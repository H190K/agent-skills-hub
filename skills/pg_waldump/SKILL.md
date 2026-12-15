---
name: pg_waldump
version: 1.0.0
author: Hasan Albehadili
description: "Decode a PostgreSQL write-ahead log record by record — offline or live: crash timelines, FPI/rmgr accounting, archived segments by LSN. Use when you need to see what a cluster actually wrote. Measured on 16.16: the trailing-zeros pad law (scans past a shutdown checkpoint die rc 1 unless bounded at the checkpoint LSN), --limit <= 0 acts unlimited, block-data checksum catches tail damage but interior bytes slip through, strict filter grammars, 22 rmgr names, LSN-to-filename math."
---

# pg_waldump — record-level WAL reader, measured on 16.16

`pg_waldump` is the only stock tool that shows PostgreSQL WAL *record by record*:
resource manager, transaction id, LSN, prev-link and a decoded human description
per record. It connects to no server and writes nothing (one option family
exports page images instead of text), so it runs on a stopped data directory, an
archive directory, or the live `pg_wal` of a running cluster — with hard limits
spelled out below. It is the read-side sibling of `pg_controldata`,
`pg_checksums` and `pg_resetwal`: where the control-file pair tells you *where*
recovery must start, this tool tells you *what* is in the WAL between those
points. Everything here was measured live on the PostgreSQL 16.16 distro
toolchain (Ubuntu noble; `pg_waldump (PostgreSQL) 16.16
(Ubuntu 16.16-0ubuntu0.24.04.1)`) against scratch trust-auth clusters driven
through clean stops, dirty stops, live traffic, `pg_switch_wal()` padding and
byte-level offline damage. Flag surfaces are version-build bound — read
`--help` on your build before trusting anything you did not measure.

## Tool layout and install

`pg_waldump` ships in the **server** package (`postgresql-16`, under
`usr/lib/postgresql/16/bin/`), alongside `pg_controldata`, `pg_checksums`,
`pg_resetwal`, `initdb` and `pgbench`; `psql` ships in the client package.
Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
pg_waldump --version
```

The 16 manual page for this tool lives at `postgresql.org/docs/16/pgwaldump.html`
— no `app-` prefix, unlike the surrounding server applications (the `app-`
variant 404s, measured).

## Two invocation modes — and a start is never optional

`pg_waldump [OPTION]... [STARTSEG [ENDSEG]]`. With a `-p` directory there are
two distinct modes and they fail differently:

- **Positional segment window** — `pg_waldump -p DIR STARTSEG [ENDSEG]` where
  the arguments are 24-hex segment names. The window covers the named segment(s)
  (through ENDSEG's file when given).
- **LSN walk** — `pg_waldump -p DIR --start LSN [--end LSN]`. Measured behavior:
  the scan crosses segment boundaries it must cross (a `SWITCH` record is
  *decodable, non-fatal* mid-walk: a `--start` walk crossed from segment 1 into
  segment 2 in the lab) and keeps going until `--end`, a satisfied `--limit`, a
  `SWITCH` stop, or the trailing-pad death (below).

The path search: `-p` takes a WAL-segment directory *or* a directory containing
`./pg_wal` (passing the data directory itself works); with `-p` unset the search
is the current directory, then `./pg_wal`, then `$PGDATA/pg_wal`.

**A start is mandatory in directory mode.** Every directory scan tried without
`--start` or a positional segment failed the same way, `--stats` included:

```
pg_waldump: error: no start WAL location given
pg_waldump: hint: Try "pg_waldump --help" for more information.
```

rc 1. This kills the instinctive `pg_waldump -p data/pg_wal --stats` one-liner.
The minimal working full-cluster read needs a start anchor — see the pad-law
section for the safe anchors.

### LSN → filename math (two measured cross-checks)

At the default 16 MB segment size a segment file name is
`%08X(timeline) %08X(LSN>>32) %08X((LSN low32)>>24)`:

- `0/300F648` → `000000010000000000000003` (`0x300F648 >> 24 = 3`) — and that is
  exactly the `REDO WAL file` `pg_controldata` reports for the same cluster.
- `0/70000000` → `...000070`; `abc/1234` is *accepted* by the LSN parser (hex is
  lenient, no lowercase validation) and looks up `0000000100000ABC00000000`,
  which fails `could not find file` — the parser never rejects the offset digits.
- `--timeline 2` on a timeline-1 directory does not produce a special error; it
  just names the wrong first file: `could not find file
  "000000020000000000000003"`.

Reverse anchor (verified against `pg_controldata`): `Latest checkpoint's REDO
location: 0/300F648` ↔ `Latest checkpoint's REDO WAL file:
000000010000000000000003`, and `pg_waldump -p DIR --start 0/300F648 --limit 1`
decodes exactly that cluster's shutdown checkpoint.

The first record of a used segment sits at offset `0x28` (long page header)
measured (`lsn: 0/03000028`).

## Record line anatomy

```
rmgr: Heap        len (rec/tot):    211/   211, tx:        736, lsn: 0/03000088, prev 0/03000058, desc: INSERT off: 16, flags: 0x00, blkref #0: rel 1663/5/1247 blk 14
```

- `len (rec/tot)` = record data length / total including block-ref images; a
  blkref carrying a full-page image gets a `FPW` suffix inline.
- `tx:` is the transaction id; background work (VACUUM, freeze, visibility)
  shows `tx: 0`.
- Block references name the relation `rel tablespace/db/filenode` and block; a
  non-main fork is named inline (`blkref #0: rel 1663/5/16384 fork vm blk 0`).
