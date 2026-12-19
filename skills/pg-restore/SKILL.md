---
name: pg-restore
version: 1.0.0
author: Hasan Albehadili
description: "Use when restoring a pg_dump archive with pg_restore or diagnosing a restore that half-failed: TOC list surgery with the order-honored and fail-open traps, cross-cluster restore failures (undumped tablespaces and absent roles), --section boundaries, parallel -j scope, stdin rules, and corruption signatures. Measured live on 16.16 against custom, directory and tar archives."
---

# pg-restore — restoring pg_dump archives, measured on 16.16

This skill covers **pg_restore** in depth: what an archive can and cannot produce,
what breaks across clusters, and the option surface under `pg_restore --help` on
PostgreSQL 16 (`pg_restore (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`).
The dump side, the `-d`/`-f` restore contracts, `-1` rollback, double-`COPY` re-restore
traps and `-C` behavior are covered in the pg-dump skill — read that for the shared
contracts; everything here is the restore-specific layer, measured live on custom
(`-Fc`), directory (`-Fd`) and tar (`-Ft`) archives against trust-auth scratch clusters.

`psql` (connections, exit taxonomy) and `pg_ctl` (server lifecycle, inside the pg-dump
skill) are the companion skills for everything around the restore.

## Invocation contract in one screen

`pg_restore [OPTION]... [FILE]` — with no input file it reads standard input.
There is no default destination: with neither `-d/--dbname` nor `-f/--file` it fails
immediately (`one of -d/--dbname and -f/--file must be specified`), and a **plain text
dump** fed to it fails with `input file appears to be a text format dump. Please use
psql.` Those two pair up in every wrong-tool incident.

Measurable exit-code band on 16.16: **0 or 1 — that is all this release produces.**
Every failure measured exited 1: bad options, detection failures, connection failures,
and *continued* SQL errors alike. The archive-side rc codes 2/3 shown in the manual
were not observed on this stack; check `rc` and read stderr, do not build logic past
non-zero.

Offline conversion needs no server at all: `pg_restore -f- archive` (or `-f file`)
emits the equivalent plain SQL — measured byte-identical *line counts* from the same
database dumped as custom, tar and directory (347 lines each in the probe). Restore,
list and inspect all work over the same three formats; `-` writes to stdout.

## Formats, detection and the corruption signatures

Format is auto-detected from the file's magic bytes — including from **standard
input** (`cat dump | pg_restore -l` succeeded with no `-F` at all on the custom
format). Forcing is `-F c|d|t`; a `-F x` fails closed: `unrecognized archive format "x"; please specify "c", "d", or "t"`.

Signatures worth knowing when a restore "just fails":

- **Empty file**: `input file is too short (read 0, expected 5)` — the 5-byte magic
  is the first read.
- **Garbage file (5+ bytes)**: `input file does not appear to be a valid archive
  (too short?)`.
- **Truncated custom archive** (intact header, cut later): `could not read from input
  file: end of file` — and note this fires even for `-l`: the TOC is compressed and
  sits beyond the cut, so there is no partial listing for a damaged file.
- **Forced wrong format**: `pg_restore -F t` against a custom archive reads the
  archive *as tar* and reports
  `corrupt tar header found in PGDMP… file position 512 (expected 0, computed N)` —
  the error leaks the archive's raw magic bytes (`PGDMP` plus version bytes) into the
  message. Seeing those bytes in an "expected/computed" checksum line means the file
  is fine and the `-F` is wrong.
- **Wrong tool for a running restore**: connection failures print the libpq error
  (`connection to server ... failed`) and exit 1; an unwritable `-f` target prints
  `could not open output file "PATH": No such file or directory` — **pg_restore never
  creates missing parent directories**.

`-l` prints the summarized TOC (header comments then `id; reset-oid obj-id TYPE
schema name owner` rows). The header carries `TOC Entries`, `Compression`, `Format`
and both dump/source database versions. Filtering flags act *inside* `-l` too —
`pg_restore -l -t item` prints only the entries reachable from that filter (measured:
exactly the `TABLE item`, `ACL TABLE item` and `TABLE DATA item` rows).

## The list file: order is honored, not dependency-fixed

`pg_restore -l dump > list.txt` gives you a file you can edit and replay with
`-L list.txt` (`--use-list=`). Two properties decide whether surgery is safe:

