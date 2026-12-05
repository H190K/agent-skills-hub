---
name: pg-dump
version: 1.0.0
author: Hasan Albehadili
description: "Dump, restore and run PostgreSQL from the shell — the pg_dump/pg_restore/pg_ctl companions to psql: the format matrix (custom/directory/tar, -Z0-9, gzip and lz4-compressed plain), fail-closed dump filters with the schema-dot pattern rule, restore contracts (-d or -f mandatory, filters exclude the SCHEMA entry, -t is a case-sensitive literal name, list-file surgery, -1 rollback vs partial restores, the -C continue-into-existing trap that doubles unconstrained tables), pg_ctl mode and exit taxonomy with stop-mode timing, and per-run \restrict tokens that break byte-diffing plain dumps. Measured live on the 16.15 distro toolchain."
---

# pg-dump — PostgreSQL dump, restore and cluster control, measured on 16.15

`psql` runs SQL (see the psql skill for its exit taxonomy, `\copy`, and connection
matrices). This skill covers its three companions that get data in, out, and keep a
server managed: **pg_dump** (logical backup), **pg_restore** (restore from archive
formats), and **pg_ctl** (server lifecycle). Everything below was measured live against the
PostgreSQL 16.15 distro toolchain on Ubuntu noble: `pg_dump`, `pg_restore`, `pg_ctl`,
`pg_isready`, `pg_dumpall` build `(PostgreSQL) 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`,
with a scratch trust-auth 16.15 server. Flags shift between major versions — re-measure
on your stack before relying on a boundary.

## Tool layout and a no-root install

Debian/Ubuntu split the binaries across packages:

- `postgresql-client-<ver>` (`postgresql-client-16`): `psql`, `pg_dump`, `pg_restore`,
  `pg_isready`, `pg_dumpall` and the other client wrappers.
- `postgresql-<ver>` (`postgresql-16`): `initdb`, `pg_ctl`, the server.
- `libpq5`: the client shared library `pg_dump`/`pg_restore`/`psql` all load.

Without root, install into a scratch root and point loaders at it:

```bash
apt-get download postgresql-client-16 postgresql-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot ; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
$PWD/pgroot/usr/lib/postgresql/16/bin/pg_dump --version
```

No root needed for any command in this install: the server can live on a non-default
port and a non-standard socket directory (started by `pg_ctl` below), and the client
tools take `PGHOST`/`PGPORT`/`PGUSER` just like `psql`. URL-style connection strings
work too: `pg_dump -d 'postgres://user@/shop?host=/path/to/sock&port=5439'` succeeds
exactly like the plain `-d shop` form.

## The safe invocation and the rc contract

`pg_dump`/`pg_restore` errors print to **stderr** and the process exits non-zero —
check the return code, never stdout emptiness. Measured taxonomy:

| Situation | rc | Where it lands |
| --- | --- | --- |
| success (including silently empty selections on restore) | 0 | — |
| SQL statement fails during restore | 1 | stderr, restore continues |
| `-t`/`-n` matches nothing | 1 | `no matching tables were found` |
| connection failure (bad host/socket/db) | 1 | libpq `connection to server ... failed: ...` |
| `-s` with `-a` | 1 | `options -s/--schema-only and -a/-a/--data-only cannot be used together` |
| unknown option (e.g. `--transaction-size` on 16) | 1 | `unrecognized option '...'` |

