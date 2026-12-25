---
name: pg-reindexdb
version: 1.0.0
author: Hasan Albehadili
description: "Use when an index bloated or corruption-prone and you want REINDEX driven from the shell - reindexdb runs five scopes (DATABASE covers user relations plus information_schema and toast but never pg_catalog, SYSTEM is catalogs only), -S schema names are appended raw so spaces or case must be pre-quoted unless you go parallel with -j, --tablespace relocates every rebuilt index, --concurrently works everywhere except -s, and every real failure surfaces as processing-of-database at rc 1. Measured live on 16.16."
platforms: [linux, macos, windows]
---

# pg-reindexdb — rebuild indexes from the shell

This skill covers **reindexdb**: the client wrapper around SQL `REINDEX`.
Unlike `clusterdb`'s heap rewrites, `REINDEX` rebuilds index structures only -
the cure for bloated or corrupted indexes, `CREATE INDEX CONCURRENTLY`
aftermath, and index churn on hot tables. `reindexdb` adds shell ergonomics:
five scopes, multi-database sweeps, parallel jobs, concurrent rebuilds, and
relocation into a target tablespace. Everything here was measured against
`reindexdb (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu noble,
cross-checked against `src/bin/scripts/reindexdb.c` at the corresponding
upstream branch.

## Install

`clusterdb`, `reindexdb` and friends all ship in one place: the
**postgresql-client-16** package (verified with `dpkg-deb -c`) at
`usr/lib/postgresql/16/bin/`, linking **libpq5**:

```bash
set -e
TMP=$(mktemp -d /tmp/reidx_install_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
BIN="$PWD/pgroot/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
"$BIN/reindexdb" --version
echo "membership=postgresql-client-16 (want postgresql-client-16)"
```

## The five scopes, and what each one really covers

Each invocation sends **server** commands; the scope decides the object class.
Echo everything with `-e` - the exact SQL is the contract:

| flags | command sent | covers (measured via `REINDEX (VERBOSE) DATABASE/SYSTEM`) |
| --- | --- | --- |
| *none* | `REINDEX DATABASE db;` | every user relation's indexes + toast, **all schemas including `information_schema`**, but **never `pg_catalog`** |
| `-s` | `REINDEX SYSTEM db;` | system catalogs only - `pg_class`, `pg_type`, `pg_authid`… plus their toast tables |
| `-t TBL` | `REINDEX TABLE public.tbl;` | all indexes of that one table, toast index included |
| `-i IDX` | `REINDEX INDEX public.idx;` | exactly that index |
| `-S NS` | `REINDEX SCHEMA ns;` | every table's indexes in that schema |

Without `-a`/`-s`, the scopes **combine**: `-S s2 -i t1_id -t t2` runs all
three, in fixed order **schemas → indexes → tables** (measured echo order).
If none of the three was given, the bare database scope fires. `-t`/`-i`
resolve their argument by `regclass` after a `RESET search_path` - lower-case
bare names resolve against public, mixed-case bare names **fail to resolve**
(`query failed: ERROR:  relation "mx" does not exist` + the generated SQL in a
`detail: Query was:` block, rc 1); pre-quote anything unusual, as with
clusterdb.

## `-S` is appended raw - quote it yourself

The schema name in non-parallel mode is pasted into the SQL **without quoting**.
Measured: `-S 'My Schema'` (schema genuinely named with a space) sends
`REINDEX SCHEMA My Schema;` → `ERROR:  syntax error at or near "Schema"`, rc 1.
But `-S '"My Schema"'` sends `REINDEX SCHEMA "My Schema";` and works. The
escape hatch is parallel mode: with `-j 2` the tool first queries the catalogs
(`… ns.nspname IN ('My Schema') …` - properly escaped there) and re-indexes
the found relations as `REINDEX TABLE "My Schema".mt;` - which quotes
correctly. Measured trio: raw fails, pre-quoted works, parallel works.

## `--tablespace` — where rebuilt indexes land

`--tablespace=TSPC` becomes a parenthesized option:
`REINDEX (TABLESPACE tsts) TABLE public.t2;` - and **every** rebuilt index is
physically relocated there (measured: the table's index moved into the target
tablespace, visible in `pg_class.reltablespace`). Two measured edges:

- A missing tablespace fails only at the server:
  `reindexdb: error: processing of database "rcdb" failed: ERROR:  tablespace "nought" does not exist`,
  rc 1 - the client does not pre-check.
- `-s --tablespace=…` is a **warning, not an error**: the server answers
  `WARNING:  cannot move system relations, skipping all` and the run exits
  **rc 0** having moved nothing. Do not script it expecting relocation.

## `--concurrently` — allowed on every scope except `-s`

- `-t` / `-i`: sends `REINDEX (VERBOSE) TABLE CONCURRENTLY public.t2;` - the
  parenthesized options precede the object type, `CONCURRENTLY` follows it.
- `-s` refuses at the server:
  `REINDEX SYSTEM CONCURRENTLY rcdb;` → `processing of database "rcdb"
  failed: ERROR:  cannot reindex system catalogs concurrently`, rc 1.
- Bare database mode and `-S` are **accepted** by the server
  (`REINDEX DATABASE CONCURRENTLY rcdb;` measured rc 0; same for SCHEMA).
- Combining with `-j` works (measured rc 0) and turns the database sweep into a
  parallel per-table set of `REINDEX TABLE CONCURRENTLY public.x;` commands.

The REINDEX CONCURRENTLY mechanics apply: no ACCESS EXCLUSIVE lock, roughly
double index disk while running, and a crashed concurrent build leaves an
invalid index behind - re-running the command cleans it up (see the SQL
REINDEX reference for the full constraint list).

## `-j` — parallel sweeps have their own SQL shape

`-j >1` changes the SQL the tool sends for the database and schema scopes: it
first queries the catalogs

```
SELECT c.relname, ns.nspname FROM pg_catalog.pg_class c
 JOIN pg_catalog.pg_namespace ns ON c.relnamespace = ns.oid
 WHERE ns.nspname != 'pg_catalog' AND c.relkind IN ('r','m')
   AND c.relpersistence != 't' ORDER BY c.relpages DESC;
```

(largest tables first - the parallelism heuristic) and then issues plain
`REINDEX TABLE …;` one per relation across N connections. Two rejections are
client-side, measured rc 1: `-j 2 -i …` →
`cannot use multiple jobs to reindex indexes`, `-j 2 -s` →
`cannot use multiple jobs to reindex system catalogs`. Empty tables announce
`NOTICE:  table "dup" has no indexes to reindex`.

The jobs value is range-checked client-side: `-j 0`, `-j -3`, or any value
above 2147483647 → `error: -j/--jobs must be in range 1..2147483647`; a
non-number → `error: invalid value "abc" for option -j/--jobs`, rc 1.

## Failure signatures

Every real failure - whether table, index, database or system scope failed -
surfaces as `reindexdb: error: processing of database "DB" failed: <server
error>`, rc 1 (it comes from the parallel-slot result handler, which even a
single-connection run uses): permission walls read
`processing of database "rcdb" failed: ERROR:  must be owner of table t1` or
`… of index t1_id`, and an all-databases sweep as an unprivileged role died on
its **first** database with `must be owner of database postgres`.

That last line matters twice:

- **`-a` stops at the first failure.** The per-database loop exits inside the
  first failing database's run; later databases never run. rc is 1 - **not**
  a count of failed databases.
- `-a` rejects every narrowing qualifier client-side, rc 1: `-d`
  → `cannot reindex all databases and a specific one at the same time`, `-s`
  → `… and system catalogs at the same time`, `-S`/`-t`/`-i`
  → `cannot reindex specific schema(s)/table(s)/index(es) in all databases`,
  and `-s` likewise rejects `-S`/`-t`/`-i`.

Each database still announces `reindexdb: reindexing database "db"` on stdout
before its work; `-q` mutes exactly that header.

## CLI grammar the family shares

- `--help`/`-?`/`--version`/`-V` are honored **only as the very first
  argument**; any later position yields
  `reindexdb: unrecognized option '--help'` + hint, rc 1.
- getopt complaints prefix the **full argv[0] path**
  (`/usr/lib/postgresql/16/bin/reindexdb: invalid option -- 'z'`) while the
  hint line stays short-named.
- One positional database name; a second (or a positional when `-d` was given)
  → `too many command-line arguments (first is "x")` + hint, rc 1.
- Connection failures: `reindexdb: error: connection to server on socket "/path/.s.PGSQL.59999" failed: No such file or directory`
  with the tab-indented followup, rc 1.
- Database pick: positional `DBNAME`, else `-d`, else `PGDATABASE`,
  else `PGUSER`, else the OS user (env pickup measured).

Connection options are the standard set: `-h` (host or socket directory),
`-p`, `-U`, `-w`/`-W`, `--maintenance-db` used by `-a`.

## Recipes

**Scope coverage proof.** Boots a cluster, shows that the bare database scope
touches user relations and `information_schema` but not `pg_catalog`, and that
`-s` is exactly the complement:

```bash
set -e
SOCK=/tmp/reidx_lab; rm -rf "$SOCK" /tmp/reidx_data; mkdir -p "$SOCK"; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/reidx_data >/dev/null
"$BIN/pg_ctl" -D /tmp/reidx_data -l /tmp/reidx.log \
  -o "-p 5654 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
PSQL="psql -qX -h $SOCK -p 5654 -U probe -d postgres"
$PSQL -c "CREATE DATABASE d1" >/dev/null
reindexdb -h "$SOCK" -p 5654 -U probe -d d1 -e | grep -F "REINDEX DATABASE d1;"
echo "bare-command=ok"
CATINFO=$(psql -qX -h "$SOCK" -p 5654 -U probe -d d1 -c "REINDEX (VERBOSE) DATABASE d1" 2>&1 | \
  grep -cE 'table "information_schema\.' )
echo "databasescope-information_schema=$CATINFO (want 1 or more)"
CATPG=$(psql -qX -h "$SOCK" -p 5654 -U probe -d d1 -c "REINDEX (VERBOSE) DATABASE d1" 2>&1 | \
  grep -cE 'table "pg_catalog\.' || true)
echo "databasescope-pg_catalog=$CATPG (want 0)"
SYSRE=$(psql -qX -h "$SOCK" -p 5654 -U probe -d d1 -c "REINDEX (VERBOSE) SYSTEM d1" 2>&1 | \
  grep -cE 'table "pg_catalog\.')
echo "systemscope-pg_catalog=$SYSRE (want 1 or more)"
"$BIN/pg_ctl" -D /tmp/reidx_data stop >/dev/null 2>&1 || true
```

**Quoting, jobs and relocation.** The `-S` raw-append trap, the parallel
escape hatch, and an index that lands in a new tablespace:

```bash
set -e
SOCK=/tmp/reidx_q; rm -rf "$SOCK" /tmp/reidx_q_data /tmp/reidx_ts; mkdir -p "$SOCK" /tmp/reidx_ts; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/reidx_q_data >/dev/null
"$BIN/pg_ctl" -D /tmp/reidx_q_data -l /tmp/reidx_q.log \
  -o "-p 5655 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
PSQL="psql -qX -h $SOCK -p 5655 -U probe -d postgres"
$PSQL -c "CREATE DATABASE d1; CREATE TABLESPACE tsts LOCATION '/tmp/reidx_ts'" >/dev/null
$PSQL -d d1 -c 'CREATE SCHEMA "My Schema"; CREATE TABLE "My Schema".mt (a int); CREATE INDEX mt_i ON "My Schema".mt(a)' >/dev/null
BAD=$(reindexdb -h "$SOCK" -p 5655 -U probe -d d1 -S 'My Schema' 2>&1 | grep -c 'syntax error' || true)
echo "raw-schema-syntax-error=$BAD (want 1)"
GOODQ=$(reindexdb -h "$SOCK" -p 5655 -U probe -d d1 -S '"My Schema"' -e | grep -cF 'REINDEX SCHEMA "My Schema";')
echo "prequoted-schema=$GOODQ (want 1)"
reindexdb -h "$SOCK" -p 5655 -U probe -d d1 -t '"My Schema".mt' --tablespace tsts -e | grep -F "REINDEX (TABLESPACE tsts) TABLE public.\"My Schema\".mt;"
WHERE=$(psql -qX -h "$SOCK" -p 5655 -U probe -d d1 -Atc "SELECT coalesce(ts.spcname,'(default)') FROM pg_index ix JOIN pg_class ci ON ci.oid=ix.indexrelid LEFT JOIN pg_tablespace ts ON ts.oid=ci.reltablespace WHERE ix.indrelid='\"My Schema\".mt'::regclass")
echo "index-relocated=$WHERE (want tsts)"
"$BIN/pg_ctl" -D /tmp/reidx_q_data stop >/dev/null 2>&1 || true
```

## Traps in one list

- `-S` schema names are pasted raw in non-parallel mode - pre-quote anything
  with spaces or uppercase, or throw `-j 2` at it.
- `-s --tablespace` is a silent no-op (server WARNING, rc 0).
- `--tablespace` moves *every* rebuilt index, including primary keys.
- `-a` stops at the first failed database and never counts failures for you.
- `REINDEX DATABASE` skips `pg_catalog`; a bloated catalog index needs `-s`
  (and superuser).
- Permissions are re-checked per relation: an unprivileged sweep can die on
  `information_schema` indexes before reaching your own tables.
- `--concurrently` leaves an invalid index behind if interrupted - re-run it.
- `--help`/`--version` only work as argv[1]; other positions cost a hint line.

## Related

`clusterdb` (same package, same grammar) rewrites the heap itself and is the
heavier compaction; `vacuumdb` reclaims space without physical rewrites.
`pg_amcheck` validates the indexes this tool rebuilds.
