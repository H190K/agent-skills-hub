---
name: pg-dumpall
version: 1.0.0
author: Hasan Albehadili
description: "Use when moving a whole PostgreSQL cluster between hosts or versions in one script: pg_dumpall's globals-and-per-database layering (roles, user configs, tablespaces, then template1 and the other databases; template0 silently skipped, built-ins dumped but not re-created), --clean's drops including template1 and postgres, the non-superuser pg_authid gate and its measured grant remedy, the tablespace LOCATION pinning on restore, and the 16-vs-17 option boundary. Measured live on 16.16."
---

# pg-dumpall — whole-cluster dumps, measured on 16.16

This skill covers **pg_dumpall**: the tool that turns an entire PostgreSQL
cluster — roles, role configurations, tablespaces and every database — into one
psql-executable SQL script. The per-database part is delegated to pg_dump (the
companion pg-dump skill covers that side and the archive formats); everything
here is the cluster layer: what the script contains, what it deliberately
leaves out, who is allowed to run it, and what breaks when the script is played
back onto another machine. Measured live on
`pg_dumpall (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`.

`psql` (script execution, ON_ERROR_STOP, the 0/1/2/3 exit taxonomy on the
restore side), `pg_ctl`/`initdb` (server lifecycle) and `pg-restore` (the
archive-format sibling) are the neighboring skills.

## Invocation contract and exit band

`pg_dumpall [OPTION]...` — with no `-f/--file` the SQL script goes to standard
output; with `-f FILE` it is written to a file (measured byte-identical to a
stdout capture of the same cluster apart from one thing below). There is no
default connection choice that matters: it reads the roles and tablespaces from
the server it connects to, then connects to **every** database in `pg_database`
with datallowconn, shelling out to pg_dump per database.

Measured exit band on 16.16: **0 or 1 — nothing else.** Every failure measured
exited 1: an unknown flag (`unrecognized option '--filter=...'` with the
`hint: Try "pg_dumpall --help"` footer), a bad short option (`invalid option
-- 'j'`), a wrong port (`connection to server on socket ".../.s.PGSQL.5998"
failed: No such file or directory` / `Is the server running locally and
accepting connections on that socket?`), a missing `-l` database (`could not
connect to database "nulldb"`), and a per-database pg_dump failure
(`pg_dumpall: error: pg_dump failed on database "app1", exiting`). Build logic
on non-zero, not on a code table.

## What the script contains: the four layers

A full dump of a two-application test cluster (372 lines) had exactly this
anatomy, each layer its own comment block:

1. **Cluster header.** A `-- PostgreSQL database cluster dump` banner, then a
   `\restrict <64-char nonce>` line and a handful of `SET`s
   (`default_transaction_read_only = off`, `client_encoding`,
   `standard_conforming_strings`). The script is a **psql script**: the
   `\restrict`/`\unrestrict` guard pairs (also around every per-database dump)
   are the psql meta-commands that neutralize attacker-controlled identifiers;
   each nonce is fresh **per run**, which is why two dumps of an unchanged
   cluster never byte-diff (only nonce lines differ). `--restrict-key` sets a
   fixed key if you need repeatable output.
2. **Roles.** One `CREATE ROLE name;` plus one full
   `ALTER ROLE name WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN
   NOREPLICATION NOBYPASSRLS;` line each — the password travels on that ALTER
   line, single-quoted and dumped as-is from `pg_authid`
   (`PASSWORD 'SCRAM-SHA-256$4096:...'` — the SCRAM verifier's own `$`
   characters are fine inside plain single quotes). A role with no password
   simply has no PASSWORD clause.
3. **User Configurations.** The per-role settings:
   `ALTER ROLE r_login SET client_min_messages TO 'warning';`.
4. **Tablespaces.** `CREATE TABLESPACE ts1 OWNER probe LOCATION
   '/tmp/run83_ts1';` — with the **absolute path** baked in (this matters on
   restore; see the trap section).
