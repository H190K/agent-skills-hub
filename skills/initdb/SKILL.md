---
name: initdb
version: 1.0.0
author: Hasan Albehadili
description: "Create a fresh PostgreSQL data directory with initdb and know what it refuses. Use when bootstrapping a cluster: default trust auth plus the pg_hba.conf shapes it writes, -A/--auth-local/--auth-host with the peer-ident host mirror, the --pwfile first-line-only password law, md5s password_encryption coercion, encoding/locale pairing, --data-checksums, --wal-segsize, group access and -X WAL relocation, and the -S sync-only passthrough that happily syncs an empty directory. Measured on 16.16."
---

# initdb — the cluster constructor, measured on 16.16

`initdb` builds the data directory of a new PostgreSQL cluster: the
`PG_VERSION` marker, the global system catalogs, the `template0`/`template1`
template databases, the default `postgres` database, and the three config
files (`postgresql.conf`, `pg_hba.conf`, `pg_ident.conf`). There is no
second chance at option time: the auth layout, encoding, locale, checksum
setting, superuser name, group access mode and WAL geometry in this file are
all decided once, and undoing any of them later costs a dump/reload or an
offline tool run. So the interesting engineering is knowing exactly which
decisions initdb makes for you (and whether it will warn about them) before
you commit them to disk.

Everything below was measured live on PostgreSQL 16.16 (Ubuntu noble,
`postgresql-16 16.16-0ubuntu0.24.04.1`) against scratch clusters covering
the default/no-`-A` split, every common auth method, the local/host option
split, password-file edge cases, all the refusal paths, checksums, WAL
segment size, group access and WAL relocation, with source checks against
the `REL_16_STABLE` tree where a claim is noted as coming from `initdb.c`.
The help surface is version-build bound — re-read `initdb --help` on your
build before trusting an unmeasured flag.

## Tool layout and install

