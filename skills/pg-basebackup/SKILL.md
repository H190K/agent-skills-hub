---
name: pg-basebackup
version: 1.0.0
author: Hasan Albehadili
description: "Take, verify and restore a physical backup of a running PostgreSQL 16 cluster with pg_basebackup; validate it offline with pg_verifybackup or stream WAL with pg_receivewal. Use when you need a whole-cluster copy (all databases and roles), an -R replication-ready standby, or a restore runbook — measured traps: once-started backups fail verification on their runtime files, unlogged tables return empty, -X none backups cannot start. Measured live on the 16.15 distro toolchain."
---

# pg-basebackup — physical backup, verification and WAL streaming, measured on 16.15

`psql` runs SQL (see the psql skill) and `pg_dump` writes logical, per-database
archives (see the pg-dump skill). This skill covers the other half of backup
work — whole-cluster physical copies that the SQL layer never sees:
**pg_basebackup** streams the data directory of a running primary, including
every database, every role, and the server configuration; **pg_verifybackup**
validates a backup offline against its manifest; **pg_receivewal** streams WAL
segments to disk for archive-style protection. Everything below was measured
live against the PostgreSQL 16.15 distro toolchain on Ubuntu noble
(`pg_basebackup`, `pg_verifybackup`, `pg_receivewal` build
`(PostgreSQL) 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`) with a scratch
trust-auth 16.15 server. Flags shift between major versions — re-measure on
your stack before relying on a boundary.

## Tool layout and a no-root install

The binaries sit in the same package split as the other client tools:
`postgresql-client-<ver>` carries `pg_basebackup`, `pg_verifybackup` and
`pg_receivewal`; `postgresql-<ver>` carries `initdb`/`pg_ctl` and the server;
`libpq5` is the shared client library. Without root:

```bash
apt-get download postgresql-client-16 postgresql-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot ; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
$PWD/pgroot/usr/lib/postgresql/16/bin/pg_basebackup --version
```

## The invocation and connection contract

`pg_basebackup` opens a replication-protocol connection to a **running**
primary, so it needs a superuser (or a connection whose role owns
`REPLICATION`). Error output goes to stderr and every failure measured exits
**rc 1** — check the return code, not stdout emptiness:

| Situation | rc | stderr |
| --- | --- | --- |
| no `-D` | 1 | `must specify output directory or backup target` |
| dead port / missing socket | 1 | libpq `connection to server on socket "..." failed: No such file or directory` |
| nonexistent role | 1 | libpq `failed: FATAL:  role "ghost" does not exist` |
| target dir exists non-empty | 1 | `directory "..." exists but is not empty` |
| unknown option | 1 | `pg_basebackup: error: unrecognized option '...'` |

URL connection strings work exactly like the plain form:
`pg_basebackup -d 'postgres://probe@/postgres?host=/path/to/sock&port=5439' -D ...`.

Two asymmetries to know before scripting:

- **Missing parents are created.** `-D /backups/2026-12-06/base` succeeds even
  when `backups` does not exist — the whole chain is made (measured at depth
  3). Only an existing *non-empty* leaf is refused.
- `pg_receivewal` behaves the **opposite** way (see its section): its `-D`
  directory must already exist.

## The output-shape matrix

`-Fp` (plain, default) writes a ready data directory into `-D`:
`PG_VERSION`, `base/`, `pg_wal/`, config files — plus **`backup_manifest`**
(the file inventory every verification reads). `-Ft` writes three loose files
instead: `base.tar`, `pg_wal.tar` (tar mode always ships WAL in a **separate**
tar, empty `pg_wal/` member inside `base.tar`) and the manifest as a
**plain-text uncompressed file**, even under `-z`:

| Invocation | Files in `-D` |
| --- | --- |
| `-Fp` (default) | data directory + `backup_manifest` |
| `-Ft` | `backup_manifest` + `base.tar` + `pg_wal.tar` |
| `-Ft -z` | `backup_manifest` + `base.tar.gz` + `pg_wal.tar.gz` |
| `-Ft -Z server-gzip` | `backup_manifest` + `base.tar.gz` + **plain `pg_wal.tar`** |
| `-Ft -X none` | `backup_manifest` + `base.tar` (no WAL tar at all) |

Measured sizes on one small cluster: `-Ft -Z0` 39.2 MB vs `-Z9` 5.2 MB
`base.tar.gz`. The manifest (`sha256` inventory of every file plus the WAL
ranges) was 1576 lines there — the ground truth pg_verifybackup reads.

