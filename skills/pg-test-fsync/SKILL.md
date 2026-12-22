---
name: pg-test-fsync
version: 1.0.0
author: Hasan Albehadili
description: "Use when choosing or sizing a PostgreSQL wal_sync_method, explaining commit latency on a disk, or auditing a storage box before a cluster lands - pg_test_fsync as the micro-benchmark. Covers the five-section/16-row output with the glibc O_DSYNC surprise (open_datasync actually measures), the n/a vs n/a* distinction, the write-on-the-fs-that-pg_wal-will-use placement rule, the 0/1-only exit band, the ^C-cleans-up vs SIGKILL-litters split, and the per-row seconds knob. Measured live on 16.16."
platforms: [linux, macos, windows]
---

# pg-test-fsync — the disk's wal_sync_method micro-benchmark, with the traps measured

This skill covers **pg_test_fsync**: the standalone I/O benchmark that times how
fast the different `wal_sync_method` candidates can push 8 kB blocks to the sync
point on a specific filesystem. It writes, syncs and reports an ops/sec and a
usecs/op figure per method, then finishes with a buffered-write ceiling row — the
gap between the sync rows and that ceiling row is what write-ahead logging costs
per transaction commit. It is the tool to run before you set `wal_sync_method`
and `commit_delay`, and the tool to run when "the disk is slow" is a suspicion
rather than a number.