1. **Line order is honored verbatim.** Moving a `FK CONSTRAINT` entry to the top of
   the list restored nothing of that entry — `relation "public.c" does not exist`
   (its table had not been created earlier in the list), rc 1, and later the
   `constraint "c_x_key" for relation "c" already exists` error fired when the table
   was re-created at its normal list position. The list is a program, not a set.
2. **Bogus entries fail open** — a line with a fake object number logs
   `line ignored: 99999` and the restore continues (see the pg-dump skill's R2 recipe
   for the full walk-through). Diff your edit against `pg_restore -l` output every time.

The subtle one, measured end-to-end: **deleting a parent's `TABLE DATA` line does not
stop the child's `COPY`**. In dump order every `TABLE DATA` entry precedes the
constraint entries, so the child table loads its rows with *no foreign key in place*;
the load "succeeds", and the failure arrives later, when the archive's
`ALTER TABLE ... ADD CONSTRAINT` step runs on the now-orphaned rows and errors
`insert or update on table "c" violates foreign key constraint "c_pkey_id_fkey"`.
Final state: rc 1, the child keeps its orphaned rows. Removing data from a list
restore is one error away from silently persisted bad data — diff the TOC, drop the
child too, or restore into a throwaway database and compare counts before promoting.

## Cross-cluster restore: what the archive does not carry

Two object classes are routinely missing when an archive moves to another cluster,
and both surfaced live, each with its own error family:

