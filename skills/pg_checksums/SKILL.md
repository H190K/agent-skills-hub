---
name: pg_checksums
version: 1.0.0
author: Hasan Albehadili
description: "Verify, enable or disable PostgreSQL data-page checksums offline — the shutdown precondition, exit contract, report shapes, filenode scoping and the enable-masks-corruption trap. Use when checking a suspect cluster while the server is down, converting an existing cluster to or from data checksums, or preflighting page integrity before backups. Traps — the cluster must be cleanly stopped (an immediate stop still refuses), enable rewrites checksums over damaged content, disable never scans pages. Measured on 16.16."
---

# pg_checksums — offline data-checksum verify/enable/disable, measured on 16.16

Sibling tools check *content* (`pg_amcheck` calls into a running server) or
move *data* (`pg-basebackup`, `pg-dump`); `pg_checksums` is the filesystem-level
tool: it walks the relation files on disk and verifies, writes or clears the
per-page CRC stored in each 8 KB page. No SQL, no server connection — it runs as
the OS user that owns `PGDATA` and needs nothing but the files. Everything here
was measured live against the PostgreSQL 16.16 distro toolchain on Ubuntu noble
(`pg_checksums (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`) with two
scratch clusters (one `initdb --data-checksums`, one plain), real page and fork
corruption injected offline by byte-level writes, and a 217 MB lab for the
enable/disable timings. Flags and messages shift between majors — re-measure on
your stack.

## Tool layout

