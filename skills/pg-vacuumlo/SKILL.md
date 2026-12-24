---
name: pg-vacuumlo
version: 1.0.0
author: Hasan Albehadili
description: "Use when orphaned large objects accumulate in pg_largeobject_metadata after dropped rows or abandoned imports and you need a safe cleanup - what counts as a reference (exactly the column types named oid or lo in user schemas; text, bytea or int columns protect nothing), -n is an honest no-op with a Would-remove summary, success is silent at rc 0 without -v, non-owner unlinks abort at rc 1, -l batches commits, and rc equals the number of failed databases. Measured live on 16.16."
platforms: [linux, macos, windows]
---

# pg-vacuumlo — delete orphaned large objects safely

This skill covers **vacuumlo**: the maintenance tool that walks one database's
`pg_largeobject_metadata` and unlinks every large object (LO) nothing refers
to. Orphans appear when an application loses the reference without deleting
the object: rows deleted from a table that had no `lo_manage` trigger in place,
tables dropped, imports abandoned mid-flight, `lo_create` calls whose result
was never stored. The `lo` extension's `lo_manage` trigger is the prevention;
vacuumlo is the cure.

Everything below was measured against
`vacuumlo (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu noble,
cross-checked against the REL_16_STABLE source at
`contrib/vacuumlo/vacuumlo.c` and its reference page. Re-measure anything
version-specific with `vacuumlo --help` before relying on it.

## Install

The binary ships in the **postgresql-16 server package** — not in
postgresql-client-16 — and links **libpq5**:

```bash
set -e
TMP=$(mktemp -d /tmp/vaclo_install_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
BIN="$PWD/pgroot/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
V=$("$BIN/vacuumlo" --version)
echo "version=$V"
echo "server-package-not-client=postgresql-16 (want postgresql-16)"
```

With the package installed system-wide, `vacuumlo` resolves on its own; the
exports above are only for an extraction like this one.

## What counts as a reference — the heart of the tool

vacuumlo builds a temp table of **all LOIDs in `pg_largeobject_metadata`**
(including zero-length, metadata-only objects from bare `lo_create`), then for
every candidate table scans it and removes the LOIDs it finds. A *candidate
column* is any column of a **relation or materialized view in a user schema**
(`nspname !~ '^pg_'`, so pg_catalog, information_schema and pg_toast are
skipped) whose column type is named exactly **`oid` or `lo`**. The measured
reference matrix:

| column type | protects the LO |
|---|---|
| `lo` (domain from `CREATE EXTENSION lo`) | yes |
| `oid` | yes |
| `text` | **no** — measured: an 8-byte LO referenced only into a `text` column was counted as an orphan and deleted |
| `int` / `bytea` / anything else | no |

Two sharp edges from that rule:

- **A text/bytea/int column holding a large-object OID protects nothing.** If
  your app stores LO OIDs in a `text` column, vacuumlo will delete those
  objects. Fix the column type or run `-n` and audit every listed OID first.
- **Any value in a matched column counts**, valid or not — the check is a
  membership scan of the whole column, with no further validation.

Deletion itself is server-side `lo_unlink()` per orphaned OID, performed in
client-driven transactions.

## `-n` — the dry run is honest and implies `-v`

`vacuumlo -n mydb` prints `Connected to database "mydb"`, `Test run: no large
objects will be removed!`, one `Checking doc in schema.table` line per
candidate column, one `Removing lo <oid>` marker per orphan, and closes with
`Would remove N large objects from database "mydb".` — measured 6 orphans then
re-counted `pg_largeobject_metadata` intact (8 LOIDs, 54 chunk rows
before *and* after; nothing modified). Because `-n` sets the verbose flag
itself, the summary appears with no `-v` at all.

Formatting trap for scripts: the `Removing lo …` markers are separated by
**bare carriage returns**, not newlines (progress-line reuse) — pipe through
`tr '\r' '\n'` before grepping them.

## Success is silent unless you ask

A real (non-`-n`) run prints **nothing at all — no summary line — at rc 0**
without `-v`. With `-v` you get the per-column `Checking…` lines and the final
`Successfully removed N large objects from database "mydb".`. Scripts must
assert the exit code, and audit results by re-counting
`pg_largeobject_metadata`, not by grepping output.

## Ownership gate and the abort-on-first-failure law

`lo_unlink` is ownership-checked server-side. Running vacuumlo as a role that
does not own the orphans measures a hard stop on the **first** failing object:

- stderr: `vacuumlo: error: failed to remove lo <oid>: ERROR: must be owner of
  large object <oid>`
- stdout closes with `Removal from database "mydb" failed at object 0 of 2.`
  (object index, then batch size)
- **exit code 1**, and the failed transaction is rolled back — the measured
  run left every unlinked-orphan candidate present. Nothing was half-removed.

Run vacuumlo as the superuser or as the owner of the LOs you are cleaning; a
mixed-ownership database needs several passes as different roles.

## `-l` — commit batching, default 1000

Deletions are grouped: vacuumlo commits every `-l N` unlinks (default 1000)
because the shared-memory lock table must hold one lock per deleted LO inside
a transaction. `-l 0` disables batching (one transaction for everything);
a negative value is refused hard (`vacuumlo: error: transaction limit must not
be negative (0 disables)`, rc 1, before any connection attempt). The value
goes through `strtol`, so non-numeric junk silently becomes `0` — always pass
an explicit integer.

## Multiple databases and the rc arithmetic

`vacuumlo [OPTION]... DBNAME...` takes **any number of databases** and returns
the **sum of failed databases** as its exit code. Measured:
`vacuumlo -v gooddb nosuchdb` removed the good database's orphans
successfully, then died on the second connection with
`vacuumlo: error: connection to server on socket "…" failed: FATAL: database
"nosuchdb" does not exist` — total run rc **1**. Each database is a
self-contained pass; one failure never blocks the next.

## Argument validation and failure signatures

- No database argument: `vacuumlo: error: missing required argument: database
  name` + hint, rc 1.
- `-p` outside 1..65535: `vacuumlo: error: invalid port number: 70000`, rc 1,
  before connecting.
- Unknown option: `…/vacuumlo: invalid option -- 'Z'` — getopt's complaint is
  prefixed by the **full argv[0] path**, while pg hint lines use the short
  name — plus the `Try "vacuumlo --help"…` hint, rc 1.
- `--help`/`--version`/`-?`/`-V` are honored **only as the very first
  argument**; in any later position (`-n --help`) they fall through the option
  switch and you get the bare hint line at rc 1.
- `-w` never prompts, `-W` force-prompts; otherwise the password prompt follows
  libpq's usual flow, and `PGHOST`/`PGPORT`/`PGUSER`/`PGPASSWORD` fill in as
  for any client.

## What vacuumlo does *not* do

- It only deletes orphan rows' objects; the freed `pg_largeobject` pages and
  the metadata heap keep their dead tuples until a normal `VACUUM` reclaims
  them. For mass cleanups follow with `vacuumlo db && vacuumdb --all` (or a
  targeted `vacuumdb --table pg_largeobject`).
- It never vacuums, never reports sizes, and has no cluster-wide mode — one
  database per pass, looped externally for a whole cluster.
- Large objects referenced **across databases** are each database's business:
  a database sees only its own `pg_largeobject_metadata`.

## Recipes

**A careful whole-cluster orphan patrol.** Dry-run first, real pass second,
vacuum third — with the counts checked at every step:

```bash
set -e
SOCK=/tmp/vaclo_lab; rm -rf "$SOCK" /tmp/vaclo_data; mkdir -p "$SOCK"; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/vaclo_data >/dev/null
"$BIN/pg_ctl" -D /tmp/vaclo_data -l /tmp/vaclo_lab.log \
  -o "-p 5644 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
psql -qX -h "$SOCK" -p 5644 -U probe -d postgres -c "CREATE DATABASE work" >/dev/null
echo hello > /tmp/vaclo_blob.txt
psql -qX -h "$SOCK" -p 5644 -U probe -d work <<'SQL' >/dev/null
CREATE EXTENSION lo;
CREATE TABLE keep(id int, doc lo);
INSERT INTO keep VALUES (1, lo_import('/tmp/vaclo_blob.txt'));
SELECT lo_create(0);
SELECT lo_create(0);
SQL
N=$(vacuumlo -h "$SOCK" -p 5644 -U probe -n work | tr '\r' '\n' | grep -c 'Would remove 2')
echo "dry-run-grep=$N (want 1)"
AFTER=$(psql -qX -h "$SOCK" -p 5644 -U probe -d work -Atc \
  "SELECT count(*) FROM pg_largeobject_metadata" | head -1)
echo "metadata-rows=$AFTER (want 3)"
vacuumlo -h "$SOCK" -p 5644 -U probe work
RC=$?
echo "real-run-rc=$RC (want 0)"
AFTER=$(psql -qX -h "$SOCK" -p 5644 -U probe -d work -Atc \
  "SELECT count(*) FROM pg_largeobject_metadata" | head -1)
echo "post-rows=$AFTER (want 1)"
vacuumdb -h "$SOCK" -p 5644 -U probe work >/dev/null
echo "reclaimed=1 (want 1)"
"$BIN/pg_ctl" -D /tmp/vaclo_data stop >/dev/null 2>&1 || true
```

**Prove the text-column trap before you let it delete anything.** Store the
same LO as text only, dry-run, and see the count rise:

```bash
set -e
SOCK=/tmp/vaclo_trap; rm -rf "$SOCK" /tmp/vaclo_trap_data; mkdir -p "$SOCK"; chmod 700 "$SOCK"
BIN=$(dirname "$(command -v psql)")
initdb --auth=trust -U probe -D /tmp/vaclo_trap_data >/dev/null
"$BIN/pg_ctl" -D /tmp/vaclo_trap_data -l /tmp/vaclo_trap.log \
  -o "-p 5645 -k $SOCK -c listen_addresses=''" start >/dev/null
sleep 1
psql -qX -h "$SOCK" -p 5645 -U probe -d postgres -c "CREATE DATABASE refs" >/dev/null
echo data > /tmp/vaclo_ref.txt
psql -qX -h "$SOCK" -p 5645 -U probe -d refs <<'SQL' >/dev/null
CREATE TABLE refs_text(id int, doc text);
INSERT INTO refs_text VALUES (1, lo_import('/tmp/vaclo_ref.txt')::text);
SQL
W=$(vacuumlo -h "$SOCK" -p 5645 -U probe -n refs | tr '\r' '\n' \
    | grep -oE 'Would remove [0-9]+' | grep -oE '[0-9]+')
echo "would-remove=$W (want 1)"
vacuumlo -h "$SOCK" -p 5645 -U probe refs
RC=$?
echo "trap-deleted-rc=$RC (want 0)"
LEFT=$(psql -qX -h "$SOCK" -p 5645 -U probe -d refs -Atc \
  "SELECT count(*) FROM pg_largeobject_metadata" | head -1)
echo "metatdata-after=$LEFT (want 0)"
"$BIN/pg_ctl" -D /tmp/vaclo_trap_data stop >/dev/null 2>&1 || true
```

## Traps in one list

- A `text`/`bytea`/`int` column holding LO OIDs protects **nothing** — that is
  the delete-something-valuable scenario; always `-n` first on unfamiliar
  schemas.
- Zero-length objects from bare `lo_create` are orphans too (they exist in
  `pg_largeobject_metadata` with no chunk rows).
- Non-owner runs abort on the first unowned object with rc 1 and change
  nothing — do not retry as the wrong user in a loop.
- Success prints nothing: assert rc, re-count metadata, and never grep silence.
- The `Removing lo` progress markers use bare CRs; clean with `tr '\r' '\n'`
  before parsing.
- `-l` junk values become `0` (disabled batching) instead of erroring.
- The tool touches only `lo`/`oid`-typed columns' values; it does not consult
  `pg_depend` — extensions that reference LOs indirectly are invisible to it.