`initdb` ships in the **server** package (`postgresql-16`, under
`usr/lib/postgresql/16/bin/`) — the client package alone does not carry it.
Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
initdb --version
```

## The exit-code contract is binary

Unlike `pg_ctl` (whose `status` uses the LSB 3/4 codes) or `pg_isready`
(usage errors exit 3), `initdb` has exactly two outcomes:

| rc | meaning | shapes measured |
| - | - | - |
| 0 | created, or a no-op success | every success path, including `-S` on a junk directory and `-s` discovery runs |
| 1 | everything else | all refusals, usage errors, bad option values, `-c` failures, wrong-directory cases |

Measured usage-error shape: `initdb --definitely-bogus-flag` prints
`initdb: unrecognized option '--definitely-bogus-flag'` plus a `hint:` line
pointing at `--help`, rc 1. With no `-D` and no (or an empty) `PGDATA`:
`initdb: error: no data directory specified` with the
`-D or the environment variable PGDATA` hint, rc 1.

One refusal is source-cited only, since the prober was not root:
`initdb.c` checks `geteuid() == 0` and exits with `initdb: error: cannot be
run as root` — the cluster must be owned by the user who will run the
server, and root may not create it.

## The default is trust — on every line, but the warning only names local

With no `-A`, no `--auth-local` and no `--auth-host` (source: each of the
two methods independently falls back to `trust` with a warning flag):
initdb still succeeds rc 0, and the generated `pg_hba.conf` is trust on all
six default lines — local socket, both loopback host lines, and the
replication pairs:

```
local   all             all                                     trust
host    all             all             127.0.0.1/32            trust
host    all             all             ::1/128                 trust
local   replication     all                                     trust
host    replication     all             127.0.0.1/32            trust
host    replication     all             ::1/128                 trust
```

The file also gets a long trailing comment block warning that trust is
enabled ("If you do not trust all your local users, use another
authentication method."). On stderr initdb adds:

```
initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.
```

The warning's wording names only *local connections*, but the measured
file shows loopback TCP/IP was made trust as well — do not read the warning
as scoping. And the warning fires exactly once, from the defaulting path
(source: `check_authmethod_unspecified()` sets the warning flag):
an **explicit** `-A trust` is completely silent — same file contents, zero
stderr lines, measured. Scripts that detect "am I on trust?" must read
`pg_hba.conf`, not parse initdb's stderr.

## The auth matrix: one `-A`, two independent flags

`-A/--auth=METHOD` sets *both* the local-socket and host methods (source:
`authmethodlocal = authmethodhost = ...`), then applies a mirror rule
(source comment verbatim in `initdb.c`: "Mirrored, when peer is specified,
use ident for TCP/IP connections"): if the host side ended up `ident`, the
local side becomes `peer`; if the local side ended up `peer`, the host side
becomes `ident`. Measured consequences:

- `initdb -A peer` and `initdb -A ident` write **byte-identical**
  `pg_hba.conf` files: local lines `peer`, host lines `ident`. Both exit
  rc 0, and the cluster boots. There is no way to say "peer for TCP" — the
  flag you pass silently rewrites the other side.
- `initdb -A bogus` refuses with
  `initdb: error: invalid authentication method "bogus" for "local"
  connections` — note the message reports the *local* side, which the
  option parser validates first, rc 1.

The valid method lists differ per side (source tables), so methods legal on
sockets are not all legal on host lines and vice versa. In practice the
socket-only method is `peer` (mirrored to `ident` for host lines), the
TCP-side specials are `ident` (mirrored back to `peer`), `cert` (requires a
TLS build) and `gss`/`sspi`/`ldap` per build; both sides accept
`trust`, `reject`, `scram-sha-256`, `md5`, `password` and `radius`.

`--auth-local=METHOD` and `--auth-host=METHOD` set the two sides
independently, which is the only way out of the mirror rule:

```bash
initdb -D "$DATA" --auth-local trust --auth-host scram-sha-256 -U probe
```

### The password gate only checks one pair of conditions

Source (`check_need_password()`): a superuser password is *required* only
when **both** the local and the host method are password-family
(`md5`, `password` or `scram-sha-256`). Measured shapes:

- `-A scram-sha-256` (both sides) with no password source →
  `initdb: error: must specify a password for the superuser to enable
  password authentication`, rc 1.
- `--auth-local trust --auth-host scram-sha-256` with **no** password
  source → rc 0, cluster built — and verified by booting + connecting: the
  superuser's `pg_authid.rolpassword` is `NULL`. The cluster runs, socket
  logins pass (trust local), but TCP logins prompt for a password and then
  fail with `FATAL: password authentication failed for user "probe"`. A
  quiet initdb success here does not mean the cluster is reachable over
  TCP — the host lines demand a password that does not exist.

### --pwfile: the first-line law

`--pwfile=FILE` reads **only the first line** (source: one `pg_get_line()`
call, CR/LF stripped — the rest of the file is never consulted) as the new
superuser's password. Measured edge cases, each rc 1:

- missing file: `initdb: error: could not open file "X" for reading: No
  such file or directory`
- empty file: `initdb: error: password file "X" is empty`
- `-W/--pwprompt` together with `--pwfile: initdb: error: password prompt
  and password file cannot be specified together`

`-W` (prompt) is the TTY-only alternative; there is no interactive prompt
fallback behind `--pwfile`.

### What the superuser password verifier becomes

initdb also rewrites `password_encryption` in `postgresql.conf` when it
must (source: when one side is `md5` and the other is *not*
`scram-sha-256`; note a `hash` was chosen only for md5 — `password` and
the scram family never touch the setting). Measured verifier outcomes
(booted each cluster, then read `pg_authid.rolpassword`):

- `-A md5 --pwfile` → `postgresql.conf` gains an uncommented
  `password_encryption = md5` line, and the stored verifier is an **md5**
  hash.
- `-A password --pwfile` → `pg_hba.conf` says `password`, but the setting
  is untouched, so the verifier is a **SCRAM-SHA-256** hash — the hba
  method controls what the *wire* sees, the GUC controls what is stored.
- `--auth-local scram-sha-256 --auth-host md5` → no coercion (the
  condition fails), password line absent from `postgresql.conf`, verifier
  SCRAM — and this combination still authenticates over the md5 hba line,
  since md5 hba entries accept SCRAM verifiers (measured end-to-end).

## Refusals — the measured battery (each rc 1 with its exact error)

- directory exists and holds anything at all (including a lone `PG_VERSION`):
  `initdb: error: directory "X" exists but is not empty` plus the
  remove-or-empty hint. There is no "resume/upgrade into this directory"
  path — check emptiness *before* pointing `-D` at it.
- `--wal-segsize=3` / `=12` / `=2048`:
  `initdb: error: argument of --wal-segsize must be a power of two between
  1 and 1024` (unit is MB; defaults 16).
- bogus encoding: `initdb: error: "BOGUSENC" is not a valid server
  encoding name`.
- relative WAL directory: `initdb: error: WAL directory location must be
  an absolute path`; non-empty WAL dir: the same not-empty refusal as the
  data dir, with a WAL-specific hint.
- unknown `-c` name (`initdb -c bogus_guc_x=42`): rc 1 — the *bootstrap
  backend* dies with a timestamped
  `LOG: unrecognized configuration parameter "bogus_guc_x" in file
  ".../postgresql.conf" line N` and `FATAL: configuration file ... contains
  errors`, and the half-built directory is cleaned up. It fails late, from
  the server process, not from the option parser.
- root: see the exit-code section (source-cited).

## The irreversible choices, and what they look like in the control file

These are the settings later tools must live with — `pg_checksums` can
convert checksums only offline, WAL segment size is fixed in the control
file, and locale/encoding are baked into template0:

```
--data-checksums   -> pg_controldata: Data page checksum version:  1
omitted (default)  -> Data page checksum version:  0  and the initdb
                      output line 'Data page checksums are disabled.'