`pg_checksums`, `pg_controldata`, `pg_resetwal` and `initdb` all ship in the
**server** package (`postgresql-16`, under `usr/lib/postgresql/<major>/bin/`);
`psql` and the dump tools ship in the client package. Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
pg_checksums --version
```

## Clean shutdown is the gate for every mode — not just writing

`-c/--check`, `-e/--enable`, `-d/--disable` all refuse with the same error
unless the cluster's `pg_control` state is cleanly shut down:

```text
pg_checksums: error: cluster must be shut down      <- rc 1, all three modes
```

Measured states:

- server running (`pg_controldata` shows `Database cluster state: in
  production`) → refused, rc 1.
- after `pg_ctl stop -m immediate` → **still refused** — an immediate stop makes
  nobody rewrite `pg_control`, so the on-disk state still reads `in
  production`. The recovery path is mandatory: start the server once (it replays
  WAL), then do a clean stop (`pg_ctl stop`, fast or smart); after that
  checkpoint the state is `shut down` and `pg_checksums` works.
- cleanly stopped → accepted.
- source-verified on REL_16_STABLE: the gate also accepts
  `DB_SHUTDOWNED_IN_RECOVERY` (a standby shut down cleanly under recovery), so
  `in crash recovery`-after-clean-standby-stop is allowed, while *any* other
  state refuses.

A stopped-but-crashed cluster (immediate stop, kill -9, lost power still showing
`in production`) is the common false "it refuses for no reason" case.

## The exit contract — documented by the manual, measured as all-1

Unlike its siblings `pg_amcheck` and `vacuumdb` (whose manuals list no exit
statuses), the `pg_checksums` manual *does* document them — one line: zero for
no checksum errors, nonzero when a failure is detected. Measured on 16.16
nothing ever returns anything but 0 or 1:

| Situation | rc | Where the text goes |
| --- | --- | --- |
| check/enabled-verify completes with 0 bad blocks | 0 | summary on stdout |
| any bad block found | 1 | one stderr line per bad block + stdout summary |
| cluster not shut down / `pg_control` CRC bad / block-size mismatch / version incompatible | 1 | stderr (aborts before the scan) |
| usage — no data dir, `too many command-line arguments`, unknown option, `--filenode` with a non-integer or used outside `--check` | 1 | stderr |
| `--help`, `--version` | 0 | stdout |

Scripting note: a failed verification **still prints its summary** to stdout
after the error lines, so gate on both sides — stderr must be empty on the good
path, stdout's `Bad checksums:  0` line on any path.

## Report shapes

Stdout carries one fixed summary block (check and enable), then the mode banner:

```text
Checksum operation completed
Files scanned:   953
Blocks scanned:  4475
Bad checksums:   0
Data checksum version: 1
```

Stderr carries one line per bad block — each damaged block gets its **own**
line, and the scan continues past them (the summary counts them):

```text
pg_checksums: error: checksum verification failed in file "/data/base/5/16384", block 1: calculated checksum 37D9 but block contains C474
```

Path is absolute as typed. With `-v`, each file checked adds an info line on
stderr (`pg_checksums: checksums verified in file "..."`; enable mode says
`checksums enabled in file "..."`). With `-P`, stderr gains progress lines in
**megabytes**, not blocks: `0/217 MB (0%) computed` … `217/217 MB (100%)
computed` (and the run walks the tree twice to know the total first).

## What is verified, and what is exempt

Measured by corrupting each class and watching `Bad checksums`:

- Every relfilenode-named file under `base/<dboid>/`, `global/` and
  `pg_tblspc/`: ordinary tables, catalog relfiles, and — contra the instinct
  that aux forks are skipped — **`_fsm` and `_vm` fork files are verified like
  any page** (corrupting either adds to `Bad checksums`).
- Whole-file coverage: the checksum covers segment files in order; `pg_verifybackup`
  style manifest logic does not exist here — a checksum match on file N says
  nothing about file N+1, so a full sweep is the only full answer.
- **New pages are exempt**: a block of all zero bytes (the `PageIsNew` case) is
  counted in `Blocks scanned` but not checksummed — appending an 8 KB zero block
  to a relation file measured `Blocks scanned` +1 with `Bad checksums` unchanged.
- `pg_control` itself is not scanned as a page file, but it *is* read as the
  preflight (next section).

## Preflight: pg_control is checked, but not exhaustively

Before any scan the tool reads and CRC-checks `global/pg_control`. Measured: a
flipped byte at header offset 100 → `pg_checksums: error: pg_control CRC value
is incorrect`, rc 1, nothing scanned. A flipped byte at offset 500 — inside the
8192-byte file but past the CRC-covered region — **slipped through** and the
scan ran normally. Treat the preflight as partial: damage to trailing padding
will not stop a run.

## `-f/--filenode` — check-only, matches every fork, fail-open on no match

- Integer only: `-f bogus` → `pg_checksums: error: invalid value "bogus" for
  option -f/--filenode`, rc 1.
- With `-e` or `-d`: `pg_checksums: error: option -f/--filenode can only be used
  with --check`, rc 1.
- The filenode is matched per file stem (the part before `_fsm`/`_vm`/segment
  suffix), so `-f 16384` covers that relation's **main fork plus all its forks**.
- A filenode that matches nothing is a **silent no-op at rc 0**: `Files scanned:
  0`, `Blocks scanned: 0`, `Bad checksums: 0`. A typo'd filenode checks nothing
  and succeeds — always assert the `Files scanned` count is plausible.

## Enable / disable — measured economics (217 MB lab)

The two write modes are not symmetric. Source-verified and measured on 16.16:

- **`--enable` is a full read-and-compare pass** over every file, rewriting only
  pages whose stored checksum differs from the computed one. On a
  no-checksums cluster that is (almost) every page: 217 MB measured in ~2.0 s,
  27854 of 27878 blocks written (the 24 skipped were new/zero pages). On
  pages already carrying the right checksum it writes nothing.
- **`--disable` never scans and never rewrites pages.** Measured stderr shows
  only `syncing data directory` + `updating control file`, stdout only the
  banner `Checksums disabled in cluster`; the control file's checksum-version
  flips 1→0 and all page bytes stay as they were. Its cost is the fsync pass:
  measured ~1.8 s for 217 MB.
- Both write modes fsync the whole directory before flipping the control file
  (`pg_checksums: syncing data directory`, then `pg_checksums: updating control
  file`, both on stderr). `-N/--no-sync` skips that pass — measured the same
  enable re-run drop from 1.86 s to 0.07 s. Use `-N` only on throwaway copies;
  a lost fsync on a real cluster is what the sync exists to prevent.
- Mode preconditions measured, all rc 1:
  - check on a version-0 cluster → `data checksums are not enabled in cluster`
  - disable on a version-0 cluster → `data checksums are already disabled in cluster`
  - enable on a version-1 cluster → `data checksums are already enabled in cluster`

## The headline trap: --enable masks corruption instead of repairing it

`--enable` computes each page's checksum from the bytes *as they are now* and
writes that value into the page header. Damaged **content** therefore gets a
fresh, valid checksum — verified clean — while the damage remains:

Measured end-to-end: corrupt one data byte → `-c` reports the block (rc 1) →
`-d` → `-e` → `-c` exits 0 with `Bad checksums:  0` — but overwriting that same
damaged byte again puts the block right back to rc 1, proving the content was
never touched. The same mechanism surfaced as "enable writes only the damaged
blocks": a disable→enable round trip on an intact cluster wrote 0 blocks, and
after damage exactly the damaged blocks.

Procedure that survives this: **always `-c` first**; treat any `Bad checksums:
> 0` as a stop sign (find and restore the affected data — `pg_amcheck` for
content-level damage, `pg-basebackup`/`pg-dump` restores for recovery); only
use `-e`/`-d` on a verified-clean cluster.

## CLI conventions worth scripting around

- Data directory: `[-D, --pgdata=]DATADIR`, a positional `[DATADIR]`, or `PGDATA`
  — using `-D` and a positional together → `pg_checksums: error: too many
  command-line arguments (first is "...")`, rc 1; none of the three →
  `no data directory specified`, rc 1.
- `-c`, `-e`, `-d` do **not** conflict-error — getopt overwrites the mode and
  the *last* flag wins. Measured: `pg_checksums -e -d` on a stopped cluster
  performed the **disable** (banner `Checksums disabled in cluster`, control
  version 0). In scripts use one mode flag and gate on the stdout banner, not
  on which flag you believe you passed.
- Run it as the OS owner of the data files: a file without read/write permission
  aborts the whole run mid-scan — measured `pg_checksums: error: could not open
  file "...": Permission denied`, rc 1, no summary. (`--check` only needs read;
  enable needs write access too.)
- The binary's major version must match the cluster's (it reads the same
  `pg_control` struct layout; a foreign-major binary reports
  `cluster is not compatible with this version of pg_checksums`, measured shape
  from source).

## Recipes

Six self-contained recipes. Recipe 1 installs the distro toolchain into a cache
dir without root; run it first — the later recipes re-anchor the same
environment and exit with instructions if it is missing. Each recipe creates its
own throwaway cluster under `mktemp -d` and cleans up on exit.

Recipe 1 — bootstrap the toolchain:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
if [ ! -x "$ROOT/usr/lib/postgresql/16/bin/pg_checksums" ]; then
  mkdir -p "$ROOT/debs" && cd "$ROOT/debs"
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" "$ROOT"; done
fi
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
"$PGROOT/pg_checksums" --version
```

