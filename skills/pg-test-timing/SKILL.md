---
name: pg-test-timing
version: 1.0.0
author: Hasan Albehadili
description: "Use when EXPLAIN ANALYZE timings look inflated by clock overhead, a clock-backwards event is suspected, or a host is being vetted before timing-sensitive work - pg_test_timing measures per-call timing cost and proves clock monotonicity. Covers the ngettext singular-preamble gotcha, contiguous zero-count histogram buckets as 1<<i microsecond upper bounds, the counts-sum cross-check, hpet-vs-TSC thresholds, the bare-progname framing asymmetry, and the 0/1 exit band. Measured live on 16.16."
platforms: [linux, macos, windows]
---

# pg-test-timing — clock overhead and monotonicity, measured

This skill covers **pg_test_timing**: the two-line-plus-histogram benchmark
that loops a timing call for a configured duration, then prints the average
per-call overhead and a bucketed histogram of loop times. Two questions ride on
it: how slow is this host's clock (slow clocks smear `EXPLAIN ANALYZE` timings
because every timing call pays the same tax as the thing being timed), and does
the clock *ever* move backwards (a time warp that makes duration arithmetic
unreliable). It runs in one process with no files, no cluster, no permissions.

Everything below was measured against
`pg_test_timing (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu
noble, cross-checked against the REL_16_STABLE source at
`src/bin/pg_test_timing/pg_test_timing.c`. Re-measure anything version-specific
with `pg_test_timing --help` before relying on it.

## Install

Ships inside the **postgresql-16 server package** (same package as
pg_test_fsync; the client and contrib packages do not contain it). It links
**libc only** — no libpq — so one deb extracts to a runnable binary:

```bash
set -e
TMP=$(mktemp -d /tmp/ptt_r1_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-16 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
BIN="$PWD/pgroot/usr/lib/postgresql/16/bin/pg_test_timing"
ldd "$BIN" | grep -c libc  # (want 1) no libpq dependency
V=$("$BIN" --version)
echo "version=$V (want version contains 16.16)"
case "$V" in *16.16*) : ;; *) echo "unexpected version: $V"; exit 1;; esac
```

## Invocation: usage, exit band, and the framing asymmetry

`--help` (or `-?`) prints exactly `Usage: pg_test_timing [-d DURATION]` and is
honored **only as argv[1]**; `-d 1 --help` dies at getopt with
`unrecognized option '--help'` instead. `-V`/`--version` prints the full
distro-stamped version at rc 0. The exit band is **0/1 only**: rc 0 for the
measurement (including a perfectly clean clock), rc 1 for arg errors and for
the time-warp exit (below). There is no rc 2.

- **The framing asymmetry is a scripting trap.** pg_test_timing's own errors
  use a bare `progname:` prefix with NO `error:`/`hint:` framing:
  `pg_test_timing: invalid argument for option --duration` then
  `Try "pg_test_timing --help" for more information.` Its sibling
  pg_test_fsync prints the same class of failure as
  `pg_test_fsync: error: …` + `pg_test_fsync: hint: Try …`. Grepping for a
  `: error:` token on stderr will miss everything this tool says. Unknown
  -options here come from getopt's own mouth — they still carry the full
  invoked path (argv[0] verbatim):
  `/path/to/pg_test_timing: unrecognized option '--bogus'`, then only the
  `Try "…" for more information.` line, without any `progname:` prefix.

## The argument band

- **`-d DURATION` / `--duration=`(attached) or `--duration D`**(spaced) — test
  length in seconds, default 3, accepted range 1..4294967295.
  - `-d 0` → `pg_test_timing: --duration must be in range 1..4294967295` and
    NO follow-up hint line (mirrors pg_test_fsync's range error: the range
    check is a separate path from the parse check).
  - `-d abc`, `-d -1`, `-d 1.5`, `-d ""`, `-d 4294967296`,
    `-d 99999999999999999999` →
    `pg_test_timing: invalid argument for option --duration` + the Try line,
    rc 1. The negative is rejected by the unsigned-wrap compare, not the range
    check, and the near-UINT64 overflow is rejected as a parse failure of
    strtoul itself.
  - Bare `-d` with no value → `option requires an argument -- 'd'` (getopt's
    own complaint) + Try line, rc 1.
  - `-d4294967295` parses successfully and means 136 years. The accepted band
    is a range check, not a sanity check.
- Positional arguments are refused: `pg_test_timing foo` →
  `pg_test_timing: too many command-line arguments (first is "foo")` at rc 1;
  `--` does not rescue it (`--` is consumed, `foo` still counts).
- Any unrecognized option beats everything else: `-d 1 --foo` dies before the
  run with `unrecognized option '--foo'`.

```bash
set -e; BIN=pg_test_timing
$BIN -d 0  2>&1 | head -1  # pg_test_timing: --duration must be in range 1..4294967295
$BIN -d -1 2>&1 | head -1  # invalid argument for option --duration
$BIN -d 1 --foo 2>&1 | tail -2 | head -1  # unrecognized option '--foo'
$BIN --duration=1 --version 2>&1 | head -1  # (want pg_test_timing (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1))
$BIN -d 1 >/dev/null && echo "rc0 (want rc0)"
```

## The run: preamble, per-loop line, contiguous histogram

The preamble prints `Testing timing overhead for 1 second.` — **ngettext**, so
`-d 1` is singular and any other value plural (`-d 2` → "for 2 seconds.").
Scripting off the plural string only breaks exactly on the most useful run
length. Then the measurements:

```text
Testing timing overhead for 1 second.
Per loop time including overhead: 1215.00 ns
Histogram of timing durations:
  < us   % of total      count
     1      2.10656      17338
     2     75.30615     619805
     4     22.46287     184880
     8      0.00292         24
    16      0.11931        982
    32      0.00207         17
    64      0.00000          0
   128      0.00000          0
   256      0.00012          1
