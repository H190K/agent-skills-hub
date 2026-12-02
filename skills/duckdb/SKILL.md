---
name: duckdb
description: "Use when a task needs SQL over CSV, Parquet, or JSON files — query, join, convert, profile, or persist into one small database file — with duckdb, a single embedded binary and no server. Covers the CLI's own agent mode (typed markdown tables, output caps, JSON errors, stable exit codes), file reads where one non-conforming row silently flips the whole parse to single-column whole-line output (null_padding keeps the row, ignore_errors drops it), COPY round-trips, and the storage-version wall to older duckdb releases."
version: 1.0.0
author: original
license: MIT
---

# duckdb — embedded SQL over CSV, Parquet, and JSON with no server

One binary turns SQL loose on files: `SELECT ... FROM 'data.csv'` with delimiter and
type sniffing, `COPY (SELECT ...) TO 'out.parquet'` round-trips, and a persistent
single-file database. Recent builds additionally render output for an AI coding agent
when they detect one — which is exactly how scripted and agent runs invoke the tool, so
this skill documents that mode's whole contract in one place.

Everything below was measured live on the official v2.0.1 release binary
(`v2.0.1 "Cyanoptera" 8d78114e90`; conda-forge and PyPI `duckdb-cli` also carried 2.0.1).

## Install — mind the name collision

- **pip:** `pip install duckdb-cli` ships the `duckdb` CLI binary.
- **pip:** `pip install duckdb` ships the *Python library* — **no CLI executable at all**.
  Installing the wrong one is the most common way to end up with no `duckdb` command.
- **Official release:** grab `duckdb-cli-linux-amd64.tar.gz` (or the `-musl` variant) from
  the GitHub release; the release API publishes a per-asset `digest` field
  (`sha256:<64 hex>`), which is the only checksum channel — there is no checksums file
  to fetch alongside the assets.
- **conda-forge** ships `duckdb` at the same version; Ubuntu 24.04 (noble) has **no apt
  package**.
- Verify any install with `duckdb --version` — it prints version, code name, and commit.

## Agent mode — the mode scripted runs actually get

The CLI switches into agent output mode when **all** of these hold: an agent environment
variable is set in the process environment, stdout is not a terminal, and no explicit
output-mode flag is given. In practice: every non-interactive run inside another agent's
sandbox, cron job, or CI container.

- When it activates, duckdb prints a one-line notice to **stderr** naming the environment
  variable it saw (e.g. `AI_AGENT`), plus the off switch: `-no-agent`.
- **Query results render as compact markdown** with typed headers: `| n:BIGINT |` on the
  first line, so a parser can read column types without a schema query.
- **Caps:** a result up to 1000 rows and 10000 bytes renders whole; larger results render
  their first and last 20 rows plus a footer —
  `first 20 and last 20 of 5000 rows (.maxrows -1 for all), hash 3c5dca59d725c463` —
  the footer names the cap that triggered, how to lift it, and an order-independent
  content hash (16 hex chars). Cells are cut at 500 characters as
  `xyyyyyyyyyyyy…(+21 chars)` under `.maxcellwidth N`.
- **Errors are single-line JSON on stderr, exit code 1**, with useful fields:
  `exception_type` (`Binder`, `IO`), `exception_message`, the failing `name`/`location`,
  byte `position`, and an `error_subtype` (`COLUMN_NOT_FOUND`).
- Large reads print an **estimate line** to stderr before results return, e.g.
  `estimate: ~4342644 rows read (read_csv_auto ~4342644), ~1 rows returned` on a
  2M-row/43 MB CSV.
- **Forcing the mode:** `-agent` / `-no-agent` flags win, and `DUCKDB_AGENT_MODE=1` or
  `=0` forces it with its own banner text; an output-mode flag (`-csv`, `-json`, …)
  leaves agent mode off entirely and prints no banner.
- The startup line can be silenced with `.startup_text none` — it must be the **first
  line** of `~/.duckdbrc` (that file is read from `$HOME` and later lines like `.mode csv`
  still apply).

Without agent mode, piped output defaults to a drawn box table that labels columns with
physical names (`int32`); `-markdown` renders a standard GFM table (with alignment row
`|--:|`) instead. `-csv` writes **no header unless `-header` is also passed** —
`duckdb -csv -header -c 'SELECT 42 AS n'` gives `n\n42`, bare `-csv` gives just `42`;
`-json` wraps the result in a JSON array.

## Exit codes and the failure contract

- **0 on success, 1 on any SQL error** — consistently for `-c`, `-f`, and piped stdin.
- Agent mode wraps the error as the JSON above; non-agent mode prints a plain line like
  `Binder Error: ...`. Same exit code either way, so scripts can branch on rc alone.
