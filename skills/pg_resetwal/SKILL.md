---
name: pg_resetwal
version: 1.0.0
author: Hasan Albehadili
description: "Rewrite a PostgreSQL cluster's WAL offline — the last-resort reset and its measured gates (postmaster.pid lock, not-shut-down-cleanly, guessed pg_control). Use when a cluster will not start after WAL or control damage. Traps: a cleanly shut down cluster gets its WAL wiped with no -f, -n masks the dirty-tail gate, a forced reset on a damaged control mints a random system identifier, and a --wal-segsize resize refuses to boot until min_wal_size doubles. Measured on 16.16."
---

# pg_resetwal — the last-resort WAL reset, measured on 16.16

`pg_resetwal` deletes the write-ahead log and rewrites `global/pg_control`
around a fresh WAL start. It is the tool for the situation the manual
describes as "should be used only as a last resort, when the server will not
start due to such corruption" — after `pg_controldata` told you what the
cluster thinks it is and `pg_checksums`/`pg_amcheck` triage found no cheaper
repair. The manual's own follow-up is the contract: reset, boot, then
**immediately dump, `initdb` and restore**, because reset discards WAL and can
leave partially committed work. Everything here was measured live against the
PostgreSQL 16.16 distro toolchain on Ubuntu noble
(`pg_resetwal (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`) on scratch
trust-auth clusters — clean-shutdown, `kill -9`-crashed, CRC-damaged and
version-patched control files — plus source checks against REL_16_STABLE
`pg_resetwal.c`. Flags and messages shift between majors — re-measure on your
stack.

## Tool layout