--wal-segsize=64   -> Bytes per WAL segment:  67108864
omitted            -> Bytes per WAL segment:  16777216
--locale=C         -> 'The default database encoding has accordingly
                      been set to "SQL_ASCII".'
--locale=en_US.UTF-8 -> ... set to "UTF8".
```

(the "accordingly been set to" line only prints when `-E` is omitted; an
explicit `-E UTF8` with `--locale=C` is *accepted*, because the C locale's
SQL_ASCII passes the mismatch check — measured rc 0. The hard
`encoding mismatch` error is source-cited from `initdb.c`: the encoding you
selected and the encoding the locale uses "do not match. This would lead
to misbehavior in various character string processing functions.")

Others measured on `pg_controldata`/the tree:

- `-g/--allow-group-access` → data directory mode `750` (default `700`)
  and an uncommented `log_file_mode = 0640` in `postgresql.conf`, so
  group members can read logs produced later.
- `-U NAME` → the superuser's name. The default is the **OS user's name**
  — measured via `-s` output (`POSTGRES_SUPERUSERNAME=`). Scripts that
  assume `postgres` must pass `-U postgres` explicitly.
- `-X WALDIR` relocates WAL: `pg_wal` becomes a symlink to the (absolute,
  empty) target, holding the WAL segment file and `archive_status/`. The
  target gets no `PG_VERSION` of its own (measured listing).
- `--locale-provider=icu --icu-locale=...` (16.x surface) is accepted by
  the distro build, rc 0.

## What the finished directory looks like

Exactly five regular files at the top level (measured listing):
`PG_VERSION` (`16`), `postgresql.conf`, `postgresql.auto.conf`,
`pg_hba.conf`, `pg_ident.conf` — plus the catalog subdirectories.
`postgresql.auto.conf` is 88 bytes of pure comment ("Do not edit this file
manually! It will be overwritten by the ALTER SYSTEM command"). The
generated `postgresql.conf` is the commented sample with a handful of
values baked *uncommented* by initdb — measured set:
`max_connections = 100`, `shared_buffers = 128MB`,
`dynamic_shared_memory_type = posix`, `max_wal_size = 1GB`,
`min_wal_size = 80MB`, `datestyle = 'iso, mdy'`, `timezone` and
`log_timezone` (from the host clock zone), `lc_messages`/`lc_monetary`/
`lc_numeric`/`lc_time` (from the host locale) and
`default_text_search_config`. Host-dependent values land here, so two
`initdb` runs on different machines differ more than you might expect.

Success output tail:

```
creating directory canon ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... Europe/Istanbul
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