`-Z` also accepts an `explicit client|server` prefix. `server-gzip` compressed
only `base.tar` while `pg_wal.tar` stayed plain — the streamed WAL was not
server-compressed — while plain `-z` (client gzip) gzipped both tars. If exact
archive shapes matter, prefer `-z`.

## The WAL method `-X` decides whether the backup can ever start

| `-X` | Effect measured |
| --- | --- |
| `stream` (default) | One extra connection streams the WAL produced during the backup; it lands in `pg_wal/` (plain) or `pg_wal.tar` (tar) and the backup **can start by itself**. |
| `fetch` | Succeeded rc 0 with `archive_mode=off` and its WAL segment present — it collects the WAL without an archiver. The default `stream` is the usual pick. |
| `none` | No WAL stored. The restored directory **panics on first start** with `FATAL:  could not locate required checkpoint record` — verbatim, measured. `-X none` is only restorable from the WAL archive of the same server. |

`-c` controls the first checkpoint: default (`spread`) can wait for a spread
checkpoint window on a busy server; `-c fast` (checkpoint immediately) is the
script-friendly choice. On the idle scratch cluster both measured ≈3 s
(3.07 vs 3.04 s), so the difference only shows under load — but `-c fast` is
what automated scripts should pin.

## Restore runbooks

### Plain backup: the directory is the data directory

```bash
pg_ctl -D /backups/base -o "-p 5480 -k /run/sock -c listen_addresses=''" -l /backups/base.log -w start
psql -X -At -p 5480 -d app -c 'SELECT count(*) FROM t'
pg_ctl -D /backups/base -m fast stop -w
```

Measured live: the first start performs backup recovery
(`starting backup recovery with redo LSN ..., checkpoint LSN ...` then
`completed backup recovery`); after it, the clone contains **every database**
(`app`, `aux`, `postgres`) and **every role** (`pg_roles` count identical to
the primary) — physical backups are not per-database selective. File
permissions and `postgresql.conf` ride along; the plain backup starts without
any chmod since `pg_basebackup` created its own 0700 directory.