Recipe 2 — clean check on a checksummed cluster:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/pg_checksums" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cA" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe --data-checksums -D "$W/cA" >/dev/null
pg_ctl -D "$W/cA" -o "-p 5594 -c listen_addresses= -k $W" -l "$W/logA" start >/dev/null
sleep 2
psql -h "$W" -p 5594 -U probe -d postgres -qc "create table t as select g from generate_series(1,200000) g"
pg_ctl -D "$W/cA" stop -t 30 >/dev/null 2>&1
pg_checksums -c -D "$W/cA" >"$W/out" 2>"$W/err"
test ! -s "$W/err"
grep -Fq "Bad checksums:  0" "$W/out"
grep -Fq "Data checksum version: 1" "$W/out"
pg_controldata "$W/cA" | grep -Eq "Data page checksum version:[[:space:]]+1$"
echo "clean check OK"
```

Recipe 3 — inject corruption, detect it:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cB" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe --data-checksums -D "$W/cB" >/dev/null
pg_ctl -D "$W/cB" -o "-p 5594 -c listen_addresses= -k $W" -l "$W/logB" start >/dev/null
sleep 2
PSQL='psql -h '"$W"' -p 5594 -U probe -d postgres'
$PSQL -qc "create table t as select g, md5(g::text) from generate_series(1,200000) g"
REL=$($PSQL -tAc "select pg_relation_filepath('t')")
pg_ctl -D "$W/cB" stop -t 30 >/dev/null 2>&1
printf '\xff' | dd of="$REL" bs=1 seek=11192 conv=notrunc status=none
RC=0; pg_checksums -c -D "$W/cB" >"$W/out" 2>"$W/err" || RC=$?
[ "$RC" = 1 ] || { echo "expected rc 1, got $RC"; exit 1; }
grep -Fq "checksum verification failed in file" "$W/err"
grep -Fq "calculated checksum" "$W/err"
grep -Fq "Bad checksums:  1" "$W/out"
echo "corruption detected OK"
```