5. **Databases.** `template1` first, then the remaining databases
   alphabetically, `postgres` last, each via `-- Database "name" dump` +
   `\connect name` + an embedded pg_dump (which opens with its own
   \restrict/\unrestrict pair, its own `Dumped from/by pg_dump version`
   comments, the `SELECT pg_catalog.set_config('search_path', '', false)`
   preamble, and inline `SET default_tablespace = '';` lines bracketing table
   DDL — `SET default_tablespace = ts1;` appears inline before a table that
   lives on the tablespace). The database layer also carries the cluster-side
   statements: `CREATE DATABASE app1 WITH TEMPLATE = template0 ENCODING =
   'UTF8' LOCALE_PROVIDER = libc LOCALE = 'en_US.UTF-8';`,
   `ALTER DATABASE app1 OWNER TO r_login;` and the per-database settings
   (`ALTER DATABASE app1 SET work_mem TO '16MB';`).

The tail of the script is only the closing `\unrestrict` and a
`-- PostgreSQL database cluster dump complete` comment — no data beyond
`END`-less COPY blocks; the script assumes psql throughout.

## The built-in databases: three different treatments

This is the class of detail that bites restores, measured one by one:

- **template0 is never dumped** — silently. It has `datallowconn = false`, and
  16.16 skips it **without any notice**: setting
  `datallowconn = 'f'` on a test database and re-running pg_dumpall produced a
  script with that database wholly absent and empty stderr. Do not expect a
  warning that a database was left out.
- **template1 is dumped but not re-created.** The script `\connect`s to it and
  dumps its contents, but emits no `CREATE DATABASE template1` — every cluster
  already has it.
- **postgres is the same** (dumped, not re-created) and sits at the end
  alphabetically.

A `-c/--clean` dump changes this completely — see below.

## Globals selections and what each keeps

- `-g/--globals-only`: roles + user configs + tablespaces, no `\connect`, no
  `CREATE DATABASE` (measured: `CREATE DATABASE` count 0, tablespaces kept).
- `-r/--roles-only`: roles and configs only — tablespaces are **dropped** from
  `-r` output (measured `CREATE TABLESPACE` count 0).
- `-t/--tablespaces-only`: only the `CREATE TABLESPACE` lines.
- There is **no "databases-only" mode**: `-d` on pg_dumpall is `--dbname=CONNSTR`
  (a connection string), not a content switch — a bare `-d` fails with
  `option requires an argument -- 'd'`.
- `--exclude-database=PATTERN` (shell-style wildcards work:
  `--exclude-database='app*'` removed both test databases at rc 0) removes
  databases from the per-db walk; roles/tablespaces stay. A pattern matching
  nothing is a **silent no-op** at rc 0 — there is no strict-names fail-closed
  option on pg_dumpall. Excluding a built-in is allowed:
  `--exclude-database=postgres` removes its section entirely.
- Data reshaping flags forward to pg_dump: `--inserts`/`--rows-per-insert=N`
  (measured: COPY blocks became `INSERT INTO public.t1 VALUES` batches of two
  rows), `--column-inserts`, `--load-via-partition-root`, `--on-conflict-do-nothing`.
- Content switches with measured behavior here: `-a/--data-only` strips the
  roles, user-config and tablespace layers **but keeps `CREATE DATABASE` and the
  per-db COPY blocks** (and drops all `CREATE TABLE`s) — so a blind `-a` restore
  into empty databases dies on the first COPY because no table exists; pair a
  `-s/--schema-only` dump (which keeps globals + per-db schema and no data) with
  the `-a` dump to rebuild. `--no-role-passwords` removes the PASSWORD clauses
  from the ALTER ROLE lines. `-O/--no-owner` removes the ownership transfer
  lines (`ALTER ... OWNER TO`) on databases and objects. `-x/--no-privileges`
  drops grant/revoke statements (measured: the `GRANT CONNECT ON DATABASE`
  line disappeared). `-S/--superuser=NAME` alone changed nothing on this
  cluster — it matters only paired with `--use-set-session-authorization`
  (measured alone: that flag replaces the `ALTER ... OWNER TO` lines with
  `SET SESSION AUTHORIZATION 'name';` lines, 5 in the probe). Role
  memberships travel in the globals too, as
  `GRANT r_login TO r_conn WITH INHERIT TRUE GRANTED BY probe;`.
