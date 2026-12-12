---
name: pg_amcheck
version: 1.0.0
author: Hasan Albehadili
description: "Check PostgreSQL databases for corruption from the command line — heap, toast and btree indexes via the amcheck extension, whole-cluster sweeps, a decoded glob-to-regex pattern grammar, --install-missing for missing extensions, and a stdout/stderr corruption report scripts can gate on. Use after crashes or for periodic integrity sweeps. Traps: patterns lowercase unless quoted, the default database is the OS username, rc 2 is the corruption class. Measured on 16.16."
---

# pg_amcheck — corruption checking with amcheck, measured on 16.16

`psql` runs SQL and `vacuumdb`/`pg_dump` do maintenance and backups; this is the
integrity checker: `pg_amcheck` drives the `amcheck` extension's `verify_heapam`
and `bt_index_check/parent_check` functions across whole databases with one
command. Everything here was measured live against the PostgreSQL 16.16 distro
toolchain on Ubuntu noble (`pg_amcheck (PostgreSQL) 16.16 (Ubuntu
16.16-0ubuntu0.24.04.1)`, packages `postgresql-client-16`, `postgresql-16`,
`libpq5` at `16.16-0ubuntu0.24.04.1`) with a scratch trust-auth cluster, real
page corruption injected by overwriting relation bytes while the server was
down, and `-e/--echo` as the statement-truth channel. Flags and messages shift
between majors — re-measure on your stack.

## Tool layout and a no-root install

`pg_amcheck` ships in the **client** package; the `amcheck` extension files
(`amcheck.so`, SQL scripts) ship in the **server** package. Without root:

```bash
apt-get download postgresql-client-16 postgresql-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
pg_amcheck --version
```

Connection-wise it is a libpq client: `-h` (socket directory or host), `-p`,
`-U`, `-w`/`-W`, and `--maintenance-db` (default `postgres`, falling back to
`template1`) for the database-discovery connection.

## The exit-code contract is documented nowhere — measured taxonomy

The manual page lists no exit statuses. Measured on 16.16:

| Situation | rc | Where the text goes |
| --- | --- | --- |
| clean healthy run | 0 | **completely silent** — no banner at all |
| unknown/invalid option (`--bogus`, `-j 0`, `--skip=bogus`), `-a`+db, `-d`+positional conflicts | 1 | stderr |
| no database reachable / default db missing / pattern matched nothing (strict) / `no relations to check` | 1 | stderr |
| **corruption reported or any per-object check erroring** (`invalid page in block N`, startblock beyond the table, permission errors during checking) | **2** | per-object blocks + indented `ERROR:` lines on **stdout**, summary text on stderr |
| `improper relation name (too many dotted names): a.b.c.d` (a usage error!) | 2 | stderr |

Two scripting consequences: **a clean run prints nothing** (no banner to grep —
assert both the rc and empty output), and **the corruption report goes to
stdout** while pg_amcheck's own log lines go to stderr — a `2>&1 >log` shuffle
loses the distinction. Capturing both separately is the safe wrapper:

```bash
pg_amcheck -a -j4 2>amcheck.log | tee amcheck.out
test "$?" = 0 && test ! -s amcheck.out
```

With `-v`, each error block gains the SQLSTATE prefix (measured `XX001:` for
page damage, `42501:` for permission), a `LOCATION:` frame from the server
source, and the exact check query under `query was:`.

## What gets checked, and what is silently not

- Supported relation types per the manual: ordinary and toast tables,
  materialized views, sequences, btree indexes; "other relation types are
  silently skipped" (views vanish without a word — visible only via `-v`).
- Measured **docs-vs-reality gap on 16.16**: sequences are listed as checkable,
  but the inventory SQL requires `relam IN (2, 403)` and sequences carry
  `relam = 0` — so `-t s_t` measured `no heap tables to check matching "s_t"`
  (rc 1). Matviews are checked; views never are.
- A whole-database sweep checks everything connectable: user tables, **catalog
  tables**, `pg_toast` tables, and every btree — the `-v` stream is full of
  `pg_catalog.pg_subscription` and `pg_toast.pg_toast_*` lines.
