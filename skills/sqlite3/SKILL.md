---
name: sqlite3
description: "Operate SQLite databases from the sqlite3 CLI: the exit-code law (SQL failures exit with the raw SQLite result code - 8 readonly, 26 not-a-database - while dot-command failures exit 1; without -bail a bad statement never aborts the script), the .import matrix (bare .import splits on the display separator, --csv auto-creates all-TEXT schemas, headers become data rows in existing tables, width mismatches are rc-0 notes), the output-mode contract, and backup/.dump/sqlar-archive semantics. Measured live on 3.45.1."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# sqlite3 — the embedded SQL CLI's real contract

`sqlite3` is the zero-install SQL workbench that ships with nearly every Unix image, and
it is the fastest way to inspect, convert, and repair data an agent already has on disk.
The CLI, however, has several laws that bite exactly the workflows agents write every day:
exit codes that are SQLite result codes rather than 0/1, an importer that silently shapes
your table around the display mode, and a lazy database open that can make a corrupt file
look healthy. Every claim below was measured live on Ubuntu noble's `sqlite3 3.45.1`
(`3.45.1-1ubuntu2.12`). Upstream SQLite is public domain; the skill text is original.

## Install and invocation basics

- Debian/Ubuntu: `apt install sqlite3` (the CLI depends on `libsqlite3-0`). Verify with
  `sqlite3 --version` — prints version, date, and source-id on **stdout, exit 0**.
- `sqlite3 --help` works too — but the usage text goes to **stderr and the exit code is 1**
  (measure both, unlike most tools). `-help` is identical.
- Usage shape is `sqlite3 [OPTIONS] FILENAME [SQL]`. Omit the filename and you get a
  transient `:memory:` database. A missing database file is **created silently** on open.
- One SQL argument only: `sqlite3 db.sql 'SELECT 1;'`. For a script, pipe SQL on stdin.
- **Two filenames are not supported.** `sqlite3 a.db b.db` parses `b.db` as SQL text and
  fails with `Error: in prepare, near "m2": syntax error` pointing at the filename.
  To touch several databases, `ATTACH 'b.db' AS b;` instead, and check them with
  `.databases` (rows shaped `name: path r/w`).
- Unknown options fail closed: `sqlite3 -frobnicate db 'SELECT 1;'` prints
  `sqlite3: Error: unknown option: -frobnicate` / `Use -help for a list of options.` on
  stderr, exit 1 — and never prints the accepted list itself.
- `-readonly` refuses to open-or-create a missing file (`unable to open database "x.db"`),
  so a readonly query against a nonexistent filename errors instead of creating it.

## Exit codes — read them before parsing output

This is the section that keeps scripts honest. Three different paths, three different
codes:

- **SQL-path failures exit with the raw SQLite result code.** A syntax or missing-column
  error prepares with `SQLITE_ERROR` = 1 (`Parse error near line N: ...` plus a caret
  column on stderr). A write blocked by `-readonly` exits **8**
  (`Error: stepping, attempt to write a readonly database (8)`). Reading a file that is
  not a SQLite database at all exits **26**
  (`Error: in prepare, file is not a database (26)`).
- **Dot-command failures exit 1** regardless of cause: unknown command
  (`.frobnicate` prints `Error: unknown command or invalid arguments:  "frobnicate".
  Enter ".help" for help`), `.read` of a missing file, argless `.headers` /
  `.separator` printing their `Usage:` lines. Same file that exits 26 for
  `PRAGMA integrity_check` exits only 1 for `.schema`.
- **Without `-bail`, nothing aborts the script.** Every bad statement is noted on stderr
  and execution continues; successful statements keep printing to stdout; the final exit
  code becomes 1 if *anything* failed. `sqlite3 db 'SELECT 1; SELECT badbad;'` still
  prints `2` and exits 1. A script that greps output for "data present" while ignoring
  `$?` is lying to itself — check both.
- **`-bail` (or `.bail on`) stops at the first error** — SQL errors, and with the flag
  also failures inside `-cmd` startup commands. An error inside a plain `-cmd` is printed
  but *not counted* on this build: the main SQL still runs and the exit code stays 0
  unless `-bail` is in effect.