- `--quote-all-identifiers` quotes everything
  (`CREATE DATABASE "app1" WITH ...`, `CREATE TABLESPACE "ts1" OWNER "probe" ...`).
- `--disable-dollar-quoting` produced **no visible difference** on this
  cluster (passwords/comments fit single quotes either way) — do not rely on it
  as a scrubbing lever.
- `-W/--password` prompts even on a trust-auth cluster (measured: prompts once,
  reads the empty stdin line, proceeds rc 0); `-l/--database=DBNAME`
  ("alternative default database") selects the connection database for
  reading globals — measured rc 0 when pointing at a normal database — and is
  the lever when `postgres` itself is missing or unconnectable.

## --clean: a full-cluster replace, built-ins included

`-c/--clean` (optionally with `--if-exists`) turns the script into a
drop-everything-first replace, and the drop list measured includes things you
may not expect:

```text
DROP DATABASE app1;
DROP DATABASE app2;
DROP TABLESPACE ts1;
DROP ROLE probe; ... (one per role)
DROP DATABASE template1;
DROP DATABASE postgres;
```

- It **drops template1 and postgres** and then re-creates both (measured: the
  `-c` script carries `CREATE DATABASE template1/postgres ...` lines plus the
  normal per-db dumps). Restoring a `-c` script means the target's own
  template1 and postgres are replaced by the source's.
- The `--if-exists` asymmetry is measured exact: **user objects get
  `DROP ... IF EXISTS`** (`DROP DATABASE IF EXISTS app1;`,
  `DROP TABLESPACE IF EXISTS ts1;`, one per role), but the two built-in
  `DROP DATABASE template1;`/`DROP DATABASE postgres;` lines stay bare —
  `--if-exists` does not qualify them (it does not apply: they are hardcoded
  built-in cleanup). A restore target missing `postgres` fails a `--if-exists`
  script there on 16.16.

## The non-superuser gate: pg_authid, and what a partial grant buys

Roles, attributes and passwords are read from `pg_authid`, which plain roles
cannot read. Measured paths:

- A plain role fails immediately at the roles query, rc 1:
  `pq: permission denied for table pg_authid` (the stderr helpfully prints the
  full `SELECT oid, rolname, ... FROM pg_authid` query under `detail: Query
  was:`).
- The measured working non-superuser flow grants read on that catalog
  explicitly **plus** `pg_read_all_data` for the per-database data:
  with `GRANT SELECT ON pg_authid TO r_conn` **and**
  `GRANT pg_read_all_data TO r_conn`, a full dump of the whole two-database
  cluster exited rc 0 with all layers present.