Success. You can now start the database server using:

    pg_ctl -D canon -l logfile start
```

`--no-instructions` suppresses that final block (measured), and `-c
NAME=VALUE` bakes any *known* GUC into the file uncommented (measured
`-c fsync=off` → `fsync = off ...`). Unknown names fail as in the
refusals section.

## -S/--sync-only verifies nothing

`-S` is "fsync what would be there and exit" — and it performs no
cluster verification at all (source: after a bare readability `pg_check_dir`
it calls `fsync_pgdata()` directly). Measured:

- on a healthy *stopped* cluster: `syncing data to disk ... ok`, rc 0.
- on an **empty** directory and on a junk directory containing one text
  file: it still prints `syncing data to disk ... ok` and exits **rc 0**,
  after emitting per-file stderr errors for paths that don't exist
  (`initdb: error: could not stat file "X/pg_wal": No such file or
  directory` and the same for `pg_tblspc`). The `ok` and rc 0 mean nothing
  except "fsync pass finished".
- on a nonexistent directory:
  `initdb: error: could not access directory "X": No such file or
  directory`, rc 1 — the only honest failure.

So never use `-S` as a cluster-health probe; read `pg_controldata` (or the
cluster state) instead.

## -s/--show is the real dry run

`-s` prints its resolution on stderr and exits rc 0 *without creating the
directory* (measured):

```
VERSION=16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)
PGDATA=/abs/path/show-target
share_path=/abs/pgroot/usr/share/postgresql/16
PGPATH=/abs/pgroot/usr/lib/postgresql/16/bin
POSTGRES_SUPERUSERNAME=<os-user>
POSTGRES_BKI=/abs/pgroot/usr/share/postgresql/16/postgres.bki
POSTGRESQL_CONF_SAMPLE=/abs/pgroot/usr/share/postgresql/16/postgresql.conf.sample
PG_HBA_SAMPLE=/abs/pgroot/usr/share/postgresql/16/pg_hba.conf.sample
PG_IDENT_SAMPLE=/abs/pgroot/usr/share/postgresql/16/pg_ident.conf.sample
```

That is how to learn which files your build actually reads (via `-L` they
can be redirected) and what the default superuser name will be. There is no
other non-interactive dry run; `-n/--no-clean` is a debugging flag that
keeps the wreckage after a failed run, not a preview.

## -N/--no-sync is quieter than you think

In the 16.16 build, `-N` produces **no warning line at all** ("disabling
sync for data directory" is not in this build's output — do not copy later
docs onto 16). The skip notice lands on **stdout**, unprefixed, right
before the Success block, where it reads like ordinary output tail:

```
Sync to disk skipped.
The data directory might become corrupt if the operating system crashes.
```

If your harness greps stderr for these lines, it will see nothing; they are
on stdout. Nothing about `-N` warns on stderr in this build (measured:
empty stderr with the notices on stdout).

## Recipes

Each recipe is self-contained: it downloads the server packages (skip the
`apt-get` block if the binaries already exist), builds scratch clusters in
a temp directory, boots on private ports with absolute socket directories,
and asserts measured shapes. Ports 5624-5628 are used; pick another private
range if they are taken. Run with `bash <file>`.

### Recipe 1 — a plain cluster: rc contract, control-file defaults, modes

```bash
set -e
T="$(pwd)/initdb-recipe1"; rm -rf "$T"; mkdir -p "$T"
if ! command -v initdb >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
initdb -D "$T/data" -A trust -U probe > "$T/init.out" 2> "$T/init.err"
test -s "$T/init.out"
grep -q 'Success. You can now start the database server using' "$T/init.out"
test ! -s "$T/init.err"
grep -q 'Data page checksums are disabled.' "$T/init.out"
grep -q 'Data page checksum version:[[:space:]]*0' <(pg_controldata "$T/data")
grep -q 'Bytes per WAL segment:[[:space:]]*16777216' <(pg_controldata "$T/data")
grep -q '^16$' "$T/data/PG_VERSION"
test "$(stat -c %a "$T/data")" = "700"
echo OK1
```

### Recipe 2 — the default vs explicit trust split

```bash
set -e
T="$(pwd)/initdb-recipe2"; rm -rf "$T"; mkdir -p "$T"
if ! command -v initdb >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
# no -A at all: rc 0, warning on stderr, trust on all six lines
initdb -D "$T/default" -U probe -N > "$T/o1" 2> "$T/e1"
test "$(grep -c 'warning: enabling "trust" authentication' "$T/e1")" = "1"
test "$(grep -c 'trust' "$T/default/pg_hba.conf")" -ge 6
grep -q 'use another authentication method' "$T/default/pg_hba.conf"
# explicit -A trust: no warning, hba content still trust; stderr empty
initdb -D "$T/explicit" -A trust -U probe > "$T/o2" 2> "$T/e2"
test ! -s "$T/e2"
grep -q '127.0.0.1/32[[:space:]]*trust' "$T/explicit/pg_hba.conf"
# C locale passes an explicit UTF8 (SQL_ASCII exemption), SQL_ASCII default
initdb -D "$T/caloc" --locale=C -U probe -N 2>/dev/null | grep -q 'set to "SQL_ASCII"'
echo OK2
```

### Recipe 3 — scram-sha-256 and the first-line password law

```bash
set -e
T="$(pwd)/initdb-recipe3"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v initdb >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
printf 'correctpw\nwrongpw-never-read\n' > "$T/pwfile"
# scram on both sides without a password source is refused
RC=$(initdb -D "$T/x" -A scram-sha-256 -U probe -N > "$T/r1.out" 2> "$T/r1.err"; echo $?); test "$RC" = "1"
grep -q 'must specify a password for the superuser' "$T/r1.err"
test ! -e "$T/x"      # the refusal leaves no directory behind (measured)
HBA() { grep -v '^#' "$T/data/pg_hba.conf" | grep -v '^[[:space:]]*$'; }
initdb -D "$T/data" -A scram-sha-256 --pwfile="$T/pwfile" -U probe -N >/dev/null 2>&1
HBA | grep -q 'local[[:space:]]\+all[[:space:]]\+all[[:space:]]\+scram-sha-256'
HBA | grep -q '127.0.0.1/32[[:space:]]\+scram-sha-256'
pg_ctl -D "$T/data" -l "$T/s.log" start -o "-p 5624 -k $T/sock -c listen_addresses=''" >/dev/null
PGPASSWORD=correctpw psql -At -h "$T/sock" -p 5624 -U probe -d postgres </dev/null -c "SELECT 'connected-first-line'"
RC=$(PGPASSWORD=wrongpw-never-read psql -At -h "$T/sock" -p 5624 -U probe -d postgres </dev/null -c "SELECT 1" > "$T/fail.out" 2> "$T/fail.err"; echo $?)
test "$RC" = "2"
grep -q 'password authentication failed for user "probe"' "$T/fail.err"
VP=$(PGPASSWORD=correctpw psql -At -h "$T/sock" -p 5624 -U probe -d postgres </dev/null \
     -c "SELECT substr(rolpassword,1,13) FROM pg_authid WHERE rolname='probe'")
