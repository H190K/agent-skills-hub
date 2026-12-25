---
name: pg-clusterdb
version: 1.0.0
author: Hasan Albehadili
description: "Use when you want to physically rewrite and compact a PostgreSQL database's clustered tables from the shell instead of writing CLUSTER SQL - bare clusterdb runs plain CLUSTER (only tables you can maintain, silently skipping the rest at rc 0), -t re-clusters via the previously clustered index and never does a first-time cluster, -a prints per-database headers and stops the whole run at the first failure, and --help/--version only work as argv[1]. Measured live on 16.16."
platforms: [linux, macos, windows]
---

# pg-clusterdb — re-cluster a PostgreSQL database from the shell

This skill covers **clusterdb**: the client wrapper around the SQL `CLUSTER`
statement. `CLUSTER` is a *physical* operation - like `VACUUM FULL` it rewrites
every table it touches (new files, ACCESS EXCLUSIVE lock, an index-scan or a
sequential-scan-plus-sort rebuild), reclaiming the space bloat cannot get back.
`clusterdb` exists so you can do that without typing SQL, including sweeping
every database in the cluster. The surprise measured below: it only ever
**re-**clusters tables that carry a previously-clustered mark. It is not the
tool for a first-time cluster of an ordinary table.

Everything here was measured against
`clusterdb (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu noble,
cross-checked against `src/bin/scripts/clusterdb.c` at the corresponding
upstream branch. Re-measure anything version-specific before relying on it.

## Install

Both `clusterdb` and its sibling `reindexdb` ship inside the
**postgresql-client-16** package (verified with `dpkg-deb -c`) at
`usr/lib/postgresql/16/bin/`, linking **libpq5**:

```bash
set -e
TMP=$(mktemp -d /tmp/clstr_install_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
BIN="$PWD/pgroot/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
"$BIN/clusterdb" --version
echo "membership=postgresql-client-16 (want postgresql-client-16)"
```

With the package installed system-wide the binary is on the versioned path and
resolves through PATH; the exports are only for an extraction like this one.

## What bare `clusterdb` actually does

With no qualifiers it sends exactly `CLUSTER;` to the one database (positional
`DBNAME`, or `-d`, or `PGDATABASE`, or `PGUSER`, or the OS user). Bare
`CLUSTER` re-clusters every relation in that database **that was previously
clustered** and nothing else. A relation is marked by having been clustered
once, either way:

- `CLUSTER mytable USING myindex;` in psql, or
- `ALTER TABLE mytable CLUSTER ON myindex;`

Measured with `-v` (which adds `VERBOSE`): on a database holding four marked
relations - two foreign-owned, two owned by the connecting user but only one
maintainable - the notices were:

```
INFO:  clustering "public.m1" using sequential scan and sort
INFO:  clustering "public.t1" using sequential scan and sort
INFO:  clustering "public.o2f" using index scan on "o2f_i"
INFO:  clustering "public.ao" using index scan on "ao_i"
```

Relations clustered via a plain `CREATE INDEX` first-cluster are *not* marked -
`clusterdb` cannot pick them up. Two hard consequences, both measured:

- **Bare mode silently skips every marked relation you cannot maintain.**
  Run as an unprivileged user it does nothing at all and exits **rc 0** - the
  emptiest success in the client family. If nothing moves, check whose tables
  you are standing in before trusting the exit code.
- **`-t` is strict.** Explicit `-t` re-clusters exactly that relation **using
  its previously clustered index**; a table with no such mark fails:
  `clusterdb: error: clustering of table "t2" in database "rcdb" failed: ERROR:  there is no previously clustered index for table "t2"`,
  rc 1. There is no way to tell `clusterdb` to perform a first-time cluster -
  for that you must run `CLUSTER t USING i` yourself.

`-t` accepts a list (repeat the flag) but the list **stops at the first
failure** and exits rc 1 - later tables silently unprocessed, even though
their SQL was already echoed with `-e`.

## How `-t` resolves names

`-t` resolves its argument by casting to `regclass` - after first sending
`RESET search_path;` on the connection. Measured behaviors, in this order:

- A lower-case bare name (`t1`) resolves against the server default search path
  (`"$user", public`) and the command is echoed fully qualified:
  `CLUSTER public.t1;`.
- A bare **mixed-case** name fails to resolve:
  `clusterdb: error: query failed: ERROR:  relation "mx" does not exist` +
  `clusterdb: detail: Query was: SELECT …` - the **generated SQL leaks on
  stderr**, rc 1. Pass it pre-quoted: `-t '"Mx"'`.
- A **schema-qualified** name passes through unharmed: `-t s2.tbl2` echoes
  `CLUSTER s2.tbl2;`.
- An **ambiguous** bare name (exists in `public` and in `s2`) does *not* error -
  the regclass cast silently picks the first search-path hit. No ambiguity
  complaint exists in this path.
- A nonexistent name fails with the same query-leak signature as mixed case.

The `-e` flag echoes every statement actually sent, including the
`SELECT pg_catalog.set_config('search_path', '', false);` preambles - the
fastest way to see what the tool really negotiated.

## Permissions: two different failure faces

- Bare mode: relations you lack maintain rights on are skipped **without a
  word** - rc 0, no error, nothing done (see above).
- `-t` mode: an explicit foreign table hard-fails at the server:
  `clusterdb: error: clustering of table "t1" in database "rcdb" failed: ERROR:  must be owner of table t1`,
  rc 1.

Own the table (or hold the MAINTAIN privilege) and both faces turn green -
measured: an app-owned table re-clustered fine via `-t` by its owner, while the
same command against a foreign table produced the error above.

## `-a` — the all-databases sweep

`-a` connects to the **maintenance database** (default `postgres`,
`--maintenance-db=DB` to override), runs

```
SELECT datname FROM pg_database WHERE datallowconn AND datconnlimit <> -2 ORDER BY 1;
```

and re-clusters each result in name order. Details measured:

- `template0` (no connections allowed) and any database with its connection
  limit set to -2 (invalided) are excluded; `template1` **is included** and
  gets re-clustered like any other database.
- Each database announces `clusterdb: clustering database "mydb"` **on
  stdout**. `-q` suppresses exactly these headers - and is otherwise a no-op
  in single-database mode.
- **A failure anywhere kills the whole sweep.** The per-database loop calls the
  single-database path, which `exit(1)`s on the first server error. Later
  databases never run, and rc is 1 - **not** a count of failed databases.
  Measured: sweeping as an unprivileged role stopped at the first database and
  never printed the later headers.
- `-v` adds `VERBOSE` (per-relation INFO notices); `-a` combined with either
  `-d` or `-t` is rejected before any connection:
  `cannot cluster all databases and a specific one at the same time` /
  `cannot cluster specific table(s) in all databases`, rc 1.

## CLI grammar the family shares

- `--help`/`-?` and `--version`/`-V` are honored **only as the very first
  argument**. Any later position - even `-t t1 --help` - is "unrecognized
  option" at rc 1 (`clusterdb: unrecognized option '--help'`, then the hint).
- getopt complaints prefix the **full argv[0] path** you invoked:
  `/usr/lib/postgresql/16/bin/clusterdb: invalid option -- 'z'` for short
  options, `… : unrecognized option '--bogus'` for long ones - followed by
  `clusterdb: hint: Try "clusterdb --help" for more information.`
- One positional only: `clusterdb db1 db2` →
  `error: too many command-line arguments (first is "db2")` + hint, rc 1; the
  same error fires when `-d` already consumed the database name.
- Connection failure (dead port, missing socket dir):
  `clusterdb: error: connection to server on socket "/path/.s.PGSQL.59999" failed: No such file or directory`
  with the tab-indented `Is the server running locally…` tail, rc 1.

Connection options are the standard set: `-h` (host **or** socket directory),
`-p`, `-U`, `-w`/`-W`, `--maintenance-db`; libpq envs fill in silently.

## Recipes

**Mark, verify, and re-cluster - the intended loop.** Boots a scratch cluster,
first-times a table via psql, then does everything `clusterdb` legitimately CAN
do (including failing a fresh table on purpose):

```bash
set -e
SOCK=/tmp/clstr_lab; rm -rf "$SOCK" /tmp/clstr_data; mkdir -p "$SOCK"; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/clstr_data >/dev/null
"$BIN/pg_ctl" -D /tmp/clstr_data -l /tmp/clstr.log \
  -o "-p 5652 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
PSQL="psql -qX -h $SOCK -p 5652 -U probe -d postgres"
$PSQL -c "CREATE DATABASE d1" >/dev/null
$PSQL -d d1 -c "CREATE TABLE t1 (i int); CREATE INDEX t1_i ON t1(i)" >/dev/null
$PSQL -d d1 -c "INSERT INTO t1 SELECT generate_series(1,10000); DELETE FROM t1 WHERE i%2=0" >/dev/null
# mark t1 as the clustered table (this is the first-time step psql must do)
$PSQL -d d1 -c "ALTER TABLE t1 CLUSTER ON t1_i" >/dev/null
# bare sweep is silent; -v shows the rewrite
NOTICES=$(clusterdb -h "$SOCK" -p 5652 -U probe -d d1 -v 2>&1 | grep -c "INFO:  clustering \"public.t1\"")
echo "bare-verbose-clusters=$NOTICES (want 1)"
# -t re-clusters explicitly, fully qualified
clusterdb -h "$SOCK" -p 5652 -U probe -d d1 -e -t t1 | grep -F "CLUSTER public.t1;"
echo "recluster-qualified=ok"
# a fresh table cannot be clustered by clusterdb - measured trap
$PSQL -d d1 -c "CREATE TABLE fresh (i int); CREATE INDEX fresh_i ON fresh(i)" >/dev/null
FRESH=$(clusterdb -h "$SOCK" -p 5652 -U probe -d d1 -t fresh 2>&1 | grep -c "no previously clustered index" || true)
echo "fresh-table-refused=$FRESH (want 1)"
"$BIN/pg_ctl" -D /tmp/clstr_data stop >/dev/null 2>&1 || true
```

**The `-a` sweep and its blind spots.** Proves the header line, the `-q`
suppression, the template handling, and the silent-skip of an unprivileged
user:

```bash
set -e
SOCK=/tmp/clstr_all; rm -rf "$SOCK" /tmp/clstr_all_data; mkdir -p "$SOCK"; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/clstr_all_data >/dev/null
"$BIN/pg_ctl" -D /tmp/clstr_all_data -l /tmp/clstr_all.log \
  -o "-p 5653 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
PSQL="psql -qX -h $SOCK -p 5653 -U probe -d postgres"
$PSQL -c "CREATE DATABASE d1" >/dev/null
$PSQL -c "CREATE DATABASE d2" >/dev/null
$PSQL -c "CREATE ROLE app LOGIN" >/dev/null
$PSQL -d d1 -c "CREATE TABLE s (i int); CREATE INDEX s_i ON s(i)" >/dev/null
$PSQL -d d1 -c "ALTER TABLE s CLUSTER ON s_i" >/dev/null
HEADERS=$(clusterdb -h "$SOCK" -p 5653 -U probe -a | grep -c 'clustering database')
echo "headers-connallowed=$HEADERS (want 4)"
QUIET=$(clusterdb -h "$SOCK" -p 5653 -U probe -a -q | grep -c 'clustering database' || true)
echo "quiet-headers=$QUIET (want 0)"
# template0 must never appear (no connections allowed); template1 must
clusterdb -h "$SOCK" -p 5653 -U probe -a | grep -F 'clustering database "template0"' >/dev/null && T0=1 || T0=0
echo "template0-in-list=$T0 (want 0)"
# unprivileged sweep: runs, but silently does nothing it is not allowed to
SKIPPED=$(clusterdb -h "$SOCK" -p 5653 -U app -a 2>&1 | grep -c 'error:' || true)
echo "app-sweep-errors=$SKIPPED (want 0)"
"$BIN/pg_ctl" -D /tmp/clstr_all_data stop >/dev/null 2>&1 || true
```

## Traps in one list

- `clusterdb` only **re-**clusters marked relations; a first-time cluster needs
  psql (`CLUSTER t USING i`). Error signature: `there is no previously
  clustered index for table "t"`.
- Bare mode as a user without maintain rights **succeeds while doing nothing**
  (rc 0). `-t` against a foreign table instead hard-fails: "must be owner".
- A failed `-t` in a list stops the list; tables after the failure never ran.
- Bare mixed-case `-t` names leak SQL and die; pre-quote them.
- `-a` stops at the first failed database (rc 1, not a count) and includes
  `template1`.
- `-q` only mutes the `-a` headers; `-v` routes server INFO notices to stderr
  while the `-a` headers stay on stdout.
- `--help`/`--version` in any later position are unrecognized options, rc 1.

## Related

`reindexdb` rebuilds indexes (same client package, same CLI grammar) without
rewriting heap rows; `vacuumdb` is the non-physical compaction sibling with the
same argument style.