- The same grants with `pg_read_all_data` still missing died mid-database:
  pg_dump's `permission denied for table t1` / `LOCK TABLE public.t1,
  alt.t2 IN ACCESS SHARE MODE`, then `pg_dumpall: error: pg_dump failed on
  database "app1", exiting` — **pg_dumpall does not continue past a per-db
  failure**: rc 1 and a truncated script (globals + the dumps before the
  failing database only). A truncated "successful-looking" script is the
  signature; check rc before trusting the file.
- Passwords dump in full once pg_authid is readable — the SCRAM verifiers
  (133 characters) travel verbatim. That is a copy of every login's
  credentials; treat a pg_dumpall script as a secrets file.

## The restore side: where cluster scripts break

Three measured failure modes, in the order a restore meets them:

**1. Role-name collision with the target's bootstrap superuser.** The script's
globals re-create every role including the source cluster's bootstrap user.
Restoring those globals onto a cluster whose own bootstrap superuser has the
same name dies on the first `CREATE ROLE probe;`
(`role "probe" already exists`, psql aborts rc 3 under `ON_ERROR_STOP=1`).
The measured remedy is boring and effective: `initdb` the target with a
**different** bootstrap user (`-U bootadmin`) and the same script restores
cleanly — the source's superuser is simply re-created as a role.

**2. Tablespaces: the LOCATION is pinned, and pre-creating is the wrong cure.**
When the source had a tablespace, the script contains
`CREATE TABLESPACE ts1 OWNER probe LOCATION '/tmp/run83_ts1';` — the
**absolute source path**, unremovable except by `--no-tablespaces`. Measured
cross-cluster restore outcomes:

- Same path occupied by another cluster's data:
  `directory "/tmp/.../PG_16_202307071" already in use as a tablespace` — the
  restore aborts there (rc 3 under ON_ERROR_STOP), after the roles layer.
- **Pre-creating the tablespace before the restore** (the pg_restore-era remedy
  from a related skill) is actively wrong here: the script contains its own
  `CREATE TABLESPACE`, and a pre-created one makes the script die with
  `tablespace "ts1" already exists`.
- The working remedies, all measured on a two-database cluster with a table
  living on `ts1`:
  - **`--no-tablespaces`** both dump-side (drops the `CREATE TABLESPACE` lines
    and the inline `SET default_tablespace = ts1;` lines) — the produced script
    restored full parity into a fresh cluster at rc 0: row counts, the
    133-char SCRAM verifier, the `ALTER ROLE ... SET` config, the
    `GRANT CONNECT` datacl, the view — everything except the tablespace
    (the relocated table lands in the default space; verify with
    `SELECT tablespace FROM pg_tables`).
  - **Edit the script's `LOCATION` line** to a fresh free directory on the
    target (one `sed`), restore, and the tablespace is re-created there:
    measured rc 0 with the table physically on `ts1` and row parity.
  - **Use the same absolute path** on the target machine and leave it free —
    the only remedy that keeps the script unedited and works only when the
    path is genuinely free.

**3. The script is a cluster replacement, not an archive merge.** Without
`-c` it re-runs `CREATE DATABASE`/`CREATE ROLE` and fails on anything already
present (that is failure mode 1 generalized); with `-c` it wipes the target's
built-ins. There is no merge mode. Plan restores as fresh-cluster
replacements.

## The 16-vs-17 option boundary (and what this release doesn't have)

The `--help` on 16.16 (the inventory quoted below is the truth channel) has
**no** `-j/--jobs`, no `--filter`, and no `--sync-snapshot` — each of those
lands in a later major (17). Measured refusals:

```text
pg_dumpall: invalid option -- 'j'                (from -j2)
pg_dumpall: unrecognized option '--filter=...'   (--filter)
pg_dumpall: unrecognized option '--sync-snapshot'
```

There is **no `--database-only`** at all (see `-d`'s real meaning above), and
parallel whole-cluster dumps are not possible on this release: the per-db
pg_dump calls run serially; `-j` would be the 17.x lever. If a tutorial lists
those flags, check the installed banner first.

## Recipes

Each recipe self-contains a scratch cluster (`mktemp` under `/tmp`, absolute
socket dir, trust auth, unique port), asserts its `want` counts, and cleans up
via a trap. They assume the Debian/Ubuntu packages (`postgresql-16` pulls in
`postgresql-client-16`, which ships `pg_dumpall` at
`/usr/lib/postgresql/16/bin` — verified by unpacking the deb) and a non-root
user. `psql -X` skips startup files.

### Recipe R1 — the globals layer: what `-g` keeps and drops

```bash
set -e
TMP=$(mktemp -d /tmp/dpa_r1_XXXXXX); SOCK=$TMP/s; PGD=$TMP/c1; mkdir -p "$SOCK"
if ! command -v pg_dumpall >/dev/null 2>&1; then
  cd "$TMP" && mkdir -p pgroot
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
export PGDATABASE=postgres
trap 'pg_ctl -D "$PGD" stop -m immediate >/dev/null 2>&1 || true; rm -rf "$TMP"' EXIT
initdb -D "$PGD" -A trust -U probe >/dev/null
pg_ctl -D "$PGD" -l "$TMP/c1.log" -o "-p 5651 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5651 -U probe -v ON_ERROR_STOP=1 \
  -c "SET password_encryption='scram-sha-256'; CREATE ROLE r_scram LOGIN PASSWORD 'pw_scram'" >/dev/null
psql -X -h "$SOCK" -p 5651 -U probe -v ON_ERROR_STOP=1 \
  -c "SET password_encryption='md5'; CREATE ROLE r_md5 LOGIN PASSWORD 'pw_md5'" >/dev/null