test "$VP" = "SCRAM-SHA-256"
pg_ctl -D "$T/data" stop >/dev/null
echo OK3
```

### Recipe 4 — what `-A md5` and `-A password` actually store

```bash
set -e
T="$(pwd)/initdb-recipe4"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v initdb >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
printf 'correctpw\n' > "$T/pwfile"
# md5 on both sides bakes password_encryption = md5 and stores md5 verifiers
initdb -D "$T/md5" -A md5 --pwfile="$T/pwfile" -U probe -N >/dev/null 2>&1
grep -q '^password_encryption = md5' "$T/md5/postgresql.conf"
pg_ctl -D "$T/md5" -l "$T/m.log" start -o "-p 5625 -k $T/sock -c listen_addresses=''" >/dev/null
V1=$(PGPASSWORD=correctpw psql -At -h "$T/sock" -p 5625 -U probe -d postgres </dev/null \
     -c "SELECT substr(rolpassword,1,3) FROM pg_authid WHERE rolname='probe'")
test "$V1" = "md5"
pg_ctl -D "$T/md5" stop >/dev/null
# 'password' hba method, untouched GUC: SCRAM verifier still stored
initdb -D "$T/pw" -A password --pwfile="$T/pwfile" -U probe -N >/dev/null 2>&1
P1=$(grep -v '^#' "$T/pw/pg_hba.conf" | grep 'local[[:space:]]\+all[[:space:]]\+all' | awk '{print $NF}')
test "$P1" = "password"
pg_ctl -D "$T/pw" -l "$T/p.log" start -o "-p 5626 -k $T/sock -c listen_addresses=''" >/dev/null
V2=$(PGPASSWORD=correctpw psql -At -h "$T/sock" -p 5626 -U probe -d postgres </dev/null \
     -c "SELECT substr(rolpassword,1,13) FROM pg_authid WHERE rolname='probe'")