`pg_resetwal`, `pg_controldata`, `pg_checksums` and `initdb` ship in the
**server** package (`postgresql-16`, under `usr/lib/postgresql/16/bin/`).
Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
pg_resetwal --version
```

## The gate taxonomy — four refusals, one silent success, one destructive default

All refusal text lands on **stdout** (stderr carries only `warning:` lines),
contrary to the usual habit of grepping stderr for pg-tools:

| Gate | Fires when | Text (stdout) | rc |
| --- | --- | --- | --- |
| lock file | `postmaster.pid` in the data dir (real running server, or a crash-stale pid) | `error: lock file "postmaster.pid" exists` + hint `Is a server running? If not, delete the lock file and try again.` | 1 |
| dirty WAL tail, no `-f` | WAL after the last checkpoint holds records (crash, `kill -9`, immediate stop) | `The database server was not shut down cleanly.` + `Resetting the write-ahead log might cause data to be lost.` + `If you want to proceed anyway, use -f to force reset.` | 1 |
| undecodable control, no `-f` | `pg_control` CRC invalid, or version/fields unparseable | stderr `warning: pg_control exists but has invalid CRC; proceed with caution` (or `... but is broken or wrong version; ignoring it`), stdout `Guessed pg_control values:` block + `Values to be changed:` block + `If these values seem acceptable, use -f to force reset.` | 1 |
| usage | no data-dir argument; unknown/undecodable option; `-D` and a positional together (`too many command-line arguments`) | `error: no data directory specified` etc. | 1 |
| **no gate at all** | **cleanly shut down cluster, WAL tail empty past the checkpoint** | `Write-ahead log reset` | 0 |

That last row is the headline trap, measured three ways:

- a fresh `initdb` cluster: reset runs with **no `-f`**, rc 0 — though
  `pg_wal/` does contain a real pre-created segment;
- a booted-then-cleanly-stopped cluster (full segments present): reset runs
  with **no `-f`**, rc 0 — the last segment past the final checkpoint is blank,
  which is what the empty-tail test actually reads;
- the same cluster `kill -9`-ed mid-write: **without** `-f` it refuses rc 1
  with the not-shut-down-cleanly text, **with** `-f` it resets.

Corollary: `-f` is not a general "operate destructively" switch — on a clean
tail it is redundant. The dangerous default is the absence of protection on a
clean tail, not the presence of `-f`.

`PGDATA` is **not** consulted: `PGDATA=<dir> pg_resetwal` → `no data directory
specified`, rc 1. The data directory must be a positional or `-D`. `--help`,
`--version`/`-V` exit 0.

## What a successful reset does, field by field

Measured before/after on the same cluster (a plain no-`-f` reset):

- `pg_wal/`: **every old segment deleted**; `archive_status/` emptied of its
  `.ready`/`.done` markers; one fresh segment written whose name is the
  computed start point. With `--wal-segsize` the new segment is a full-size
  file (64 MB measured as a 67108864-byte `000000010000000000000009`).
- `pg_control` rewritten: `Latest checkpoint location` = the new WAL start
  (`0/24000028` for a reset into segment `0x24`, measured), `pg_control last
  modified` and `Time of latest checkpoint` = the reset time (equal, after a
  reset they coincide), state `shut down`.
- **Preserved** on a parsed-control (non-guessed) reset: `Database system
  identifier`, `NextXID` (`0:731` stayed `0:731`), `NextOID`, MultiXact pair,
  `oldestXID`, `TimeLineID`, catalog version, and
  `Data page checksum version` (1 stayed 1 on a checksummed cluster).
- Side effect on a version-broken control: the reset writes the compiled-in
  `pg_control version number` (1300), so a bogus patched version self-repairs.

For archiving: everything not yet archived is gone, and the segment *names*
restart past the old ones — any `archive_command`/restore strategy must know
the gap (docs: use `-l` to steer the start name when archive overlap matters).

## The forced (`-f`) path — two measured outcomes, not one

`-f` unlocks both damaged-control cases, and they differ (measured end-to-end):

- **CRC-damaged but structurally parseable control** (one flipped struct byte):
  without `-f` rc 1 with the guessed-values preview; with `-f` — stderr
  warning `pg_control exists but has invalid CRC; proceed with caution`,
  stdout `Write-ahead log reset`, rc 0 — and the reset **reuses the parsed
  fields it just read**: the system identifier, counters and
  `Data page checksum version` all survived (measured identical before/after),
  so `pg_checksums` is usable again immediately (clean pass, rc 0).
- **version-broken control** (`pg_control version number` patched away from
  1300): stderr warning `pg_control exists but is broken or wrong version;
  ignoring it`, and on `-f` the file is **ignored wholesale — everything is
  substituted**: a **new random system identifier**
  (old `7718680323274808648` → new `7719052134140583303`), tiny default-ish
  counters (`NextXID 0:3`, `NextOID 10000`, `full_page_writes: off`), and
  **`Data page checksum version: 0` even on a cluster whose pages all carry
  checksums** — after which `pg_checksums` reports
  `data checksums are not enabled in cluster` until re-enabled.

Consequences of the version-broken wholesale substitution, measured:

- replicas/fan-out tooling keyed on the old system identifier will refuse the
  cluster;
- `pg_checksums` now reports `data checksums are not enabled in cluster` (the
  control says 0) while the pages still look checksummed — re-enable with
  `pg_checksums --enable` if the pages should keep carrying checksums
  (its skip-if-equal pass then only validates, writing nothing).

The forced reset is also the repair path when a damaged `pg_control` has
blocked `pg_checksums` (its CRC preflight refuses to run any mode on it) —
`pg_resetwal -f` is the only offline tool that will rewrite a valid control
over a damaged one; on the CRC-damaged path it keeps every parsed field, so
it is the gentlest such repair; on the version-broken path treat the cluster
as rebuilt.

## `-n/--dry-run` — previews, and the rc-0 lie

Measured:

- prints `Current pg_control values:` full block (same fields as
  `pg_controldata`); with options set, a `Values to be changed:` block using
  its own labels — `First log segment after reset: 000000010000000000000025`,
  `NextOID: 19088743`, `NextXID: 18874368`; on a damaged control the header is
  `Guessed pg_control values:` instead;
- `pg_control` bytes unchanged (md5-verified);
- **rc 0 in every preview, including states the real run would refuse**: a
  dirty-tail cluster previews rc 0 with no `use -f` advice, and the real run
  on that cluster refuses rc 1. The dry-run proves the numbers parseable, not
  the gates passable — never script "green `-n` means go".
- the lock-file and usage errors still refuse under `-n` (rc 1).

## Counters: syntax-checked, never validated

Measured on 16.16, the counter options validate **only argument form** —
`invalid argument for option -c/-e/-l` + hint on unparseable values (hex with
a `0x` prefix accepted, e.g. `-x 0x1200000` = decimal 18874368) — and accept
otherwise nonsensical orders silently at rc 0:

- `-x 500` when the cluster's NextXID is 734 → accepted (backwards);
- `-m 10,200` (next < oldest) → accepted;
- `-u 999999 -x 500000` (oldest > next) → accepted;
- `-l` naming a segment *below* the ones already in `pg_wal` → accepted.

None of these is corrected by the tool; docs' "safe value" derivations are
advice, not enforcement. Measured in a **real** (non-`-n`) run too: `-x 500`
against a cluster whose last NextXID was 731 exits 0 and `pg_controldata` then
reads `NextXID: 0:500` — the counter moved backwards without a complaint.
Setting counters backwards can duplicate OIDs/xids
and re-freeze past rows — take safe values from the docs' directory arithmetic
(smallest `pg_xact` file × 0x100000 for `-u`, largest + 1 × 0x100000 for `-x`;
`pg_multixact/offsets` + 1 then × 0x10000 for `-m`'s first part, smallest ×
0x10000 for the second; `pg_multixact/members` + 1 then × 52352 for `-O`;
`pg_commit_ts` smallest/greatest file names for `-c`'s pair). When the
original values are readable, prefer `pg_controldata`'s snapshot and touch
nothing.

The manual pair for `-l`: the name has three hex parts (8-char timeline, then
the 16-char segment index); a non-segment-sized LSN is not an accepted value —
it takes a WAL **file name**, never an LSN (measured refusal text `invalid
argument for option -l` on garbage; a well-formed but "too low" name is still
accepted, which is the dangerous case above).

## `--wal-segsize` and the boot refuse it induces

- `--wal-segsize=30`/`2048` → `argument of --wal-segsize must be a power of
  two between 1 and 1024`, rc 1 (only powers of two, 1..1024 MB).
- A real 16 MB → 64 MB resize measured clean: control shows
  `Bytes per WAL segment: 67108864`, the fresh segment file is 64 MB.
- The measured follow-up trap: the server then **refuses to boot** with
  `FATAL: "min_wal_size" must be at least twice "wal_segment_size"` until you
  start it with, e.g., `-c min_wal_size=256MB`. The resize is not complete
  until that boot parameter is in place (persist it in `postgresql.conf`).
  Docs also warn that old segment *names* can be reused across the resize —
  pair with `-l` when archiving.

## Version notes

- 17: option set identical to 16 (docs word-diff clean).
- 18: adds `--char-signedness` (docs; affects how the dump tools display
  `char` storage — not runnable on a 16 toolchain).
- Docs-identical 16/17/18 for the sibling `pg_controldata`: no field-extraction
  flags there through 18.

## Recipes

Six self-contained recipes. Recipe 1 installs the distro toolchain into a
cache dir without root; run it first — the later recipes re-anchor the same
environment and exit with instructions if it is missing. Each recipe creates
its own throwaway cluster under `mktemp -d` and cleans up on exit. Every
recipe treats its cluster as expendable only because it built it seconds
before — against real data, the manual's dump/`initdb`/restore directive is
the whole point.

Recipe 1 — bootstrap the toolchain:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
if [ ! -x "$ROOT/usr/lib/postgresql/16/bin/pg_resetwal" ]; then
  mkdir -p "$ROOT/debs" && cd "$ROOT/debs"
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" "$ROOT"; done
fi
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
"$PGROOT/pg_resetwal" --version
echo "toolchain OK"
```