- `-f FILE` runs a SQL file and **stops at the first failing statement** — later
  statements are skipped and the exit code is 1 even without `-bail`.
- `duckdb -c "COPY (...) TO '/nonexistent-dir/f.csv'"` fails rc 1 with an `IO` JSON error
  that carries an `errno` (`"2"` = directory missing).
- `SELECT * FROM 'nope.csv'` is rc 1: `No files found that match the pattern "nope.csv"`.
- `-readonly` on a missing file is rc 1 (`Cannot open database ... in read-only mode:
  database does not exist`) and — unlike the default open — **creates nothing**; use
  `-readonly` on probe runs whose path argument might be a typo.

## Reading files with SQL

Any CSV/Parquet/JSON/JSONL path works as a table: `FROM 'file.csv'`,
`FROM 'data/*.parquet'` (globs are supported), or the explicit readers `read_csv()`,
`read_json_auto()`. The sniffer is the workhorse:

- **Delimiter, quote/escape rules, and header are auto-detected** — a `;`-separated file
  with a header row reads correctly with zero hints.
- **Types are inferred**: integers → `BIGINT`, decimals → `DOUBLE`, everything else
  `VARCHAR`. Run `DESCRIBE SELECT * FROM 'f.csv';` to see the inferred schema without
  executing the read.
- **One non-conforming data row flips the whole parse, silently**: with any lone-field
  line (`4` with no comma) or short row (`9,10` inside a 3-column file, at any position),
  the plain-path read `SELECT * FROM 'f.csv'` returns **one VARCHAR column named after
  the literal first line** (`| a,b,c:VARCHAR |`) whose values are whole lines — **exit
  code 0, no error, no warning**, and nothing is dropped: a row count still matches the
  source line count, so a naive count cross-check looks healthy. Blank lines do not
  trigger this (they are ignored). The tripwire is `DESCRIBE SELECT * FROM 'f.csv';` —
  if the schema collapses to that single VARCHAR column whose name is the header text,
  the sniffer refused the file.
- **Recovering a messy file needs an explicit reader mode**, and the modes differ in row
  semantics (both measured): `read_csv('f.csv', delim=',', null_padding=true)` parses
  real columns and **keeps** the non-conforming row padded with NULLs (lone `4` becomes
  `4, NULL, NULL`); `read_csv('f.csv', delim=',', ignore_errors=true)` parses the columns
  and **drops** the bad rows (3 data rows → 2). `delim=','` alone or plus
  `strict_mode=false` fails with rc 1 — `It was not possible to automatically detect the
  CSV parsing dialect` plus a `Possible fixes` list — so the working pair is delim with
  one of null_padding/ignore_errors.
- A large read announces itself before results flow: expect the estimate line from the
  previous section on stderr.

## Writing: COPY round-trips and persistence

- `COPY (SELECT ...) TO 'out.parquet' (FORMAT PARQUET)` writes real Parquet;
  `FROM 'out.parquet'` reads it straight back.
- `COPY (...) TO 'o.json' (FORMAT JSON)` writes **newline-delimited JSON** — one object
  per line, not a single array. `read_json_auto('o.json')` reads that form natively.
- CSV export: bare `COPY (...) TO 'f.csv'` includes headers by default.
- Persist anything with `CREATE TABLE t AS SELECT ... FROM 'f.csv';` — a bare
  `duckdb my.duckdb` opens/creates that file; open with a SQL argument and writes are
  stored; reopen later and the tables are there. A fresh 2-row database is already
  ~0.5 MB on disk, so do not be surprised by small-db file sizes.
- No filename argument means an in-memory database: useful for one-off SQL, but
  everything disappears at exit.

### The storage-version wall

The v2-series default storage format is **not readable by duckdb v1.0.0** — the old
binary fails with `Trying to read a database file with version number 999, but we can
only read version 64`. If someone older must open the file, write it with
`duckdb -storage-version v0.10.0 compat.db ...`; that database was read successfully by
v1.0.0 in-probe. The flag fails closed on a bad value, printing every valid version
string (`v0.0.4` … `v2.0.1`, `latest`) — that list doubles as a version menu.

## Meta-commands and flags worth knowing

- `.maxrows N` (default 40; `-1` = all), `.maxbytes N` (`0` = all), `.maxcellwidth N`
  (`0` = all) — the same caps agent mode advertises in its footer, settable inside a
  `.duckdbrc` so agent output is never truncated for you.
- `.output FILE` redirects all subsequent output to a file (`.output stdout` returns;
  redirected output keeps the agent markdown rendering). `.once FILE` redirects exactly
  one command's output.