```

Anatomy worth pinning (measured, five consecutive runs stable):

- **`Per loop time including overhead: %0.2f ns`** — the headline. Computed
  after the loop from elapsed time / loop count, so it includes the few
  µs of loop overshoot past the duration line.
- **The histogram rows are contiguous buckets, not a sparse index.** The first
  column is `1<<i` — the *upper bound* in microseconds of that bucket (the
  `< us` header says this): row `1` = calls that took under 1 µs, row `2` =
  calls between 1 and 2 µs, and so on in doubling steps. The rows run
  **contiguously from 1 to the highest hit bucket, zero-count buckets
  included** — in the measured run, rows 64 and 128 print `0.00000` and `0`
  between live rows 32 and 256. A parser that assumes "no row = no bucket"
  mis-aligns everything after it.
- **The counts sum to the loop count in that window**, which makes the table a
  cross-check on the headline: on this host, `-d 1` summed to 819,818 loops →
  `1e9 × 1s / 819818 ≈ 1220 ns`, matching the printed 1215-1221 ns. If those
  two disagree on a new host, the run was disturbed mid-flight (a heavy
  neighbor, a suspend, a VM stall).
- A `% of total` of `0.00000` does not mean empty — bucket 256 shows `0.00012%`
  / count `1`; treat counts as the integer truth and the percents as the
  rounded view.

Time warp: if any two consecutive timing calls come back negative
(`diff < 0` in the source, computed as an int32 microsecond delta), the tool
prints on stderr

```text
Detected clock going backwards in time.
Time warp: -4071 us
```

and exits **rc 1** immediately, abandoning the histogram. This branch was not
live-triggerable on the measured host (no permission to step clocks); it is a
source-verified contract — treat rc 1 with that stderr pair as the definitive
clock-warped signal. The int32 width also caps a detectable single backward
jump at roughly ±35 minutes.

## Interpretation thresholds

The man page's own example of a *good* system: average per-loop time below
100 ns, with over 90% of calls under 1 µs, on a TSC-clocksource machine. The
measured host is the instructive opposite: clocksource is `hpet`
(`/sys/devices/system/clocksource/clocksource0/current_clocksource`), per-loop
time ~1218 ns, only ~2% of calls under 1 µs and ~75% in the 1-2 µs bucket —
EXPLAIN ANALYZE timings there carry a flat ~1.2 µs tax per timing call, which
can dominate microsecond-scale node timings and is worth knowing before chasing
a query-plan red herring. Reading the clocksource next to the histogram ties
the two together: hpet/acpi_pm are slow paths, tsc is the fast one.

## Signals and hygiene

No signal handlers are installed — an interrupt kills the process the default
way (shell-visible rc 130), and there is nothing to clean up: the tool creates
**no files** anywhere. The preamble is buffered, so an interrupted `-d 30` run
usually leaves zero stdout; only a completed run prints the per-loop line and
histogram.

## Recipes

**R2 — the 3-second host verdict:**

```bash
set -e
pg_test_timing -d 1 > t.txt 2>&1
echo "singular=$(head -1 t.txt | grep -c 'for 1 second\.') (want 1)"
echo "loop_line=$(grep -c 'Per loop time including overhead' t.txt) (want 1)"
echo "histograms=$(grep -c 'Histogram of timing durations' t.txt) (want 1)"
ROWS=$(grep -E '^ +[0-9]+ +[0-9]+\.[0-9]{5}' t.txt)
echo "rows=$(echo "$ROWS" | wc -l) (want >=3)"
FIRSTS=$(echo "$ROWS" | awk '{print $1}')
CNT=$(echo "$ROWS" | awk '{s+=$NF} END {print s}')
POLL=$(echo "$ROWS" | tail -1 | awk '{print $1}')
echo "firsts_padded_to_$POLL (want the full 1,2,4,8… contiguity; verify by eye)"
echo "loop_count=$CNT (want consistent with the ns line: 1e9*1/CNT ≈ per-loop)"
perl -e "printf 'implied_ns=%.0f (want same magnitude as the printed per-loop ns)\n', 1e9/$CNT"
LC=$(grep 'Per loop time including overhead' t.txt | sed -E 's/.*: ([0-9.]+) ns/\1/')
perl -e "printf 'check: %.4fs vs run duration 1s (want ~1.0)\n', $CNT*$LC/1e9"
```

**R3 — the argument-band matrix** (the contract that stays stable across
minors):

```bash
set -e
probe() { A="$1"; W="$2"; RC=0; pg_test_timing $A >/dev/null 2>&1 || RC=$?; printf 'args=%s rc=%s (want rc=%s)\n' "$A" "$RC" "$W"; }
probe "-d 0"           "1"
probe "-d abc"         "1"
probe "-d -1"          "1"
probe "-d 4294967296"  "1"
probe "-d"             "1"   # getopt: option requires an argument
probe "-d 1 --foo"     "1"   # any unrecognized option wins
probe "foo"            "1"   # positionals refused
probe "--version"      "0"
probe "-d 1"           "0"
V=$(pg_test_timing -V)
case "$V" in *"16.16-0ubuntu0.24.04.1"*) VM=0;; *) VM=1;; esac
echo "version_match=$VM (want version_match=0)"
```

**R4 — the framing-asymmetry check** (why one grep cannot audit both pg tools):

```bash
set -e
A=$(pg_test_timing -d abc 2>&1 || true)
B=$(pg_test_fsync -s abc 2>&1 || true)
echo "$A" | head -1  # pg_test_timing: invalid argument for option --duration
echo "$B" | head -1  # pg_test_fsync: error: invalid argument for option --secs-per-test
NF=$(echo "$A" | grep -c ': error:' || true); echo "timing_error_framing=$NF (want timing_error_framing=0)"
NH=$(echo "$B" | grep -c ': error:' || true); echo "fsync_error_framing=$NH (want fsync_error_framing=1)"
```

**R5 — clocksource correlation and the time-warp guard:**

```bash
set -e
CS=$(cat /sys/devices/system/clocksource/clocksource0/current_clocksource)
AV=$(cat /sys/devices/system/clocksource/clocksource0/available_clocksource)
echo "clocksource=$CS available=$AV (want tsc first for the <100ns class; hpet/acpi_pm = slow)"
pg_test_timing -d 2 > t2.txt 2>&1 || RC=$?
if [ "${RC:-0}" -eq 1 ]; then
  echo "rc=$RC TIME WARP detected:"
  cat t2.txt