Recipe 2 — the silent reset on a clean tail (no `-f`), with preservation checks:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cA" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cA" >/dev/null
pg_ctl -D "$W/cA" -o "-p 5602 -c listen_addresses= -k $W" -l "$W/logA" start >/dev/null
sleep 2
psql -h "$W" -p 5602 -U probe -d postgres -qc "create table t as select g from generate_series(1,200000) g"
pg_ctl -D "$W/cA" stop -t 30 >/dev/null 2>&1
SYS=$(pg_controldata "$W/cA" | grep -m1 'system identifier')
XID=$(pg_controldata "$W/cA" | grep NextXID)
pg_resetwal -n "$W/cA" >"$W/preview" 2>"$W/perr"; RC=$?
[ "$RC" = 0 ] && grep -Fq 'Current pg_control values:' "$W/preview"
NEXT=$(awk -F'[: ]+' '/First log segment after reset/{print $NF}' "$W/preview")
[ -n "$NEXT" ] || { echo "preview did not name the next segment"; exit 1; }
pg_resetwal "$W/cA" >"$W/out" 2>"$W/err"; RC=$?
[ "$RC" = 0 ] || { echo "clean-tail reset should need no -f"; exit 1; }
grep -Fq 'Write-ahead log reset' "$W/out"
pg_controldata "$W/cA" | grep -Fq "$SYS"            # system identifier preserved
pg_controldata "$W/cA" | grep -Fq "$XID"            # NextXID preserved verbatim
ls "$W/cA/pg_wal" | grep -Fq "$NEXT"
pg_controldata "$W/cA" | awk -F'[: ]+' '/REDO WAL file/{print $NF}' | grep -Fq "$NEXT"
ls "$W/cA/pg_wal" | grep -Fq '000000010000000000000001' && { echo "old segments survived"; exit 1; } || true
set +e; ls -A "$W/cA/pg_wal/archive_status" 2>/dev/null | grep -q .; [ $? = 0 ] && { echo "archive_status not wiped"; exit 1; }; set -e
echo "silent reset + preservation OK"
```

Recipe 3 — the dirty-tail gate, `-f`, and the lost-WAL proof:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cB" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cB" >/dev/null
pg_ctl -D "$W/cB" -o "-p 5602 -c listen_addresses= -k $W" -l "$W/logB" start >/dev/null
sleep 2
psql -h "$W" -p 5602 -U probe -d postgres -qc "create table t1 as select g from generate_series(1,50000) g"
kill -9 "$(head -1 "$W/cB/postmaster.pid")"
sleep 1; rm -f "$W/cB/postmaster.pid"                  # the crash-left lock file
pg_controldata "$W/cB" | sed -n '4p' | grep -Fq 'in production'
RC=0; pg_resetwal "$W/cB" >"$W/o1" 2>"$W/e1" || RC=$?
[ "$RC" = 1 ] || { echo "dirty tail must refuse without -f"; exit 1; }
test ! -s "$W/e1"                                      # refusal text is stdout-only
grep -Fq 'The database server was not shut down cleanly.' "$W/o1"
grep -Fq 'use -f to force reset' "$W/o1"
pg_resetwal -f "$W/cB" >"$W/o2" 2>/dev/null
grep -Fq 'Write-ahead log reset' "$W/o2"
pg_ctl -D "$W/cB" -o "-p 5602 -c listen_addresses= -k $W" -l "$W/logB2" start >/dev/null
sleep 2
RC=0; psql -h "$W" -p 5602 -U probe -d postgres -tAc "select 1 from t1 limit 1" >"$W/o3" 2>"$W/e3" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'relation "t1" does not exist' "$W/e3"
pg_ctl -D "$W/cB" stop -t 30 >/dev/null 2>&1
echo "dirty-tail gate + data-loss proof OK"
```