Always dump to a file (`-f path`) in scripts. Dumping without `-f` writes the same
plain SQL to stdout, but **plain-format dumps are not byte-stable run to run**: every
dump is wrapped in `\restrict <token>` / `\unrestrict <token>` lines with a **random
token per dump** (16.15's metacommand-injection hardening for restored text). Two
consecutive dumps of an unchanged database differ in those lines, so byte-diffing a
plain dump (or hashing it for change detection) reports phantom changes. The custom
format is the stable one to snapshot.

`pg_dump -s -a` fails closed (rc 1). `pg_dump -Fp -j 4` fails closed with
`parallel backup only supported by the directory format`.

## Format matrix

| Flag | Format | Shape | Restore tool |
| --- | --- | --- | --- |
| `-Fp` (default) | plain SQL | `-- Name: app; Type: SCHEMA; Schema: -; Owner: probe` markers, `COPY app.item (id, name, price, ts) FROM stdin;` data blocks with `\.` terminators | `psql -f` |
| `-Fc` | custom | file starts with magic bytes `PGDMP`, all objects compressed together | `pg_restore` |
| `-Fd` | directory | `toc.dat` + one `NNNN.dat.gz` member per table-data object (**gzip by default**) | `pg_restore` |
| `-Ft` | tar | one tar containing member files | `pg_restore` |

Custom-format compression: `-Z0` disables, `-Z1` lightest useful, `-Z9` max — measured
sizes on one dataset: `-Z0` 8575 bytes, `-Z1` 5997, default and `-Z9` both 5934.
LZ4 works on the **custom** format too (`--compress=lz4`, 6038 bytes there).

The surprise: **plain format can be compressed on 16** —
`pg_dump -Fp --compress=gzip` writes a gzip stream (magic `1f8b`) and
`pg_dump -Fp --compress=lz4` writes an lz4 frame (magic `0x04 0x22 0x4d 0x18`), both rc 0.
`psql -f` cannot read them directly; pipe through `gzip -dc` / `lz4 -d` first, and
`pg_restore` on either says `input file does not appear to be a valid archive`.

## Selecting what gets dumped

- **`-t` patterns need the schema dot.** `-t app.item` dumps the table (plus its
  constraint and data); `-t 'app.*'` dumps the schema's objects. A bare `-t item` or
  `-t '*item'` matches NOTHING: rc 1, `no matching tables were found` — the same
  message for a typo and for a missing schema qualification.
- **Quote only the case-sensitive segment** against mixed-case objects: with
  `app."CaseTab"`, `-t 'app."CaseTab"'` matches while `-t app.casetab` and the fully
  quoted `-t '"app.CaseTab"'` both fail closed — inside the quotes the `.` stops
  splitting schema from name.
- `-t` / `-n` / `--exclude-table` may be repeated; both `-t app.item -t app2.small`
  rc 0 with both tables.
- `-s` schema-only (no `COPY` blocks, includes functions), `-a` data-only (`COPY`
  blocks only), `--section=pre-data|data|post-data` for finer slices.
- `--clean --if-exists` emits `DROP TABLE IF EXISTS app.item;` ahead of the `CREATE`
  for a self-replacing dump.
- `--no-owner` strips `ALTER ... OWNER` statements, `--no-privileges` strips the
  `GRANT`/`REVOKE` (one `GRANT` measured in a default dump after `GRANT SELECT`).

## pg_restore — the contracts before the convenience

### `-d` or `-f` is mandatory

`pg_restore` has **no default destination**: running it against a custom archive with
neither `-d` nor `-f` fails immediately with
`one of -d/--dbname and -f/--file must be specified`. On a **plain-format** file:

```text
pg_restore: error: input file appears to be a text format dump. Please use psql.
```

That pairing traps text dumps through `pg_restore`. `-f` with an archive needs **no
server**: `pg_restore -f dump.sql full.dump` converts any archive back to plain SQL
offline, and `psql -f dump.sql` then reproduces a direct `-d` restore byte-count for
byte-count (verified: identical row counts and rc 0 both ways).

### Restore is rc-1-on-any-error but continues by default

Without `-d` objects pre-existing, a restore into a used database prints one
`could not execute query: ERROR  ... already exists` per conflicting object and exits 1,
then **`COPY` data was still appended to every table it could reach** (details below).

Measured on the same archive into the same conflicting target:

- plain restore: ran everything, 11 `already exists` + 2 `duplicate key` errors, rc 1.
- `--exit-on-error`: aborts at the **first** error (1 error logged), rc 1.
- `-1` / `--single-transaction`: one transaction — any error rolls back **everything**,
  leaving only pre-existing objects, rc 1.

The safe replace flow is `pg_restore -c` (clean, i.e. drop then recreate via
`IF EXISTS` semantics), measured rc 0 repeatedly against a populated target.

### Re-restore without `-c`: which tables double

`COPY` in a restore is **append-only**. Restoring the same archive twice into one
database measured:

- the PK-keyed table stayed at 60 rows (its `COPY` failed wholesale on the duplicate
  key — one statement, all-or-nothing),
- the unconstrained tables **silently doubled** (3→6 and 2→4).

No unique index = no protection. Treat any restore lacking `-c` (or a clean target)
as repeatable corruption for unconstrained tables, with rc 1 as the only symptom.

### `-C` and the continue-into-existing trap

`pg_dump -C` stores the source database as a hidden archive entry (string-typed
`DATABASE` alongside `ENCODING`/`STDSTRINGS`/`SEARCHPATH` in the `pg_restore` binary),
surfaced only at restore time: `pg_restore -C -f- shop.dump` offline-emits
`CREATE DATABASE shop WITH ...` plus a `-- Name: shop; Type: DATABASE` comment.

The trap, measured twice end-to-end: `pg_restore -C -d postgres` onto a cluster where
`shop` already exists prints
`ERROR: database "shop" already exists` and exits 1 — **but does not abort**. It
proceeds to restore into the existing database under the archive's name, and
unconstrained tables double exactly as in the re-restore trap above (measured
`nopk 2→4`, `small 3→6`; the PK tables' `COPY`s failed wholesale and stayed put).
To replace a database with `-C`: `dropdb` it first, then `pg_restore -C -d postgres`
succeeds rc 0 with all data — or skip `-C` and use `pg_restore -c -d shop`.

### Filters on restore omit the containers

Restore-side filters select objects, not their dependencies:

- `pg_restore -n app` against an empty database fails rc 1 — the **`SCHEMA` entry does
  not match `-n`** (its archive namespace field is `-`), so nothing creates the
  namespace: `ERROR: schema "app" does not exist` on the first function/table it hits.
- `pg_restore -t item` restores table `item` + data + its constraint, but not the
  schema it lives in: rc 1 on an empty target, rc 0 when the schema pre-exists
  (measured `r:item` restored with all 60 rows into a pre-made `app` schema).
- `-t` on restore is a **case-sensitive literal**: `-t item` matches, while `-t ITEM`,
  `-t 'i?em'`, `-t 'item*'`, `-t 'app.item'`, `-t '*.item'` all restore NOTHING at
  rc 0 — filters accept no wildcards or schema qualification, and a non-matching
  filter fails silent-empty, not closed.
- `-t v_item` (a view) fails rc 1 with `relation "app.item" does not exist` — a view's
  dump dependency is not pulled in by the filter.
- There is no `--exclude-table` in pg_restore 16 (unrecognized option; `pg_dump` has
  it, `pg_restore` does not).

Two sane subset-restores come out of this:

1. **Two-phase schema+data**: `pg_restore -s` (recreates everything, rc 0), then
   `pg_restore -a` (all data, rc 0) — measured full parity (60/3/3/2 rows).
2. **List-file surgery** for precision.

### `-L` list surgery, fail-open

`pg_restore -l full.dump > list.txt` prints the TOC — a header block of `;` lines, then
entries like `3452; 0 16530 TABLE DATA app nopk probe` (first listed id was 6: the
archive also holds the unnumbered internal entries above, so the header
`TOC Entries: 22` exceeds the 20 listed — expected, not corruption).

Edit the list, restore with `-L list.txt`:

- Prefix a line with `;` to skip it (measured: commenting the two `TABLE DATA` lines
  restored schemas and constraints rc 0 with exactly those tables empty, 60/3/0/0).
- A list entry with a **bogus number is only a warning**: `9999; 1234 5678 TABLE ...`
  logs `pg_restore: warning: line ignored: 9999` and the restore continues rc 0.
  List surgery fails **open** — a typo'd list silently narrows your restore. Diff the
  line count against `pg_restore -l` output length after every edit.

### Parallel restore

`-j N` parallel restore works from custom archives and directory dumps (measured rc 0
on both; directory members are the parallel unit). It is refused for tar:
`parallel restore is not supported with this archive file format`. It cannot combine
with `-1`: `cannot specify both --single-transaction and multiple jobs`. There is no
`--transaction-size` on 16 (17th-major feature — unrecognized option rc 1).

## pg_ctl — server lifecycle

Modes measured on 16.15 (+ `logrotate`, which `--help` lists): `start`, `stop`,
`restart`, `reload`, `status`, `promote`, `logrotate`, `init[db]`.

- **rc taxonomy of `status`**: rc 0 running (`pg_ctl: server is running (PID: N)` + the
  full command line), rc 3 not running (`pg_ctl: no server running`), rc 4 when the
  directory passed to `-D` does not exist (`pg_ctl: directory "..." does not exist`),
  rc 1 with no `-D` and no `PGDATA` (verbatim
  `pg_ctl: no database directory specified and environment variable PGDATA unset`).
  `PGDATA` env is honored in place of `-D` (rc 0).
- **`-o` flags are NOT persisted.** The `-o '-p 5439 -k ...'` passed at start lives
  only in that command (and in `postmaster.pid`, where `status` shows it). A later
  bare `pg_ctl -D data start` spawns `postgres` with compiled-in defaults; for a
  cluster configured on the command line only, that start fails to bind/serve. Keep
  socket/port config in `postgresql.conf`, or repeat `-o` on every start/restart.
- **`init[db]` is a mode, not a separate path**: `pg_ctl -D datadir initdb -o
  '--auth=trust -U ownername'` initializes the cluster; `-D` belongs to `pg_ctl`
  itself (inside `-o` it fails with the no-directory error above). Re-running over a
  non-empty data directory exits 1.
- **Start waiting**: default `-w` blocks until accepting (printed
  `waiting for server to start.... done`); `-W` returns immediately (rc 0
  `server starting`) while the server is still coming up — wait with `pg_isready`.
- **Start and `-l`**: without `-l log`, the daemonized server takes over pg_ctl's
  stdout/stderr; a capturing parent never sees EOF and can block indefinitely
  (measured: 30 s forced kill, server perfectly up and answerable). In automation
  always start with `-l logfile`.
- **Stop modes and timing** (`-m`): the **default is fast** — measured 0.10 s with a
  client mid-`pg_sleep(6)`, whose connection saw
  `FATAL: terminating connection due to administrator command`. `smart` waits for all
  clients to finish naturally (measured 3.5 s). Then: rc 0 and stdout
  `waiting for server to shut down.... done` + `server stopped`.
- **`immediate`** kills without a clean shutdown; the next start performs WAL
  recovery, logged as `database system was interrupted; last known up at ...`, and all
  data survives (measured row counts unchanged).
- **`promote`** on a non-standby fails closed rc 1:
  `pg_ctl: cannot promote server; server is not in standby mode`.
- **`reload`** SIGHUPs and returns rc 0 (`server signaled`); **`logrotate`** rotates and
  returns rc 0 (`server signaled to rotate log file`).
- Starting on an already-running cluster fails rc 1 with the child's
  `FATAL: lock file "postmaster.pid" already exists` in stderr.

## pg_isready and pg_dumpall

`pg_isready` is a server-availability check only: bogus database (`-d nonexist`) and
bogus user (`-U nouser`) still answer rc 0 `accepting connections`; a dead port gives
rc 2 and `no response`. It cannot verify a login — that is `psql -c 'select 1'`
territory.

`pg_dumpall` dumps the whole cluster as **plain SQL only**: `-F` is rejected verbatim
(`invalid option -- 'F'`). `--globals-only` prints only `CREATE ROLE` statements
(roles/users) without touching table data; the full form prints one
`-- PostgreSQL database dump complete` marker per database (7 measured —
`postgres` + user databases; templates excluded) with `\connect` switches between
them. Restore it with `psql`, not `pg_restore`.

## Recipes

Each recipe is self-cleaning and assumes a server reachable via connection env
(`PGHOST`/`PGPORT`/`PGUSER` or defaults) with permission to create and drop scratch
databases. `psql -X` skips startup files (see the psql skill for the connection and
`.psqlrc` details).

### Recipe R1 — the full round-trip, proven by row count

```bash
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_src'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_src'
psql -X -d pgd_demo_src -c 'CREATE TABLE t(i int PRIMARY KEY); INSERT INTO t SELECT g FROM generate_series(1,9) g'
pg_dump -Fc -d pgd_demo_src -f /tmp/pgd_demo.dump
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_dst'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_dst'
pg_restore -d pgd_demo_dst /tmp/pgd_demo.dump
psql -X -At -d pgd_demo_dst -c 'SELECT count(*) FROM t'
psql -X -d postgres -c 'DROP DATABASE pgd_demo_src' -c 'DROP DATABASE pgd_demo_dst'
rm /tmp/pgd_demo.dump
```

Expected: the count query prints `9`; every earlier step is rc 0. The `-Fc` custom
archive restores through `pg_restore` into a fresh database with identical data.

### Recipe R2 — list-file surgery: skip one table's data, prove the list is fail-open

```bash
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_src'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_src'
psql -X -d pgd_demo_src -c 'CREATE TABLE keep(i int); INSERT INTO keep VALUES (1)'
psql -X -d pgd_demo_src -c 'CREATE TABLE drop_me(i int); INSERT INTO drop_me VALUES (9)'
pg_dump -Fc -d pgd_demo_src -f /tmp/pgd_demo.dump
LIST=/tmp/pgd_list.txt
pg_restore -l /tmp/pgd_demo.dump > "$LIST"
sed -E 's|^([0-9]+; [0-9]+ [0-9]+ TABLE DATA public drop_me )|;\1|' "$LIST"
echo '99999; 0 0 TABLE DATA public bogus probe' >> "$LIST"
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_dst'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_dst'
pg_restore -L "$LIST" -d pgd_demo_dst /tmp/pgd_demo.dump
psql -X -At -d pgd_demo_dst -c 'SELECT (SELECT count(*) FROM keep) || ''/'' || (SELECT count(*) FROM drop_me)'
psql -X -d postgres -c 'DROP DATABASE pgd_demo_src' -c 'DROP DATABASE pgd_demo_dst'
rm /tmp/pgd_demo.dump "$LIST"
```

Expected: prints `keep → 1` and `drop_me → 0` as `1|0` — the commented data line was
skipped while its table still got created — and the restore exits 0 despite the bogus
`99999` list line, logging only `pg_restore: warning: line ignored: 99999`. Surgery
omits data silently; verify list edits after every change.

### Recipe R3 — `-1` rollback vs the partial default restore

```bash
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_src'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_src'
psql -X -d pgd_demo_src -c 'CREATE TABLE t1(i int PRIMARY KEY); INSERT INTO t1 SELECT g FROM generate_series(1,5) g'
psql -X -d pgd_demo_src -c 'CREATE TABLE t2(i int PRIMARY KEY); INSERT INTO t2 SELECT g FROM generate_series(101,105) g'
pg_dump -Fc -d pgd_demo_src -f /tmp/pgd_demo.dump

psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_r'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_r'
psql -X -d pgd_demo_r -c 'CREATE TABLE t1(i int PRIMARY KEY); INSERT INTO t1 SELECT g FROM generate_series(1,5) g'
pg_restore -1 -d pgd_demo_r /tmp/pgd_demo.dump; echo "single-tx rc=$?"
psql -X -At -d pgd_demo_r -c 'SELECT to_regclass($$public.t2$$) IS NULL'
pg_restore -d pgd_demo_r /tmp/pgd_demo.dump >/dev/null 2>&1; echo "partial rc=$?"
psql -X -At -d pgd_demo_r -c 'SELECT (SELECT count(*) FROM t1) || ''/'' || (SELECT count(*) FROM t2)'
psql -X -d postgres -c 'DROP DATABASE pgd_demo_src' -c 'DROP DATABASE pgd_demo_r'
rm /tmp/pgd_demo.dump
```

Expected: the first restore exits 1 (its `CREATE TABLE t1` hits the pre-populated
table) and the rolled-back cluster answers `t` (t2 is NULL after restore) — one
error poisons the whole `-1` restore. The non-`-1` rerun also exits 1 but leaves
`5/5` — t1's `COPY` failed wholesale on the duplicate key (its 5 pre-made rows
untouched, zero corruption), t2 restored cleanly.

### Recipe R4 — offline conversion: archive to SQL with no server round-trip

```bash
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_src'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_src'
psql -X -d pgd_demo_src -c 'CREATE TABLE t(i int PRIMARY KEY); INSERT INTO t SELECT g FROM generate_series(1,7) g'
pg_dump -Fc -d pgd_demo_src -f /tmp/pgd_demo.dump
pg_restore -f /tmp/pgd_offline.sql /tmp/pgd_demo.dump
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_dst'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_dst'
psql -X -d pgd_demo_dst -f /tmp/pgd_offline.sql >/dev/null
psql -X -At -d pgd_demo_dst -c 'SELECT count(*) FROM t'
grep -c 'CREATE TABLE' /tmp/pgd_offline.sql
psql -X -d postgres -c 'DROP DATABASE pgd_demo_src' -c 'DROP DATABASE pgd_demo_dst'
rm /tmp/pgd_demo.dump /tmp/pgd_offline.sql
```

Expected: prints `7` rows restored from the converted SQL and `1` `CREATE TABLE`
statement in it — `pg_restore -f` never touched a database, and `psql` consumed the
converted SQL with the same result as a direct `-d` restore would have.

### Recipe R5 — the `-C` trap: it continues into an existing database

```bash
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgd_demo_src'
psql -X -d postgres -c 'CREATE DATABASE pgd_demo_src'
psql -X -d pgd_demo_src -c 'CREATE TABLE u1(i int); INSERT INTO u1 SELECT g FROM generate_series(1,3) g'
pg_dump -Fc -C -d pgd_demo_src -f /tmp/pgd_demo.dump
pg_restore -C -f- /tmp/pgd_demo.dump | grep -c 'CREATE DATABASE pgd_demo_src'
pg_restore -C -d postgres /tmp/pgd_demo.dump >/dev/null 2>&1; echo "rc over existing=$?"
psql -X -At -d pgd_demo_src -c 'SELECT count(*) FROM u1'
pg_restore -c -d pgd_demo_src /tmp/pgd_demo.dump >/dev/null 2>&1
psql -X -At -d pgd_demo_src -c 'SELECT count(*) FROM u1'
psql -X -d postgres -c 'DROP DATABASE pgd_demo_src'
rm /tmp/pgd_demo.dump
```

Expected: the offline conversion shows `1` (the stored `CREATE DATABASE`), the
`-C` restore over the existing source exits 1 — and the count prints `6`, the
measured **doubling** of an unconstrained table after the failed `CREATE DATABASE`
(3 original + 3 re-appended). The `-c` repair run restores the table to `3` rc 0.
Never point `-C` at a populated target; `dropdb` first or use `-c`.

### Recipe R6 — the `pg_ctl status` rc ladder

```bash
pg_ctl -D /nonexistent-pgd-demo status >/dev/null 2>&1; echo "missing-dir rc=$?"
env -u PGDATA pg_ctl status >/dev/null 2>&1; echo "no-D-no-PGDATA rc=$?"
pg_ctl -D "$PGDATA" status >/dev/null 2>&1; echo "with-PGDATA rc=$?"
```

Expected: `missing-dir rc=4` (`directory "..." does not exist` in stderr),
`no-D-no-PGDATA rc=1` with the verbatim unset-PGDATA error, and `with-PGDATA rc=0`
against a running server (rc 3, `no server running`, when it is stopped). `PGDATA`
substitutes for `-D` on every `pg_ctl` mode.

## Version hygiene

- Measured on **16.15** distro clients and server (Ubuntu noble packages
  `postgresql-client-16`, `postgresql-16`, `libpq5` at `16.15-0ubuntu0.24.04.1`).
  Format shapes, filter semantics and `pg_restore` flag presence (no
  `--exclude-table`, no `--transaction-size`, `-j` parallel restore unsupported on
  tar) are version-specific; re-measure on any other major.
- The `\restrict` token wrapper and the compressed-plain support are 16-patch-era
  behaviors absent from old text dumps.
- Copyright banner of the toolchain: `Portions Copyright (c) 1996-2023, PostgreSQL
  Global Development Group` (plus the Berkeley regents line), per `psql \copyright`.
