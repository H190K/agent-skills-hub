---
name: pg-oid2name
version: 1.0.0
author: Hasan Albehadili
description: "Use when you need to map a filenode or table OID seen on disk or in a log back to its name, inventory a database's physical file layout, or inspect tablespaces - the four output modes, -f/-o resolve TABLES (never large-object oids), search mode ORs repeated qualifiers, matches LIKE wildcards and scans toast/indexes/sequences unfiltered, -f is per-database, -S drops every system filter, -q strips all furniture, and --help/--version only work as the very first argument. Measured live on 16.16."
platforms: [linux, macos, windows]
---

# pg-oid2name — resolve PostgreSQL file numbers back to names

This skill covers **oid2name**: the little helper that answers "which table is
file `16401` inside the data directory?", "what is this table's filenode?",
"list everything that lives on disk in a database". Upstream's own doc note
warns the name is misleading: in practice you use it to resolve **filenode
numbers** (the filenames you actually see under `base/<dboid>/`), and you must
not confuse those with **table OIDs**. When a table outgrew its toast table,
when `pg_relation_filepath()` printed a path you now want de-aliased, or when a
corruption report names a relfilenode, `oid2name` is the resolver.

Everything below was measured against
`oid2name (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu noble,
cross-checked against the REL_16_STABLE source at
`contrib/oid2name/oid2name.c` and its reference page. Re-measure anything
version-specific with `oid2name --help` before relying on it.

## Install

The binary ships in the **postgresql-16 server package** — not in
postgresql-client-16 — and links **libpq5**:

```bash
set -e
TMP=$(mktemp -d /tmp/oid2n_install_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
BIN="$PWD/pgroot/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
V=$("$BIN/oid2name" --version)
echo "version=$V"
echo "server-package-not-client=postgresql-16 (want postgresql-16)"
```

With the package installed system-wide, `oid2name` resolves on its own; the
exports above are only for an extraction like this one.

## The four modes, and the order they fire

Mode selection is exclusive first-match, in this order (from `main()`):

1. `-s` — **tablespaces only**: header `All tablespaces:`, columns `Oid` /
   `Tablespace Name` from `pg_tablespace`. Nothing else runs.
2. Any of `-o` / `-f` / `-t` given — **search mode** for named objects (below).
3. `-d DBNAME` given — **listing mode**: header `From database "DBNAME":`,
   columns `Filenode` / `Table Name`, one row per user table.
4. Neither — **cluster-inventory mode**: connects to database `postgres`
   (hardcoded default when `-d` is absent), header `All databases:`, columns
   `Oid` / `Database Name` / `Tablespace` (the database's own tablespace),
   ordered by name. This includes `template0`/`template1`.

All rows are right-padded to column width, and every non-quiet mode draws a
`-`-rule exactly as wide as the header. That rule line is the visual anchor
recipes below parse for.

## Search mode: `-f` / `-o` / `-t`

This is the killer use. The qualifiers **OR together** (each flag may repeat;
`-f 16392 -o 16395` returns both rows), and the query scans `pg_class` with
`relkind IN ('r','m','i','S','t')` — relations, materialized views, **indexes,
sequences and toast tables — with no schema filter at all**:

- `-f FILENODE` matches `pg_relation_filenode(c.oid) IN (...)` — this is the
  inverse of `pg_relation_filepath()`. Measured: a toast table stored at
  `base/16384/16401` resolves via `oid2name -d lodb -f 16401` to
  `pg_toast_16398`.
- `-o OID` matches the **table's** OID. Measured trap: passing a *large
  object's* OID returns an empty result at rc 0 — `-o` never resolves LO ids,
  only table OIDs. In a large-object context this confusion is the single
  easiest mistake.
- `-t TABLE` matches `relname ~~ ANY (...)` — a **LIKE pattern**, so wildcards
  work: `-t 'ref_%'` measured returning 3 tables plus the index `reflow_idx`
  (search mode sees indexes; it is not a user-tables-only view).
- An exact filenode that does not exist prints the header and **no rows, rc 0**
  — search fails open. Only invalid *syntax* fails hard.
- A bad value (`-f abc`) dies at the SQL layer:
  `oid2name: error: query failed: ERROR: invalid input syntax for type oid: "abc"`
  followed by `oid2name: detail: Query was: SELECT …` — the **full generated
  SQL leaks on stderr**, rc 1. That leak is itself a source-reading shortcut.

`-x` adds columns `Oid`, `Schema`, `Tablespace` in both listing and search
mode; `-q` drops the banner line (but keeps the rows). Note that `-q` does
**not** strip the per-column padding: each value is still printed right-aligned
to its column width, so parse `-q` rows with awk, not by whitespace-splitting
into fixed positions.

## Listing mode and its filters

`oid2name -d mydb` lists user tables only, because the query filters
`n.nspname NOT IN ('pg_catalog','information_schema') AND n.nspname !~ '^pg_toast'`.
Measured exactly: `ref_lo`, `ref_oid`, `ref_txt` — no sequences, no indexes.

- `-S` "**system objects too**" does two things at once: it *removes the schema
  filter entirely* (pg_catalog and information_schema rows appear) *and* adds
  relkind `t`, so **toast tables appear too** — they are hidden otherwise even
  though their files sit right next to the others under `base/`.
- `-i` adds relkinds `i` and `S`: indexes and sequences. Measured: an index
  `reflow_idx` on `ref_lo` and sequence `seq1` appear only with `-i`.
- With `-S`, `-i` becomes redundant for toast (already included) but still
  matters for indexes inside pg_catalog listings.

## `-f` is per-database

Filenodes are `base/<dboid>/<filenode>` values: the number is only meaningful
*inside* its database. Measured: `-f 16392 -d lodb` returns `ref_lo`; the same
`-f 16392` against `-d lodb2` (a different database) prints an empty table at
rc 0. If you know only the path (`base/16384/16392`), derive the database from
the `16384` = SELECT oid FROM pg_database (or the `All databases:` inventory
mode above), then search inside that database.

## `-s` — tablespaces

`oid2name -s` ignores `-t/-f/-o/-d` completely (mode 1 in the ladder) and
prints the two stock tablespaces measured: `1663 pg_default`, `1664
pg_global`. A custom tablespace shows here with its OID; cross-checking a row
of listing mode with `-x` then naming which objects sit in which tablespace is
its everyday use.

## Connection and auth

`-d`, `-h`, `-p`, `-U` follow the standard client pattern — `-h` accepts a
socket directory as well as a hostname, and libpq environment variables
(`PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, …) fill in silently. Two
differences from the rest of the client family worth knowing:

- There is **no `-w`/`-W`**: when the server asks for a password, oid2name
  prompts interactively (`Password:` with terminal echo off) and retries —
  script it only on trust/.pgpass-backed connections.
- `-H` still exists as a deprecated exact alias of `-h` (same option letter in
  the switch; help lists it under Connection options).

## Exit codes and failure signatures

Everything in this class exits **0 on success, 1 on every failure**:

- Unknown short option: `…/oid2name: invalid option -- 'Z'` — note the **full
  argv[0] path** prefixes getopt's own complaint, while pg's hint lines use the
  short name — plus `oid2name: hint: Try "oid2name --help" for more
  information.`, rc 1.
- `--help`, `--version`, `-?`, `-V` are honored **only as the very first
  argument** (checked before option parsing). In any later position — even
  `-d mydb --help` — they fall through getopt's switch, which has no case for
  them, and you get the bare `hint:` line at rc 1.
- Extra positional argument: `oid2name: error: too many command-line arguments
  (first is "extra")`, rc 1 (oid2name takes no positional arguments at all).
- Dead server / bad port / missing database: one
  `oid2name: error: connection to server on socket "…"` line (libpq text,
  including the familiar `Is the server running locally…` tail), rc 1.

## Recipes

**Resolve a filenode back to a name — the everyday use.** Boots its own
scratch cluster with trust auth, then proves `-f` is the inverse of
`pg_relation_filepath()`:

```bash
set -e
SOCK=/tmp/oid2n_lab; rm -rf "$SOCK" /tmp/oid2n_data; mkdir -p "$SOCK"; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/oid2n_data >/dev/null
"$BIN/pg_ctl" -D /tmp/oid2n_data -l /tmp/oid2n_lab.log \
  -o "-p 5642 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
psql -qX -h "$SOCK" -p 5642 -U probe -d postgres -c "CREATE DATABASE d1" >/dev/null
psql -qX -h "$SOCK" -p 5642 -U probe -d d1 -c "CREATE TABLE t1(x int)" >/dev/null
psql -qX -h "$SOCK" -p 5642 -U probe -d d1 -c "INSERT INTO t1 VALUES (1)" >/dev/null
FP=$(psql -qX -h "$SOCK" -p 5642 -U probe -d d1 -Atc "SELECT pg_relation_filepath('t1')")
FN=$(echo "$FP" | awk -F/ 'NF >= 3 {print $NF}')
DB=$(echo "$FP" | awk -F/ 'NF >= 3 {print $(NF-1)}')
echo "dboid=$DB filenode=$FN"
ANS=$(oid2name -h "$SOCK" -p 5642 -U probe -d d1 -q -f "$FN" | awk '{print $1, $2}')
echo "resolve=$ANS (want $FN t1)"
BAD=$(oid2name -h "$SOCK" -p 5642 -U probe -d postgres -f "$FN" | grep -c '[0-9]' || true)
echo "cross-db-rows=$BAD (want 0)"
"$BIN/pg_ctl" -D /tmp/oid2n_data stop >/dev/null 2>&1 || true
```

**Inventory a whole cluster and its tablespaces.**

```bash
set -e
SOCK=/tmp/oid2n_inv; rm -rf "$SOCK" /tmp/oid2n_inv_data; mkdir -p "$SOCK"; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/oid2n_inv_data >/dev/null
"$BIN/pg_ctl" -D /tmp/oid2n_inv_data -l /tmp/oid2n_inv.log \
  -o "-p 5643 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
oid2name -h "$SOCK" -p 5643 -U probe | grep -c '^ *1 *template1' >/dev/null && Y=1 || Y=0
echo "inventory-template1-row=$Y (want 1)"
DUMMIES=$(oid2name -h "$SOCK" -p 5643 -U probe -s | grep -cE 'pg_default|pg_global')
echo "tablespaces=$DUMMIES (want 2)"
"$BIN/pg_ctl" -D /tmp/oid2n_inv_data stop >/dev/null 2>&1 || true
```

## Traps in one list

- `-o` takes **table** OIDs; large-object ids are not its input. Empty output
  rc 0 is the failure signature.
- `-t` is a LIKE match — quote it, and remember it also matches indexes
  (search mode has no system filter).
- `-S` turns the listing into a *everything-in-pg_class-but-acls* dump; count
  rows before pasting.
- `-f` results are empty across databases — per-database scope.
- `--help` after any option just costs you the hint line at rc 1.
- Search mode fails open (empty rc 0 for nonexistent numbers); scripts must
  parse the found row, not just the exit code.