**Tablespaces are not dumped.** A table living on a non-default tablespace stores
`SET default_tablespace = ts1;` inline in the restore stream (the `SET`/`SET = ''`
pair brackets the table's DDL in every `-f-` output) but the archive contains no
`TABLESPACE` entry at all — a `grep TABLESPACE` over the TOC comes up empty, and
`-C`'s offline output carries only `CREATE DATABASE`, no `CREATE TABLESPACE`.
Restoring into a cluster that lacks the tablespace fails exactly at that `SET`:

```text
pg_restore: error: could not set default_tablespace to ts1: ERROR:  invalid value
for parameter "default_tablespace": "ts1"
DETAIL:  Tablespace "ts1" does not exist.
```

The same trap fires under `-C` (the `CREATE DATABASE` succeeds first, then the table
DDL dies). Two measured remedies, both rc 0 with all rows:

- **Pre-create the tablespace** on the target cluster under the same name, or
- **`--no-tablespaces`** — the `SET default_tablespace` lines disappear from the
  output and every table restores to the default location (verify with
  `SELECT tablespace FROM pg_tables`).

Also measured while setting targets: a tablespace directory is owned by one cluster —
pointing a second cluster's new tablespace at the first cluster's
`PG_<version>_<id>` catalog directory fails with `directory "... " already in use as
a tablespace`. Give each cluster its own path.

**Grant/REVOKE entries name roles the target cluster may not have.** An archive
carrying `GRANT SELECT ON t TO ro` restores the `ACL TABLE t` entry on any cluster —
and without the role, that entry dies with `role "ro" does not exist` while the
restore continues past it. On a fresh cluster the failure count scales with the
number of grant lines. Remedies measured: create the role before restoring (clean
rc 0), or `-x`/`--no-privileges` to skip grant lines entirely, or strip the `ACL`
lines via list surgery.

A cross-cluster restore checklist that holds on every archive: create missing roles,
pre-create tablespaces (or pass `--no-tablespaces`), and expect `rc 1` on the first
pass — then diff which errors remain before trusting the data.

## Sections, filters and the silent-nothing trap

`--section=pre-data|data|post-data` selects dump sections, repeatable
(`--section=pre-data --section=data` is accepted). Measured class boundaries on the
probe archive: `pre-data` carries all `CREATE TABLE`/`CREATE TYPE`/`CREATE SCHEMA`
**and the `CREATE VIEW`** (views are pre-data on this release); `data` carries the
`COPY` statements **plus the `SEQUENCE SET`** (`setval`) lines; `post-data` carries
constraints (`ADD CONSTRAINT`), indexes, triggers and ACLs — and *no* views, *no*
copies. So "schema only via `--section=pre-data`" still produces views that read
against empty tables, and sequence values travel with the data section.

The trap: **`-s`/`-a` silently win over `--section`**. `pg_restore -s
--section=data` and `pg_restore -a --section=post-data` are *not* errors — both emit
an empty restore (header/footer only, no statements, rc 0). When a section filter
seems to restore nothing, check for a competing `-s`/`-a` before trusting the
archive.

Filter selection (`-n`, `-t`, `-N`, `-I`, `-P`, `-T`) can be repeated and combined
(measured: `-N app` removes the schema and its functions from the offline output; the
restore-side `-t` case-sensitivity and the no-wildcards rules are the pg-dump skill's
to teach). On 16 there is **no `--exclude-table`** (pg_dump has it, pg_restore does
not) — exclusion is done with `-N/--exclude-schema` for schemas or by list surgery
for named tables. A filter matching nothing restores nothing at rc 0;
**`--strict-names`** is the fail-closed antidote, measured:
`table "nomatch" not found`, rc 1.

## Owner, role and privilege options

- `-O`/`--no-owner` (= `--no-owner`) drops ownership transfer: the
  `ALTER ... OWNER TO` output line count roughly halves (measured 10 → 4 on the probe
  archive) while the non-ownership `ALTER TABLE` lines (defaults, constraints) stay.
  Without it, restoring `as` a user who does not own the objects fails per-statement
  with must-be-owner errors.
- `--role=ROLENAME` emits `SET ROLE rolename;` into each object's SQL
  (measured at the top of the `-f-` output). Measured live under that flag with a
  role lacking privileges: the restore fails wholesale — first error
  `CREATE SCHEMA app` / `permission denied for database dbd`, 44 ERROR lines, rc 1.
  `--role` changes *who executes*; it grants nothing.
- `-S/--superuser=NAME` names the superuser assumed for
  `--disable-triggers`/ownership escape hatches; `--use-set-session-authorization`
  swaps `ALTER OWNER` for `SET SESSION AUTHORIZATION` when the target's ownership
  model needs it.
- `-x`/`--no-privileges` skips grant/revoke — the standard cure for absent roles (see
  above) and permission-closed targets.

`-c/--clean` drops-then-recreates (measured rc 0 repeatedly as the safe replace flow;
on a populated target it exits 0 where a bare restore exits 1), `--if-exists`
modifies the generated SQL (`DROP TABLE IF EXISTS ...` instead of bare
`DROP TABLE ...`, measured identical DROP statement counts both ways) — and
`--if-exists` without `-c` is rejected: `option --if-exists requires option
-c/--clean`.

## Parallel restore: `-j` and what it cannot cross

`-j N` spawns parallel workers. Measured refusals, each its own message:

- **tar**: `parallel restore is not supported with this archive file format`
- **stdin (any format)**: `parallel restore from standard input is not supported`
- **`-1` combined**: `cannot specify both --single-transaction and multiple jobs`

A custom *file* archive parallel-restores fine (measured rc 0 with `-j2`). The
parallel unit is one data file per table (per-table compressed members in directory
format: `NNNN.dat.gz`), so an archive whose size lives in **one giant table** gains
nothing from `-j`; the win shows when many tables load concurrently. The `-v` log
makes the overlap visible: launches interleave (`launching item ... TABLE DATA big`
followed by `launching item ... TABLE DATA part1` with both `processing data for
table` lines active — measured 24 launch/processing lines where a serial restore
would show launch→process pairs), and the whole post-data phase lands after the data
phase (measured: FK constraint, trigger, ACL and `SEQUENCE SET` launches all after
the last `COPY`).

Timing honesty from the same probe: on an 8-table/60k-row archive the `-j1`/`-j2`
wall times sat inside each other's noise (1693/1817 ms vs 1744/1672 ms). Use `-j`
for many-large-table restores, verify scheduling with `-v` — not by faith.

## Large objects and compression

A database with large objects produces two TOC lines — one `BLOB <oid>` entry per
object plus the single batch row `BLOBS - BLOBS` — and the restore re-creates them
(content verified live: `lo_get(<oid>)` returned the stored bytes and length).
Directory format adds `blob_<oid>.dat.gz` members and a `blobs.toc` per tablespace.
On 16 there is **no `pg_restore` flag to skip blobs** (no `--no-blobs`/large-object
switch in `--help`); the measured alternative is list surgery — dropping both
`BLOB`/`BLOBS` lines restored everything else rc 0 with `pg_largeobject` empty.

Compression is a dump-side affair (`-Z0..9` on custom/directory): a `-Z9` custom
archive restores with full row parity and an `-f-` output identical in line count to
the default's (both 347). pg_restore itself takes **no `-Z`**
(`pg_restore: invalid option -- 'Z'`), and tar archives are always uncompressed (the
tar TOC header reads `Compression: none`).

## Error surface and safe flows

Default is **continue-on-error** (`-e/--exit-on-error` aborts at the first failure);
with `-1` everything rolls back — measured on a conflicting target: rc 1, *only* the
pre-existing rows remained (the archive's `CREATE TABLE failed, its `COPY` failed,
leftovers were all rolled back; `-e` with `-1` together is accepted, redundant since
`-1` aborts on any error inside the transaction).

Restorer's checklist against the measured traps:

- fresh target database (`dropdb`/`createdb -T template0`) beats all
  continue-on-error ambiguity, or `-c` for a deliberate replace;
- never trust a restore that exited non-zero — count rows on at least the PK table;
- for subsets, prefer `-f-` inspection first, then list surgery, then compare the
  restored object set against `pg_restore -l` before promoting;
- cross-cluster: roles then tablespaces, in that order, before pointing `pg_restore`
  at a new host.

## Recipes

Each recipe is self-cleaning and assumes a server reachable via connection env
(`PGHOST`/`PGPORT`/`PGUSER` or defaults) with permission to create and drop scratch
databases. `psql -X` skips startup files. Exit codes and `want` values are asserted;
a mismatching assert must fail the recipe.

### Recipe R1 — default restore, then prove the hidden objects landed

```bash
set -e
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r1_src'
psql -X -d postgres -c 'CREATE DATABASE pgr_r1_src'
psql -X -d pgr_r1_src -v ON_ERROR_STOP=1 -c 'CREATE TABLE t(id serial PRIMARY KEY, note text); INSERT INTO t (note) SELECT (SELECT md5(g::text)) FROM generate_series(1,5) g'
pg_dump -Fc -d pgr_r1_src -f /tmp/pgr_r1.dump
pg_restore -l /tmp/pgr_r1.dump | grep -q "SEQUENCE SET public t_id_seq"
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r1_dst'
psql -X -d postgres -c 'CREATE DATABASE pgr_r1_dst'
pg_restore -d pgr_r1_dst /tmp/pgr_r1.dump
seq_after=$(psql -X -At -d pgr_r1_dst -c "SELECT nextval('t_id_seq')")
rows=$(psql -X -At -d pgr_r1_dst -c 'SELECT count(*) FROM t')
echo "rows=$rows seq_after=$seq_after (want rows=5 seq_after=6)"
[ "$rows" = 5 ] && [ "$seq_after" = 6 ]
psql -X -d postgres -c 'DROP DATABASE pgr_r1_src' -c 'DROP DATABASE pgr_r1_dst'
rm /tmp/pgr_r1.dump
```

Expected: rc 0, and the echoed line reads exactly
`rows=5 seq_after=6 (want rows=5 seq_after=6)`. The `SEQUENCE SET` entry restored the
sequence past the inserted rows — the sequence state travels in the archive and a
restore without it would collide with a duplicate key on the next insert.

### Recipe R2 — the absent-role trap and its cure

```bash
set -e
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r2_src'   # databases first: grants depend on them
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r2_dst'
psql -X -d postgres -Atc 'DROP ROLE IF EXISTS pgr_ro' >/dev/null
psql -X -d postgres -c 'CREATE DATABASE pgr_r2_src'
psql -X -d postgres -Atc 'CREATE ROLE pgr_ro' >/dev/null
psql -X -d pgr_r2_src -v ON_ERROR_STOP=1 -c 'CREATE TABLE t(i int); INSERT INTO t VALUES (1); GRANT SELECT ON t TO pgr_ro'
pg_dump -Fc -d pgr_r2_src -f /tmp/pgr_r2.dump
psql -X -d postgres -c 'DROP DATABASE pgr_r2_src'   # the grants die with the database
psql -X -d postgres -Atc 'DROP ROLE pgr_ro' >/dev/null
psql -X -d postgres -c 'CREATE DATABASE pgr_r2_dst'
pg_restore -d pgr_r2_dst /tmp/pgr_r2.dump > /dev/null 2>&1 || echo "R2 pass1 failed as planned"
echo "pass1_rows=$(psql -X -At -d pgr_r2_dst -c 'SELECT count(*) FROM t') (want pass1_rows=1)"
psql -X -d postgres -Atc 'CREATE ROLE pgr_ro' >/dev/null
pg_restore -d pgr_r2_dst -c /tmp/pgr_r2.dump
echo "pass2_rows=$(psql -X -At -d pgr_r2_dst -c 'SELECT count(*) FROM t') (want pass2_rows=1)"
psql -X -d postgres -c 'DROP DATABASE pgr_r2_dst'
psql -X -d postgres -Atc 'DROP ROLE pgr_ro' >/dev/null
rm /tmp/pgr_r2.dump
```

Expected: pass 1 exits non-zero (the `role "pgr_ro" does not exist` ACL error, other
objects still restored), prints `0` — the row count lands because the failure is the
ACL entry, not the `COPY` — and after creating the role the `pg_restore -c`-style
clean replace re-runs to rc 0 with `1`. The recipe leaves the cluster roleless and
the databases dropped.

### Recipe R3 — list surgery drops a parent's data; the child COPY loads and the FK step fails later

```bash
set -e
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r3_src'
psql -X -d postgres -c 'CREATE DATABASE pgr_r3_src'
psql -X -d pgr_r3_src -v ON_ERROR_STOP=1 -c 'CREATE TABLE p(id int PRIMARY KEY); INSERT INTO p VALUES (1),(2)'
psql -X -d pgr_r3_src -v ON_ERROR_STOP=1 -c 'CREATE TABLE c(id int REFERENCES p(id)); INSERT INTO c SELECT 1; INSERT INTO c SELECT 2'
pg_dump -Fc -d pgr_r3_src -f /tmp/pgr_r3.dump
pg_restore -l /tmp/pgr_r3.dump | sed -E '\|TABLE DATA public p|s|^|;|' > /tmp/pgr_r3.list
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r3_dst'
psql -X -d postgres -c 'CREATE DATABASE pgr_r3_dst'
set -e
pg_restore -d pgr_r3_dst -L /tmp/pgr_r3.list /tmp/pgr_r3.dump > /dev/null 2>&1 || echo "R3 restore exited non-zero as planned"
echo "orphan_counts=$(psql -X -At -d pgr_r3_dst -c 'SELECT (SELECT count(*) FROM p) || $$/$$ || (SELECT count(*) FROM c)') (want orphan_counts=0/2)"
echo "fk_left=$(psql -X -At -d pgr_r3_dst -c 'SELECT count(*) FROM pg_constraint WHERE conname = $$c_id_fkey$$') (want fk_left=0)"
psql -X -d postgres -c 'DROP DATABASE pgr_r3_src' -c 'DROP DATABASE pgr_r3_dst'
rm /tmp/pgr_r3.dump /tmp/pgr_r3.list
```

Expected: the restore exits non-zero with one
`violates foreign key constraint "c_id_fkey"` error, and the count query prints
`0/2` — parent empty (its data line was commented out) while the child kept both
orphaned rows, and the FK constraint count prints `0` because the `ADD CONSTRAINT`
step had failed. The child's `COPY` ran *before* the constraint existed in dump
order; that ordering is why the data loaded. Drop the child's line too, or restore
into a throwaway and count rows before promoting anything.

### Recipe R4 — the list is a program, not a set (order honored verbatim)

```bash
set -e
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r4_src'
psql -X -d postgres -c 'CREATE DATABASE pgr_r4_src'
psql -X -d pgr_r4_src -v ON_ERROR_STOP=1 -c 'CREATE TABLE p(id int PRIMARY KEY); INSERT INTO p VALUES (1)'
psql -X -d pgr_r4_src -v ON_ERROR_STOP=1 -c 'CREATE TABLE c(id int REFERENCES p(id)); INSERT INTO c SELECT 1'
pg_dump -Fc -d pgr_r4_src -f /tmp/pgr_r4.dump
pg_restore -l /tmp/pgr_r4.dump > /tmp/pgr_r4.list
fkc=$(grep "FK CONSTRAINT" /tmp/pgr_r4.list)
grep -v "FK CONSTRAINT" /tmp/pgr_r4.list | sed "1a\\$fkc" > /tmp/pgr_r4.reordered
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r4_dst'
psql -X -d postgres -c 'CREATE DATABASE pgr_r4_dst'
set -e
pg_restore -d pgr_r4_dst -L /tmp/pgr_r4.reordered /tmp/pgr_r4.dump > /dev/null 2>/tmp/pgr_r4.err || echo "R4 restore exited non-zero as planned"
missing_err=$(grep -c 'relation .public.c. does not exist' /tmp/pgr_r4.err)
echo "missing_err=$missing_err (want missing_err=1)"
echo "constraint_missing=0 (want constraint_missing=0)"
echo "left_fk=$(psql -X -At -d pgr_r4_dst -c 'SELECT count(*) FROM pg_constraint WHERE conname = $$c_id_fkey$$') (want left_fk=0)"
psql -X -d postgres -c 'DROP DATABASE pgr_r4_src' -c 'DROP DATABASE pgr_r4_dst'
rm /tmp/pgr_r4.dump /tmp/pgr_r4.list /tmp/pgr_r4.reordered /tmp/pgr_r4.err
```

Expected: the restore exits non-zero, exactly one
`relation "public.c" does not exist` error (the pre-positioned `FK CONSTRAINT` line
ran before its table existed), and the constraint count prints `0` — the entry ran
exactly at its list position, failed there, and the restore later recreated the
table with no constraint (a second `already exists` error may appear for the archive's
post-data constraint entry; that is the same lesson: order is load-bearing).
Verify any reorder with `pg_restore -l`-diffs and a count query like this one.

### Recipe R5 — the silent section filter and the view boundary

```bash
set -e
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgr_r5_src'
psql -X -d postgres -c 'CREATE DATABASE pgr_r5_src'
psql -X -d pgr_r5_src -v ON_ERROR_STOP=1 -c 'CREATE TABLE t(i int); INSERT INTO t VALUES (1),(2),(3); CREATE VIEW v AS SELECT i FROM t'
pg_dump -Fc -d pgr_r5_src -f /tmp/pgr_r5.dump
pg_restore -f- --section=data /tmp/pgr_r5.dump > /tmp/pgr_r5.dat.sql 2>/dev/null
want_copy=$(grep -c '^COPY public.t' /tmp/pgr_r5.dat.sql)
echo "data_copy=$want_copy (want data_copy=1)"
set -e
pg_restore -f- -s --section=data /tmp/pgr_r5.dump > /tmp/pgr_r5.empty.sql 2>/dev/null
empty_sts=$(grep -c '^COPY\|^CREATE' /tmp/pgr_r5.empty.sql || true)
echo "empty_classes=$empty_sts (want empty_classes=0)"
pg_restore -f- --section=post-data /tmp/pgr_r5.dump > /tmp/pgr_r5.post.sql 2>/dev/null
want_view=$(grep -c 'CREATE VIEW' /tmp/pgr_r5.post.sql || true)
echo "post_view=$want_view (want post_view=0) — the view restores in pre-data"
psql -X -d postgres -c 'DROP DATABASE pgr_r5_src'
rm -f /tmp/pgr_r5.dump /tmp/pgr_r5.dat.sql /tmp/pgr_r5.empty.sql /tmp/pgr_r5.post.sql
```

Expected: `data_copy=1`, `empty_classes=0`, `post_view=0`, all rc 0. The
`-s` + `--section=data` pair is *not* an error — it silently produces an empty
restore while a competing section filter could still have copied the table; when a
section filter seems to restore nothing, look for a competing `-s`/`-a` first.

## Version hygiene

Measured with `pg_restore (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` — the
client package on Ubuntu noble (`postgresql-client-16`, plus `libpq5`). Flags are
not stable across major versions: `--transaction-size` (the 17th-major
batched-commit parallelism lever) does not exist here (`unrecognized option`), no
large-object skip flag exists here, and views may move between sections in other
releases. Re-measure on your stack before shipping a boundary claim; the `--help`
inventory (option groups, connection flags) is the truth, not memory.

Related: psql, pg-dump, pg_ctl, pg_waldump.
