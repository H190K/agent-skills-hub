---
name: pg-bench
version: 1.0.0
author: Hasan Albehadili
description: "Load-test PostgreSQL with pgbench: init TPC-B-style schemas at scale, drive client and duration batteries, weight built-ins or write scripts, and read the stats, progress and rate-lag fields. Use when you need repeatable Postgres throughput numbers. Measured traps: -i drops existing pgbench tables without asking, the default builtin is tpcb-like not default, gset abutting a :variable injects a stray control byte, skipped transactions stay out of tps. Measured on the 16.15 distro toolchain."
---

# pg-bench — load testing with pgbench, measured on 16.15

PostgreSQL ships its own load generator. `psql` runs one-off SQL (see the psql
skill), `pg_dump` moves data (see the pg-dump skill), `pg_basebackup` copies
whole clusters (see the pg-basebackup skill), `pg_rewind` resynchronizes
diverged ones (see the pg-rewind skill) — **pgbench** answers "how fast is
this server": it builds a standard scale-out schema, drives N clients against
it with simple/extended/prepared protocol, and prints per-run latency and
throughput you can compare across machines. Everything below was measured live
against the PostgreSQL 16.15 distro toolchain on Ubuntu noble
(`pgbench (PostgreSQL) 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`) with a scratch
trust-auth 16.15 server. Numbers and failure lines are version-coupled —
re-measure on your stack before trusting a boundary.

## Tool layout and a no-root install