- **Warnings that are not errors, all exit 0**: `.import` width notes (below), `.dump` of
  a table name that matches nothing (silent two-line framing), `.clone` into a path that
  already exists (stderr `File "cl.db" already exists.`, target untouched). Each one
  pretends success — verify content, or `$?` will happily agree with a no-op.
- **`.exit N` sets the exit code; `.quit N` does not** on this build. Pipe `printf
  '.exit 5\n' | sqlite3 :memory:; echo $?` and you get 5; the same with `.quit 4` gives 0.
- **The lazy-open trap**: opening a garbage file succeeds — SQLite reads nothing until a
  statement needs the schema or a page. `printf 'garbage' > junk.db &&
  sqlite3 junk.db 'SELECT 1;'` prints `1` and exits **0**. Touch any table-ish thing
  (`SELECT * FROM sqlite_master;`, `PRAGMA integrity_check;`, `CREATE TABLE ...`) and it
  fails with 26. Never trust a "healthy exit" on an unknown file — gate on
  `PRAGMA integrity_check` first, and see the `sqlite-recovery` skill when that check
  fails on a file you must recover.

## Output modes — the shapes scripts actually parse

Default is `list` mode, columns joined by `|`, headers off, NULL rendered as the empty
string, floats printed plainly (`2.5`). Set modes three ways: `.mode json` as a dot
command, a `-json`-style CLI flag, or `.show`/argless `.mode` to see
`current output mode: list`.

| mode | flag | shape notes |
| --- | --- | --- |
| `list` (default) | `-list` | `a\|b` rows; `.separator` sets the joiner; NULL → empty |
| `csv` | `-csv` | RFC-4180 quoting (embedded commas/quotes doubled, quoted newlines kept); NULL → empty field, indistinguishable from `''` |
| `json` | `-json` | one object per row; **all rows present past 2^53 exactly** (9007199254740993 survives); true `null`; empty result = `[]` |
| `box` / `qbox` | `-box` | Unicode table; with `.headers off` only value rows render |
| `quote` | `-quote` | SQL literals: `NULL,1,'a,b'` |
| `line` | `-line` | one ` key = value` pair per line, blank line between rows |
| `insert` | `-insert` | `INSERT INTO "table" VALUES(...);` — a table argument re-targets it (`.mode insert t`), NULL spelled literally |
| `ascii` | `-ascii` | unit separator `\x1F` between columns, record separator `\x1E` between rows, including after the last row |
| `tcl` | `-tcl` | quoted `"a" "b"` list, embedded quotes/newlines backslash-escaped |
| `column`, `table`, `markdown`, `tabs`, `html` | matching flags | aligned ASCII table, `| a | b |` header-plus-dashes rows (markdown), tab join, HTML rows |

The full accepted set on this build is: `ascii box column csv html insert json line list
markdown qbox quote table tabs tcl`. `.mode values` is **rejected**
(`Error: mode should be one of: ...`).

- `.headers on` prints a header row for *each* SELECT (a second query prints its own).
- `.nullvalue NIL` replaces NULL in list/csv/line output — `json` still prints `null`.
- `.separator ','` (usage `.separator COL ?ROW?`) also feeds the **importer** (below);
  argless `.headers` errors with its `Usage:` line, argless `.mode` prints the state.
- `-newline` takes the **literal** segment bytes — `sqlite3 -newline $'\r\n'` (bash
  ANSI-quoting) produces real CRLF rows; passing the four characters `\r\n` reproduces
  the letters. The chosen separator is also emitted after the final row.
- `-echo` re-prints each SQL statement before its result; `-stats` appends allocator
  statistics after the output; `-csv` on a piped run keeps headers off unless
  `.headers on` applies.

## .import — the matrix that bit you if you guessed

`.import FILE TABLE` splits input **on the current display separator**. With the default
`list` mode (separator `|`) a comma-CSV lands as *one* TEXT column whose header row named
the column literally `"a,b"`:

```bash
printf 'id,name,city\n1,Ann,Rome\n' > c.csv
sqlite3 :memory: '.import c.csv imp' '.schema imp'
# CREATE TABLE IF NOT EXISTS "imp"("id,name,city" TEXT);   <- one column, commas intact
```

Fixes, in order of preference:

1. **`.import --csv c.csv imp`** — decouples the import from the display mode entirely
   (comma + newline parsing, like `.mode csv` would). `--ascii` is its US/RS sibling.