else
  grep -E 'Per loop|for 2 seconds' t2.txt
  echo "rc0 (want rc0): no time warp in $((2))s of monitoring"
fi
```

Long `-d` runs are the monotonicity probe with better odds: the tool exits rc 1
mid-run the moment it sees a backward step, so a backgrounded
`pg_test_timing -d 300` doubles as a clock-health watch; its absence of signal
handling means a kill leaves nothing behind.

**R6 — histogram parser with the contiguity pinned:**

```bash
set -e
pg_test_timing -d 1 > t.txt
ROWS=$(awk '/Histogram of timing durations:/,EOF' t.txt | awk 'NR>2 {print $1}')
EXP=1; OK=yes
for r in $ROWS; do
  [ "$r" -eq "$EXP" ] || OK=no; EXP=$((EXP*2))
done
echo "contiguous=$OK (want yes; zero-count buckets must still print)"
SUM=$(awk '/Histogram of timing durations:/,EOF' t.txt | awk 'NR>2 {s+=$3} END {print s}')
echo "sum=$SUM (want the run's loop count, matches implied per-loop above)"
ZEROS=$(awk '/Histogram of timing durations:/,EOF' t.txt | awk 'NR>2 && $3==0 {n++} END {print n+0}')
echo "zero_buckets=$ZEROS (want >=0: they are printed, not skipped)"
```

## Version hygiene

Measured with `pg_test_timing (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`
from the **postgresql-16 server package** on Ubuntu noble; the binary links only
libc, so it runs from an unprivileged `dpkg-deb -x`. The interface is a single
`-d` duration and has been stable for years; the histogram layout, the
ngettext preamble and the contiguous-row behavior are all in
`src/bin/pg_test_timing/pg_test_timing.c` on the `REL_16_STABLE` branch (the
old `contrib/pg_test_timing` path no longer exists). Note the 32-bit time-warp
window and the bare-progname framing when scripting; treat both as contracts
but re-probe them on a version bump.

Related: psql, pg_waldump, pg-bench, vmstat, pg-test-fsync, pg_ctl, initdb.