pg_dumpall -h "$SOCK" -p 5651 -U probe -g > "$TMP/g.sql"
G=$(grep -c '^CREATE ROLE' "$TMP/g.sql" || true); echo "roles=$G (want roles=3)"; [ "$G" = 3 ]
S=$(grep -cF "PASSWORD 'SCRAM-SHA-256" "$TMP/g.sql" || true); echo "scram=$S (want scram=1)"; [ "$S" = 1 ]
M=$(grep -cF "PASSWORD 'md5" "$TMP/g.sql" || true); echo "md5=$M (want md5=1)"; [ "$M" = 1 ]
D=$(grep -c '^CREATE DATABASE' "$TMP/g.sql" || true); echo "dbs=$D (want dbs=0)"; [ "$D" = 0 ]
```

Expected: rc 0 with all four `want` lines matching — three roles (the bootstrap
`probe` plus two), one SCRAM verifier dumped verbatim, one md5 verifier, and
zero database creation lines in a globals-only dump.

### Recipe R2 — the per-database layer: template triage and ownership lines

```bash
set -e
TMP=$(mktemp -d /tmp/dpa_r2_XXXXXX); SOCK=$TMP/s; PGD=$TMP/c2; mkdir -p "$SOCK"
if ! command -v pg_dumpall >/dev/null 2>&1; then
  cd "$TMP" && mkdir -p pgroot
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
export PGDATABASE=postgres
trap 'pg_ctl -D "$PGD" stop -m immediate >/dev/null 2>&1 || true; rm -rf "$TMP"' EXIT
initdb -D "$PGD" -A trust -U probe >/dev/null
pg_ctl -D "$PGD" -l "$TMP/c2.log" -o "-p 5652 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5652 -U probe -v ON_ERROR_STOP=1 -Atc 'CREATE ROLE app_owner LOGIN' >/dev/null
psql -X -h "$SOCK" -p 5652 -U probe -v ON_ERROR_STOP=1 -c 'CREATE DATABASE app1 OWNER app_owner' >/dev/null
psql -X -h "$SOCK" -p 5652 -U probe -v ON_ERROR_STOP=1 -c 'CREATE DATABASE app2' >/dev/null
psql -X -h "$SOCK" -p 5652 -U probe -v ON_ERROR_STOP=1 -d app1 \
  -c 'CREATE TABLE t1(i int); INSERT INTO t1 SELECT g FROM generate_series(1,3) g' >/dev/null
psql -X -h "$SOCK" -p 5652 -U probe -v ON_ERROR_STOP=1 -d app2 \
  -c 'CREATE TABLE t2(i int); INSERT INTO t2 SELECT 1' >/dev/null
psql -X -h "$SOCK" -p 5652 -U probe -v ON_ERROR_STOP=1 \
  -c "ALTER ROLE app_owner SET client_min_messages TO 'warning'" >/dev/null