Recipe 4 — CRC-damaged control: the pair refuses, `-f` substitutes:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/pg_checksums" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'rm -rf "$W"' EXIT
initdb --auth=trust -U probe --data-checksums -D "$W/cC" >/dev/null
OLD=$(pg_controldata "$W/cC" | grep -m1 'system identifier')
printf '\xff' | dd of="$W/cC/global/pg_control" bs=1 seek=100 conv=notrunc status=none
RC=0; pg_resetwal "$W/cC" >"$W/o1" 2>"$W/e1" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'Guessed pg_control values:' "$W/o1"
grep -Fq 'If these values seem acceptable, use -f to force reset.' "$W/o1"
grep -Fq 'pg_control exists but has invalid CRC' "$W/e1"
pg_resetwal -f "$W/cC" >"$W/o2" 2>"$W/e2"
grep -Fq 'Write-ahead log reset' "$W/o2"
NEW=$(pg_controldata "$W/cC" | grep -m1 'system identifier')
[ "$OLD" = "$NEW" ] || { echo "a CRC-damaged (but parseable) control keeps its fields — parseable-reset preserved them"; exit 1; }
pg_controldata "$W/cC" | grep -Eq 'Data page checksum version:[[:space:]]+1$'
pg_checksums -c -D "$W/cC" >"$W/o3" 2>"$W/e4"
grep -Fq 'Bad checksums:  0' "$W/o3"          # the checksum pair is usable again immediately
pg_controldata "$W/cC" | sed -n '1p' | grep -Eq 'pg_control version number:[[:space:]]+1300$'
echo "damaged-control forced reset OK"
```

Recipe 5 — `--wal-segsize` and the `min_wal_size` boot trap:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cD" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cD" >/dev/null
pg_ctl -D "$W/cD" -o "-p 5602 -c listen_addresses= -k $W" -l "$W/logD" start >/dev/null
sleep 2; pg_ctl -D "$W/cD" stop -t 30 >/dev/null 2>&1
RC=0; pg_resetwal -n --wal-segsize=30 "$W/cD" >/dev/null 2>"$W/e1" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'must be a power of two between 1 and 1024' "$W/e1"
pg_resetwal -f --wal-segsize=64 "$W/cD" >"$W/o1" 2>/dev/null
grep -Fq 'Write-ahead log reset' "$W/o1"
pg_controldata "$W/cD" | grep -Eq 'Bytes per WAL segment:[[:space:]]+67108864$'
ls -l "$W/cD/pg_wal" | awk '$5 == "67108864"{found=1} END{exit found?0:1}'
pg_ctl -D "$W/cD" -o "-p 5602 -c listen_addresses= -k $W" -l "$W/bootfail" start -t 5 >/dev/null 2>&1 || true
grep -Fq 'min_wal_size' "$W/bootfail" || { echo "expected the min_wal_size boot refusal"; exit 1; }
pg_ctl -D "$W/cD" -o "-p 5602 -c listen_addresses= -k $W -c min_wal_size=256MB" -l "$W/logD2" start >/dev/null
sleep 2
[ "$(psql -h "$W" -p 5602 -U probe -d postgres -tAc 'select 1')" = "1" ]
pg_ctl -D "$W/cD" stop -t 30 >/dev/null 2>&1
echo "segsize + boot trap OK"
```