2. `.mode csv` before a bare `.import` — then the *display* separator feeds the parser.
   `.separator '\t'` / `.mode tabs` covers tab files the same way.
3. Options ride *after* the command name: `--csv`, `--ascii`, `--skip N` (skip leading
   rows), `--schema S` (target an attached schema's table — the alias, not `db.table`),
   and `-v` (verbosity: echoes the `CREATE TABLE` statement used and ends with
   `Added N rows with M errors using L lines of input`).

Auto-creation rules when the table does **not** exist:

- Row 1 becomes the **column names**; every column is **TEXT** — no type inference at all
  (`SELECT typeof(id)` after importing `1` returns `text`). Pre-create the table with
  real types when you do not want strings.
- A leading `# comment line` is just a data row: it named a single column
  `"# comment line"` in one measured import. `--skip 1` exists for exactly this.

Importing into an **existing** table flips the rules:

- Row 1 is imported **as data** — your header becomes a row. Pair `--skip 1` with a
  pre-created typed table, or strip the header first.
- **Width mismatches are rc-0 stderr notes, not failures.** Extra columns:
  `bad.csv:3: expected 2 columns but found 4 - extras ignored` — the row *is inserted*
  with the extra values dropped. Too few:
  `few.csv:2: expected 3 columns but found 1 - filling the rest with NULL` — the row is
  inserted with NULL padding. Count rows afterward
  (`SELECT count(*) FROM t;`) when a file's widths matter.
- Empty CSV fields import as **empty strings**, not NULL (there is no `--nullvalue`
  import option on this build; `.import --bogus` prints the full option list).
- A nonexistent import file errors like `.read` does (`Error: cannot open ...`) and, with
  `-bail` unset, the script continues.

## Export — .dump, .output, the safe handoffs

- `.dump` wraps a full schema+data script in `PRAGMA foreign_keys=OFF;` /
  `BEGIN TRANSACTION;` ... `COMMIT;` (tables, indexes, views, then data). `.dump t1`
  emits only that table and its indexes. Two traps: a **nonexistent table name dumps
  nothing and exits 0** — you get just the framing lines, so grep for content, not for
  `BEGIN TRANSACTION`; `.dump --data-only` prints bare `INSERT INTO ...` statements with
  no wrapper and no schema.
- `.output FILE` redirects subsequent results (back with `.output stdout`); `.once FILE`
  redirects exactly the next result; `.print TEXT` writes a marker; `.output | cmd` (and
  `.system cmd`) shell out. A piped-command failure does not fail the CLI, so verify
  target files after `.output`.
- Handing JSON to another tool: `.mode json` output is a single array literal, safe to
  feed straight to `jq` (see the `jq` skill).

## Schema inspection

- `.tables` (LIKE patterns, no-match silent) lists user tables; internal `sqlite_%`
  objects such as `sqlite_sequence` are hidden even though they exist.
- `.schema [pattern]` prints DDL; `.schema --indent` pretty-prints the CREATE statements.
- `.indexes` prints index **names** space-separated (uniqueness is not flagged); against
  a **view** it is silent-empty, rc 0. `.indexes zzz%` on nothing is also silent.
- `.databases` numbers each attached database as `main: "" r/w` etc.
- `PRAGMA table_info(t);` for columns/types, `.show` for the full settings dump
  (`mode`, `headers`, `nullvalue`, ...).

## Persistence — backup, clone, restore, archive

- `.backup FILE` snapshots the current database, **overwriting an existing target
  silently** (missing-dir target: `Error: cannot open "/nope/x.db"`, rc 1). `.save FILE`
  is its write-the-current-db sibling.
- `.clone FILE` prints one `name... done` progress line per table and **refuses an
  existing target** (`File "cl.db" already exists.` on stderr) — while still exiting **0**.
  `rm` the path first or check the target's row counts.
- `VACUUM INTO 'fresh.db'` (SQL, not a dot command) writes a compacted copy; an existing
  target fails with `Error: stepping, output file already exists` rc **1** — the strict
  one of the three. Note `ATTACH ':memory:' AS m;` is a *syntax error* in SQL context
  (`unrecognized token: ":"`); attach a real file or use `''`-style paths.
- `.restore FILE` replaces the current database's schema and data from a dump-like file,
  silently.
- **SQL archives** (`.ar`, alias `.archive`, or `-A` on the command line): without
  `-f`, archive operations act on **the main database itself** (it grows an `sqlar`
  table — visible in `.tables` as `sqlar`). With `-f FILE`, archive files ending in
  `.zip` are real ZIP files (readable by `unzip`), anything else is a SQLite database
  holding `sqlar`. Verbs: `-c` create, `-t` list, `-x` extract, `-r` remove, `-u`
  update, `-i` insert-always, plus `-v`, `-C dir` (extraction/inclusion root) and
  `-g` (glob names). The archive argument must be `-f`-attached even for read
  operations: `.ar -x -f arch.zip` extracts; `.ar -x ../rel.zip` instead looks for a
  *file named* `../rel.zip` inside the (absent) main-db archive.

```bash
sqlite3 :memory: '.ar -c -f a.zip f1.txt f2.txt'   # store relative names verbatim
sqlite3 :memory: '.ar -t -f a.zip'                  # list
sqlite3 :memory: '.ar -x -f a.zip'                  # extract into cwd
python3 - <<'PY'
# paths are stored exactly as given: absolute input = absolute stored name
PY
```

- Opening a `.zip` **without** `-zip` auto-detects it on this build: `.tables` reveals a
  `zip` virtual table, and `SELECT * FROM zip;` reads the archive. `-zip` forces that
  interpretation.

## Startup files — the reliable hook is -init

- The auto-loaded rc file behaved as **inert on the measured build**: with a
  `.sqliterc` containing `.print MARKER` in `$HOME`, the marker never printed in piped
  runs, under `-batch`, or in an interactive pty session, and the mode stayed default.
  Do not rely on it; keep this in mind when a machine seems to have "no rc support".
- **`-init FILE` is the hook that always loaded**: `sqlite3 -init rc.sql db 'SELECT 1;'`
  applied a `.mode json` from the file in a non-interactive run. A missing init file
  prints `cannot open: "x.sql"` to stderr and **continues with exit 0**.
- Interactive sessions print the version banner (`SQLite version 3.45.1 ...` /
  `Enter ".help" for usage hints.`), prompt with `sqlite> ` and continue partial
  statements with `   ...> `. Piped stdin never shows prompts; `script`-driven ptys do.
- `-cmd 'SQL'` runs before the main input, in order (a later `-cmd '.mode json'` wins
  over an earlier one). `-batch`/`-interactive` set the I/O style; `-A ARGS` runs
  `.archive ARGS` and exits.

## Recipes

**CSV into a typed table, verified:**

```bash
rm -rf /tmp/sqlite-skill-demo && mkdir -p /tmp/sqlite-skill-demo && cd /tmp/sqlite-skill-demo
printf 'id,name,score\n1,Ann,91\n2,Bo,77\n' > in.csv
command -v sqlite3 >/dev/null || { echo 'install sqlite3 first (apt install sqlite3)'; exit 1; }
sqlite3 demo.db 'CREATE TABLE people(id INTEGER PRIMARY KEY, name TEXT, score REAL);'
sqlite3 demo.db '.import --csv --skip 1 in.csv people' \
  && sqlite3 demo.db 'SELECT count(*) = 2 AND count(DISTINCT typeof(score)) = 1
                      FROM people;'            # 1 = rows landed, score stays REAL
sqlite3 demo.db 'PRAGMA integrity_check;'      # ok = gate before trusting any file
```

**Schema + data handoff in one line:**

```bash
rm -rf /tmp/sqlite-skill-demo && mkdir -p /tmp/sqlite-skill-demo && cd /tmp/sqlite-skill-demo
printf 'id,name,score\n1,Ann,91\n2,Bo,77\n' > in.csv
sqlite3 demo.db 'CREATE TABLE people(id INTEGER PRIMARY KEY, name TEXT, score REAL);'
sqlite3 demo.db '.import --csv --skip 1 in.csv people'
sqlite3 demo.db '.schema' > schema.sql          # DDL only, plain text
sqlite3 demo.db '.dump --data-only people' > people.sql   # bare INSERTs
sqlite3 demo.db '.mode json' '.backup /tmp/sqlite-skill-demo/snapshot.db' 'SELECT * FROM people;'
```

## Behavioral spot-checks

The one-liners below re-verify the laws this skill pins. Each prints `k=v (want w)`
lines; run the block and confirm every want matches.

```bash
rm -f j.db seed.db m1.db m2.db h.out h.err o.txt e.txt
sqlite3 --version >/dev/null 2>&1;                      echo "version-rc=$? (want 0)"
sqlite3 --help >h.out 2>h.err;                          echo "help-rc=$? (want 1)"
[ -s h.out ];                                           echo "help-stdout-empty=$? (want 1)"
[ -s h.err ];                                           echo "help-stderr-written=$? (want 0)"
sqlite3 -frobnicate :memory: 'SELECT 1;' >o.txt 2>e.txt; echo "unknown-opt-rc=$? (want 1)"
grep -q 'unknown option' e.txt;                         echo "unknown-opt-msg=$? (want 0)"
printf 'garbage-data-only-30B' > j.db                   # some bytes, not a database
O=$(sqlite3 j.db 'SELECT 1;');                          echo "junk-select-out=$O (want 1)"
sqlite3 j.db 'SELECT 1;' >/dev/null 2>&1;               echo "junk-select-rc=$? (want 0)"
sqlite3 j.db 'SELECT * FROM sqlite_master;' >/dev/null 2>&1; echo "junk-master-rc=$? (want 26)"
sqlite3 j.db 'PRAGMA integrity_check;' >/dev/null 2>&1; echo "junk-pragma-rc=$? (want 26)"
sqlite3 j.db '.schema' >/dev/null 2>&1;                 echo "junk-schema-rc=$? (want 1)"
sqlite3 seed.db 'CREATE TABLE x(a);' >/dev/null;        echo "create-seed-rc=$? (want 0)"
sqlite3 -readonly seed.db 'DELETE FROM x;' >/dev/null 2>&1; echo "readonly-write-rc=$? (want 8)"
sqlite3 -readonly seed.db 'SELECT * FROM x;' >/dev/null 2>&1; echo "readonly-read-rc=$? (want 0)"
printf '.exit 5\n'  | sqlite3 :memory: >/dev/null 2>&1; echo "exit5-rc=$? (want 5)"
printf '.quit 4\n'  | sqlite3 :memory: >/dev/null 2>&1; echo "quit4-rc=$? (want 0)"
sqlite3 -cmd 'SELECT badbad;' :memory: 'SELECT 7 a;' >/dev/null 2>&1; echo "cmd-err-rc=$? (want 0)"
sqlite3 -bail -cmd 'SELECT badbad;' :memory: 'SELECT 7 a;' >/dev/null 2>&1; echo "bail-cmd-rc=$? (want 1)"
printf 'SELECT 1+1;\nSELECT badbad;\n' | sqlite3 :memory: >/dev/null 2>&1; echo "good-and-bad-rc=$? (want 1)"
: > m1.db; : > m2.db
sqlite3 m1.db m2.db 'SELECT 1;' >/dev/null 2>e.txt;     echo "two-filenames-rc=$? (want 1)"
grep -q 'syntax error' e.txt;                           echo "two-filenames-msg=$? (want 0)"
```

```bash
rm -f i.db w.err e2.txt
printf 'a,b\n1,x\n' > c.csv
sqlite3 i.db '.import c.csv im' >/dev/null
COL=$(sqlite3 i.db "SELECT group_concat(name) FROM pragma_table_info('im')")
echo "bare-import-columns=$COL (want a,b)"
printf '.mode csv\n.import c.csv cm\n' | sqlite3 i.db >/dev/null
T=$(sqlite3 i.db 'SELECT typeof(a) FROM cm LIMIT 1');    echo "csv-auto-typof=$T (want text)"
printf '.import --csv c.csv dc\n' | sqlite3 i.db >/dev/null
N=$(sqlite3 i.db 'SELECT count(*) FROM dc');             echo "dashcsv-rows=$N (want 1)"
sqlite3 i.db 'CREATE TABLE pe(p,q);' >/dev/null
printf '.import --csv --skip 1 c.csv pe\n' | sqlite3 i.db >/dev/null
M=$(sqlite3 i.db 'SELECT count(*) FROM pe');             echo "skip1-existing-rows=$M (want 1)"
printf 'w1,w2,w3,w4\n1,x\n' > wide.csv
printf 'only\nq1\n' > few.csv
sqlite3 i.db '.import --csv wide.csv pe' >/dev/null 2>w.err; echo "wide-rc=$? (want 0)"
grep -q 'extras ignored' w.err;                         echo "extra-cols-note=$? (want 0)"
sqlite3 i.db '.import --csv few.csv pe' >/dev/null 2>w.err;  echo "few-rc=$? (want 0)"
grep -q 'filling the rest with NULL' w.err;             echo "null-fill-note=$? (want 0)"
E=$(sqlite3 i.db "SELECT count(*) FROM pe WHERE q IS NULL")
echo "null-filled-rows=$E (want 2)"
R=$(sqlite3 i.db 'SELECT count(*) FROM pe');             echo "pe-rows=$R (want 5)"
printf '.import --csv /no-such-file.csv zz\n' | sqlite3 i.db >/dev/null 2>e2.txt; echo "missing-file-rc=$? (want 1)"
```

```bash
rm -f s.db snap.db v2.db cl.db a.zip ar.db d1.out d2.out c.err p1.e p2.e
printf 'CREATE TABLE t(a);\nINSERT INTO t VALUES(7);\n' | sqlite3 s.db
sqlite3 s.db '.backup snap.db' '.backup snap.db' >/dev/null 2>&1; echo "backup-twice-rc=$? (want 0)"
sqlite3 s.db '.clone cl.db' >/dev/null
C=$(sqlite3 cl.db 'SELECT count(*) FROM t');             echo "clone-rows=$C (want 1)"
sqlite3 s.db '.clone cl.db' >/dev/null 2>c.err;          echo "clone-exists-rc=$? (want 0)"
grep -q 'already exists' c.err;                         echo "clone-note=$? (want 0)"
sqlite3 s.db 'VACUUM INTO "v2.db";' >/dev/null 2>&1;     echo "vacuum-fresh-rc=$? (want 0)"
sqlite3 s.db 'VACUUM INTO "v2.db";' >/dev/null 2>p1.e;   echo "vacuum-exists-rc=$? (want 1)"
printf '.dump nope\n' | sqlite3 s.db > d1.out 2>/dev/null
L=$(grep -c . d1.out);                                   echo "dump-missing-lines=$L (want 3)"
sqlite3 s.db '.dump --data-only t' > d2.out 2>/dev/null
grep -q '^INSERT INTO' d2.out;                          echo "dataonly-insert=$? (want 0)"
grep -q 'BEGIN TRANSACTION' d2.out;                      echo "dataonly-no-begin=$? (want 1)"
printf 'AAA' > f1.txt
sqlite3 :memory: '.ar -c -f a.zip f1.txt' '.ar -t -f a.zip' >/dev/null 2>&1; echo "ar-zip-rc=$? (want 0)"
sqlite3 :memory: '.ar -c -f ar.db f1.txt' >/dev/null; A=$(sqlite3 ar.db '.tables'); echo "ar-db-table=$A (want sqlar)"
Z=$(sqlite3 a.zip '.tables');                            echo "zip-autodetect-table=$Z (want zip)"
sqlite3 :memory: '.ar -x ../a.zip' >/dev/null 2>p2.e;    echo "ar-extract-nof-rc=$? (want 1)"
grep -q "sqlar' table" p2.e;                             echo "ar-extract-nof-msg=$? (want 0)"
mkdir -p .home && printf '.print RC-MARKER\n' > .home/.sqliterc
HOME=$PWD/.home sqlite3 :memory: 'SELECT 1;' </dev/null | grep -q RC-MARKER
echo "sqliterc-inert-rc=$? (want 1)"
printf '.mode json\n' > in.sql
J=$(sqlite3 -init in.sql :memory: 'SELECT 1 a;')
[ "$J" = '[{"a":1}]' ];                                  echo "init-json-exact=$? (want 0)"
sqlite3 -init /no-such.sql :memory: 'SELECT 1;' >/dev/null 2>&1; echo "init-missing-rc=$? (want 0)"
```


- `duckdb` — analytics over CSV/Parquet/JSON files when you want type sniffing instead
  of sqlite3's explicit schema.
- `sqlite-recovery` — when `PRAGMA integrity_check` fails on a database you must
  salvage rather than reject.
- `jq` — downstream for `.mode json` output.