The trap inside every plain restore: **unlogged tables return empty**. A
300-row-unlogged table measured `0` rows in the clone right after backup
(`UNLOGGED` data is truncated at the clone's first startup), while its PK and
ordinary neighbors came back complete. Copy unlogged data by other means if it
matters.

### Tar backup: extract, then WAL into its own slot

```bash
mkdir -m 700 /backups/restored
tar -xf /backups/tar/base.tar -C /backups/restored
tar -xf /backups/tar/pg_wal.tar -C /backups/restored/pg_wal
```

Two measured rules hold the runbook together:

- The **extraction root gets no permissions from the tar** — `mkdir -p` leaves
  0755 and the server refuses to start:
  `FATAL:  data directory "..." has invalid permissions` with
  `DETAIL:  Permissions should be u=rwx (0700) or u=rwx,g=rx (0750).`
  Use `mkdir -m 700`, or `chmod 700` afterwards. (`tar -xzf` unpacks the
  `.gz` pair directly.)
- `pg_wal.tar` is unpacked **into the extracted tree's `pg_wal/`** member —
  `base.tar` ships that directory only as an empty entry.

Run `pg_verifybackup` **before** the first server start (next section), then
start with `pg_ctl` exactly like the plain runbook.

## pg_verifybackup — offline validation, and the once-started trap

Verification is fully offline (no server), reads the `backup_manifest` next to
the data, and checks three things: the manifest's own checksum, every listed
file's sha256 and presence, and the WAL ranges. A pristine backup verifies rc 0
with no output. Measured failure shapes — all rc 1, all stderr:

| Defect | stderr (verbatim) |
| --- | --- |
| data file corrupted | `pg_verifybackup: error: checksum mismatch for file "base/16384/2838"` |
| file deleted | `pg_verifybackup: error: "base/16384/pg_filenode.map" is present in the manifest but not on disk` |
| extra file present | `pg_verifybackup: error: "pg_stat/pgstat.stat" is present on disk but not in the manifest` |
| manifest edited | `pg_verifybackup: error: could not parse backup manifest: parsing failed` |

**Extra files are hard errors, not warnings.** And the trap that bites
every runbook: a backup directory that has **started a server once** acquires
runtime files (`pg_stat/pgstat.stat`, `backup_label.old`,
`global/pg_internal.init`) and verification fails on them for good. Verify
**before** the first start, or keep a pristine copy, or pass `-i` once per
polluted path (measured: a single `-i pg_stat/pgstat.stat` left the two other
extras failing the run).

Flags measured against `--help` on 16.15 (the two easy-to-misremember names —
`--skip-wal` and `--no-verify-wal` — **do not exist**, both fail closed with
`unrecognized option`):

| Flag | Effect |
| --- | --- |
| `-n` / `--no-parse-wal` | skip WAL parsing (checksums still verified; a `-X none` backup verifies rc 0 with it) |
| `-s` / `--skip-checksums` | skip file checksums (WAL still checked) |
| `-e` / `--exit-on-error` | stop at the first problem instead of listing all |
| `-i PATH` | ignore that relative path; repeat per path |
| `-w DIR` | look for the WAL files elsewhere |
| `-m PATH` | verify an extracted backup against a manifest stored elsewhere |

Tar backups **cannot be verified directly**: `base.tar` / `pg_wal.tar` are not
in the manifest and fail the extra-file rule (`"...is present on disk but not
in the manifest"`). Extract first, verify, then start.

## `-R` — replication-ready standby in one flag

```bash
pg_basebackup -h /sock -p 5439 -U probe -c fast -R -D /backups/standby
```

Measured on 16.15: beside `standby.signal`, pg_basebackup writes the clone's
`postgresql.auto.conf` with a full `primary_conninfo` (recording `user`,
`host`, `port`, `passfile`, `sslmode=prefer`, `gssencmode=prefer`, … from the
connection used). Starting that directory on another port — no manual config
edits — produced a live replica:

- server log: `entering standby mode` then
  `started streaming WAL from primary at 0/16000000 on timeline 1`;
- `pg_stat_wal_receiver` answered `status = streaming`;
- the primary's `pg_stat_replication` showed the standby with
  `state = streaming`.

Note for verification queries: **`pg_stat_replication` has no
`wait_event`/`wait_event_type` columns in 16** — prove streaming with
`state`, `sent_lsn`, `write_lsn`, `flush_lsn`, `replay_lsn` (measured column
list) or `pg_stat_wal_receiver.status`.

## pg_receivewal — archive-style WAL streaming

Streams WAL segments from the primary into a directory as ordinary files —
protection that survives even losing the primary, and the archive format
`pg_wal` restore jobs use. Measured contract, different from pg_basebackup at
every turn:

- **The `-D` directory must exist**: `pg_receivewal: error: could not open
  directory "...": No such file or directory` — it creates nothing
  (`pg_basebackup` creates missing parents; the WAL streamer does not).
- It writes `<oid/segment>.partial` files (24 hex chars, e.g.
  `000000010000000000000019.partial`). Run `SELECT pg_switch_wal()` on the
  primary and the partial became the finished, un-suffixed segment name
  `000000010000000000000019` (measured); a killed receiver leaves the current
  `.partial` behind (`not renaming "...", segment is not complete`).
- `-Z` takes a compression **argument** — a bare `-Z` swallows the next flag:
  `-Z -v` died with
  `pg_receivewal: error: unrecognized compression algorithm: "-v"`. Write
  `-Z gzip`; filenames then carry `.partial.gz` (`.gz` before `.partial`,
  measured `00000001000000000000001D.gz.partial`).
- `-S slot` needs a slot that **exists** on the primary:
  `pg_receivewal: error: replication slot "rws" does not exist`. And it
  **retries forever** — `disconnected; waiting 5 seconds to try again` — the
  default is a resilient daemon loop, disabled by `-n`/`--no-loop`. The same
  loop is what you see after `requested WAL segment ... has already been
  removed` (WAL recycled out from under it).
- Slot creation is server-side SQL, not this tool:
  `--create-slot` exists (long form only — the short `-C` is
  `invalid option`, measured) and pairs with `--if-not-exists`. Slot
  lifecycle: `SELECT pg_create_physical_replication_slot('rws')` /
  `pg_drop_replication_slot('rws')`. A slot that a receiver uses pins WAL on
  the primary — delete it when the receiver retires or the primary's disk
  fills.
- `-E LSN` (`--endpos`) should make the receiver exit once that LSN is
  received; on an idle cluster it did not self-exit in 10 s (still waiting for
  produced WAL), so script it with a timeout.
- In the primary's `pg_stat_replication` the receiver appears as
  `application_name = pg_receivewal`, `state = streaming` (measured).

## Recipes

Each recipe is self-cleaning and assumes a running local cluster reachable via
the connection env (`PGHOST`/`PGPORT`/`PGUSER`/`PGPASSWORD` or defaults) that
the recipe may replicate from (trust auth or a password in env), plus writable
`/tmp` space. Ports derive from the primary's.

### Recipe R1 — the full physical round-trip, proven by row count

```bash
P1="${PGPORT:-5432}"; SOCK="/tmp/pgbb_demo_sock.$P1"
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgbb_demo_src'
psql -X -d postgres -c 'CREATE DATABASE pgbb_demo_src'
psql -X -d pgbb_demo_src -c 'CREATE TABLE t(i int PRIMARY KEY); INSERT INTO t SELECT g FROM generate_series(1,7) g'
pg_basebackup -D /tmp/pgbb_demo_r1 -c fast
pg_verifybackup /tmp/pgbb_demo_r1 >/dev/null && echo verify-ok
mkdir -p "$SOCK"
pg_ctl -D /tmp/pgbb_demo_r1 -o "-p $((P1+1)) -k $SOCK -c listen_addresses=''" -l /tmp/pgbb_demo_r1.log -w start
psql -X -At -p $((P1+1)) -h $SOCK -d pgbb_demo_src -c 'SELECT count(*) FROM t'
pg_ctl -D /tmp/pgbb_demo_r1 -m fast stop -w
psql -X -d postgres -c 'DROP DATABASE pgbb_demo_src'
rm -rf /tmp/pgbb_demo_r1 "$SOCK" /tmp/pgbb_demo_r1.log
```

Expected: `verify-ok`, then the clone answers `7` — a plain backup is itself a
data directory; verify before the first start, start on a scratch port, one
count proves the physical copy.

### Recipe R2 — the tar runbook: two tars, one chmod, live clone

```bash
P1="${PGPORT:-5432}"; SOCK="/tmp/pgbb_demo_sock2.$P1"
psql -X -d postgres -c 'CREATE DATABASE pgbb_demo_src2'
psql -X -d pgbb_demo_src2 -c 'CREATE TABLE t(i int PRIMARY KEY); INSERT INTO t VALUES (3),(5),(9)'
pg_basebackup -Ft -z -D /tmp/pgbb_demo_r2 -c fast
mkdir -m 700 /tmp/pgbb_demo_r2x
mkdir -p "$SOCK"
tar -xzf /tmp/pgbb_demo_r2/base.tar.gz -C /tmp/pgbb_demo_r2x
tar -xzf /tmp/pgbb_demo_r2/pg_wal.tar.gz -C /tmp/pgbb_demo_r2x/pg_wal
pg_ctl -D /tmp/pgbb_demo_r2x -o "-p $((P1+2)) -k $SOCK -c listen_addresses=''" -l /tmp/pgbb_demo_r2x.log -w start
psql -X -At -p $((P1+2)) -h $SOCK -d pgbb_demo_src2 -c 'SELECT count(*) FROM t'
pg_ctl -D /tmp/pgbb_demo_r2x -m fast stop -w
psql -X -d postgres -c 'DROP DATABASE pgbb_demo_src2'
rm -rf /tmp/pgbb_demo_r2 /tmp/pgbb_demo_r2x "$SOCK" /tmp/pgbb_demo_r2x.log
```

Expected: the count prints `3` after the clone starts from the extracted tars.
Removing either rule — root `chmod 700`, or `pg_wal.tar` into `pg_wal/` —
fails the start (`has invalid permissions`, then `could not locate required
checkpoint record`).

### Recipe R3 — verification matrix in one pass

```bash
pg_basebackup -c fast -D /tmp/pgbb_demo_r3 >/dev/null
pg_verifybackup /tmp/pgbb_demo_r3 >/dev/null && echo clean-rc0
printf CORRUPT | dd of=$(ls /tmp/pgbb_demo_r3/base/*/2[0-9]* | head -1) bs=1 seek=8 conv=notrunc 2>/dev/null
pg_verifybackup /tmp/pgbb_demo_r3 >/dev/null 2>/tmp/pgbb_demo_verify1 ; echo "corrupt rc=$? (want 1)"
grep -m1 'checksum mismatch' /tmp/pgbb_demo_verify1
touch /tmp/pgbb_demo_r3/extra.txt
pg_verifybackup /tmp/pgbb_demo_r3 >/dev/null 2>/tmp/pgbb_demo_verify2 ; echo "extra-file rc=$? (want 1)"
grep -m1 'present on disk but not in the manifest' /tmp/pgbb_demo_verify2
rm -rf /tmp/pgbb_demo_r3 /tmp/pgbb_demo_verify1 /tmp/pgbb_demo_verify2
```

Expected: `clean-rc0` first; after the byte flip, rc `1` plus a
`checksum mismatch` line naming the heap file; with `extra.txt` dropped in,
rc `1` plus the `present on disk but not in the manifest` line — extra files
are errors, not warnings.

### Recipe R4 — the `-X none` backup that cannot start

```bash
P1="${PGPORT:-5432}"
psql -X -d postgres -c 'CREATE DATABASE pgbb_demo_src4'
psql -X -d pgbb_demo_src4 -c 'CREATE TABLE t(i int); INSERT INTO t VALUES (1),(2),(3)'
pg_basebackup -X none -D /tmp/pgbb_demo_r4 -c fast >/dev/null
mkdir -p /tmp/pgbb_demo_sock4
pg_ctl -D /tmp/pgbb_demo_r4 -o "-p $((P1+4)) -k /tmp/pgbb_demo_sock4 -c listen_addresses=''" -l /tmp/pgbb_demo_r4.log -w start >/dev/null 2>&1 ; echo "start rc=$? (want 1)"
grep -m1 'could not locate required checkpoint record' /tmp/pgbb_demo_r4.log
psql -X -d postgres -c 'DROP DATABASE pgbb_demo_src4'
rm -rf /tmp/pgbb_demo_r4 /tmp/pgbb_demo_r4.log /tmp/pgbb_demo_sock4
```

Expected: the start fails rc `1` and the log names
`could not locate required checkpoint record` — the proof that a backup
without WAL is unstartable, so default `-X stream` (or a WAL archive) is not
optional for self-contained restores.

### Recipe R5 — the `-R` standby, verified streaming

```bash
P1="${PGPORT:-5432}"; SOCK="/tmp/pgbb_demo_sock5.$P1"
psql -X -d postgres -c 'CREATE DATABASE pgbb_demo_src5'
psql -X -d pgbb_demo_src5 -c 'CREATE TABLE t(i int PRIMARY KEY); INSERT INTO t SELECT g FROM generate_series(1,11) g'
pg_basebackup -R -c fast -D /tmp/pgbb_demo_r5 >/dev/null
ls /tmp/pgbb_demo_r5/standby.signal
mkdir -p "$SOCK"
pg_ctl -D /tmp/pgbb_demo_r5 -o "-p $((P1+5)) -k $SOCK -c listen_addresses=''" -l /tmp/pgbb_demo_r5.log -w start
sleep 3
psql -X -At -p $((P1+5)) -h $SOCK -d postgres -c 'SELECT status FROM pg_stat_wal_receiver'
psql -X -At -d postgres -c 'SELECT count(*) FROM pg_stat_replication WHERE state=$$streaming$$'
psql -X -At -p $((P1+5)) -h $SOCK -d pgbb_demo_src5 -c 'SELECT count(*) FROM t'
pg_ctl -D /tmp/pgbb_demo_r5 -m fast stop -w
psql -X -d postgres -c 'DROP DATABASE pgbb_demo_src5'
rm -rf /tmp/pgbb_demo_r5 "$SOCK" /tmp/pgbb_demo_r5.log
```

Expected: `standby.signal` present; the receiver answers `streaming`; the
primary counts `1` streaming replica; the standby reads `11` original rows.
`-R` wrote the primary connection itself — no config editing.

### Recipe R6 — receivewal: pre-existing dirs, partial files, the switch

```bash
P1="${PGPORT:-5432}"
mkdir -p /tmp/pgbb_demo_r6wal
PIDFILE=/tmp/pgbb_demo_r6wal.pid
pg_receivewal -D /tmp/pgbb_demo_r6wal & echo $! > "$PIDFILE"
sleep 2
ls /tmp/pgbb_demo_r6wal | head -3
psql -X -At -d postgres -c 'SELECT pg_switch_wal()' >/dev/null
sleep 2
ls /tmp/pgbb_demo_r6wal | head -3
kill $(cat "$PIDFILE") 2>/dev/null
sleep 1
rm -rf /tmp/pgbb_demo_r6wal "$PIDFILE"
```

Expected: a `.partial` file at first listing, and after the server-side WAL
switch, the same segment **renamed without the suffix**. Removing the
`mkdir -p` reproduces the measured refusal: `could not open directory "..."`,
No such file or directory — the directory must pre-exist.

## Version hygiene

- Measured on **16.15** distro clients and server (Ubuntu noble packages
  `postgresql-client-16`, `postgresql-16`, `libpq5` at
  `16.15-0ubuntu0.24.04.1`). Manifest naming, verify message wording, the
  `server-` compression prefix, `--create-slot` (long-form only on 16), the
  receivewal `-Z`-swallow behavior and the `pg_stat_replication` column list
  are version-specific — re-measure on any other major.
- Copyright banner of the toolchain: `Portions Copyright (c) 1996-2023,
  PostgreSQL Global Development Group` (plus the Berkeley regents line), per
  `psql \copyright`.