test "$V2" = "SCRAM-SHA-256"
pg_ctl -D "$T/pw" stop >/dev/null
echo OK4
```

### Recipe 5 — the peer/ident mirror and the no-password host trap

```bash
set -e
T="$(pwd)/initdb-recipe5"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v initdb >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
# -A peer and -A ident write byte-identical hba files
initdb -D "$T/apeer" -A peer -U probe -N >/dev/null 2>&1
initdb -D "$T/aident" -A ident -U probe -N >/dev/null 2>&1
cmp "$T/apeer/pg_hba.conf" "$T/aident/pg_hba.conf"
grep -q 'local[[:space:]]\+all[[:space:]]\+all[[:space:]]\+peer' <(grep -v '^#' "$T/apeer/pg_hba.conf")
grep -q '127.0.0.1/32[[:space:]]\+ident' <(grep -v '^#' "$T/apeer/pg_hba.conf")
# host-only scram needs no pwfile: rc 0, superuser has NO password
initdb -D "$T/split" --auth-local trust --auth-host scram-sha-256 -U probe -N >/dev/null 2>&1
pg_ctl -D "$T/split" -l "$T/s1.log" start -o "-p 5627 -k $T/sock -c listen_addresses=''" >/dev/null
NP=$(psql -At -h "$T/sock" -p 5627 -U probe -d postgres </dev/null \
     -c "SELECT COALESCE(rolpassword,'<NULL>') FROM pg_authid WHERE rolname='probe'")