Everything below was measured against
`pg_test_fsync (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu
noble, cross-checked against the REL_16_STABLE source at
`src/bin/pg_test_fsync/pg_test_fsync.c`. Re-measure anything version-specific
with `pg_test_fsync --help` before relying on it.

## Install

Ships inside the **postgresql-16 server package** (the client and contrib
packages do not contain it; `dpkg-deb -C postgresql-16_*.deb` shows
`usr/lib/postgresql/16/bin/pg_test_fsync`). The binary links **libc only** — no
libpq, no SSL — so an unprivileged extract-and-run works with a single deb:

```bash
set -e
TMP=$(mktemp -d /tmp/ptf_r1_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-16 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
BIN="$PWD/pgroot/usr/lib/postgresql/16/bin/pg_test_fsync"
ldd "$BIN" | grep -c libc  # (want 1) no libpq dependency
V=$("$BIN" --version)
echo "version=$V (want version contains 16.16)"
case "$V" in *16.16*) : ;; *) echo "unexpected version: $V"; exit 1;; esac
```

Why extract instead of `apt install`: extraction keeps the root filesystem
untouched and still runs the exact package bits, and this tool needs nothing
beyond libc. The version banner doubles as the dpkg version
(`16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`), which makes cross-checking a running
binary against its package trivial.

## Invocation: the usage line and the 0/1 exit band

`pg_test_fsync --help` (or `-?`) prints exactly one line —
`Usage: pg_test_fsync [-f FILENAME] [-s SECS-PER-TEST]` — and that help is
honored **only when it is the first argument**. Every other failure is rc 1.
There is **no rc 2 class**: arg errors, I/O deaths and interrupted runs all leave
rc 1.

- `-V` / `--version` → `pg_test_fsync (PostgreSQL) 16.16 (Ubuntu …)` at rc 0.
- `--help` or `-?` as argv[2+] → getopt's `unrecognized option '--help'` at rc 1.
- `-s --help` → `--help` is swallowed as the **value** of `-s`, so the error is
  `invalid argument for option --secs-per-test`, which is the giveaway that an
  option consumed a flag it should not have.
- A positional argument (`pg_test_fsync foo`) → `too many command-line arguments
  (first is "foo")` at rc 1; `--` does not rescue it (`--` is consumed, `foo`
  still counts).
- Unknown options print the **path as invoked** (argv[0] verbatim) before the
  generic hint: `/opt/pg16/bin/pg_test_fsync: unrecognized option '--bogus'`.
- Fatal I/O errors read `pg_test_fsync: error: could not open output file: <errno
  text>` — the errno detail (`No such file or directory`, `Is a directory`,
  `Permission denied`) is what names the real fault.

Messages use the newer two-part framing — an `error:` line then a `hint:`
line — except the range error for `-s`, which prints only the first line
(see below). The sibling pg_test_timing uses different framing entirely;
compare skills when scripting against both.

## The argument band

```bash
set -e; B=pg_test_fsync
probe() { RC=0; $B "$@" >/dev/null 2>err || RC=$?; echo "rc=$RC (want $2) | $(head -1 err | sed 's/^pg_test_fsync: //')"; }
V=$(mktemp -d /tmp/ptf_args_XXXXXX); trap 'rm -rf "$V"' EXIT; cd "$V"
probe "-s 0"          "1"   # --secs-per-test must be in range 1..4294967295 (no hint line)
probe "-s abc"        "1"   # invalid argument for option --secs-per-test
probe "-s -1"         "1"   # also invalid: strtoul wraps -1, the unsigned compare catches it
probe "-s 1.5"        "1"   # a fraction is not a parse success
probe "-x"            "1"   # invalid option -- 'x' + hint line
probe "foo"           "1"   # too many command-line arguments (first is "foo")
RC=0; $B -V >/dev/null || RC=$?; echo "version_rc=$RC (want version_rc=0)"
V=$($B -V); echo "$V (want version contains 16.16)"
RC=0; $B --help >/dev/null || RC=$?; echo "help_rc=$RC (want help_rc=0)"
RC=0; $B -s 1 --help >/dev/null || RC=$?; echo "late_help_rc=$RC (want late_help_rc=1)"
```

- **`-f FILENAME` / `--filename=`** — the test file, default `./pg_test_fsync.out`
  in the current directory. Everything is measured on the filesystem this file
  lands on, so this is the knob that decides *where* you are benchmarking.
- **`-s SECS-PER-TEST`** — seconds given to **each timed row**, default 5. The
  accepted band is 1..4294967295.
  - `-s 0` → `--secs-per-test must be in range 1..4294967295` and **no hint
    line** (a pg_fatal path, not an arg-parse error).
  - `-s abc`, `-s -1`, `-s 1.5`, `-s ""`, `-s 4294967296` →
    `invalid argument for option --secs-per-test` + hint, rc 1. Note `-s -1` is
    rejected: `strtoul` turns `-1` into ULONG_MAX and the
    `optval != (unsigned int) optval` compare rejects the wrap before the range
    check fires.
  - `-s 4294967295` parses fine and is a mistake: it asks every timed row for
    136 years. The parser is a range check, not a sanity check.

## The run: 16 rows in 5 sections (on this build; see the n/a rules)

The preamble prints `1 second per test` (ngettext — `-s 2` prints plural) and —
on Linux — `O_DIRECT supported on this platform for open_datasync and open_sync.`
Then: a 16 MB buffer is written and fsynced into the target file
(`DEFAULT_XLOG_SEG_SIZE` = 16 MiB — that is the floor of run time and disk
space), and the five sections run. A full measured run at `-s 1`:

```text
1 second per test
O_DIRECT supported on this platform for open_datasync and open_sync.