- `-b/--bkp-details` splits every blkref onto its own tab-indented continuation
  line, which is where the FPI hole data lives:

```
rmgr: Heap        len (rec/tot):     54/  2582, tx:        736, lsn: 0/03000508, prev 0/030004C0, desc: INSERT off: 2, flags: 0x01
\tblkref #0: rel 1663/5/1259 fork main blk 6 (FPW); hole: offset: 344, length: 5664
```

- `-F/--fullpage` (`-w`) filters to records containing an FPI — pair it with
  `--save-fullpage` (below).
- Descriptions decode per record type on this build, for example `INSERT`,
  `UPDATE old_xmax: N, old_off: N ...`, `COMMIT <timestamp>` (plus `; inval
  msgs: ...` when there are catalog invalidations), `SWITCH`,
  `CHECKPOINT_SHUTDOWN redo 0/300F648; tli 1; ... ; shutdown`,
  `CHECKPOINT_ONLINE`, `Storage CREATE base/5/16395`, `Standby LOCK xid ... db 5
  rel ...`, `Heap2 PRUNE/VACUUM/VISIBLE/FREEZE_PAGE/MULTI_INSERT`,
  `Btree INSERT_LEAF/VACUUM`.

Resource managers: `--rmgr=list` prints the 22 valid names (measured):
XLOG, Transaction, Storage, CLOG, Database, Tablespace, MultiXact, RelMap,
Standby, Heap2, Heap, Btree, Hash, Gin, Gist, Sequence, SPGist, BRIN, CommitTs,
ReplicationOrigin, Generic, LogicalMessage. An unknown name is refused up front:
`resource manager "Bogus" does not exist` + hint, rc 1. Valid forks are
`main fsm vm init`; anything else: `invalid fork name: "bogus"` + hint, rc 1.

### Filter grammar, measured

- `--relation T/D/R`: tablespace/database/relfilenode OIDs, e.g. `1663/5/16384`
  (from `psql: SELECT pg_relation_filepath('t')` → `base/5/16384`). A malformed
  value is refused with detail: `invalid relation specification: "999999/999999999/0"`
  + `pg_waldump: detail: Expecting "tablespace OID/database OID/relation
  filenode".` + hint, rc 1. A match includes records touching the relation on
  **any** fork (VM-fork VISIBLE records matched a plain `-R` in the lab).
- `--block N` is only meaningful with `--relation`: without it, `option
  -B/--block requires option -R/--relation to be specified` + hint, rc 1; with
  it, a record matches when *any* of its block references touches that block
  (`-B 99` matched via `blkref #1` in the lab).
- `--xid XID`: exact transaction id; non-numeric → `invalid transaction ID
  specification: "..."` + hint, rc 1. Grab an id in-band:
  `psql -qAtc "BEGIN; DELETE FROM t WHERE i=1; SELECT txid_current(); COMMIT;"`
  prints [`DELETE 1`, the xid, `COMMIT`] on three lines — the value is line 2.