On Ubuntu noble, `pgbench` ships in the **server** package, not a contrib
package (`postgresql-contrib-16` has no candidate on noble's distro feed —
measured). Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot ; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
$PWD/pgroot/usr/lib/postgresql/16/bin/pgbench --version
```

`pgbench` connects like any libpq client: `-h/-p/-U/-d` or the standard libpq
environment, so the same environment you use for `psql` drives it.

## Exit codes, default database, and the stdout/stderr split

| Situation | rc | where the text lands |
| --- | --- | --- |
| clean run or clean init | 0 | header + statistics on **stdout** |
| bad option, refused value, dead socket, parse-time script error | 1 | stderr |
| a client error aborts the run mid-flight | **2** | `pgbench: error: client 0 script 0 aborted in command N ...` then `Run was aborted; the above results are incomplete.` on stderr, partial stats on stdout |

Three consequences worth encoding:

- **Statistics go to stdout, everything else to stderr.** The per-run
  `starting vacuum...end.` line, `-P` progress lines and init progress print on
  stderr — pipe stdout only when you want just the summary block, and expect
  `2>err` to hold the noise (measured both ways).
- **No `-d` means the database is your username.** With `-U probe` and no
  target, the connection fails with
  `FATAL:  database "probe" does not exist` and rc 1, then
  `could not create connection for setup`.
- An aborted run still prints a full-looking statistics block with
  `number of transactions actually processed: 0/3` and
  `number of failed transactions: 0 (NaN%)` — the `NaN` signals the abort; do
  not grep for a failure percentage that is not there.

## Building the workload: `-i` initialization

`pgbench -i dbname` creates `pgbench_branches`, `pgbench_tellers`,
`pgbench_accounts` and `pgbench_history`. The row counts scale on `-s` exactly
linearly: branches = *s*, tellers = *10s*, accounts = *100000s* (measured
`1 | 10 | 100000` at s=1 and `2 | 20 | 200000` at s=2).

**The trap: `-i` is destructive without asking.** On every init (and every
re-init of the same database) pgbench first drops the old tables —
`dropping old tables...` with `NOTICE:  table "pgbench_accounts" does not
exist, skipping` on fresh targets is the normal path:

> `pgbench -i` on a database that already holds pgbench tables **silently
> replaces their data**. Never point `-i` at a shared dev database; there is no
> `--force`, no prompt, no undo.

Also measured on the init path:

- `-s 0` is refused: `error: -s/--scale must be in range 1..2147483647`
  (rc 1). `-c`, `-j`, `-t`, `-T` enforce the same 1..2147483647 range.
- `--unlogged` makes **all five tables UNLOGGED** (including every
  `pgbench_accounts` partition — `relpersistence = u` across the board).
  Fastest init and fastest load, but the schema is uncrashable and won't be
  replicated.
- `--foreign-keys` adds `accounts_bid_fkey` per partition plus
  `history_aid_fkey`/`history_bid_fkey`/`history_tid_fkey` — slower init and
  slower updates, real constraint coverage.
- `--partitions 4` partitioned `pgbench_accounts` into four children with
  per-child PK/FK; `--partition-method=range` **without** `--partitions` is
  refused: `error: --partition-method requires greater than zero
  --partitions`.
- The closing summary is per-phase: `done in 0.18 s (drop tables ..., create
  tables ..., client-side generate ..., vacuum ..., primary keys ...)`.

## Running: duration, clients, and reading the statistics block

Without `-t` or `-T`, a run is **10 transactions per client** (measured header
`number of transactions per client: 10`). Only one of `-t`/`-T` is allowed:
pass both and pgbench refuses with
`error: specify either a number of transactions (-t) or a duration (-T), not
both`. Every run vacuum-analyzes the tables first (drop it with
`-n` when the data is already in cache and you are timing tight loops).

The stdout block, verbatim anatomy:

```
transaction type: <builtin: TPC-B (sort of)>
query mode: extended
number of clients: 3
number of transactions actually processed: 6/6
latency average = 7.713 ms
initial connection time = 8.448 ms
tps = 388.978930 (without initial connection time)
```

- **`initial connection time` is never inside tps** — the parenthetical is the
  contract. Compare tps numbers only between runs with comparable connection
  costs.
- `transaction type` names the script: the default builtin prints
  `<builtin: TPC-B (sort of)>`; a `-f` file prints **the file path as given**;
  weighted multi-script runs print `multiple scripts`.
- `-r` (`--report-per-command`) appends
  `statement latencies in milliseconds and failures:` with one line per
  command — including the `\set` meta-command lines — which is how you find
  the expensive statement inside the transaction.

Protocol modes `-M simple|extended|prepared` all work from the same script,
with `query mode:` naming the choice (multi-statement lines measured fine in
both simple and extended on 16.15).

## Built-in scripts: names, weights, and the "default" refusal

Three built-ins ship: `tpcb-like` (the default), `simple-update`,
`select-only`. `-b list` prints the roster (to stderr):

```
      tpcb-like: <builtin: TPC-B (sort of)>
  simple-update: <builtin: simple update>
    select-only: <builtin: select only>
