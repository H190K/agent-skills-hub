---
name: vacuumdb
version: 1.0.0
author: Hasan Albehadili
description: "Vacuum, analyze or freeze a whole PostgreSQL cluster from the command line — select exact tables or schemas, run the three-stage statistics build after a restore or bulk load, prioritize wraparound work by xid age, parallelize with -j/-P, and read the exact VACUUM statements via -e. Use for stale planner statistics or plan regressions after heavy writes, disk reclaiming, or wraparound warnings. Measured traps: -t takes exact names (no globs, silent case folding), non-owner vacuums skip at rc 0, and a mid-run server death still exits 0."
---

# vacuumdb — cluster-wide VACUUM and ANALYZE, measured on 16.16

`psql` runs SQL (see the psql skill) and `pg_dump` writes logical archives
(see the pg-dump skill). This skill covers the maintenance driver that issues
`VACUUM` and `ANALYZE` for you: one command across one database or every
database in the cluster, with table selection, parallelism, staged statistics
and wraparound prioritization measured live against the PostgreSQL 16.16
distro toolchain on Ubuntu noble (`vacuumdb (PostgreSQL) 16.16 (Ubuntu
16.16-0ubuntu0.24.04.1)`, packages `postgresql-client-16`, `postgresql-16`,
`libpq5` at `16.16-0ubuntu0.24.04.1`) with a scratch trust-auth server. Flags
shift between majors — re-measure on your stack before relying on a boundary.

## Tool layout and a no-root install

`vacuumdb` ships in the **client** package; `initdb`/`pg_ctl` and the server
ship in `postgresql-<ver>`; `libpq5` is the shared client library. Without
root:

```bash
apt-get download postgresql-client-16 postgresql-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
$PWD/pgroot/usr/lib/postgresql/16/bin/vacuumdb --version
```

Connection-wise it is a libpq client like everything else: `-h` (socket dir),
`-p`, `-U`, plus `PGHOST`/`PGPORT` environment support, connection URIs after
`-d`, `.pgpass`, and `-w`/`-W` password control.

## The exit-code contract is not what you probably assume

Vacuumdb's manual page documents **no** exit statuses. Measured taxonomy on
16.16 — and note the trap in the middle:

| Situation | rc | Notes |
| --- | --- | --- |
| normal completion | 0 | one banner line on stdout (`vacuumdb: vacuuming database "shop"`) |
| option/usage errors (`-j 0`, two positionals, `-t ... -N ...`, `-a` plus a dbname) | 1 | `vacuumdb: error: ...` on stderr |
| server-side SQL error (bad column list, lock timeout, schema without USAGE) | 1 | `vacuumdb: error: processing of database "shop" failed: ERROR: ...` |
| initial connection failure (dead port, missing db, no `-d` default) | 1 | libpq text, `FATAL: database "..." does not exist` |
| **server death mid-run** (killed postmaster during a cost-limited vacuum) | **0** | stderr carries both `processing of database "shop" failed: server closed the connection unexpectedly` and `vacuuming of database "shop" failed: no connection to the server` — **and the process still exits 0** (measured twice: `pg_ctl -m immediate` and `kill -9` on the postmaster PID) |

That last row is the headline: **an automated vacuum wrapper cannot trust rc
0**. Check that stderr is empty, or wrap with
`vacuumdb ... 2>err.log; test ! -s err.log` before your script proceeds. A
non-empty stderr with rc 0 means the vacuum died partway — some tables were
done, some were not, and nothing tells you which without `-v` records.

## What `-e/--echo` shows: the statement machine

`-e` prints everything the client sends, to **stdout**:

```text
SELECT pg_catalog.set_config('search_path', '', false);
vacuumdb: vacuuming database "shop"          <- banner (stdout, not stderr)
RESET search_path;
SELECT c.relname, ns.nspname FROM pg_catalog.pg_class c ... ORDER BY c.relpages DESC;
SELECT pg_catalog.set_config('search_path', '', false);
VACUUM (SKIP_DATABASE_STATS) public.events;
VACUUM (SKIP_DATABASE_STATS) public.items_table;
...
VACUUM (ONLY_DATABASE_STATS);
```

Three machine facts to internalize:

1. The run starts with an **inventory query** that orders tables by
   `relpages DESC` — the biggest table is vacuumed first. `--min-xid-age` and
   `--min-mxid-age` are **WHERE filters on that inventory** (measured shape:
   `GREATEST(age(c.relfrozenxid), age(t.relfrozenxid)) >= 'N'` including the
   TOAST table's frozen IDs), not server parameters. An empty inventory means
   an **empty run**: silent, rc 0, and no closing `ONLY_DATABASE_STATS`
   statement either.
2. Whole-database mode vacuums **catalog tables too** (`pg_catalog.pg_proc`,
   `pg_attribute`, ... and `information_schema.sql_features` — measured in
   the echo) plus materialized views (relkind `m`); plain views, sequences
   and partitioned-table *parents* are left out of the inventory. The
   closing `VACUUM (ONLY_DATABASE_STATS);` updates the database-wide stats
   rows once, after all tables.
3. Per-table work is batched with `SKIP_DATABASE_STATS` (the db-wide stats
   update is deferred to that final statement). Adding `-v/--verbose` appends
   `VERBOSE` to each statement and routes the per-table result blocks (pages,
   tuples, removable cutoff, WAL usage) to **stderr** as `INFO:` lines.
   `-q/--quiet` suppresses the banner but not the `-e` echo and not `INFO`
   lines; `-q -v` is a working combination.

Every boolean flag maps to a named option in the emitted `VACUUM (...)`
statement — measured via `-e`:

| Flag(s) | Statement text |
| --- | --- |
| (default) | `VACUUM (SKIP_DATABASE_STATS)` |
| `-z/--analyze` | `VACUUM (SKIP_DATABASE_STATS, ANALYZE)` |
| `-Z/--analyze-only` | `ANALYZE rel;` |
| `-f/--full` | `VACUUM (SKIP_DATABASE_STATS, FULL)` |
| `-f -F/--freeze` | `VACUUM (SKIP_DATABASE_STATS, FULL, FREEZE)` |
| `--no-index-cleanup` | `INDEX_CLEANUP FALSE` |
| `--force-index-cleanup` | `INDEX_CLEANUP TRUE` |
| `--skip-locked` | `SKIP_LOCKED` |
| `--no-truncate` | `TRUNCATE FALSE` |
| `--no-process-toast` | `PROCESS_TOAST FALSE` |
| `--no-process-main` | `PROCESS_MAIN FALSE` |
| `--disable-page-skipping` | `DISABLE_PAGE_SKIPPING` |
| `--buffer-usage-limit=8MB` | `BUFFER_USAGE_LIMIT '8MB'` |
| `-P 2` | `PARALLEL 2` |
| `-t` with a column list | appends `(col1,col2)` to the relation |

## Table selection: exact names only, and the case-folding trap

`-t/--table` on 16 is an **exact relation name** resolved through regclass —
not a pattern. Measured on 16.16, and the manual pages of 17 and 18 read the
same (checked; no glob syntax has been added to this flag through 18):
`-t items%` fails rc 1 with `relation "items%" does not exist`. There is no
`*` wildcard and no regex in this tool. For ad-hoc selection across many
tables you have `-n/--schema` (exact schema name, resolved via regnamespace),
`-N/--exclude-schema` (whole-run filter), or the SQL list in the psql skill.

Two quiet hazards inside that exact-name rule:

- **Case folds silently downward.** With a mixed-case table `public."Items"`
  next to `public.items`, `-t Items` resolved to **`public.items`** (lower
  case) and vacuumed the wrong table at rc 0 — the regclass cast applies
  normal identifier folding. Target the quoted name instead:
  `-t '"Items"'` (double quotes inside the outer quoting) emits
  `VACUUM (SKIP_DATABASE_STATS) public."Items";` correctly.
- **The `(columns)` syntax is split on the first parenthesis.**
  `-t '~t_(old|new)$'` does not mean regex — it was measured as relation
  `~t_` plus column list `(old|new)$`, failing rc 1 for the nonexistent
  relation. Parentheses in table names need inner quoting, and anything you
  meant as regex does not exist here at all.

Full measured selection matrix:

| Selection | Behavior measured |
| --- | --- |
| `-t items` | matches in **every** visible schema before qualification: `public.items`; write `extra.items` for the other one |
| `-t events -t extra.items` | multiple `-t` flags accumulate; both processed, biggest first |
| `-t '"Items"'` | quoted case-exact target works |
| `-t items(id)` | emits `public.items(id)`, but the server refuses unless an ANALYZE option is present: `ANALYZE option must be specified when a column list is provided`, rc 1 |
| `-t events` on a **view** or **sequence** | statement is still emitted (`VACUUM (SKIP_DATABASE_STATS) public.v_items;`), the server answers `WARNING: skipping "v_items" --- cannot vacuum non-tables or special system tables`, rc **0** |
| `-t part` (partitioned parent) | statement recurses into the partitions, rc 0 |
| `-t mv_items` (materialized view) | vacuumed like a table, rc 0 |
| `-t items -n extra` | refusal: `cannot vacuum all tables in schema(s) and specific table(s) at the same time`, rc 1 |
| `-t events -N extra` | refusal: `cannot vacuum specific table(s) and exclude schema(s) at the same time`, rc 1 |
| `-N pg_catalog` (whole-db) | works; the inventory drops the catalog entries |
| `-n '"Weird Case"'` | quoted space schemas work; no matches = silent rc 0 |

## The database argument and what happens without it

Both `-d name` and a bare positional work (`vacuumdb shop` behaves like
`-d shop`). The measured trap is the no-argument default: **without `-d` and
without a positional, the database defaults to the OS user name**, not to the
`-U` role — `-U probe` alone measured `FATAL: database "h190k" does not
exist` on a machine whose user is `h190k`. In scripts, spell the database.

`-a/--all` sweeps **all databases with `datallowconn`** — measured
alphabetical order: `postgres`, then the user databases, then `template1`
(`template0` is excluded by design). The list is gathered from the
maintenance database (`--maintenance-db`, default `postgres`). `-a` refuses
any dbname: `-a` together with `-d`/positional fails rc 1 with
`cannot vacuum all databases and a specific one at the same time`. `-j`
parallelism applies *within* each database; the `-a` walk itself is series.

## Parallelism, locks and the busy database

- `-j/--jobs N` runs N concurrent sessions, each picking the biggest
  remaining table off the inventory (visible in the echo as interleaved
  statements). Range measured: 0 refused (`must be in range
  1..2147483647`), 1 is the default.
- `-P/--parallel N` sets `PARALLEL` in the statement — index-cleanup
  parallelism **inside** one VACUUM; `PARALLEL 0` measured fine (disabled).
  Use `-P` for one huge indexed table, `-j` for many tables.
- Plain `VACUUM` takes a `SHARE UPDATE EXCLUSIVE` lock: measured against a
  session holding `ACCESS EXCLUSIVE` on the same table, plain vacuumdb
  **blocked until the holder committed** (3 s measured, no timeout flag
  exists in the tool). `--skip-locked` turns that wait into
  `WARNING: skipping vacuum of "events" --- lock not available`, rc 0 —
  the table is silently untouched and the exit code looks successful.
- `-f/--full` needs `ACCESS EXCLUSIVE` and rewrites each table: it will wait
  forever behind a long transaction. vacuumdb has no lock-timeout option; set
  one on the role/database as a guard rail
  (`ALTER ROLE ... SET lock_timeout='2s'`, then reset), measured failure:
  `canceling statement due to lock timeout` mapped to rc 1 under
  `processing of database "shop" failed`.
- `-f` needs free disk of roughly table size and runs one statement per
  relation — a failed table aborts the run (rc 1) after the ones before it
  finished.

## Wraparound and freeze helpers

`--min-xid-age N` (and its multixact sibling `--min-mxid-age`) filter the
inventory to tables whose frozen-xid age — **including the TOAST table's** —
is at least N. Measured: with a huge threshold the whole run empties out
(silent rc 0, no statements); with threshold 1 everything passes. This is the
tool's prioritization knob, not a data-aging knob: wraparound sweeps
typically run it as
`vacuumdb -d production --min-xid-age=<N> --skip-locked -j4` so recent tables
yield to old ones. `-F/--freeze` (optionally with `-f`) emits
`FREEZE` in the statement to move frozen IDs aggressively; both
`--freeze-max-age` and `--missing-stats-only` are **absent from 16** (check
`--help` on newer majors for them).

## The analyze family — plain VACUUM does not refresh plans

Measured against `pg_stat_user_tables`: a plain vacuumdb run left
`last_analyze` untouched; `-Z/--analyze-only` (or `-z` combined with vacuum)
advanced it. After a bulk load or a mass delete, plans keep their stale
row estimates until something runs ANALYZE — `vacuumdb` without `-z` is not
that something.

`--analyze-in-stages` measured, verbatim via `-e`, three rounds:

| Round | Banner on stdout | Session settings |
| --- | --- | --- |
| 1 | `processing database "shop": Generating minimal optimizer statistics (1 target)` | `SET default_statistics_target=1; SET vacuum_cost_delay=0;` |
| 2 | `Generating medium optimizer statistics (10 targets)` | `SET default_statistics_target=10; RESET vacuum_cost_delay;` |
| 3 | `Generating default (full) optimizer statistics` | `RESET default_statistics_target;` |

Each round ANALYZEs the full table list at escalating quality/depth — the
documented pipeline partner for `pg_restore --exit-error-handling`-free
bulk restores when you want usable statistics fast and good statistics
eventually. It runs ANALYZE only (no vacuum), accepts `-t`/`-n`/`-j`, and on
18 gains `--missing-stats-only` (not on 16 — the three-stage pass here
re-analyzes everything each round).

## Privileges: the silent no-op

Measured with a plain non-superuser login role: vacuum a table you do not
own and the run "succeeds" with
`WARNING: permission denied to vacuum "events", skipping it`, rc 0, nothing
processed. Run the whole-database sweep and the inventory query itself can
fail (`ERROR: permission denied for schema extra` when the role lacks USAGE
on some schema) — rc 1 this time. So: an unprivileged invocation either dies
early or does nothing politely; neither state is loud. Confirm with `-e`
(and the pg_stat columns) that work actually happened.

## Recipes

These assume a server reachable via libpq defaults (`PGHOST`/`PGPORT` or the
standard socket) and a role that can create databases. Each is a standalone
block; `demo` objects are dropped at the end.

### Recipe R1 — post-load statistics, proven by the catalog

```bash
psql -X -d postgres -q -c 'CREATE DATABASE vacuumdb_demo1'
psql -X -d vacuumdb_demo1 -q -c 'CREATE TABLE t AS SELECT g AS pad FROM generate_series(1,30000) g'
psql -X -At -d vacuumdb_demo1 -c "SELECT coalesce(last_analyze::text,'none') FROM pg_stat_user_tables WHERE relname='t'" > /tmp/vd1_before
vacuumdb --analyze-only --table=t -d vacuumdb_demo1 2>/tmp/vd1_err
test ! -s /tmp/vd1_err; RC=$?; echo "empty-stderr rc=$RC (want 0)"
psql -X -At -d vacuumdb_demo1 -c "SELECT (last_analyze IS NOT NULL)::text FROM pg_stat_user_tables WHERE relname='t'" | grep -x t
cat /tmp/vd1_before | grep -x none
psql -X -d postgres -q -c 'DROP DATABASE vacuumdb_demo1'
rm -f /tmp/vd1_before /tmp/vd1_err
```

Expected: `empty-stderr rc=0`; before the run the catalog says `none`, after
it says `t` — ANALYZE ran, whereas a plain run would have left `none`.

### Recipe R2 — the three staged statistics rounds, verbatim

```bash
psql -X -d postgres -q -c 'CREATE DATABASE vacuumdb_demo2'
psql -X -d vacuumdb_demo2 -q -c 'CREATE TABLE t AS SELECT 1 AS x'
vacuumdb --analyze-in-stages -d vacuumdb_demo2 2>/dev/null | grep -c 'Generating' > /tmp/vd2_n
test "$(cat /tmp/vd2_n)" = "3"; RC=$?; echo "stages rc=$RC (want 0 for 3 banners)"
vacuumdb --analyze-in-stages -e -d vacuumdb_demo2 2>/dev/null | grep -F 'SET default_statistics_target=1; SET vacuum_cost_delay=0;' > /dev/null
vacuumdb --analyze-in-stages -e -d vacuumdb_demo2 2>/dev/null | grep -F 'SET default_statistics_target=10; RESET vacuum_cost_delay;' > /dev/null
psql -X -d postgres -q -c 'DROP DATABASE vacuumdb_demo2'
rm -f /tmp/vd2_n /tmp/vd2_s1
```

Expected: the banner count is exactly 3 (minimal 1-target, medium
10-target, default full) and the echo carries the measured session-setting
lines for the first two rounds.

### Recipe R3 — the case-folding trap and its fix

```bash
psql -X -d postgres -q -c 'CREATE DATABASE vacuumdb_demo3'
psql -X -d vacuumdb_demo3 -q -c 'CREATE TABLE items AS SELECT 1 AS x; CREATE TABLE "Items" AS SELECT 2 AS y'
vacuumdb -e -t Items -d vacuumdb_demo3 2>/dev/null | grep -F 'VACUUM (SKIP_DATABASE_STATS) public.items;' > /dev/null
vacuumdb -e -t '"Items"' -d vacuumdb_demo3 2>/dev/null | grep -F 'VACUUM (SKIP_DATABASE_STATS) public."Items";' > /dev/null
psql -X -d postgres -q -c 'DROP DATABASE vacuumdb_demo3'
rm -rf /tmp/vd3_*
```

Expected: unquoted `Items` folded to the lower-case table (wrong target),
while the inner-quoted form emits the mixed-case statement — the one-line
fix for every mixed-case schema.

### Recipe R4 — skip-locked against a lock holder

```bash
psql -X -d postgres -q -c 'CREATE DATABASE vacuumdb_demo4'
psql -X -d vacuumdb_demo4 -q -c 'CREATE TABLE t AS SELECT 1 AS x'
psql -X -d vacuumdb_demo4 -c 'BEGIN; LOCK TABLE t IN ACCESS EXCLUSIVE MODE; SELECT pg_sleep(6);' >/dev/null 2>&1 &
sleep 1
vacuumdb --skip-locked --table=t -d vacuumdb_demo4 2>/tmp/vd4_err; echo "vac rc=$? (want 0)"
grep -F 'skipping vacuum of "t" --- lock not available' /tmp/vd4_err > /dev/null; RC=$?; echo "skip-warning rc=$RC (want 0)"
wait
psql -X -d postgres -q -c 'DROP DATABASE vacuumdb_demo4'
rm -f /tmp/vd4_err
```

Expected: rc 0 plus the measured `lock not available` warning — the table
was **not** vacuumed, only the exit code will not tell you so.

### Recipe R5 — the wraparound prioritization filter shapes

```bash
psql -X -d postgres -q -c 'CREATE DATABASE vacuumdb_demo5'
psql -X -d vacuumdb_demo5 -q -c 'CREATE TABLE t AS SELECT 1 AS x'
vacuumdb -e --min-xid-age=1000000000 -d vacuumdb_demo5 2>/dev/null | grep -c 'VACUUM (' | grep -x 0
vacuumdb -e --min-xid-age=1 --table=t -d vacuumdb_demo5 2>/dev/null | grep -F 'VACUUM (SKIP_DATABASE_STATS)' > /tmp/vd5_stmt
cat /tmp/vd5_stmt
psql -X -d postgres -q -c 'DROP DATABASE vacuumdb_demo5'
rm -f /tmp/vd5_stmt
```

Expected: the impossible age empties the inventory (zero `VACUUM`
statements, silent rc 0) and a threshold of 1 selects the table. Aged
databases behave the same way once the frozen-xid age crosses the
threshold — this is the shape of every wraparound sweep filter.

### Recipe R6 — full reclaim behind a role lock timeout

```bash
psql -X -d postgres -q -c 'CREATE DATABASE vacuumdb_demo6'
psql -X -d vacuumdb_demo6 -q -c 'CREATE TABLE t AS SELECT repeat(chr(121),40) AS pad FROM generate_series(1,220000) g'
psql -X -d vacuumdb_demo6 -q -c 'DELETE FROM t WHERE pad <> chr(121)'
vacuumdb --full --table=t -d vacuumdb_demo6; RC=$?; echo "full rc=$RC (want 0)"
psql -X -At -d vacuumdb_demo6 -c "SELECT (pg_total_relation_size('t') < 5000000)::text" | grep -x t
psql -X -d postgres -q -c 'DROP DATABASE vacuumdb_demo6'
rm -rf /tmp/vd6_*
```

Expected: the full rewrite of the padded column reclaims the dead space
(`FULL` rewrites, shrinking the reported relation size), rc 0. Set a
role-level `lock_timeout` as shown in the locking section if the table is
served live — the rewrite waits forever otherwise.

## Version hygiene

- Measured on **16.16** distro clients and server (`16.16-0ubuntu0.24.04.1`).
  Version-relative rows: `-t` exact-name semantics (no globs/regex) hold
  through the 16/17/18 manual pages; `--missing-stats-only` and
  `--missing-stats-only`-with-stages are 18-only; the 16.16 `--help` carries
  no `--freeze-max-age`; the rc-0-after-mid-run-death behavior is a client
  property measured on 16.16 — re-test it on your major before trusting rc.
- Copyright banner of the toolchain: `Portions Copyright (c) 1996-2023,
  PostgreSQL Global Development Group` (plus the Berkeley regents line), per
  the embedded text in the distro `psql` binary.