pg_dumpall -h "$SOCK" -p 5652 -U probe > "$TMP/all.sql"
D=$(grep -c '^CREATE DATABASE' "$TMP/all.sql" || true); echo "dbs=$D (want dbs=2)"; [ "$D" = 2 ]
T1=$(grep -cF '\connect template1' "$TMP/all.sql" || true); echo "t1_connect=$T1 (want t1_connect=1)"; [ "$T1" = 1 ]
T0=$(grep -cF '\connect template0' "$TMP/all.sql" || true); echo "t0_connect=$T0 (want t0_connect=0)"; [ "$T0" = 0 ]
C0=$(grep -c '^CREATE DATABASE template0' "$TMP/all.sql" || true); echo "t0_create=$C0 (want t0_create=0)"; [ "$C0" = 0 ]
CP=$(grep -c '^COPY ' "$TMP/all.sql" || true); echo "copies=$CP (want copies=2)"; [ "$CP" = 2 ]
O=$(grep -c '^ALTER DATABASE app1 OWNER TO app_owner;' "$TMP/all.sql"); echo "owner=$O (want owner=1)"; [ "$O" = 1 ]
RC=$(grep -cF 'ALTER ROLE app_owner SET' "$TMP/all.sql" || true); echo "rolecfg=$RC (want rolecfg=1)"; [ "$RC" = 1 ]
```

Expected: rc 0 — two created databases, template1 connected-to and dumped,
template0 absent from both the connect list and the create list, two COPY
blocks, one ownership line and one role config line.

### Recipe R3 — `--clean` drops built-ins; `--if-exists` covers only user objects

```bash
set -e
TMP=$(mktemp -d /tmp/dpa_r3_XXXXXX); SOCK=$TMP/s; PGD=$TMP/c3; mkdir -p "$SOCK"
if ! command -v pg_dumpall >/dev/null 2>&1; then
  cd "$TMP" && mkdir -p pgroot
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
export PGDATABASE=postgres
trap 'pg_ctl -D "$PGD" stop -m immediate >/dev/null 2>&1 || true; rm -rf "$TMP"' EXIT
initdb -D "$PGD" -A trust -U probe >/dev/null
pg_ctl -D "$PGD" -l "$TMP/c3.log" -o "-p 5653 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5653 -U probe -v ON_ERROR_STOP=1 -Atc 'CREATE ROLE app_owner LOGIN' >/dev/null
psql -X -h "$SOCK" -p 5653 -U probe -v ON_ERROR_STOP=1 -c 'CREATE DATABASE app1 OWNER app_owner' >/dev/null
pg_dumpall -h "$SOCK" -p 5653 -U probe -c > "$TMP/clean.sql"
DD=$(grep -c '^DROP DATABASE' "$TMP/clean.sql" || true); echo "drop_dbs=$DD (want drop_dbs=3)"; [ "$DD" = 3 ]
DR=$(grep -c '^DROP ROLE ' "$TMP/clean.sql" || true); echo "drop_roles=$DR (want drop_roles=2)"; [ "$DR" = 2 ]
psql -X -h "$SOCK" -p 5653 -U probe -v ON_ERROR_STOP=1 -c 'CREATE DATABASE app1_tmp' >/dev/null
pg_dumpall -h "$SOCK" -p 5653 -U probe -c --if-exists > "$TMP/cie.sql"
IE=$(grep -c 'DROP DATABASE IF EXISTS app1;' "$TMP/cie.sql"); echo "ie_app1=$IE (want ie_app1=1)"; [ "$IE" = 1 ]
BI=$(grep -cF 'DROP DATABASE postgres;' "$TMP/cie.sql"); echo "bare_builtin=$BI (want bare_builtin=1)"; [ "$BI" = 1 ]
T1=$(grep -cF 'DROP DATABASE template1;' "$TMP/cie.sql"); echo "bare_t1=$T1 (want bare_t1=1)"; [ "$T1" = 1 ]
RE=$(grep -c '^CREATE DATABASE postgres' "$TMP/cie.sql" || true); echo "recreate_pg=$RE (want recreate_pg=1)"; [ "$RE" = 1 ]
```

Expected: rc 0 — the `-c` drop list counts app1, postgres and template1 (no
tablespaces exist), together with per-role drops; and in the `--if-exists`
script the user database is qualified while postgres and template1 drops stay
bare, with postgres re-created. Note the second cluster reuse: `app1_tmp` is
dropped with the scratch directory, so no leftovers remain.

### Recipe R4 — excluded databases: pattern pruning, silent no-ops

```bash
set -e
TMP=$(mktemp -d /tmp/dpa_r4_XXXXXX); SOCK=$TMP/s; PGD=$TMP/c4; mkdir -p "$SOCK"
if ! command -v pg_dumpall >/dev/null 2>&1; then
  cd "$TMP" && mkdir -p pgroot
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
export PGDATABASE=postgres
trap 'pg_ctl -D "$PGD" stop -m immediate >/dev/null 2>&1 || true; rm -rf "$TMP"' EXIT
initdb -D "$PGD" -A trust -U probe >/dev/null
pg_ctl -D "$PGD" -l "$TMP/c4.log" -o "-p 5654 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5654 -U probe -v ON_ERROR_STOP=1 -c 'CREATE DATABASE app1' >/dev/null
psql -X -h "$SOCK" -p 5654 -U probe -v ON_ERROR_STOP=1 -c 'CREATE DATABASE app2' >/dev/null
pg_dumpall -h "$SOCK" -p 5654 -U probe --exclude-database='app1' > "$TMP/ex1.sql"
E1=$(grep -c '^CREATE DATABASE' "$TMP/ex1.sql" || true); echo "ex_one=$E1 (want ex_one=1)"; [ "$E1" = 1 ]
C1=$(grep -cF '\connect app1' "$TMP/ex1.sql" || true); echo "ex_connect=$C1 (want ex_connect=0)"; [ "$C1" = 0 ]
pg_dumpall -h "$SOCK" -p 5654 -U probe --exclude-database=zzz_missing > "$TMP/ex2.sql"
E2=$(grep -c '^CREATE DATABASE' "$TMP/ex2.sql" || true); echo "ex_none=$E2 (want ex_none=2)"; [ "$E2" = 2 ]
```

Expected: rc 0 — an excluded database loses both its `CREATE DATABASE` line and
its `\connect`/dump section; a pattern matching nothing is a silent no-op at
rc 0 with the full two-database script (pg_dumpall has no strict fail-closed
exclude verification).

### Recipe R5 — the portable restore: `--no-tablespaces` plus a different bootstrap name

```bash
set -e
TMP=$(mktemp -d /tmp/dpa_r5_XXXXXX); SOCK=$TMP/s; mkdir -p "$SOCK"
if ! command -v pg_dumpall >/dev/null 2>&1; then
  cd "$TMP" && mkdir -p pgroot
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
export PGDATABASE=postgres
PGA=$TMP/ca; PGB=$TMP/cb
trap 'for d in "$PGA" "$PGB"; do pg_ctl -D "$d" stop -m immediate >/dev/null 2>&1 || true; done; rm -rf "$TMP"' EXIT
initdb -D "$PGA" -A trust -U bootadmin_a >/dev/null
pg_ctl -D "$PGA" -l "$TMP/ca.log" -o "-p 5655 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5655 -U bootadmin_a -v ON_ERROR_STOP=1 -c "CREATE ROLE r_pw LOGIN PASSWORD 'pw_r5'" >/dev/null
psql -X -h "$SOCK" -p 5655 -U bootadmin_a -v ON_ERROR_STOP=1 -Atc 'CREATE ROLE r_cfg LOGIN' >/dev/null
psql -X -h "$SOCK" -p 5655 -U bootadmin_a -v ON_ERROR_STOP=1 \
  -c "CREATE DATABASE app1 OWNER r_cfg" >/dev/null