- `.tables`, `.schema`, `.databases`, `.dump`, `.show` — self-inspection.
- `.bail on|off` and the `-bail` flag control stop-on-error for stdin processing.
- `-init FILE`, `-no-init`, `-cmd COMMAND` — startup hooks and pre-run commands.
- `.shell` / `.system` run a system shell; `-safe` (safe mode) blocks them with
  `.sh/.system cannot be used in -safe mode` while normal SQL keeps working — use
  `-safe` when running other people's SQL.
- `.manual list_concat` (or `-manual list_concat`) prints a signature page for any SQL
  function: signature, description, examples — cheaper than the manual site.
- `duckdb -format` formats SQL from stdin (`-format-file F` from a file); `.help` lists
  every meta-command, `.help agent` documents the mode in full, and `.help --all` is the
  extended index.
- Invalid `.mode` input fails closed with the full list:
  `ascii box column csv duckbox html insert json jsonlines latex line list markdown
  quote table tabs tcl trash`.
- Agent-mode tip set (verified runnable): `SET max_execution_time=<ms>` bounds a query;
  `DESCRIBE <query>` returns result columns without executing; `SUMMARIZE <table>` gives
  per-column profiles; `duckdb_functions()` lists all functions with descriptions.

### Recipe: verify an install and pin the version

```bash
python3 -m venv /tmp/duckdb-verify
/tmp/duckdb-verify/bin/pip install -q duckdb-cli==2.0.1
/tmp/duckdb-verify/bin/duckdb --version | grep -q '^v2.0.1' && echo "CLI binary verified at v2.0.1"
/tmp/duckdb-verify/bin/pip list | grep -x 'duckdb-cli 2.0.1'
```

Confirm the library-only trap: `pip install duckdb` in the same venv adds no `duckdb`
executable — list `venv/bin/` and the CLI is still the `duckdb-cli` package alone.

### Recipe: agent mode, JSON errors, and the mode-off switch

```bash
cd "$(mktemp -d)"
DDB=$(command -v duckdb || echo /tmp/duckdb-verify/bin/duckdb)
AI_AGENT=example-agent "$DDB" -c 'SELECT 42 AS n' 2>/dev/null
AI_AGENT=example-agent "$DDB" -c 'SELECT not_a_column' 2>err; echo "rc=$?"; cat err
DUCKDB_AGENT_MODE=0 "$DDB" -c 'SELECT 42 AS n'
"$DDB" -csv -header -c 'SELECT 42 AS n'
```

The first line prints the typed markdown table; the second exits 1 with the JSON error
object on stderr; the third falls back to the box table (banner differs); the fourth
prints `n` and `42` in CSV regardless of the surrounding agent environment.

### Recipe: the silent whole-line fallback and both explicit fixes

```bash
cd "$(mktemp -d)"
DDB=$(command -v duckdb || echo /tmp/duckdb-verify/bin/duckdb)
printf 'a,b,c\n1,2,3\n4\n5,6,7\n' > t.csv
"$DDB" -c "SELECT * FROM 't.csv'" 2>/dev/null
"$DDB" -c "SELECT * FROM read_csv('t.csv', delim=',', null_padding=true)" 2>/dev/null
"$DDB" -c "SELECT count(*) AS kept_rows FROM read_csv('t.csv', delim=',', ignore_errors=true)" 2>/dev/null
```

The first query prints one `| a,b,c:VARCHAR |` column of whole lines at rc 0 — the
sniffer refused the file and nothing warned. The second parses real columns and keeps
`4` padded as `4, NULL, NULL`; the third parses real columns and drops the bad row, so
`kept_rows` is 2. Pick null_padding when the row itself matters, ignore_errors when only
the conforming rows do.

### Recipe: file round-trips plus a backward-compatible database

```bash
cd "$(mktemp -d)"
DDB=$(command -v duckdb || echo /tmp/duckdb-verify/bin/duckdb)
"$DDB" -c "COPY (SELECT i, i*i AS sq FROM range(5) t(i)) TO 'sq.parquet' (FORMAT PARQUET)" 2>/dev/null
"$DDB" -c "SELECT sum(sq) FROM 'sq.parquet'" 2>/dev/null
"$DDB" -c "COPY (SELECT i FROM range(3) t(i)) TO 'items.json' (FORMAT JSON)" 2>/dev/null
cat items.json
"$DDB" -storage-version v0.10.0 compat.db "CREATE TABLE t(a INTEGER); INSERT INTO t VALUES (1);" 2>/dev/null
"$DDB" compat.db 'SELECT count(*) FROM t' 2>/dev/null
```

Parquet aggregation reads the written file directly; the JSON export is one object per
line; the storage-version database reopens with its row intact. Point a v1.0.0 binary at
a default-format v2 database to see the version-number failure instead.