Recipe 4 — filenode scoping:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cC" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe --data-checksums -D "$W/cC" >/dev/null
pg_ctl -D "$W/cC" -o "-p 5594 -c listen_addresses= -k $W" -l "$W/logC" start >/dev/null
sleep 2
PSQL='psql -h '"$W"' -p 5594 -U probe -d postgres'
$PSQL -qc "create table t1 as select g, md5(g::text) from generate_series(1,200000) g"
$PSQL -qc "create table t2 as select g from generate_series(1,1000) g"
T1=$($PSQL -tAc "select pg_relation_filepath('t1')")
T2=$($PSQL -tAc "select pg_relation_filenode('t2')")
pg_ctl -D "$W/cC" stop -t 30 >/dev/null 2>&1
printf '\xff' | dd of="$T1" bs=1 seek=11192 conv=notrunc status=none
RC=0; pg_checksums -c -f "$T2" -D "$W/cC" >"$W/out1" 2>"$W/e1" || RC=$?
[ "$RC" = 0 ] && grep -Fq "Bad checksums:  0" "$W/out1"
RC=0; pg_checksums -c -f 999999 -D "$W/cC" >"$W/out2" 2>/dev/null || RC=$?
[ "$RC" = 0 ] && grep -Fq "Files scanned:   0" "$W/out2"
RC=0; pg_checksums -c -D "$W/cC" >"$W/out3" 2>"$W/e3" || RC=$?
[ "$RC" = 1 ] && grep -Fq "Bad checksums:  1" "$W/out3"
echo "filenode scoping OK"
```

Recipe 5 — enable masks corruption (the trap, demonstrated):

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cD" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe --data-checksums -D "$W/cD" >/dev/null
pg_ctl -D "$W/cD" -o "-p 5594 -c listen_addresses= -k $W" -l "$W/logD" start >/dev/null
sleep 2
PSQL='psql -h '"$W"' -p 5594 -U probe -d postgres'
$PSQL -qc "create table t as select g, md5(g::text) from generate_series(1,200000) g"
REL=$($PSQL -tAc "select pg_relation_filepath('t')")
pg_ctl -D "$W/cD" stop -t 30 >/dev/null 2>&1
printf '\xff' | dd of="$REL" bs=1 seek=11192 conv=notrunc status=none
RC=0; pg_checksums -c -D "$W/cD" >/dev/null 2>"$W/e0" || RC=$?
[ "$RC" = 1 ] || { echo "expected corrupt check rc 1"; exit 1; }
pg_checksums -d -D "$W/cD" >"$W/o1" 2>/dev/null
grep -Fq "Checksums disabled in cluster" "$W/o1"
RC=0; pg_checksums -c -D "$W/cD" >/dev/null 2>"$W/e1" || RC=$?
[ "$RC" = 1 ] && grep -Fq "data checksums are not enabled in cluster" "$W/e1"
pg_checksums -e -D "$W/cD" >"$W/o2" 2>/dev/null
grep -Fq "Checksums enabled in cluster" "$W/o2"
RC=0; pg_checksums -c -D "$W/cD" >"$W/o3" 2>/dev/null || RC=$?
[ "$RC" = 0 ] && grep -Fq "Bad checksums:  0" "$W/o3"
printf '\xfc' | dd of="$REL" bs=1 seek=11192 conv=notrunc status=none
RC=0; pg_checksums -c -D "$W/cD" >/dev/null 2>/dev/null || RC=$?
[ "$RC" = 1 ] || { echo "content was supposedly repaired — masking failed"; exit 1; }
echo "enable masks corruption OK"
```

Recipe 6 — the full mode matrix on a plain cluster:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/psql" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cE" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cE" >/dev/null
RC=0; pg_checksums -c -D "$W/cE" >/dev/null 2>"$W/e1" || RC=$?
[ "$RC" = 1 ] && grep -Fq "data checksums are not enabled in cluster" "$W/e1"
RC=0; pg_checksums -d -D "$W/cE" >/dev/null 2>"$W/e2" || RC=$?
[ "$RC" = 1 ] && grep -Fq "data checksums are already disabled in cluster" "$W/e2"
RC=0; pg_checksums -e -D "$W/cE" >"$W/o1" 2>"$W/s1" || RC=$?
[ "$RC" = 0 ] && grep -Fq "Checksums enabled in cluster" "$W/o1"
grep -Fq "syncing data directory" "$W/s1"
RC=0; pg_checksums -e -D "$W/cE" >/dev/null 2>"$W/e3" || RC=$?
[ "$RC" = 1 ] && grep -Fq "data checksums are already enabled in cluster" "$W/e3"
pg_checksums -d -D "$W/cE" >"$W/o2" 2>/dev/null
grep -Fq "Checksums disabled in cluster" "$W/o2"
pg_controldata "$W/cE" | grep -Eq "Data page checksum version:[[:space:]]+0$"
RC=0; pg_checksums -e -N -D "$W/cE" >"$W/o3" 2>"$W/s2" || RC=$?
[ "$RC" = 0 ] && grep -Fq "Blocks written: 0" "$W/o3"
grep -Fq "updating control file" "$W/s2"
! grep -Fq "syncing data directory" "$W/s2"
RC=0; pg_checksums -c -D "$W/cE" >"$W/o4" 2>/dev/null || RC=$?
[ "$RC" = 0 ] && grep -Fq "Bad checksums:  0" "$W/o4"
echo "mode matrix OK"
```

Recipe 5 proves the trap by re-corrupting the same byte and seeing rc 1 again —
if enable had actually repaired content, that final check would pass and the
recipe would fail loudly.