test "$NP" = "<NULL>"
pg_ctl -D "$T/split" stop >/dev/null
# now the TCP half demands the password that does not exist
pg_ctl -D "$T/split" -l "$T/s2.log" start -o "-p 5628 -k $T/sock -c listen_addresses=127.0.0.1" >/dev/null
RC=$(PGPASSWORD=wrongpw psql -At -h 127.0.0.1 -p 5628 -U probe -d postgres </dev/null -c "SELECT 1" > "$T/hf.out" 2> "$T/hf.err"; echo $?)
test "$RC" = "2"
grep -q 'password authentication failed for user "probe"' "$T/hf.err"
pg_ctl -D "$T/split" stop >/dev/null
echo OK5
```

### Recipe 6 — refusals, the -S passthrough, -c failures, -N placement

```bash
set -e
T="$(pwd)/initdb-recipe6"; rm -rf "$T"; mkdir -p "$T"
if ! command -v initdb >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
# non-empty dir (a lone PG_VERSION counts too)
mkdir -p "$T/occupied" && touch "$T/occupied/PG_VERSION"
RC=$(initdb -D "$T/occupied" -N > "$T/nn.out" 2> "$T/nn.err"; echo $?); test "$RC" = "1"
grep -q 'exists but is not empty' "$T/nn.err"
# bad segment size
RC=$(initdb -D "$T/badseg" --wal-segsize=3 -N > /dev/null 2> "$T/seg.err"; echo $?); test "$RC" = "1"
grep -q 'power of two between 1 and 1024' "$T/seg.err"
# bogus method
RC=$(initdb -D "$T/badm" -A nonsense -N > /dev/null 2> "$T/m.err"; echo $?); test "$RC" = "1"
grep -q 'invalid authentication method "nonsense" for "local" connections' "$T/m.err"
# relative WAL dir
RC=$(initdb -D "$T/wx" -X walrel -N > /dev/null 2> "$T/w.err"; echo $?); test "$RC" = "1"
grep -q 'must be an absolute path' "$T/w.err"
# unknown -c name fails from the bootstrap backend, dir cleaned
RC=$(initdb -D "$T/badc" -c no_such_guc_xyz=1 -A trust -U probe -N > /dev/null 2> "$T/c.err"; echo $?); test "$RC" = "1"
grep -q 'unrecognized configuration parameter "no_such_guc_xyz"' "$T/c.err"
test ! -e "$T/badc"   # the failure leaves no directory behind (measured)
# -S on an empty directory: rc 0 with per-file errors, then ok
mkdir -p "$T/emptyd"
initdb -S "$T/emptyd" > "$T/s1.out" 2> "$T/s1.err"; test "$?" = "0"
grep -q 'could not stat file.*pg_wal' "$T/s1.err"
grep -q 'ok' "$T/s1.out"
# -S on a real stopped cluster: clean ok, no per-file errors
initdb -D "$T/real" -A trust -U probe -N >/dev/null 2>&1
initdb -S "$T/real" > "$T/s2.out" 2> "$T/s2.err"
test "$(grep -c 'could not stat' "$T/s2.err")" = "0"
# -s discovery: rc 0, nothing created, settings on stderr
initdb -D "$T/showt" -s > "$T/s3.out" 2> "$T/s3.err"
grep -q '^VERSION=' "$T/s3.err"; test ! -e "$T/showt"
# -N notice: unprefixed, lands on stdout right before the Success block
initdb -D "$T/nosync" -A trust -U probe -N > "$T/n.out" 2> "$T/n.err"
test ! -s "$T/n.err"
grep -q 'Sync to disk skipped' "$T/n.out"
grep -q 'might become corrupt' "$T/n.out"
# --no-instructions suppresses the Success block
initdb -D "$T/noins" -A trust -U probe -N --no-instructions > "$T/ni.out" 2>/dev/null
test "$(grep -c 'Success' "$T/ni.out")" = "0"
echo OK6
```

## Related

- `pg_ctl` — start the freshly-built cluster (the Success block even
  suggests the command); also the `-o` start-time options.
- `pg_controldata` — read back the checksum version, WAL segment size and
  locale decisions recorded above.
- `pg_checksums` — the offline tool for the checksum choice you cannot
  change with initdb again.
- `psql` — the client that will authenticate against the `pg_hba.conf`
  written here (and where `pg_authid.rolpassword` verifier checks run).