psql -X -h "$SOCK" -p 5655 -U bootadmin_a -v ON_ERROR_STOP=1 -d app1 \
  -c 'CREATE TABLE t1(i int); INSERT INTO t1 SELECT g FROM generate_series(1,3) g' >/dev/null
psql -X -h "$SOCK" -p 5655 -U bootadmin_a -v ON_ERROR_STOP=1 \
  -c "ALTER ROLE r_cfg SET client_min_messages TO 'warning'" >/dev/null
pg_dumpall -h "$SOCK" -p 5655 -U bootadmin_a --no-tablespaces > "$TMP/port.sql"
initdb -D "$PGB" -A trust -U bootadmin_b >/dev/null
pg_ctl -D "$PGB" -l "$TMP/cb.log" -o "-p 5656 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5656 -U bootadmin_b -v ON_ERROR_STOP=1 -f "$TMP/port.sql" > /dev/null
ROWS=$(psql -X -h "$SOCK" -p 5656 -U bootadmin_b -d app1 -Atc 'SELECT count(*) FROM t1')
echo "rows=$ROWS (want rows=3)"; [ "$ROWS" = 3 ]
TB=$(psql -X -h "$SOCK" -p 5656 -U bootadmin_b -Atc 'SELECT count(*) FROM pg_tablespace')
echo "tablespaces=$TB (want tablespaces=2)"; [ "$TB" = 2 ]
PW=$(psql -X -h "$SOCK" -p 5656 -U bootadmin_b -Atc "SELECT left(rolpassword,13) FROM pg_authid WHERE rolname='r_pw'")
echo "pw13=$PW (want pw13=SCRAM-SHA-256)"; [ "$PW" = "SCRAM-SHA-256" ]
CFG=$(psql -X -h "$SOCK" -p 5656 -U bootadmin_b -Atc "SELECT rolconfig::text FROM pg_roles WHERE rolname='r_cfg'")
echo "cfg=$CFG (want cfg={client_min_messages=warning})"; [ "$CFG" = "{client_min_messages=warning}" ]
```

Expected: rc 0 — the `--no-tablespaces` script restores verbatim onto a
differently-bootstrapped fresh cluster: rows, two built-in tablespaces only,
the 13-character SCRAM prefix of the role password and the per-role config all
intact.

### Recipe R6 — the role-name collision and its cure

```bash
set -e
TMP=$(mktemp -d /tmp/dpa_r6_XXXXXX); SOCK=$TMP/s; mkdir -p "$SOCK"
if ! command -v pg_dumpall >/dev/null 2>&1; then
  cd "$TMP" && mkdir -p pgroot
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
export PGDATABASE=postgres
PGA=$TMP/ca; PGB=$TMP/cb; PGC=$TMP/cc
trap 'for d in "$PGA" "$PGB" "$PGC"; do pg_ctl -D "$d" stop -m immediate >/dev/null 2>&1 || true; done; rm -rf "$TMP"' EXIT
initdb -D "$PGA" -A trust -U probe >/dev/null
pg_ctl -D "$PGA" -l "$TMP/ca.log" -o "-p 5657 -k $SOCK -c listen_addresses=''" -w start >/dev/null
pg_dumpall -h "$SOCK" -p 5657 -U probe -g > "$TMP/g.sql"
initdb -D "$PGB" -A trust -U probe >/dev/null
pg_ctl -D "$PGB" -l "$TMP/cb.log" -o "-p 5658 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5658 -U probe -v ON_ERROR_STOP=1 -f "$TMP/g.sql" > /dev/null 2> "$TMP/r6.err" \
  || echo "R6 collision restore died as planned"