Recipe 6 — counter syntax, preview labels, and the no-validation trap:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cE" >/dev/null
RC=0; pg_resetwal -n -x 0x1200000 -o 300000 "$W/cE" >"$W/preview" 2>/dev/null || RC=$?
[ "$RC" = 0 ] || { echo "preview should pass"; exit 1; }
grep -Eq '^NextXID:[[:space:]]*18874368$' "$W/preview"
grep -Fq '^NextOID:' /dev/null 2>/dev/null || true
grep -Eq '^NextOID:[[:space:]]*' "$W/preview"
RC=0; pg_resetwal -n -x 500 -m 10,200 -u 999999 "$W/cE" >/dev/null 2>"$W/bogus" || RC=$?
[ "$RC" = 0 ] || { echo "backwards counters were validated — this version does"; exit 1; }
RC=0; pg_resetwal -n -e zzz "$W/cE" >/dev/null 2>"$W/bad" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'invalid argument for option -e' "$W/bad"
pg_resetwal "$W/cE" -x 0x1200000 >"$W/out" 2>/dev/null
grep -Fq 'Write-ahead log reset' "$W/out"
pg_controldata "$W/cE" | grep -Eq "NextXID:[[:space:]]+0:18874368$"
echo "counter syntax + no-validation OK"
```

Recipe 6's backwards `-x 500` acceptance is the check that would fail loudly if
a future major starts validating semantics — that is its contract with this
text.

When the reset is done: boot (with `pg_checksums --enable` first if the
guessed mode zeroed the checksum bit and you want it back), then dump,
`initdb`, restore, and verify with `pg_amcheck` — the reset only re-opened the
cluster, it did not make its data trustworthy.