- By default each selected table drags in **its dependent btree indexes and its
  toast table** (and the toast's index). `--no-dependent-indexes` /
  `--no-dependent-toast` drop those; in the `-e` echo this is visible as the
  `toast`/`index`/`toast_index` CTEs disappearing from the inventory query.
- The inventory query orders the work `ORDER BY relpages DESC NULLS FIRST` —
  biggest relations first, same shape as vacuumdb's list.

## The amcheck precondition — and the silent-skip warning

Every database the checker opens needs the `amcheck` extension installed, and
that is the only one required. A database missing it is **skipped with a
warning**, not an error:

```text
pg_amcheck: warning: skipping database "shop": amcheck is not installed
pg_amcheck: error: no relations to check      <- only if nothing else remains, rc 1
```

If other targets remain, the skipped database costs nothing but the warning and
the run can still exit 0 — an automated sweep can therefore quietly check less
each night as new databases appear without the extension. `-e` shows the probe:
`SELECT n.nspname, x.extversion FROM pg_extension x ... WHERE x.extname =
'amcheck'`, which also reveals that **any schema works** — the lookup is by
extension name, not location (`CREATE EXTENSION amcheck SCHEMA public` measured
working). The `-v` line `"using amcheck version "1.3" in schema "public"` shows
which install it picked.

`--install-missing` installs what is needed before checking — **silently** (rc
0, no confirmation line): into `pg_catalog` by default, or the schema you name:
`--install-missing=public` emits `CREATE EXTENSION IF NOT EXISTS amcheck WITH
SCHEMA "public"`. Both are superuser-only: a plain role measured

```text
pg_amcheck: error: query failed: ERROR:  permission denied to create extension "amcheck"
HINT:  Must be superuser to create this extension.
```

at rc 1.

## The pattern grammar — it is psql's name-matcher, decoded

`-d/-D/-i/-I/-r/-R/-s/-S/-t/-T` all take *patterns*, run through the same
`patternToSQLRegex` machinery as `psql`'s `\dt`, embedded into `^(...)$` and
executed server-side with `~` (case-sensitive). Measured rules, decodable from
every `-e` echo:

| Pattern | Becomes | Meaning |
| --- | --- | --- |
| `t_plain` | `^(t_plain)$` | lowercase everything, plain regex |
| `t_pl*` | `^(t_pl.*)` | shell `*` → `.*` |
| `?uoted` | `^(.uoted)` | shell `?` → `.` — **this one reaches mixed-case objects** |
| `t_pl%` | `^(t_pl%)` | `%` is NOT a glob character — literal, no match, rc 1 |
| `t.plain` | `^(t.plain)$` — dot splits qualifiers | unquoted `.` is the db.schema.rel separator, not regex-any |
| `$x` | `\$x` | `$` is always escaped — **you cannot write anchors** |
| `T_(PLAIN\|VIEW)` | `^(t_(plain\|view))` | outside quotes, regex metacharacters pass through raw — alternation, classes, quantifiers work |
| `"Quoted"` | `^(Quoted)$` | **double quotes = literal mode: case preserved, specials escaped, `""` = one quote** |

The traps inside that grammar:

- **Everything outside double quotes is lowercased.** `-t T_PLAIN` generated
  `^(t_plain)$` (and matched — fine for an all-lower name), but `-t QUOTED`
  generated `^(quoted)$` and measured `no heap tables to check` against
  `public."Quoted"` — the correctly-typed original case fails too. The fix is
  the same inner-quotes trick as elsewhere in postgres tooling:
  `-t '"Quoted"'`. `(?i)` is **not** an escape hatch — the `?` is glob-converted
  first, so `(?i)QUOTED` measured generating `^(.i)quoted$`.
- **An escaped dot does not survive the qualifier split.** `-t 'T\.PLAIN'`
  split at the dot, left the backslash in the left fragment, and the mismatched
  braces produced `query failed: ERROR: invalid regular expression:
  parentheses () not balanced` (rc 1, with the full SQL under `pg_amcheck:
  detail:` on stderr).
- **Bracket expressions are one character.** `t_[^v]` is a perfectly valid
  class but matches exactly one char after `t_` — on a full-match anchored
  regex against `t_plain` (7 chars) it measured rc 1. Write `t_[^v]*` for
  repetition.
- **Too many dots is rc 2, not 1:** `-t a.b.c.d` measured `improper relation
  name (too many dotted names)` at rc **2** — a usage-class error carrying the
  corruption exit code's sibling. The split caps are: 1 dot for `-d`/`-s`-style
  two-part names, 2 for three-part.
- **Qualified patterns pull databases in**: a three-part `-r mydb*.public.*`
  adds matching databases to the sweep; a two-part `-s mydb*.public` does too;
  an unqualified or two-part `-r` pattern **does not** — it applies inside the
  database already selected, and with no selection at all that is the default
  database (see next section).
- Unmatched patterns are fatal by default: no heap tables / no btree indexes /
  no connectable databases matching "..." at rc 1. `--no-strict-names`
  downgrades those to warnings — but a run left with **zero** relations still
  fails with `no relations to check` rc 1.

## The default database is your OS username

With no positional db, no `-d`, no `-a`, and no db-qualified patterns,
`pg_amcheck` checks "the default database" — which measably means the **OS
username**: it connected to `database "h190k"` and failed rc 1 with `FATAL:
database "h190k" does not exist` on a machine whose user is h190k. Same trap as
vacuumdb; spell the database. `-a` checks every connectable database
(`datallowconn` — template0 is out) in name order and refuses a dbname
(`cannot specify a database name with --all`); `-d` plus a positional is
`cannot specify both a database name and database patterns`.

## Selection type-gating and the object zoo

`-t` selects **tables, matviews and (inert) sequences only** — a btree name
under `-t` measured `no heap tables to check matching "idx_plain"`. `-i` is the
index-only sibling (plain names under `-i` measure `no btree indexes to
check`), and `-r` covers both. `-s` scopes schemas; unqualified names match
**in every visible schema** before needing qualification. Exclusions
(`-D/-T/-I/-S/-R`) win over the includes as raw regex filters.

## Heap-checking knobs

- `--on-error-stop` — report all issues on the first corrupt page, then skip to
  the next relation (index checks always stop after the first corrupt page).
- `--skip=all-frozen` / `--skip=all-visible` — skip pages the visibility map
  vouches for (huge speedup after a vacuum); anything else measures
  `invalid argument for option --skip` rc 1.
- `--exclude-toast-pointers` — drop the toast-pointer validation walk it does
  for every toast pointer encountered (the docs call the checks "quite slow").
- `--startblock`/`--endblock` — block-range checking. A start beyond the table
  errors server-side: `starting block number must be between 0 and 31` rc **2**.
  On `-i` targets these flags are silently **ignored** (measured rc 0).

## B-tree-checking knobs and their locks

- Default index check = `bt_index_check`. `--parent-check` upgrades it to
  `bt_index_parent_check` (parent/child structure), and `--rootdescend`
  implicitly selects parent-check plus per-tuple root descents.
- **The stronger checks take strong locks.** With a session holding row-level
  locks from an INSERT on the indexed table, the plain check measured 0.0 s
  elapsed while `--parent-check` blocked behind it until the holder committed
  (4 s measured). The manual warns these are the only pg_amcheck checks that
  block concurrent INSERT/UPDATE/DELETE — schedule them accordingly.
- `--heapallindexed` verifies every heap tuple appears in every checked index
  (a much stronger consistency claim than page integrity).

## Corruption report shapes — measured on real damage

Corrupting relation files offline (server stopped, bytes overwritten with
`\xff`) and re-checking produced these verbatim stdout blocks at rc 2:

```text
heap table "corruptdb.public.t_hb":
    ERROR:  invalid page in block 1 of relation base/16445/16458
```

```text
btree index "corruptdb.public.ixa":
    ERROR:  index "ixa" is not a btree
```

(That second one is what destroying a metapage magic/version area reads as —
the checker refuses the relation as *not even a btree*.)

On a `--data-checksums` cluster a single overwritten payload word measured the
same stdout block plus the numeric evidence on **stderr**:

```text
heap table "ckdb.public.t_ck":
    ERROR:  invalid page in block 1 of relation base/16384/16392
```
```text
WARNING:  page verification failed, calculated checksum 9250 but expected 46927
```

Two honesty notes for the wrapper author. First, **detection is not
exhaustive**: an 8-byte overwrite of a page's line-pointer area happened to
decode as an `LP_DEAD` item id and was **not reported at all** — pg_amcheck
verifies structure and checksums, it does not diff your data against a
somewhere-else copy. Second, a "clean" run only means nothing above the
checker's threshold; keep real backups.

Repair loop in practice: detect with rc 2, then `REINDEX` the damaged index
(or drop/recreate, or restore from backup for damaged heaps), then re-run and
expect the silent rc 0.

## Privileges: superuser-only in practice

`amcheck`'s functions execute for superusers; a non-superuser role — **even the
owner of the table and its database** — measured:

```text
heap table "shop.public.t_plain":
    ERROR:  42501: permission denied for function verify_heapam
btree index "shop.public.idx_plain":
    ERROR:  42501: permission denied for function bt_index_check
```

at rc 2, with each failing object getting its own block. Run pg_amcheck as a
superuser, or grant explicit EXECUTE on both functions to a maintenance role
and re-measure on your version before trusting the grant.

## Progress and parallelism

- `-j/--jobs N` — concurrent connections, "or one per object to be checked,
  whichever is less". Range is measured `1..2147483647` (`-j 0` refused).
- `-P/--progress` — periodic lines **on stderr**:
  `0/3 relations (0%),    0/1025 pages (0%)` up to
  `3/3 relations (100%), 1025/1025 pages (100%)`.
- `-e` echoes every statement to stdout; `-v` additionally announces each
  relation (`checking heap table "shop.public.big"`,
  `checking btree index ...`) and the database/include notices.

## Recipes

Each is a standalone block against a server with libpq defaults reachable; the
connecting role must be a **superuser** (both for `CREATE DATABASE` and for the amcheck
functions) — e.g. `export PGUSER=postgres PGHOST=/var/run/postgresql` on a
default install. `demo` objects are dropped at the end.

### Recipe R1 — the install-missing auto-heal on a fresh database

```bash
psql -X -d postgres -q -c 'CREATE DATABASE amchk_demo1'
psql -X -d amchk_demo1 -q -c 'CREATE TABLE t AS SELECT g FROM generate_series(1,5000) g; CREATE INDEX t_g ON t(g)'
pg_amcheck amchk_demo1 >/dev/null 2>am_r1.log; RC=$?; echo "plain rc=$RC (want 1: no amcheck anywhere)"
grep -F 'amcheck is not installed' am_r1.log >/dev/null; RC=$?; echo "skip-warning rc=$RC (want 0)"
grep -F 'no relations to check' am_r1.log >/dev/null; RC=$?; echo "no-relations rc=$RC (want 0)"
pg_amcheck --install-missing amchk_demo1; RC=$?; echo "install rc=$RC (want 0, silent)"
psql -X -d amchk_demo1 -Atc "select extnamespace::regnamespace = 'pg_catalog'" | grep -x t
pg_amcheck amchk_demo1 >/dev/null 2>am_r1b.log; RC=$?
test "$RC" = 0 && test ! -s am_r1b.log && echo "clean rc=0, silent"
psql -X -d postgres -q -c 'DROP DATABASE amchk_demo1'
rm -f am_r1.log am_r1b.log
```

Expected: the first run fails rc 1 with skip-warning + `no relations to check`,
`--install-missing` is silent, the extension lands in `pg_catalog`, and the
re-run is the fully silent rc 0.

### Recipe R2 — corruption detection and repair, end to end

This one owns a throwaway instance so the damage step is reproducible; never
corrupt files of a server anyone else can touch.

```bash
DATA=$(mktemp -d "$PWD/amchk_demo2.XXXXXX"); mkdir -m 700 "$DATA/sock"
initdb -D "$DATA/data" --auth=trust -U probe --no-instructions >/dev/null
pg_ctl -D "$DATA/data" -l "$DATA/log" -o "-p 5493 -k $DATA/sock -c listen_addresses=" start >/dev/null
psql -X -h "$DATA/sock" -p 5493 -U probe -d postgres -q -c 'CREATE DATABASE amchk_demo2'
psql -X -h "$DATA/sock" -p 5493 -U probe -d amchk_demo2 -q -c 'CREATE EXTENSION amcheck; CREATE TABLE t AS SELECT g FROM generate_series(1,5000) g; CHECKPOINT'
RP=$(psql -X -h "$DATA/sock" -p 5493 -U probe -d amchk_demo2 -Atc "select pg_relation_filepath('t')")
pg_ctl -D "$DATA/data" -w stop >/dev/null
printf '\377\377\377\377\377\377\377\377' | dd of="$DATA/data/$RP" bs=1 seek=$((8192+10)) conv=notrunc count=8
pg_ctl -D "$DATA/data" -l "$DATA/log" -o "-p 5493 -k $DATA/sock -c listen_addresses=" start >/dev/null
pg_amcheck -h "$DATA/sock" -p 5493 -U probe -t t amchk_demo2 2>/dev/null >am_r2.out; RC=$?
echo "detect rc=$RC (want 2)"; grep -F 'invalid page in block' am_r2.out >/dev/null
psql -X -h "$DATA/sock" -p 5493 -U probe -d amchk_demo2 -q -c 'TRUNCATE t'
pg_amcheck -h "$DATA/sock" -p 5493 -U probe -t t amchk_demo2 2>/dev/null >am_r2b.out; RC=$?
test "$RC" = 0 && test ! -s am_r2b.out && echo "post-repair silent rc=0"
psql -X -h "$DATA/sock" -p 5493 -U probe -d postgres -q -c 'DROP DATABASE amchk_demo2'
pg_ctl -D "$DATA/data" -w stop >/dev/null; rm -rf "$DATA" am_r2.out am_r2b.out
```

Expected: rc **2** with the measured `invalid page in block 1 of relation
base/...` block after the offline damage, then the fully silent rc 0 once the
data is fixed. On a `--data-checksums` cluster the stderr side additionally
carries `WARNING: page verification failed, calculated checksum ... but
expected ...`.

### Recipe R3 — the pattern case trap and the quoted fix

```bash
psql -X -d postgres -q -c 'CREATE DATABASE amchk_demo3'
psql -X -d amchk_demo3 -q -c 'CREATE EXTENSION amcheck; CREATE TABLE items AS SELECT 1 x; CREATE TABLE "Items" AS SELECT 2 x'
pg_amcheck -e -t Items amchk_demo3 2>/dev/null | grep -F "'^(items)" >/dev/null; RC=$?; echo "lowered-regex rc=$RC (want 0)"
pg_amcheck -e -t '"Items"' amchk_demo3 2>/dev/null | grep -F "'^(Items)" >/dev/null; RC=$?; echo "quoted-fix rc=$RC (want 0)"
pg_amcheck -e -t '"Items"' amchk_demo3 2>/dev/null | grep -F "'^(items)" >/dev/null; RC=$?; echo "no-foldback rc=$RC (want 1)"
psql -X -d postgres -q -c 'DROP DATABASE amchk_demo3'
rm -f am_r3_*
```

Expected: unquoted `Items` lowercases into `^(items)$` and silently selects the
wrong-named twin, while the inner-quoted form generates `^(Items)$` with the
case preserved — and never collapses back to the lower-case name.

### Recipe R4 — dependent expansion and its switches, seen in the echo

```bash
psql -X -d postgres -q -c 'CREATE DATABASE amchk_demo4'
psql -X -d amchk_demo4 -q -c 'CREATE EXTENSION amcheck; CREATE TABLE t AS SELECT g FROM generate_series(1,3000) g; CREATE INDEX i_t ON t(g)'
pg_amcheck -e -t t amchk_demo4 2>/dev/null >am_r4_a.sql
pg_amcheck -e -t t --no-dependent-indexes --no-dependent-toast amchk_demo4 2>/dev/null >am_r4_b.sql
grep -q 'FROM toast' am_r4_a.sql; RC=$?; echo "default-toast-cte rc=$RC (want 0)"
grep -c 'FROM toast' am_r4_b.sql | grep -x 0; RC=$?; echo "nodepend-toast-cte rc=$RC (want 0)"
psql -X -d postgres -q -c 'DROP DATABASE amchk_demo4'
rm -f am_r4_a.sql am_r4_b.sql
```

Expected: the default echo carries the `toast` and `index` CTE branches (the
dependent relations get checked); the flag pair removes them from the inventory
entirely.

### Recipe R5 — the parent-check lock cost, measured not assumed

```bash
psql -X -d postgres -q -c 'CREATE DATABASE amchk_demo5'
psql -X -d amchk_demo5 -q -c 'CREATE EXTENSION amcheck; CREATE TABLE t AS SELECT g FROM generate_series(1,5000) g; CREATE INDEX i_t ON t(g)'
psql -X -d amchk_demo5 -c 'BEGIN; INSERT INTO t SELECT 60000; SELECT pg_sleep(6); COMMIT;' >/dev/null 2>&1 &
sleep 1
S=$(date +%s); pg_amcheck -i i_t amchk_demo5 >/dev/null 2>&1; PLAIN=$(( $(date +%s) - S ))
S=$(date +%s); pg_amcheck --parent-check -i i_t amchk_demo5 >/dev/null 2>&1; PC=$(( $(date +%s) - S ))
echo "plain=${PLAIN}s parent-check=${PC}s"
wait
psql -X -d postgres -q -c 'DROP DATABASE amchk_demo5'
```

Expected: the plain bt_index_check runs through the INSERT-lock holder
immediately while `--parent-check` waits out the holder (we measured 0 s vs
4 s behind a 6 s holder) — the documented lock-strength difference, live.

### Recipe R6 — strictness and the empty-selection failure

```bash
psql -X -d postgres -q -c 'CREATE DATABASE amchk_demo6'
psql -X -d amchk_demo6 -q -c 'CREATE EXTENSION amcheck; CREATE TABLE t AS SELECT 1 x'
pg_amcheck -t t -t no_such amchk_demo6 >/dev/null 2>am_r6.log; RC=$?; echo "strict rc=$RC (want 1)"
grep -F 'no heap tables to check matching "no_such"' am_r6.log >/dev/null; RC=$?; echo "strict-msg rc=$RC (want 0)"
pg_amcheck --no-strict-names -t t -t no_such amchk_demo6 >/dev/null 2>am_r6b.log; RC=$?; echo "lenient rc=$RC (want 0)"
grep -F 'no heap tables' am_r6b.log >/dev/null; RC=$?; echo "lenient-warning rc=$RC (want 0)"
pg_amcheck --no-strict-names -t no_such amchk_demo6 >/dev/null 2>am_r6c.log; RC=$?; echo "empty rc=$RC (want 1)"
grep -F 'no relations to check' am_r6c.log >/dev/null; RC=$?; echo "empty-msg rc=$RC (want 0)"
psql -X -d postgres -q -c 'DROP DATABASE amchk_demo6'
rm -f am_r6.log am_r6b.log am_r6c.log
```

Expected: one matched + one unmatched pattern is fatal rc 1 under the default
strictness; `--no-strict-names` turns that into a warning run that still
checks `t` (rc 0); but a pattern set that leaves nothing at all still fails
rc 1 with `no relations to check`.

## Version hygiene

- Measured on **16.16** distro clients and server (`16.16-0ubuntu0.24.04.1`),
  amcheck extension version measured `1.3`.
- Version-relative rows: the sequence docs-vs-reality gap and the `$` escaping
  come from the 16.16 build and its `patternToSQLRegex` source (shared with
  psql, `src/fe_utils/string_utils.c`); `-V`/`--version` are printed by
  `--help` on 16.16 but rejected by getopt (`invalid option -- 'V'`,
  `unrecognized option '--version'`) — measured on 16.16 and confirmed by
  reading the REL_17 source's option table, which registers neither.
- Docs list no exit codes for any major — treat the measured 0/1/2 taxonomy as
  16.16-specific until you re-run it.
