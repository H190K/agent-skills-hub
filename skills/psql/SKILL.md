---
name: psql
description: "Use when a script or agent must run SQL against PostgreSQL through psql — safe one-shot invocations, the 0/1/2/3 exit-code taxonomy and ON_ERROR_STOP, -c one-request transaction semantics, the \\\\copy vs server COPY permission split, variable interpolation with \\\\gset/\\\\gexec/\\\\gdesc, CSV export/import, .psqlrc control, and connection files (.pgpass, service files, URL connstrings). Covers psql 16.x. Behaviors measured live."
version: 1.0.0
author: original
license: MIT
platforms: [linux, macos, windows]
---

# psql — the PostgreSQL CLI, measured on 16.15

`psql` ([postgresql.org](https://www.postgresql.org/docs/current/app-psql.html)) is the terminal
client for PostgreSQL. Install `postgresql-client-16` for the client alone, or `postgresql-16`
for the server stack (`initdb`, `pg_ctl` — useful for a disposable scratch cluster). This skill's
behavior facts were measured against `(PostgreSQL) 16.15` with the matching 16.15 server on
Ubuntu noble; features of the 16-line CLI are version-stable, but metacommands added in psql 17
are flagged where they are absent here.

## The safe scripting invocation

For anything non-interactive, use this shape and deviate only with a reason:

```bash
psql -X -v ON_ERROR_STOP=1 -At -c 'select 1'
psql -X -v ON_ERROR_STOP=1 -At -f script.sql
```

- `-X` skip the user's `~/.psqlrc` — it runs even for one-shot `-c` sessions and its settings
  (formats, echoes, hooks) silently change your output.
- `-v ON_ERROR_STOP=1` make any SQL error abort the script with exit code 3. Without it, a `-f`
  script logs errors and **keeps going, then exits 0** — the single most expensive gotcha below.
- `-At` unaligned + tuples-only: bare values, one per line, no headers, no `(n rows)` footer —
  the format other commands can consume. Add `-F '<sep>'` to change the field separator.

`psql --help` is 63 lines; `psql --help=commands` lists every backslash command (145 lines),
`psql --help=variables` the special variables (172 lines).

## Exit-code taxonomy (measured)

| Exit | Measured trigger |
| --- | --- |
| 0 | normal completion — **including a `-f` script where SQL failed but `ON_ERROR_STOP` was off** |
| 1 | psql's own fatal errors: `-f` file missing (`psql: error: <file>: No such file or directory`), option parse errors (e.g. `ON_ERROR_STOP=2` → `unrecognized value "2" ... Boolean expected`), **any SQL error when the run is a single `-c`** |
| 2 | the connection failed or died: refused TCP port, missing socket path, server `FATAL` (auth failure, database does not exist), aborted `COPY FROM STDIN` handshake |
| 3 | a script error with `ON_ERROR_STOP` set: SQL error in `-f`, `\copy` failure, invalid backslash command, unmatched `\if`, `\d` on a missing object |

The `-c` vs `-f` asymmetry is the core fact: `psql -c 'select 1/0'` exits **1** whether or not
`ON_ERROR_STOP` is set (a `-c` string is one server request — its failure is final), while
`psql -f s.sql` where the middle statement fails exits **0** and runs the remaining statements.
Scripts must therefore set `ON_ERROR_STOP` explicitly; shell code must not trust rc 0 from bare
`psql -f`.

`ON_ERROR_STOP` accepts only boolean-ish values: `on`, `off`, `true`, `false`, `1`, `0`. `2` and
other tokens are rejected as option errors (exit 1). As a session variable, `\set ON_ERROR_STOP on`
has the same effect for the remainder of the script.

## `-c` sends exactly one server request

A single `-c` string is one request from the client to the server:

- Multiple SQL statements inside one `-c` are sent together and run inside **one implicit
  transaction**. Measured: `insert good; insert bad; insert good2` in one `-c` left the table
  untouched (`count = 0`) — "completely successful or completely unsuccessful".
- Multiple `-c` flags run **in the order given** on the **same session** — temp tables and
  psql variables set by an earlier `-c` are visible later (measured: `\set x 9` in one `-c`,
  `<:x>` substituted in the next).
- With no `-d`/`PGDATABASE`, psql connects to a database **named after your user**. On a fresh
  cluster that is usually `FATAL: database "<username>" does not exist` (exit 2). Always pass
  `-d` in scripts.
- A `-c` string that **starts with a backslash** is treated as a single metacommand: the rest of
  the string (newlines included) becomes its arguments. Measured: `\pset null X\n\pset null Y`
  applied only `X`; `\pset null X\nselect 42` printed the `\pset` banner and swallowed the
  `select` as ignored arguments; `select 1 \g` is a server syntax error. One SQL request or one
  metacommand per `-c` — anything richer belongs in a `-f` script.
- Variable substitution is **skipped** for `-c` SQL: `psql -v v=42 -c 'select :v + 1'` sends the
  literal `:v` and fails at the server with `ERROR: syntax error at or near ":"` (exit 1), for
  every interpolation form (measured for `:v`, `:'name'`, `:"tbl"`, via `-v` and via a prior
  `-c '\set'`). Interpolation happens only in `-f`/stdin/interactive scripts; metacommand
  arguments within `-c` (`\echo [<:v>]`) do interpolate.

Mixing `-c` and `-f` is allowed; they are processed in command-line order.

## `-f` scripts: errors continue by default

- Each statement runs on its own; a failure is logged to stderr in the form
  `psql:script.sql:2: ERROR: division by zero` and the script **continues**, exit **0**.
- With `ON_ERROR_STOP` set, the first failure stops the run, exit **3**.
- `\q` quits immediately where it appears (extra args produce `warning: \q: extra argument ...`
  and are ignored), skipping the rest at exit 0.
- `psql -f -` reads the script from stdin; a bare `psql < file` (no `-c`/`-f`) also reads stdin
  as a script.
- `\i relative.sql` resolves the file against the **process working directory**;
  `\ir relative.sql` resolves against the **containing script's directory**. Prefer `\ir` inside
  repo-rooted scripts.
- `\d missing_table` (any introspection miss) is an error that continues: exit 0 without
  `ON_ERROR_STOP`, 3 with it.
- An invalid backslash command (`\nosuchcommand`) behaves the same way: reported, continued at 0;
  3 with `ON_ERROR_STOP`.
- An **unmatched `\if`** reaches EOF: `error: reached EOF without finding closing \endif(s)` —
  exit 0 without `ON_ERROR_STOP`, 3 with.

## `-1` / `--single-transaction`

Wraps the whole `-f`/`-c` run in one transaction. Measured semantics: the first SQL error leaves
the transaction poisoned — later statements print
`ERROR: current transaction is aborted, commands ignored until end of transaction block` — and
**everything rolls back**. Exit code is 0 when `ON_ERROR_STOP` is off (a roll-back that *looks*
like success — always pair `-1` with `ON_ERROR_STOP=1`, which gives exit 3) and nothing is
committed if any statement fails.

## `\copy` vs server-side `COPY`

These are different programs with different permissions; the server's own denial message says so.

| Operation | Runs in | Allowed for | Notes (measured) |
| --- | --- | --- | --- |
| `COPY t TO 'file'` | server process | superuser or `pg_write_server_files` | exit 1: `permission denied to COPY to a file`; the `HINT` names psql's `\copy` as the universal alternative |
| `COPY t FROM 'file'` | server process | superuser or `pg_read_server_files` | same denial shape |
| `COPY t TO/FROM PROGRAM 'cmd'` | server process | superuser or `pg_execute_server_program` | runs `cmd` as the server OS user |
| `COPY t TO 'rel path'` | server process | — | `ERROR: relative path not allowed for COPY to file` (since PG 12, even superuser) |
| `COPY (query) TO STDOUT` | server → client | anyone | the one server-side form any role can run |
| `\copy t to/from 'file'` | **client** (psql) | anyone | paths relative to the **client's** cwd; the file lands where psql runs |
| `\copy t to program 'cmd'` | client | anyone | runs `cmd` as the client user |

Other measured `\copy` facts:

- File syntax: `\copy t to 'out.csv' with (format csv, header true)` or the legacy shorthand
  `\copy t to 'out.csv' csv header`. The query form needs **parentheses**:
  `\copy (select …) to 'f.csv' csv`. A bare `\copy select 1 to 'f'` fails with
  `error: \copy: parse error at "1"` — reported, script continues (exit 0).
- `\copy t to stdout csv` streams CSV through psql (redirect or pipe it client-side).
- `\copy t from stdin csv` reads the data that follows in the script until `\. ` on its own line.
  Server-side `COPY t FROM STDIN` does the same and, without a terminator, plain EOF also ends
  the COPY (measured `COPY 1`).
- A `COPY FROM STDIN` bundled with other statements in **one `-c` string** aborts the connection:
  `unexpected COPY_IN result, aborting connection`, exit 2. As the **sole** `-c`, with data piped
  in, it works: `psql -c 'COPY t FROM STDIN WITH (FORMAT csv)' < data.csv`.
- Both COPY flavors are **statement-atomic**: one bad row (`invalid input syntax for type
  integer: "notanint"`, with a `CONTEXT: COPY t, line 2, column a:` pointer) aborts the whole
  COPY — nothing before it is kept, exit 0 without `ON_ERROR_STOP`, 3 with.
- Server `COPY`'s default format is **text** (tab-separated, backslash-escaped, not quoted):
  `copy (select 1 as a, 'x,y' as b) to stdout` yields `1<TAB>x,y`. For CSV you must pass
  `with (format csv[, header true])`.
- csv mode round-trips faithfully: measured export/import kept embedded commas (`"has,comma"`),
  doubled quotes (`"has""quote"`), embedded newline (`"has␤newline"` spanning two file lines),
  and the header row is written and consumed by `header true`.
- A `\copy` failure to a missing directory is a **psql-level** error
  (`error: /no/such/dir/out.csv: No such file or directory`): the script continues (exit 0);
  with `ON_ERROR_STOP` it exits 3.

## Output control

- `--csv` (or `\pset format csv`) prints one header row plus comma fields; `NULL` renders as the
  empty string. `\pset null '<NUL>'` renames it.
- `-A -t` (or `\pset format unaligned` + tuples-only) strips decoration; `-F ' :: '` sets the
  unaligned field separator.
- `--csv -t` combines cleanly for pipe consumers.
- `\x on` switches to vertical `-[ RECORD N ]` blocks; `\gx` runs the current query expanded
  one-shot without changing the session format.
- `\pset columns 12` + `\pset format wrapped` wraps long values across visual rows (continuation
  cells are prefixed with `.`).
- `\timing on` prints `Time: 0.285 ms` after each statement.
- **`\o FILE` truncates on open** (measured: pre-existing content replaced). `\o` with no
  argument closes and restores stdout; `\o | wc -l` pipes the following output into a command.
  `-o file` and `-L logfile` are the CLI flags; a `-L` logfile records queries and results with
  `********* QUERY **********` banners.
- `-P name=value` is the CLI form of `\pset` (measured `-Pnull=NULLX`).
- `-q` suppresses command tags (`CREATE TABLE` etc.); `-a` echoes every input line as read,
  `-e` echoes queries as sent, `-b` echoes failed commands (with a `STATEMENT:` body).
- `\g FILE` sends the current query's result to a file, `\g |command` pipes it, bare `\g` is a
  semicolon. There is **no `\gcsv`** on 16.15 (`invalid command \gcsv`) — set
  `\pset format csv` before `\g`.

## Variables and the `:` interpolator

- Substitution applies in `-f` scripts, stdin scripts and interactive sessions — **never** in
  `-c` strings (see the `-c` rules above).
- `:var` substitutes psql variables into SQL — except inside single quotes, where `':var'` stays
  literal.
- `:'var'` renders an SQL **literal** (embedded quotes doubled); `:"var"` renders an
  **identifier**; `:{?var}` expands to `true`/`false` for the existence test (works in `\if`).
- Plain braces `:{var}` are **not** substituted on 16 (measured server syntax error at `:`).
- An unset variable passes through **unchanged**: a typo'd `:nosuchvar` reaches the server as
  literal text (`ERROR: syntax error at or near ":"`) — psql never errors on the client side.
- `\set name value...` concatenates the remaining tokens **without separators** on 16: measured
  `\set v2 two words` yields `twowords`. Use `\set v2 'two words'` when spaces matter.
- `-v NAME=value` sets variables from the CLI. `-v ON_ERROR_STOP=1` is the flag form of the
  session variable.
- `\gset` runs the current query and assigns each column to a variable. Measured error contract:
  zero rows → `error: no rows returned for \gset` (previous value of the variable, if any, is
  kept); multiple rows → `error: more than one row returned for \gset` (nothing assigned); an
  invalid column name (`a b`) → `error: invalid variable name: "a b"` and **no** variables are
  assigned. `\gset prefix_` namespaced-assigns (`x` becomes `prefix_x`).
- `\gexec` runs each cell of the result as its own statement — the catalog-driven-DDL tool. Zero
  rows execute nothing. `\gdesc` returns the column names and types of the pending query
  **without executing it** (verified with `pg_sleep(10)` in the query — instant, no side effects):
  use it to preview shape before an expensive run.
- Useful special variables (measured defaults): `VERBOSITY` = `default`/`verbose` (adds
  `SQLSTATE: message` plus `LOCATION:` internals)/`terse` (drops `DETAIL`/`HINT`/`CONTEXT`
  lines)/`sqlstate` (bare `ERROR: 22012`); `SHOW_CONTEXT` = `errors`/`never`/`always` controls
  the `CONTEXT:` block; `FETCH_COUNT` (0 = buffer whole results; set it to stream big `\g`
  output through cursors); `SHOW_ALL_RESULTS=on`; `LAST_ERROR_MESSAGE` for scripted checks.
  The full list is in `psql --help=variables`; `\set` with no arguments prints the current
  values.

## `.psqlrc`, `-X`, and startup files

- `~/.psqlrc` is read for **`-c`/`-f` sessions too**, not only interactive ones — a user's
  formatting preferences leak into scripted output unless you pass `-X` (long form
  `--no-psqlrc`).
- The `PSQLRC` environment variable relocates the startup file (measured: the alternative file
  ran in a non-interactive session).
- Errors inside the rc file are reported but **non-fatal**: measured rc 0 with the rest of the
  `-c` run completing, even with `ON_ERROR_STOP=1` in effect. Do not rely on rc validation to
  catch a broken rc file; pass `-X` in automation instead.
- `\s` (save history) writes nothing during non-interactive runs (measured no file, no error).

## Connections, passwords, service files

- Precedence (measured): `-h`/`-p`/`-d`/`-U` flags beat `PGHOST`/`PGPORT`/`PGDATABASE`/
  `PGUSER`/`PGPASSWORD` environment variables. `\conninfo` prints the exact resolved target —
  the cheapest way to debug which server a script hit.
- `PGPASSWORD` overrides the `.pgpass` file (both set: environment wins, measured against live
  scram auth). `PGPASSFILE` points libpq at a different password file (works as expected).
- A `~/.pgpass` with group/world permissions is **ignored** with this measured warning:
  `WARNING: password file ".../.pgpass" has group or world access; permissions should be u=rw
  (0600) or less` — non-interactive runs then fail with `fe_sendauth: no password supplied`
  (exit 2). `chmod 600 ~/.pgpass`.
- `-w` never prompts for a password (needed in automation): a required password fails closed
  with exit 2.
- Service files: `~/.pg_service.conf` in the home directory, or `PGSERVICEFILE=/path/to/file`
  for a differently named one; `psql service=mydb` or `PGSERVICE=mydb` selects the block. An
  unknown service fails closed: `psql: error: definition of service "nosuch" not found`.
- URL connstrings work as the first argument or via `-d`:
  `psql postgresql://user:pw@/postgres?host=/path/to/socket&port=5433` connects over a **unix
  socket** (`host=` taking an absolute path). Bad credentials fail with exit 2.
- `PGOPTIONS='-c statement_timeout=2s'` is applied by the server (measured: `pg_sleep(3)`
  cancelled with `canceling statement due to statement timeout`, exit 1 in `-c`).
- On socket connections `inet_server_port()` returns NULL; `\l` (or `psql -l`) lists databases.

## `\if` scripting blocks

`\if expr`, `\elif expr`, `\else`, `\endif` nest. Expressions accept only `on`/`off`/`true`/
`false`/`1`/`0` — measured: `\if 2` → `unrecognized value "2" for "\if expression": Boolean
expected`. Skipped branches are not sent to the server at all (a `select 1/0` inside `\if off`
runs nothing and raises nothing). A mismatched block fails at EOF (see exit-code table);

```sql
\if :{?defined}
\echo IS_SET
\else
\echo NOT_SET
\endif
\if 0
select 1/0 as never_ran;
\endif
```

## Introspection and misc metacommands

- `\d table` shows columns and indexes; `\d+` adds storage/compression/description/access
  method. `\dt`/`\dv`/`\di`/`\du`/`\z table` list relations/views/indexes/roles/ACLs (with `-At`
  they emit pipe-separated rows that awk/grep can consume).
- `-E` (or `\set ECHO_HIDDEN on`) prints the hidden catalog query behind every backslash
  command — the fastest way to learn psql's internals: `psql -E -Atc '\dt'`.
- `\sf+ func(int)` prints a function's source with line numbers; `\sv view` a view's.
- `\errverbose` re-reports the most recent error at maximum verbosity (SQLSTATE + `LOCATION:`).
- `\h CREATE DATABASE` prints that SQL statement's full syntax plus a docs URL.
- `\cd dir`, `\setenv NAME value` for environment tweaks mid-script; `\prompt var` reads one
  value from stdin (works non-interactively when a value is piped in).
- `\watch [sec]` re-executes the current query on an interval until interrupted (measured ~1/s
  with `\watch 1`; kill with the usual signals). `\sleep` does **not** exist on 16.15
  (`invalid command \sleep`) — use `pg_sleep()` in SQL or sleep between invocations.
- Present on the 16-line CLI but recheck on upgrades: `\gcsv` is likewise absent here; newer
  psql releases keep adding metacommands — re-probe when the version moves.

## Recipes

### Recipe R1 — prove the exit-code harness before relying on it

```bash
printf 'select 1 as pre;\nselect 1/0;\nselect 2 as post;\n' > bad.sql
psql -X -At -f bad.sql; echo "no-OES rc=$?"                     # rc=0: error logged, script continued
psql -X -At -v ON_ERROR_STOP=1 -f bad.sql; echo "OES rc=$?"     # rc=3: stopped at stmt 2
psql -X -Atc 'select 1/0'; echo "c rc=$?"                       # rc=1: -c failures are always fatal
```

Expected: the first run prints `pre`, the division error, and `post` before exiting 0; the second
prints `pre` then stops with exit 3; the third exits 1. The whole taxonomy in three lines.

### Recipe R2 — CSV export with header, then a verified round-trip

```bash
psql -X -At <<'SQL'
CREATE TEMP TABLE cargo(a int, b text);
INSERT INTO cargo VALUES (1,'plain'),(2,'has,comma'),(3,'has"quote'),(4,E'has\nnewline');
\copy cargo to '/tmp/cargo.csv' with (format csv, header true)
SQL
psql -X -At <<'SQL'
CREATE TEMP TABLE back(a int, b text);
\copy back from '/tmp/cargo.csv' with (format csv, header true)
SELECT count(*) AS rows, max(a) AS max_a FROM back;
SQL
cat /tmp/cargo.csv
```

Expected: first block prints nothing (export only), second prints `rows|max_a → 4|4`, and the
`cat` shows the header row with quoted `has,comma`, doubled `has""quote`, and a quoted
multi-line field for the embedded newline.

### Recipe R3 — catalog-driven SQL with `\gexec`

```bash
psql -X -At <<'SQL'
SELECT format('select count(*) AS %I from %I.%I;', 'n_' || relname, n.nspname, c.relname)
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE relkind = 'r' AND n.nspname NOT IN ('pg_catalog','information_schema')
ORDER BY 1 \gexec
SQL
```

Expected: one `n_<table>` count per user table; zero tables mean zero statements run (gexec on
an empty result executes nothing). Build the SQL in one query, let `\gexec` run each row.

### Recipe R4 — preview a query's shape before running it

```bash
psql -X -At <<'SQL'
SELECT pg_sleep(30) AS slow_col, 2/0 AS boom, now() AS ts
\gdesc
SQL
```

Expected: `\gdesc` returns the Column/Type table immediately — it never executes, so the
`pg_sleep` and the division never fire. Rerun the same query without `\gdesc` only once the
shape is confirmed.

### Recipe R5 — shell values into SQL, safely quoted

```bash
NAME="it's"
psql -X -At -v name="$NAME" -f - <<'SQL'
select :'name' as name_val, 1 as one;
SQL
psql -X -At -v tbl="pg_class" -f - <<'SQL'
select count(*) as n from :"tbl";
SQL
```

Expected: the first prints `it's` — `:'name'` renders the SQL **literal** (the embedded quote is
doubled), so shell values never break the statement. The second prints the row count of
`pg_class` — `:"tbl"` renders an **identifier**. Both go through `-f -` because `-c` strings are
not variable-substituted: `psql -v v=42 -c 'select :v+1'` fails with
`ERROR: syntax error at or near ":"`.

### Recipe R6 — feed a load through `COPY FROM STDIN`

```bash
printf '%s\n' "CREATE TEMP TABLE feed(a int, b text);" \
              "COPY feed FROM STDIN WITH (FORMAT csv);" \
              "1,one" "2,two" "\\." \
              "SELECT count(*) AS loaded FROM feed;" > feed.sql
psql -X -At -f feed.sql
```

Expected: prints `loaded → 2` — data lines follow the `COPY ... FROM STDIN` statement inside the
script until the `\. ` terminator, and the temp table dies with the session. For one-shot loads
the statement must be the **sole** `-c` with rows piped in
(`psql -X -Atc 'COPY t FROM STDIN WITH (FORMAT csv)' < data.csv`); bundling the COPY with other
statements in one `-c` string aborts instead:
`unexpected COPY_IN result, aborting connection`, exit 2.

### Recipe R7 — a one-line schema inventory

```bash
psql -X -Atc '\dt'                # all user tables, pipe format
psql -X -Atc '\d my_table'        # columns + indexes of one table
psql -X -P null='NULL' -Atc 'select * from my_table limit 3'
psql -X -E -Atc '\dt'             # same, plus the catalog SQL psql runs behind it
```

Expected: pipe-separated rows for the table list; the `-E` run additionally prints the
underlying `pg_catalog` query between banners.

## Version hygiene

All behavior claims above were measured on psql 16.15 with a matching 16.15 server. Items to
re-probe if the version moves: the absent metacommands (`\sleep`, `\gcsv` — newer releases add
metacommands), the `:{var}` brace form, exit codes around `-c` failures, and every `HINT:`
wording in COPY denials (server version drives those strings, not psql).