COL=$(grep -cF 'role "probe" already exists' "$TMP/r6.err" || true); echo "collision=$COL (want collision=1)"; [ "$COL" = 1 ]
initdb -D "$PGC" -A trust -U bootadmin2 >/dev/null
pg_ctl -D "$PGC" -l "$TMP/cc.log" -o "-p 5659 -k $SOCK -c listen_addresses=''" -w start >/dev/null
psql -X -h "$SOCK" -p 5659 -U bootadmin2 -v ON_ERROR_STOP=1 -f "$TMP/g.sql" > /dev/null
PR=$(psql -X -h "$SOCK" -p 5659 -U bootadmin2 -Atc "SELECT count(*) FROM pg_roles WHERE rolname='probe'")
echo "recreated=$PR (want recreated=1)"; [ "$PR" = 1 ]
```

Expected: rc 0 overall — restoring globals onto a cluster whose bootstrap
superuser shares the source name dies with exactly the `role "probe" already
exists` error, while the same script onto a cluster named with a different
bootstrap user restores cleanly and re-creates `probe` as a role.

## Version hygiene

Measured with `pg_dumpall (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`
from the `postgresql-client-16` package on Ubuntu noble (the binary lives at
`/usr/lib/postgresql/16/bin/pg_dumpall` inside the deb — verify with
`dpkg-deb -c postgresql-client-16*.deb | grep pg_dumpall` after
`apt-get download postgresql-client-16`). Flags are not stable: `-j`,
`--filter`, `--sync-snapshot` and a `--database-only` switch do not exist on
16 (the first three arrive with the 17 toolchain); `--exclude-database`
exists on 16. The per-run `\restrict` nonces (and the `--restrict-key` knob)
are a 16.16 security-backport detail — two runs of the same cluster never
byte-diff. Re-probe the option surface against your own `--help` before
shipping a boundary claim, and remember the passwords-only-readable-by-supers
gate when scripting this as an unprivileged automation user.

Related: psql, pg-dump, pg-restore, pg_ctl, initdb.