- LSN values parse as `XX/YYYYYYYY` hex; garbage after the slash fails parse
  (`invalid WAL location: "0/zzzz"` + hint, rc 1) but over-long or case-weird
  hex silently becomes a segment name to look up (see the math above).

## `--stats` and `--stats=record`

`--stats` replaces record output with a per-resource-manager table over the
scanned range, and the banner reports the *effective* extent (the first record's
LSN, not your `--start`):

```
WAL statistics between 0/3000028 and 0/300F648:
Type  N  (%)  Record size  (%)  FPI size  (%)  Combined size  (%)
...
Heap2  150  ( 49.83)  10044 ( 49.60)  15572 ( 37.75)  25616 ( 41.65)
...
Total  301  20248 [32.92%]  41252 [67.08%]  61500 [100%]
```

- Plain `--stats` prints all 22 rows including zero-count ones; `--stats=record`
  collapses zero rows and splits each row by record subtype (`Btree/INSERT_LEAF
  31`, `Heap2/VISIBLE 141`, `XLOG/CHECKPOINT_ONLINE 1`, ...).
- Totals split record bytes vs FPI bytes — that is the quick "how much of this
  WAL is full-page images" answer (`Total 301 ... 20248 [32.92%] 41252
  [67.08%]` in the lab, a vacuum-heavy range).
- Columns are fixed-width; grep ranges with `[[:space:]]+`, never hand-typed
  padding.

## The trailing-zeros pad law (the headline trap)

Three kinds of zero-padding sit in real WAL: every `pg_switch_wal()`-padded
segment tail, the tail of the final segment on a **cleanly shut down** cluster
(after the last `CHECKPOINT_SHUTDOWN` record), and the in-progress page of a
**live** or **dirty-stopped** cluster. Reading behavior, measured:

- The reader stops **cleanly, rc 0** at a `desc: SWITCH` record or wherever a
  `--limit` is satisfied *earlier than the pad*.
- Any read forced **past a non-switch zero pad** dies:
  `error in WAL record at <last-good>: invalid record length at <after>:
  expected at least 24, got 0`, rc 1. In the lab this killed: unbounded
  `--start` walks on a clean-shutdown cluster; every filtered scan (`--rmgr`,
  `--xid`, `-R`, `-w`, `--stats`) because filters must scan to the end; windows
  whose segment contains the pad (including positional `STARTSEG ENDSEG` over a
  switched/shut-down history); `--end` set beyond the last record; and
  `--limit` values *larger than the records that remain* (a `--limit 30` against
  a 21-record live segment still died hunting for more). Only a satisfied limit
  saves you — an unmet one does not make the reader lenient at the pad.
- Even an exact-start scan reads on: `--start <record LSN>` decodes the record
  at that LSN and keeps hunting — without `--limit` an exact-checkpoint-start
  scan prints the checkpoint then dies at the following pad (measured rc 1 with
  1 line of stdout); the same command with `--limit 1` stops rc 0.
- `--end` semantics measured three ways: a record whose LSN equals `--end` is
  **not** decoded (an `--end` at the shutdown checkpoint's start excludes it;
  `--end` at its end included it); a zero-width range (`--start == --end`) is an
  error, not an empty run: `could not find a valid record after <LSN>`; and an
  `--end` below the first record degenerates to a full-directory walk that dies
  at the pad — do not treat `--end` as a hard clamp.

**Safe recipes for a stopped, cleanly shut down cluster** (the values come free
from `pg_controldata`):

- Full history minus the shutdown record:
  `pg_waldump -p DIR --start <seg-begin LSN> --end <Latest checkpoint location>`
  — rc 0, bounded, and the boundary is exactly at a real record boundary.
- The shutdown record itself:
  `pg_waldump -p DIR --start <Latest checkpoint location> --limit 1` — rc 0,
  decodes `CHECKPOINT_SHUTDOWN ...` and nothing else.
- Any bounded range inside the used WAL: rc 0.
- A satisfied `--limit`: rc 0 (see above for the unmet case).

## What damage it does and does not see

Damage detection is structural **plus** the per-record resource-manager data
checksum over block data — and neither is exhaustive. Measured on single-segment
copies with bounded scans:

- A `0xFF` written 12 bytes before a record's end hits the checked region and
  dies: `error in WAL record at <r>: incorrect resource manager data checksum in
  record at <lsn>`, rc 1. Block-data damage is loud.
- A `0xFF` written 48 bytes into a plain (no-FPI) 81-byte `UPDATE` record on the
  lab cluster decoded **silently**: rc 0, output identical to the pristine copy.
  Interior damage outside the checked regions can still slip through — a clean
  pg_waldump run is a read, not an integrity verdict. Pair with the
  `pg_checksums` / `pg_amcheck` skills for content-level checks.
- A `0xFF` at byte 4 of the segment (page-header `xlp_info`) did **not** fail at
  the damaged byte: records across the damaged page still decoded, and the
  failure surfaced at the **next 8192-byte boundary** as `error in WAL record at
  <r>: out-of-sequence timeline ID 1 (after 255) in WAL segment <name>, LSN
  <lsn>, offset 8192`, rc 1. Header damage reports late, with the page offset in
  the message.

## Error shapes worth knowing

All errors go to stderr with `pg_waldump: error:` / `detail:` / `hint:` lines;
measured rc is 0 or 1 for everything (successes, refusals, bad usage; docs list
no exit codes for this tool):

| Condition | rc | Shape on stderr |
| --- | --- | --- |
| success (bounded scan, satisfied limit, switch stop) | 0 | records/stats on stdout |
| directory scan without a start | 1 | `no start WAL location given` + hint |
| positional name not resolvable | 1 | `could not locate WAL file "<name>"` |
| next-segment lookup mid-scan fails (recycled/absent, wrong timeline, garbage LSN-derived name) | 1 | `could not find file "<name>"` |
| directory with no segment-shaped files | 1 | `could not find any WAL file` |
| no records where scanning starts / zero-width range | 1 | `could not find a valid record after <LSN>` |
| read forced past a zero pad | 1 | `error in WAL record at R: invalid record length at A: expected at least 24, got 0` |
| record-tail damage in block data | 1 | `error in WAL record at R: incorrect resource manager data checksum in record at L` |
| page-header damage | 1 | `... out-of-sequence timeline ID 1 (after 255) ... offset 8192` |
| missing directory | 1 | `could not open directory "<d>": No such file or directory` |
| empty positional argument | 1 | `could not read file "": Is a directory` |
| unparseable LSN | 1 | `invalid WAL location: "0/zzzz"` + hint |
| bad rmgr / fork / relation / xid / block-in-`-R`-less | 1 | shapes in the filter section, each + hint |

`-q/--quiet` suppresses the stdout payload (a bounded quiet run: zero lines,
rc 0); errors still print.

## Live clusters, archives, and files it ignores

- Scanning a **live** `pg_wal` decodes the archived part and dies at the
  in-progress tail with the pad signature (rc 1). The tail is *dynamic*: in the
  lab the server's next commit landed exactly on the LSN where the previous scan
  had died — a rescan crossed it and delivered the new records. For live
  watching use `--follow` (measured: it waits at end-of-WAL instead of exiting —
  a 5-second timeout wrap still killed it at rc 124, i.e. it was still
  scanning), but know that a concurrent checkpoint recycling the segment being
  read kills it with `could not find file` rc 1 (measured once).
- Segments appear, vanish and reappear around checkpoints (`wal_keep_size 0`
  removed the first two segments under the lab's switches); anchoring scans on a
  stale `ls` is a race — re-list the directory at scan time.
- `.gz` copies, `.backup` files and `.partial` files are **invisible** to this
  build: a directory containing only those fails with `could not find any WAL
  file` rc 1, and naming a segment that exists only as `.partial` fails with
  `could not locate WAL file` rc 1 (there is no `--partial` flag on this build).
  `archive_status/` subdirectories are skipped by every scan.
- `--save-fullpage=DIR` (present on this 16.16 build) writes one 8 KB page
  image per FPI, named e.g. `00000001-00000000-03000508.1663.5.1259.6_main`
  (timeline, segment, LSN, tablespace, database, relfilenode, block, fork — a
  `_vm` variant was also saved). Note the interaction with the pad law: a scan
  that later hits a pad still exits rc 1 but the files it saved up to that point
  remain; re-run bounded for a clean rc 0 (9 files saved in the lab's FPI-heavy
  segment, identical set after the bounded retry).

## Related skills

- `pg_controldata` reads `pg_control` — its `Latest checkpoint location` and
  `REDO WAL file` are the safe anchors for the scans above.
- `pg_checksums` verifies page checksums offline (different layer: data pages,
  not WAL records).
- `pg_resetwal` rewrites WAL — read this skill first, then never.
- `pg_amcheck` checks indexes/heap through a live server; `pg-rewind` resyncs a
  diverged standby; `pg-basebackup`/`pg-dump` make the copies; `psql` is how you
  generate the traffic.

## Recipes

All recipes are standalone bash; recipe 1 builds the toolchain every recipe
re-anchors (`pg_waldump` needs no server, recipes 2-5 spin scratch clusters to
have real WAL to read). Ports 5613-5616 are arbitrary; change freely. Any
expected-failure step captures its rc before asserting (a failing rc is the
signal, never an abort).

### 1. Build the toolchain without root

```bash
set -e
W=$(mktemp -d); cd "$W"
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export PGROOT="$W/pgroot"
export LD_LIBRARY_PATH="$PGROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT/usr/lib/postgresql/16/bin:$PATH"
pg_waldump --version
mkdir -p "$HOME/.cache/pg-16-toolchain"
cp -a pgroot/. "$HOME/.cache/pg-16-toolchain/"
echo "toolchain cached in \$HOME/.cache/pg-16-toolchain"
```

### 2. Lab cluster, first records, bounded stats

```bash
set -e
PGROOT="$HOME/.cache/pg-16-toolchain"
export LD_LIBRARY_PATH="$PGROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT/usr/lib/postgresql/16/bin:$PATH"
W=$(mktemp -d); SOCK="$W/sock"; mkdir -p "$SOCK"
initdb -D "$W/c" --auth=trust -U probe >/dev/null 2>&1
pg_ctl -D "$W/c" -l "$W/log" -o "-p 5613 -k $SOCK -c checkpoint_timeout=2min" -w start >/dev/null 2>&1
P(){ psql -qAt -h "$SOCK" -p 5613 -U probe -d postgres "$@"; }
P -c "CREATE TABLE t(i bigint PRIMARY KEY, s text)"
P -c "INSERT INTO t SELECT g, md5(g::text) FROM generate_series(1,15000) g"
P -c "UPDATE t SET s='u'||i WHERE i <= 80" >/dev/null
P -c "CHECKPOINT" >/dev/null
P -c "VACUUM t" >/dev/null
P -c "SELECT pg_switch_wal()" >/dev/null
P -c "CREATE TABLE u(a int)" >/dev/null
pg_ctl -D "$W/c" -m fast -w stop >/dev/null 2>&1
SEG=$(ls "$W/c/pg_wal" | grep -E '^[0-9A-F]{24}$' | sort | head -1)
START="$(printf '%X' $((16#${SEG:8:8})))$(printf '/%08X' $(( (16#${SEG:16:8} << 24) )))"
pg_waldump -p "$W/c/pg_wal" "$SEG" --limit 5 | head -5 | grep -E '^rmgr: [[:space:]]?[A-Za-z2]+[[:space:]]+len \(rec/tot\):[[:space:]]+[0-9]+/'
END=$(pg_controldata "$W/c" | awk -F": *" '/Latest checkpoint location/{print $2}')
pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" --stats > "$W/stats.txt"
grep -E '^WAL statistics between 0/[0-9A-F]+ and ' "$W/stats.txt"
grep -E '^Heap2[[:space:]]+[0-9]+[[:space:]]+\(' "$W/stats.txt"
grep -E '^Total[[:space:]]+[0-9]+[[:space:]]+[0-9]+ \[' "$W/stats.txt"
pg_waldump -p "$W/c/pg_wal" "$SEG" --limit 1 | grep -E 'lsn: [0-9A-F]+/[0-9A-F]+028'
echo "recipe 2 ok"
```

### 3. Filters: rmgr list, xid, relation, and every refusal shape

```bash
set -e
PGROOT="$HOME/.cache/pg-16-toolchain"
export LD_LIBRARY_PATH="$PGROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT/usr/lib/postgresql/16/bin:$PATH"
W=$(mktemp -d); SOCK="$W/sock"; mkdir -p "$SOCK"
initdb -D "$W/c" --auth=trust -U probe >/dev/null 2>&1
pg_ctl -D "$W/c" -l "$W/log" -o "-p 5614 -k $SOCK" -w start >/dev/null 2>&1
P(){ psql -qAt -h "$SOCK" -p 5614 -U probe -d postgres "$@"; }
P -c "CREATE TABLE t(i int, s text)" >/dev/null
P -c "INSERT INTO t VALUES (1,'a'),(2,'b')" >/dev/null
XID=$(P -c "BEGIN; INSERT INTO t VALUES (3,'xid-hunt'); SELECT txid_current(); COMMIT;" | tail -1)
RFN=$(P -c "SELECT pg_relation_filepath('t')")
pg_ctl -D "$W/c" -m fast -w stop >/dev/null 2>&1
SEG=$(ls "$W/c/pg_wal" | grep -E '^[0-9A-F]{24}$' | sort | head -1)
START="$(printf '%X' $((16#${SEG:8:8})))$(printf '/%08X' $(( (16#${SEG:16:8} << 24) )))"
END=$(pg_controldata "$W/c" | awk -F": *" '/Latest checkpoint location/{print $2}')
pg_waldump -p "$W/c/pg_wal" "$SEG" --rmgr=list | sort > "$W/rmgr.txt"
for n in XLOG Heap Heap2 Btree Transaction Standby; do grep -qx "$n" "$W/rmgr.txt"; done
OUT=$(pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" --rmgr=Heap)
echo "$OUT" | head -1 | grep -E '^rmgr: Heap[[:space:]]+len \(rec/tot\):'
OUT=$(pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" --xid="$XID")
echo "$OUT" | grep -E 'tx:[[:space:]]+ *'"$XID"','
TDT="1663/$(echo "$RFN" | cut -d/ -f2)/$(echo "$RFN" | cut -d/ -f3)"
RCOUNT=$(pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" --relation="$TDT" | wc -l)
[ "$RCOUNT" -gt 0 ]
pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" --relation="$TDT" --block=0 >/dev/null
RC=0; pg_waldump -p "$W/c/pg_wal" --start "$START" --rmgr=Bogus >/dev/null 2>"$W/e1" || RC=$?
[ "$RC" -eq 1 ] && grep -E 'resource manager "Bogus" does not exist' "$W/e1"
RC=0; pg_waldump -p "$W/c/pg_wal" --start "$START" --fork=bogus >/dev/null 2>"$W/e2" || RC=$?
[ "$RC" -eq 1 ] && grep -E 'invalid fork name' "$W/e2"
RC=0; pg_waldump -p "$W/c/pg_wal" --start "$START" --block=0 >/dev/null 2>"$W/e3" || RC=$?
[ "$RC" -eq 1 ] && grep -E 'requires option -R' "$W/e3"
L0=$(pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" --limit 0 | wc -l)
LN=$(pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" | wc -l)
[ "$L0" -eq "$LN" ]
echo "recipe 3 ok"
```

### 4. The pad law: measure the death, apply the remedy

```bash
set -e
PGROOT="$HOME/.cache/pg-16-toolchain"
export LD_LIBRARY_PATH="$PGROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT/usr/lib/postgresql/16/bin:$PATH"
W=$(mktemp -d); SOCK="$W/sock"; mkdir -p "$SOCK"
initdb -D "$W/c" --auth=trust -U probe >/dev/null 2>&1
pg_ctl -D "$W/c" -l "$W/log" -o "-p 5615 -k $SOCK" -w start >/dev/null 2>&1
psql -qAt -h "$SOCK" -p 5615 -U probe -d postgres -c "CREATE TABLE t(i int); INSERT INTO t VALUES (1)" >/dev/null
SEG=$(ls "$W/c/pg_wal" | grep -E '^[0-9A-F]{24}$' | sort | head -1)
pg_ctl -D "$W/c" -m fast -w stop >/dev/null 2>&1
START="$(printf '%X' $((16#${SEG:8:8})))$(printf '/%08X' $(( (16#${SEG:16:8} << 24) )))"
RC=0; pg_waldump -p "$W/c/pg_wal" --start "$START" >/dev/null 2>"$W/pad.err" || RC=$?
[ "$RC" -eq 1 ]
grep -E 'invalid record length at 0/[0-9A-F]+: expected at least 24, got 0' "$W/pad.err"
END=$(pg_controldata "$W/c" | awk -F": *" '/Latest checkpoint location/{print $2}')
pg_waldump -p "$W/c/pg_wal" --start "$START" --end "$END" > "$W/bounded.txt"
[ "$(wc -l <"$W/bounded.txt")" -gt 0 ]
[ "$(grep -cF "lsn: $END," "$W/bounded.txt")" -eq 0 ]
pg_waldump -p "$W/c/pg_wal" --start "$END" --limit 1 | grep -F 'CHECKPOINT_SHUTDOWN'
echo "recipe 4 ok: unbounded dies rc 1, bounded rc 0, shutdown record isolated"
```

### 5. Damage lab: loud header, loud block-data tail

```bash
set -e
PGROOT="$HOME/.cache/pg-16-toolchain"
export LD_LIBRARY_PATH="$PGROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT/usr/lib/postgresql/16/bin:$PATH"
W=$(mktemp -d); SOCK="$W/sock"; mkdir -p "$SOCK"
initdb -D "$W/c" --auth=trust -U probe >/dev/null 2>&1
pg_ctl -D "$W/c" -l "$W/log" -o "-p 5616 -k $SOCK" -w start >/dev/null 2>&1
psql -qAt -h "$SOCK" -p 5616 -U probe -d postgres -c "CREATE TABLE t(i int primary key, s text); INSERT INTO t SELECT g, md5(g::text) FROM generate_series(1,400) g" >/dev/null
pg_ctl -D "$W/c" -m fast -w stop >/dev/null 2>&1
SEG=$(ls "$W/c/pg_wal" | grep -E '^[0-9A-F]{24}$' | sort | head -1)
START="$(printf '%X' $((16#${SEG:8:8})))$(printf '/%08X' $(( (16#${SEG:16:8} << 24) )))"
CP=$(pg_controldata "$W/c" | awk -F": *" '/Latest checkpoint location/{print $2}')
S="$W/segdir"; mkdir -p "$S"; cp "$W/c/pg_wal/$SEG" "$S/"
pg_waldump -p "$S" --start "$START" --end "$CP" > "$W/pristine.txt"
N=$(wc -l <"$W/pristine.txt"); [ "$N" -gt 0 ]
DLINE=$(grep -m1 'desc: INSERT' "$W/pristine.txt")
FLSN=$(printf '%s' "$DLINE" | grep -oE 'lsn: [0-9A-F]+/[0-9A-F]+' | awk '{print $2}')
PAIR=$(printf '%s' "$DLINE" | grep -oE 'len \(rec/tot\):[[:space:]]+[0-9]+/[[:space:]]+[0-9]+')
DTOT=$(printf '%s' "$PAIR" | sed -E 's/.*\/[[:space:]]*//' | tr -d ' ')
OFF=$(( (16#${FLSN#*/}) & 0xFFFFFF ))
printf '\xff' | dd of="$S/$SEG" bs=1 seek=$((OFF + DTOT - 12)) conv=notrunc status=none
RC=0; pg_waldump -p "$S" --start "$START" --end "$CP" >/dev/null 2>"$W/dmg.err" || RC=$?
[ "$RC" -eq 1 ]
grep -E 'incorrect resource manager data checksum in record at 0/[0-9A-F]+' "$W/dmg.err"
S2="$W/hdrdir"; mkdir -p "$S2"; cp "$W/c/pg_wal/$SEG" "$S2/"
printf '\xff' | dd of="$S2/$SEG" bs=1 seek=4 conv=notrunc status=none
RC=0; pg_waldump -p "$S2" --start "$START" --end "$CP" >/dev/null 2>"$W/hdr.err" || RC=$?
[ "$RC" -eq 1 ]
grep -E 'out-of-sequence timeline ID [0-9]+ \(after [0-9]+\) in WAL segment [0-9A-F]+, LSN 0/[0-9A-F]+, offset 8192' "$W/hdr.err"
echo "recipe 5 ok: record-tail damage rc 1 rmgr-data-checksum, header damage rc 1 at offset 8192"
```