```

- **`--show-script default` and `-b default` are refused** —
  `error: no builtin script found for name "default"`. The default builtin's
  *name* is `tpcb-like`; `--show-script tpcb-like` prints its source (the
  `\set aid random(1, 100000 * :scale)` line and the four-statement TPC-B
  transaction: UPDATE accounts/tellers/branches, INSERT into history).
  `--show-script` prints to stderr.
- Scripts combine with weights: `-b select-only@2 -b simple-update@1`
  selects each with relative weight 2:1 — the run header becomes
  `transaction type: multiple scripts` and the tail gains one statistics
  block per script (` - latency average = ...`, ` - latency stddev = ...`).

## Custom scripts and the variable engine

`-f file.sql` runs a script per transaction. Built-ins: `\set var expression`
and `\unset`, `\if/\elif/\else/\endif` around `\set` commands only,
`\sleep 10 ms|s`, `\random`, `\gset` (bind a one-row SELECT's columns to the
column names), plus `random_gaussian(lo, hi, 2.5)` / `random_exponential`
functions and scale-aware math through the `:scale` variable. A few
measured sharp edges:

- **`\gset` must not abut a substituted `:variable`.** A line ending
  `WHERE aid = :aid\gset` (defined variable, no space) is corrupt at the
  source: pgbench ships a **stray control byte right after the substituted
  value** into the SQL — the script file itself is clean bytes. Two measured
  manifestations on 16.15, both going away with one space (`:aid \gset`):
  with a constant `\set` value the run aborts rc 2 with a server-side
  `ERROR:  syntax error at or near ""` where the offending character is the
  control byte; with a function-computed value (`random_gaussian(...)`)
  the corruption **kills the process instead**: SIGABRT, rc 134, core dumped,
  `malloc(): invalid next size` on stderr and **nothing** from pgbench
  itself. Adjacency to a literal (`WHERE aid = 1\gset`) never breaks — but
  keep the whitespace everywhere.
- **Undefined variables pass through, they do not fail locally.** `SELECT
  :nosuchvar` ships `:nosuchvar` to the server and dies there:
  `ERROR:  syntax error at or near ":"`. The client never mentions the
  variable name — check that every `:name` is set before the first use.
- **SQL spans lines until `;`, a meta-command, or end of script.** A bare
  newline does not end a statement: an unterminated `SELECT ...` line
  followed by a second `SELECT 1` line was sent to the server as ONE query
  and died with `syntax error at or near "SELECT"` pointing at the second
  line (measured). Terminate statements with `;` like the built-in scripts
  do. `\gset` on its own line after the query also terminates it.
- **`\gset;` and a stray `\g` are parse-time refusals** (rc 1):
  `file.sql:1: invalid command in command "gset;"`. `\gset` on its own line
  after the query works.
- **Arithmetic failure aborts the client**: `\set x 1 / 0` prints
  `pgbench: error: division by zero`, then
  `client 0 aborted in command 0 (set) of script 0; evaluation of
  meta-command failed` and the whole run ends rc 2.
- **`--errors` does not exist on 16.15** (`unrecognized option`) — a client
  error aborts the run, period. `--max-tries=NUM` (default 1) exists for
  serialization/deadlock retries, which is why the header prints
  `maximum number of tries: 1`.

## Progress, rate limiting, and the lag/skipped machinery

`-P 1` prints `progress:` lines once a second (stderr). Their fields change
with the flags you pass:

```
progress: 1.0 s, 171.0 tps, lat 4.176 ms stddev 0.807, 0 failed, lag 0.099 ms, 35 skipped
```

- `lag` appears only with `-R` (throttled mode) — the
  `rate limit schedule lag`. `skipped` appears only when `--latency-limit` is
  also set. `--latency-limit` works **without** `-R` too (measured rc 0).
- **Skipped transactions are excluded from tps.** A run measured
  `actually processed: 617`, `skipped: 454 (42.390%)`, printed
  `tps = 309` over roughly 2 s: only the 617 that ran divide into the elapsed
  time. If you care about offered load, read processed + skipped.
- The rate is an average, not a per-second cap: measured attempts overshoot
  the nominal schedule (658 attempts against 600 nominal at `-R 200` over 3 s).
  Final statistics add
  `number of transactions above the 0.001 ms latency limit: 547/547
  (100.000%)` and `rate limit schedule lag: avg 0.082 (max 0.282) ms`.
- Per-transaction logging (`-l`) writes `pgbench_log.<pid>` into the **current
  working directory** (`--log-prefix` renames it). Line shape:
  `client_id transaction_no latency_us file_no epoch_seconds microseconds`
  — e.g. `0 1 6811 0 1796713470 929999`. `--sampling-rate=0.01` trims the
  log volume; `--aggregate-interval=NUM` rolls lines into per-window summaries.
- Both logging options **require `-l`**, refusal rc 1:
  `log aggregation is allowed only when actually logging transactions` /
  `log sampling (--sampling-rate) is allowed only when logging transactions
  (-l)`.
- `--random-seed` accepts `time`, `rand`, or an integer — pin it for
  reproducible runs.

## Version hygiene

- Measured on **16.15** (`pgbench (PostgreSQL) 16.15
  (Ubuntu 16.15-0ubuntu0.24.04.1)`, package `postgresql-16`; note that
  noble's distro feed has no `postgresql-contrib-16` — pgbench rides the
  server package). Version-coupled claims to re-measure on other majors: the
  `-i` drop-then-create behavior, both manifestations of the
  `\gset`-adjacency defect (the rc-2 control-byte syntax error and the
  heap-corruption SIGABRT), the SQL line-continuation rule, undefined-variable
  pass-through, the `--errors` absence, the `-t`/`-T`/`0` range refusals, the
  `default` builtin-name refusal, and `--partition-method`'s dependency on
  `--partitions`.
- Flag inventory quoted from `pgbench --help` on 16.15; refusal lines are
  verbatim measured stderr with paths elided.

## Recipes

These assume a PostgreSQL server reachable through the standard libpq
environment (`PGUSER`/`PGHOST`/`PGPORT`, e.g. a local trust-auth dev instance
with its socket directory in `PGHOST`) and `createdb`/`dropdb`/`psql` on
`PATH`. Every variable name is scratch; each recipe cleans up after itself.

### Recipe R1 — init at scale, prove the row-count formula

```bash
DB=pgbench_r1
psql -X -d postgres -c "DROP DATABASE IF EXISTS $DB"
psql -X -d postgres -c "CREATE DATABASE $DB"
pgbench -i -s 1 -q "$DB"
psql -XAt -d "$DB" -c "SELECT (SELECT count(*) FROM pgbench_branches), (SELECT count(*) FROM pgbench_tellers), (SELECT count(*) FROM pgbench_accounts)"
psql -X -d postgres -c "DROP DATABASE $DB"
```

Expected: `1|10|100000` — branches = s, tellers = 10s, accounts = 100000s.

### Recipe R2 — one run, and the stdout/stderr split on film

```bash
DB=pgbench_r2
psql -X -d postgres -c "DROP DATABASE IF EXISTS $DB"
psql -X -d postgres -c "CREATE DATABASE $DB"
pgbench -i -q "$DB"
pgbench -c 2 -t 5 "$DB" > /tmp/pgbench_r2.out 2> /tmp/pgbench_r2.err
echo "-- stdout --"; grep -E '^(tps|latency average|initial connection|transaction type)' /tmp/pgbench_r2.out
echo "-- stderr --"; cat /tmp/pgbench_r2.err
psql -X -d postgres -c "DROP DATABASE $DB"
rm -f /tmp/pgbench_r2.out /tmp/pgbench_r2.err
```

Expected: stdout holds the statistics block with
`tps = ... (without initial connection time)`; stderr holds exactly
`starting vacuum...end.` — the run noise streams separately from the numbers.

### Recipe R3 — the built-in roster, the "default" refusal, weighted mix

```bash
DB=pgbench_r3
psql -X -d postgres -c "DROP DATABASE IF EXISTS $DB"
psql -X -d postgres -c "CREATE DATABASE $DB"
pgbench -i -q "$DB"
pgbench -b list 2>&1 | grep -c '<builtin:'
pgbench --show-script default 2> /tmp/pgbench_r3.err
RC=$?
echo "refusal rc was $RC"                         # the refusal is rc 1 — expected, do not abort
grep 'no builtin script found' /tmp/pgbench_r3.err
pgbench --show-script tpcb-like 2>&1 | grep 'UPDATE pgbench_accounts'
pgbench -n -c 1 -t 6 -b select-only@2 -b simple-update@1 "$DB" | grep 'transaction type: multiple scripts'
rm -f /tmp/pgbench_r3.err
psql -X -d postgres -c "DROP DATABASE $DB"
```

Expected: three built-ins listed, `default` refused by name, `tpcb-like`
prints its four-statement transaction, and the weighted run reports
`transaction type: multiple scripts`.

### Recipe R4 — a custom script, the gset trap, and per-command timing

```bash
DB=pgbench_r4; S=/tmp/pgbench_r4.sql; BAD=/tmp/pgbench_r4_bad.sql
psql -X -d postgres -c "DROP DATABASE IF EXISTS $DB"
psql -X -d postgres -c "CREATE DATABASE $DB"
pgbench -i -q "$DB"
printf '\\set aid 1\nSELECT abalance FROM pgbench_accounts WHERE aid = :aid\\gset\nSELECT :abalance\n' > "$BAD"
pgbench -n -c 1 -t 1 -f "$BAD" "$DB" > /dev/null 2> /tmp/pgbench_r4.err
RC=$?
echo "bad-script rc was $RC"                                      # rc 2 — expected trap
grep 'syntax error' /tmp/pgbench_r4.err
sed 's/:aid\\gset/:aid \\gset/' "$BAD" > "$S"
pgbench -n -c 1 -t 3 -r -f "$S" "$DB" | grep -E 'statement latencies|failed transactions: 0'
psql -X -d postgres -c "DROP DATABASE $DB"
rm -f "$S" "$BAD" /tmp/pgbench_r4.err
```

Expected: the adjacent `\gset` aborts the run (rc 2) with the control-byte
syntax error; the same script with one space runs clean and `-r` shows
`statement latencies in milliseconds and failures:` with zero failures.
(The same defect with a function-computed `\set` value went further measured
— a core-dumped SIGABRT with no pgbench message at all — which is why the
recipe pins the constant-value shape: same defect, greppable failure.)

### Recipe R5 — progress, throttle lag, and skipped-transaction accounting

```bash
DB=pgbench_r5
psql -X -d postgres -c "DROP DATABASE IF EXISTS $DB"
psql -X -d postgres -c "CREATE DATABASE $DB"
pgbench -i -q "$DB"
pgbench -n -c 2 -T 2 -P 1 -R 200 --latency-limit 50 "$DB" 2> /tmp/pgbench_r5.err | grep 'latency average ='
grep -E 'progress: .*(lag|skipped)' /tmp/pgbench_r5.err | head -2
pgbench -n -c 2 -T 2 -R 2000 --latency-limit 0.001 "$DB" | grep -E 'transactions skipped|above the'
psql -X -d postgres -c "DROP DATABASE $DB"
rm -f /tmp/pgbench_r5.err
```

Expected: the throttled run's progress lines carry `lag`; the second run shows
`number of transactions skipped: N (...)` with N > 0 and the
`above the 0.0 ms latency limit` line — while tps still counts only the
processed ones.

### Recipe R6 — per-transaction logs, and the two logging refusals

```bash
DB=pgbench_r6; LOGD=/tmp/pgbench_r6_logs
psql -X -d postgres -c "DROP DATABASE IF EXISTS $DB"
psql -X -d postgres -c "CREATE DATABASE $DB"
pgbench -i -q "$DB"
mkdir -p "$LOGD" && cd "$LOGD"
pgbench -n -c 1 -t 2 -l "$DB" > /dev/null 2>&1
ls -1 pgbench_log.* 
head -1 pgbench_log.* | awk '{print NF}'                          # 6 columns
pgbench -n -c 1 -T 1 --aggregate-interval=1 "$DB" 2> /tmp/pgbench_r6.err
RC=$?
echo "refusal rc was $RC"                                         # rc 1 — expected, do not abort
grep 'log aggregation is allowed' /tmp/pgbench_r6.err
pgbench -n -c 1 -T 1 --sampling-rate=0.5 "$DB" 2>> /tmp/pgbench_r6.err
grep 'log sampling' /tmp/pgbench_r6.err
cd /; rm -rf "$LOGD" /tmp/pgbench_r6.err
psql -X -d postgres -c "DROP DATABASE $DB"
```

Expected: `pgbench_log.<pid>` appears in the current directory with six
space-separated columns; refusing to aggregate (or sample) without `-l` dies
rc 1 with the verbatim errors, proving the coupling.