Compare file sync methods using one 8kB write:
(in wal_sync_method preference order, except fdatasync is Linux's default)
        open_datasync                      1359.569 ops/sec     736 usecs/op
        fdatasync                           471.590 ops/sec    2120 usecs/op
        fsync                               319.633 ops/sec    3129 usecs/op
        fsync_writethrough                              n/a
        open_sync                           329.485 ops/sec    3035 usecs/op

Compare file sync methods using two 8kB writes:
(in wal_sync_method preference order, except fdatasync is Linux's default)
        open_datasync                       692.464 ops/sec    1444 usecs/op
        fdatasync                           476.623 ops/sec    2098 usecs/op
        fsync                               334.296 ops/sec    2991 usecs/op
        fsync_writethrough                              n/a
        open_sync                           163.549 ops/sec    6114 usecs/op

Compare open_sync with different write sizes:
(This is designed to compare the cost of writing 16kB in different write
open_sync sizes.)
         1 * 16kB open_sync write           332.603 ops/sec    3007 usecs/op
         2 *  8kB open_sync writes          162.072 ops/sec    6170 usecs/op
         4 *  4kB open_sync writes           81.734 ops/sec   12235 usecs/op
         8 *  2kB open_sync writes           32.290 ops/sec   30969 usecs/op
        16 *  1kB open_sync writes           16.314 ops/sec   61298 usecs/op

Test if fsync on non-write file descriptor is honored:
(If the times are similar, fsync() can sync data written on a different
descriptor.)
        write, fsync, close                 324.669 ops/sec    3080 usecs/op
        write, close, fsync                 331.266 ops/sec    3019 usecs/op

Non-sync'ed 8kB writes:
        write                           1074591.210 ops/sec       1 usecs/op
```

Anatomy worth pinning:

- **The one-8kB and two-8kB sections** are the same five-method battery with
  one or two `pg_pwrite`s per measured op — a two-write op is the commit
  path where two blocks carry one transaction, which is why row-for-row the
  two-write `open_sync` figure halves the one-write figure here.
- **Row labels** are printed with an 8-space gutter and a 30-wide label field;
  values are `%13.3f ops/sec  %6.0f usecs/op`; the n/a value is a 21-wide
  right-aligned field that ends at the same column as the real numbers.
- **n/a vs n/a\*** — two different sentences, one column:
  - bare `n/a` = the method is not compiled into this build. On Linux,
    `fsync_writethrough` always reads n/a — its implementation is `F_FULLFSYNC`,
    available on macOS, not the default Linux toolchain — and it is never timed.
  - `n/a*` (with the asterisk) = the method exists but the `open()` with
    `O_DIRECT` failed on this filesystem; after the row the tool prints the
    two-line note `* This file system and its mount options do not support
    direct I/O, e.g. ext4 in journaled mode.` This branch did **not** reproduce
    on the noble ext4 host measured here — it needs a mount that refuses
    O_DIRECT, and its existence is verified from the source, not from a live row.
- **The glibc O_DSYNC surprise**: on Linux, `open_datasync` is *not* a dead row.
  glibc defines `O_DSYNC`, so the `#ifdef O_DSYNC` branch is compiled in, the
  fd is opened with `O_DIRECT | O_DSYNC` and the row
  measures — 1359 ops/sec here, *faster* than `fdatasync` (471) on this NVMe.
  A 14-row expectation (datasync n/a) is the wrong prior for glibc builds;
  count on **16 timed rows** here (4 + 4 in the sync sections, 5 write sizes,
  2 fd-sync rows, 1 non-sync row).
- **Run-time budget** = 16 timed rows × `-s`, plus the initial 16 MB write.
  `-s 1` ≈ 16 s; the default `-s 5` ≈ 75 s, matching the man page's "under two
  minutes".

The write-sizes section is the odd one out: the five rows write the same 16 kB
per op as 1×16 kB, 2×8 kB, 4×4 kB, 8×2 kB and 16×1 kB O_SYNC writes, and the
`usecs/op` column scales roughly linearly per syscall — on this disk a
16 kB-equivalent O_SYNC op through 16 one-kilobyte writes costs 61 ms vs 3 ms
as one 16 kB write, i.e. the penalty of splitting a WAL write into 16 syncs.

## Interpretation: choosing wal_sync_method

- The rows map to real `wal_sync_method` values, and the tool's own note line
  says the print order is the preference order **except that `fdatasync` is
  Linux's default** — so on a normal Linux box, the `fdatasync` row is what
  you already get, and changing the GUC is only worth it when another
  *feasible* row beats it by a margin you care about.
- The **`Non-sync'ed 8kB writes` row is the ceiling**: a plain buffered write
  with no fsync (1,074,591 ops/sec here — three orders of magnitude above the
  sync rows). The distance from any sync row to this row is the durability
  premium; if the tool shows the sync rows near the ceiling, the storage layer
  has lost the sync problem, not solved it (a write cache or a lying virtual
  disk shows up here).
- **The `fsync on non-write file descriptor` section** answers whether one
  process can fsync another's writes cheaply — `write, close, fsync` vs
  `write, fsync, close` are near-identical here (331 vs 325 ops/sec), which is
  why PostgreSQL's multi-process WAL fsyncing scales on this filesystem.
- **`usecs/op` is the raw material for `commit_delay`**: that GUC is
  microseconds, and the sync rows give the per-fsync cost it will pay for.
- The numbers are only valid for the filesystem of `-f`'s target. The same tool
  set loose on a tmpfs (`-s 1`, /dev/shm) measured `open_datasync` at
  1,043,267 ops/sec (1 usecs/op) — sync is nearly free where there is no disk,
  which is exactly why a benchmark run from `$HOME` says nothing about a
  `/var/lib/postgresql` on another device.

## Signals and file hygiene

- Normal completion (rc 0) leaves **no test file**: the target is unlinked at
  the end.
- **SIGINT, SIGTERM, SIGHUP are trapped**: the handler unlinks the test file,
  closes the current row with a bare newline, and exits **rc 1** — an
  interrupted run is rc 1, not the shell's 130, and it leaves no litter. A
  partially-timed row shows the label with no ops value.
- **SIGKILL is not trapped**: rc 137 (or -9 from APIs) and the 16 MB test file
  is left behind. After a crashed or killed run, sweep the directory before
  interpreting anything.

```bash
set -e
D=$(mktemp -d /tmp/ptf_sig_XXXXXX); trap 'rm -rf "$D"' EXIT
cd "$D"
pg_test_fsync -s 2 >/dev/null 2>&1 &
PID=$!
sleep 0.9; kill -TERM "$PID" 2>/dev/null || true
RC=0; wait "$PID" 2>/dev/null || RC=$?
echo "term_rc=$RC file_left=$(ls "$D" | wc -l) (want term_rc=1 file_left=0)"
pg_test_fsync -s 5 >/dev/null 2>&1 &
PID=$!
sleep 1.2; kill -KILL "$PID" 2>/dev/null || true
RC=0; wait "$PID" 2>/dev/null || RC=$?
LEFT=$(ls "$D" | head -1); SZ=$(stat -c %s "$LEFT" 2>/dev/null || echo 0)
echo "kill_left=$SZ (want kill_left=16777216)"
rm -f "$D"/pg_test_fsync.out
```

The 16,777,216 figure is the proof of the 16 MB floor: only the KILL bypasses
the unlink, and what it leaves behind is exactly `DEFAULT_XLOG_SEG_SIZE`.

## Recipes

**R2 — the 60-second disk verdict** (run in, or `-f` into, the directory that
will hold `pg_wal`):

```bash
set -e
D=$(mktemp -d /tmp/ptf_r2_XXXXXX); trap 'rm -rf "$D"' EXIT
cd "$D"
pg_test_fsync -s 1 > out.txt 2> err.txt
echo "rc=$? stderr_empty=$(test ! -s err.txt && echo yes)"
echo "sections=$(grep -c 'Compare file sync methods' out.txt) (want 2)"
echo "headers=$(grep -cE '^(Compare|Test|Non-sync)' out.txt) (want 5)"
echo "timed_rows=$(grep -c 'ops/sec' out.txt) (want 16)"
echo "na_rows=$(grep -c 'n/a' out.txt) (want 1: fsync_writethrough only)"
echo "preamble=$(grep -c 'O_DIRECT supported on this platform' out.txt) (want 1)"
echo "ceiling=$(grep -A1 "Non-sync'ed" out.txt | tail -1 | awk '{print $2}')"
test ! -e pg_test_fsync.out && echo "test file unlinked at rc 0 (want present)"
```

**R3 — benchmark the exact filesystem a cluster will use:**

```bash
set -e
TARGET=${1:-/var/lib/postgresql/16/main}
[ -d "$TARGET" ] || { echo "skip: no data dir at $TARGET (create it first)"; exit 0; }
cd "$TARGET/pg_wal" 2>/dev/null || cd "$TARGET"
pg_test_fsync -s 1 | tee "$TARGET/../pg_test_fsync_$(date +%s).txt" >/dev/null
grep -E 'ops/sec|n/a' "$TARGET/../pg_test_fsync_"*.txt | head -6
```

If `wal_sync_method` must be re-pointed after this, the rows in the one-8kB
section are the valid choices; `fdatasync` is the Linux default and only worth
changing when a feasible row beats it consistently across repeated runs.

**R4 — the argument-band matrix** (the contract that stays stable across
minors — a regression here is a packaging bug, not a silent feature change):

```bash
set -e
probe() { A="$1"; W="$2"; RC=0; pg_test_fsync $A >/dev/null 2>&1 || RC=$?; printf 'args=%s rc=%s (want rc=%s)\n' "$A" "$RC" "$W"; }
probe "-s 0"          "1"
probe "-s abc"        "1"
probe "-s 1 --help"   "1"   # help is argv[1]-only; here getopt errors instead
probe "foo"           "1"   # positionals are refused
probe "-x"            "1"   # unknown short flag
probe "--version"     "0"
V=$(pg_test_fsync -V)
case "$V" in *"16.16-0ubuntu0.24.04.1"*) VM=0;; *) VM=1;; esac
echo "version_match=$VM (want version_match=0)"
```

**R5 — the `-f` failure matrix** — the errno text is the diagnostic:

```bash
set -e
D=$(mktemp -d /tmp/ptf_r5_XXXXXX); trap 'rm -rf "$D"' EXIT
RC=0; pg_test_fsync -f "$D/absent-dir/x.out" 2>"$D/e1" || RC=$?
echo "rc=$RC (want 1): $(head -1 "$D/e1")"   # parent left un-created on purpose
mkdir -p "$D/sub"; RC=0; pg_test_fsync -f "$D/sub" 2>"$D/e2" || RC=$?
echo "rc=$RC (want 1): $(head -1 "$D/e2")"
touch "$D/locked.out"; chmod 000 "$D/locked.out"
RC=0; pg_test_fsync -f "$D/locked.out" 2>"$D/e3" || RC=$?
echo "rc=$RC (want 1): $(head -1 "$D/e3")"
RC=0; pg_test_fsync -f /dev/null 2>"$D/e4" || RC=$?
echo "rc=$RC (want 1): $(head -1 "$D/e4") (write ok, fsync EINVAL)"
```

**R6 — compare two candidate devices in one sitting:**

```bash
set -e
A=/var/lib/postgresql; B=/mnt/nvme2/pgwal-test   # both device-backed, mounted
for pair in "$A A" "$B B"; do
  P=${pair% *}; [ -d "$P" ] || { echo "skip: $P missing"; exit 0; }
  ( cd "$P" && pg_test_fsync -s 2 | tail -n +3 > "/tmp/ptf_$(echo "$pair" | awk '{print $2}').txt" )
done
echo "== A rows:"; grep 'ops/sec' /tmp/ptf_A.txt | head -5
echo "== B rows:"; grep 'ops/sec' /tmp/ptf_B.txt | head -5
echo "(want: the same 16-row shape on both; pick the pair with the lower usecs/op)"
```

## Version hygiene

Measured with `pg_test_fsync (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`
from the **postgresql-16 server package** on Ubuntu noble; the binary links only
libc, so it runs from an unprivileged `dpkg-deb -x`. The five-section layout and
the `-f`/`-s`-only interface have been stable for years, but the row count is a
**compile-time** property (`#ifdef O_DSYNC`, `HAVE_FSYNC_WRITETHROUGH`) that
differs by libc and platform: 16 timed rows on glibc/Linux, and any build where
`open_datasync` prints bare `n/a` drops it to 14. The source lives at
`src/bin/pg_test_fsync/pg_test_fsync.c` on the `REL_16_STABLE` branch of the
upstream repo (the old `contrib/pg_test_fsync` path no longer exists). Treat any
row-count change in a future major as a full re-probe, and re-read the man page's
two interpretation thresholds rather than trusting this skill's numbers.

Related: psql, initdb, pg_ctl, pg_waldump, pg-bench, pg-dump, pg-controldata.
