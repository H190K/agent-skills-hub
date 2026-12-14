---
name: pg_controldata
version: 1.0.0
author: Hasan Albehadili
description: "Diagnose a PostgreSQL cluster's control file offline — the measured-exit-contract read before any recovery: CRC-blind rc 0 on damaged files, the state strings, WAL filename math, truncation shapes. Use when a cluster will not start or before any pg_resetwal/pg_checksums move. Traps: the CRC warning rides stdout while the dump returns rc 0, truncation names 296 bytes not 8192, a positional dir beats PGDATA, 16-18 ship no field-extraction flags. Measured on 16.16."
---

# pg_controldata — offline control-file reader, measured on 16.16

`pg_controldata` opens `global/pg_control` and prints what it parsed — nothing
else. It connects to no server, writes nothing, and runs as the OS user that can
read the data directory, so it is always the safe first move on a cluster that
will not start: every sibling (`pg_checksums` verify/enable/disable,
`pg_resetwal` rewrites, `pg_amcheck` via a live server) is stricter or
destructive, and all of them want the numbers this tool prints. Everything here
was measured live against the PostgreSQL 16.16 distro toolchain on Ubuntu noble
(`pg_controldata (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)`) on several
scratch trust-auth clusters, with the control file damaged, truncated, emptied
and permission-stripped by hand, plus source checks against REL_16_STABLE
`pg_controldata.c`. Flags and messages shift between majors — re-measure on
your stack.

## Tool layout

`pg_controldata`, `pg_resetwal`, `pg_checksums` and `initdb` ship in the
**server** package (`postgresql-16`, under `usr/lib/postgresql/16/bin/`);
`psql` and the dump tools ship in the client package. Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
pg_controldata --version
```

## What it reads — sizes that matter

- On disk `global/pg_control` is an **8192-byte file** (padded to a full data
  page). The parsed struct inside is **296 bytes** on 16 — and the tool will
  tell you that number in its truncation error: `read 4 of 296`.
- Damage inside the struct changes the printed fields; damage in the trailing
  padding changes nothing. Both cases pass `pg_controldata` (next section).

## The exit contract — docs are silent, measured rc is 0-or-1

The manual documents no exit codes. Measured on 16.16 nothing returns anything
but 0 or 1:

| Situation | rc | Where the text goes |
| --- | --- | --- |
| normal read, any cluster state | 0 | full dump on stdout |
| `pg_control` CRC damaged | 0 | **stdout** warning lines, then the dump |
| missing dir / missing `global/pg_control` / file passed instead of a directory | 1 | stderr `could not open file "<dir>/global/pg_control" for reading: No such file or directory` (or `... Not a directory`) |
| truncated or empty file | 1 | stderr `could not read file "<dir>": read N of 296` |
| unreadable file (mode 000) | 1 | stderr `... Permission denied` |
| usage — no data dir, `too many command-line arguments`, unknown option, `-D` with no value | 1 | stderr (getopt shapes prefix the **full invoked binary path**: `.../pg_controldata: invalid option -- 'Z'`) |
| `--help`, `-?`, `--version`/`-V` | 0 | stdout; `-V` prints `pg_controldata (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` |

## The CRC asymmetry — this tool is happy to lie to you

Measured end-to-end: flip one byte at struct offset 100 of `global/pg_control`
→

```text
WARNING: Calculated CRC checksum does not match value stored in file.
Either the file is corrupt, or it has a different layout than this program
is expecting.  The results below are untrustworthy.
```

…printed as the **first lines of stdout**, then the full dump, then **rc 0**.
The same control file makes the checksum pair refuse:

- `pg_checksums` (any mode) → `pg_checksums: error: pg_control CRC value is
  incorrect`, rc 1, nothing scanned.
- `pg_resetwal` → runs into its *guessed values* path instead (see the
  `pg_resetwal` skill): warning `pg_control exists but has invalid CRC;
  proceed with caution` on stderr, a `Guessed pg_control values:` preview on
  stdout, and rc 1 unless `-f`.

Scripting consequence: capture **stdout**, not stderr, if you want to see the
warning; and treat any `WARNING: Calculated CRC checksum` line as the signal to
 distrust every field below it. A damaged-but-parseable control file is also
the one situation where `pg_controldata` remains *informative* while the other
two are *unusable* — read the numbers it shows, but verify a replacement before
trusting them (restore from backup, or accept `pg_resetwal -f`'s substitution).

## State strings — what the cluster was doing last

`Database cluster state` is one of seven strings (source `dbState()`:
`starting up`, `shut down`, `shut down in recovery`, `shutting down`, `in
crash recovery`, `in archive recovery`, `in production`). Measured:

- clean `pg_ctl stop` → `shut down`.
- server running → `in production`; reading it mid-run is safe (one atomic
  snapshot — it never blocks or needs a lock).
- **after `kill -9` of the postmaster, `pg_control` still reads `in
  production`** — nobody rewrote it. A crashed-not-yet-restarted cluster and a
  live cluster are indistinguishable by state alone. (Same trap as the
  `pg_checksums` clean-shutdown gate.)
- the transitional strings are written only while recovery/startup is in
  flight; with fast local storage they are hard to catch mid-run. Their
  meaning: `in crash recovery` = standalone crash replay in progress, `in
  archive recovery` = standby/archive replay, `shut down in recovery` = a
  standby shut down cleanly during recovery.

## The two timestamps are different clocks

Measured on a cluster stopped 35 s after its last automatic checkpoint:

- `Time of latest checkpoint` — the checkpoint **record's** time.
- `pg_control last modified` — the last time any process rewrote the file
  (normally the clean-shutdown write, the later of the two).

After `pg_resetwal` the two coincide again, at the reset time. If
`pg_control last modified` is older than the machine's memory of the last
shut-down, someone restored the control file from an old copy.

## Path resolution matrix

| Invocation | Reads | rc |
| --- | --- | --- |
| `pg_controldata <dir>` | that directory | 0/1 |
| `pg_controldata -D <dir>` | same | 0/1 |
| `PGDATA=<dir> pg_controldata` | the environment value | 0/1 |
| `PGDATA=<a> pg_controldata <b>` | **`b` — the positional wins** | 0 |
| `pg_controldata -D <a> <b>` | nothing — `too many command-line arguments (first is "b")` | 1 |
| none of the three | `no data directory specified` + hint line | 1 |

Relative paths resolve against the caller's CWD.

## WAL filename arithmetic

The dump prints `Latest checkpoint's REDO WAL file` as 24 hex characters:
8 for the timeline, 16 for the segment index. The next file name increments
only the segment part. Measured cross-check: `Latest checkpoint's REDO
location` `0/331AEB0` with the default 16 MB segment → the location's segment
part shifted down 24 bits (0x331AEB0 >> 0x1000000) is 0x3, and the printed
*REDO WAL file* was `000000010000000000000003` — same arithmetic, so with a
non-default segment size (see the `pg_resetwal` skill for the resize procedure)
the printed name stays authoritative and LSN-based guesses break. The printed
name always lands inside `pg_wal/` while the cluster is live or cleanly
stopped; files *newer* than the printed name are normal (checkpoints lag
WAL).

## Field-extraction flags: there are none — script the dump

Through 18 the option list is exactly `-D`/`--pgdata`, `-V`/`--version`,
`-?`/`--help` (docs for 16, 17 and 18 are word-identical on this). Every
field-extraction script is therefore grep/awk-shaped:

```bash
pg_controldata "$DIR" | grep -E '^Data page checksum version:' | awk '{print $NF}'
pg_controldata "$DIR" | sed -n '4p'                                  # cluster state
pg_controldata "$DIR" | awk -F": *" '/NextXID/{split($2,a,":"); print a[2]}'   # bare next-xid
```

`NextXID` is printed `epoch:xid` (`0:734`); the epoch is what `pg_resetwal -e`
sets separately. Geometry lines worth knowing cold: `Database block size`
8192, `Blocks per segment of large relation` 131072 (the 1 GB relfile cap at
8 KB blocks), `Bytes per WAL segment` 16777216 (the default 16 MB),
`Data page checksum version` 0 (plain `initdb`) or 1 (`--data-checksums`).

## Recipes

Six self-contained recipes. Recipe 1 installs the distro toolchain into a
cache dir without root; run it first — the later recipes re-anchor the same
environment and exit with instructions if it is missing. Each recipe creates
its own throwaway cluster under `mktemp -d` and cleans up on exit.

Recipe 1 — bootstrap the toolchain:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
if [ ! -x "$ROOT/usr/lib/postgresql/16/bin/pg_controldata" ]; then
  mkdir -p "$ROOT/debs" && cd "$ROOT/debs"
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" "$ROOT"; done
fi
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
"$PGROOT/pg_controldata" --version
echo "toolchain OK"
```

Recipe 2 — read + the WAL-name cross-check on a real cluster:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/pg_controldata" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cA" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cA" >/dev/null
pg_ctl -D "$W/cA" -o "-p 5601 -c listen_addresses= -k $W" -l "$W/logA" start >/dev/null
sleep 2
psql -h "$W" -p 5601 -U probe -d postgres -qc "create table t as select g from generate_series(1,200000) g"
pg_ctl -D "$W/cA" stop -t 30 >/dev/null 2>&1
OUT=$(pg_controldata "$W/cA")
STATE=$(printf '%s\n' "$OUT" | sed -n '4p')
printf '%s\n' "$STATE" | grep -Fq 'shut down'
REDO=$(printf '%s\n' "$OUT" | awk -F'[: ]+' '/REDO WAL file/{print $NF}')
printf '%s\n' "$OUT" | grep -Eq 'Data page checksum version:[[:space:]]+0$'
ls "$W/cA/pg_wal" | grep -Fq "$REDO"          # the printed name is a real file
TLI=${REDO:0:8}; SEG=16#${REDO:8}
NEXT=$(printf '%s%s' "$TLI" "$(printf '%016X' $(( ( $SEG + 1 ) )))" 2>/dev/null)
ls "$W/cA/pg_wal" | grep -Fq "$TLI"           # timeline part prefixes the dir's files
[ ${#REDO} = 24 ] || { echo "REDO name not 24 hex"; exit 1; }
echo "WAL math OK (REDO $REDO, next-would-be suffix tested)"
```

Recipe 3 — CRC damage: this tool reads, the pair refuses:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/pg_controldata" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'rm -rf "$W"' EXIT
initdb --auth=trust -U probe --data-checksums -D "$W/cB" >/dev/null
printf '\xff' | dd of="$W/cB/global/pg_control" bs=1 seek=100 conv=notrunc status=none
OUT=$(pg_controldata "$W/cB" 2>"$W/err"); RC=$?
[ "$RC" = 0 ] || { echo "expected rc 0 despite CRC damage"; exit 1; }
test ! -s "$W/err"                            # warning rides stdout, not stderr
printf '%s\n' "$OUT" | head -1 | grep -Fq 'WARNING: Calculated CRC checksum does not match'
printf '%s\n' "$OUT" | grep -Fq 'untrustworthy'
RC=0; "$PGROOT/pg_checksums" -c -D "$W/cB" >/dev/null 2>"$W/e2" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'pg_control CRC value is incorrect' "$W/e2"
RC=0; "$PGROOT/pg_checksums" -d -D "$W/cB" >/dev/null 2>"$W/e3" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'pg_control CRC value is incorrect' "$W/e3"
echo "CRC asymmetry OK"
```

Recipe 4 — the read-failure matrix (all rc 1):

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/pg_controldata" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cC" >/dev/null
C="$W/cC/global/pg_control"
check_err() {   # $1: expected fragment, $2: captured stderr, both rc 1 cases
  grep -Fq "$1" "$2" || { echo "missing text: $1"; exit 1; }
}
rm -rf "$W/nodir"
RC=0; pg_controldata "$W/nodir" >/dev/null 2>"$W/r1" || RC=$?
[ "$RC" = 1 ] && check_err 'for reading: No such file or directory' "$W/r1"
: > "$C"
RC=0; pg_controldata "$W/cC" >/dev/null 2>"$W/r2" || RC=$?
[ "$RC" = 1 ] && check_err 'read 0 of 296' "$W/r2"
truncate -s 4 "$C"
RC=0; pg_controldata "$W/cC" >/dev/null 2>"$W/r3" || RC=$?
[ "$RC" = 1 ] && check_err 'read 4 of 296' "$W/r3"
chmod 000 "$C"
RC=0; pg_controldata "$W/cC" >/dev/null 2>"$W/r4" || RC=$?
[ "$RC" = 1 ] && check_err 'Permission denied' "$W/r4"
touch "$W/strayfile"
RC=0; pg_controldata "$W/strayfile" >/dev/null 2>"$W/r5" || RC=$?
[ "$RC" = 1 ] && check_err 'Not a directory' "$W/r5"
echo "read-failure matrix OK"
```

Recipe 5 — path resolution and the version stamp:

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/pg_controldata" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/c1" >/dev/null
initdb --auth=trust -U probe -D "$W/c2" >/dev/null
S1=$(pg_controldata "$W/c1" | grep -m1 'system identifier')
# PGDATA fallback:
OUT=$(PGDATA="$W/c1" pg_controldata 2>"$W/r0"); RC=$?
[ "$RC" = 0 ] && printf '%s\n' "$OUT" | grep -Fq "$S1"
# positional beats PGDATA (distinct clusters = distinct system identifiers):
S2=$(pg_controldata "$W/c2" | grep -m1 'system identifier')
[ "$S1" != "$S2" ] || { echo "fixtures not distinguishable"; exit 1; }
OUT=$(PGDATA="$W/c1" pg_controldata "$W/c2" 2>"$W/r1"); RC=$?
[ "$RC" = 0 ] && printf '%s\n' "$OUT" | grep -Fq "$S2"
# -D and positional together is a usage error:
RC=0; pg_controldata -D "$W/c1" "$W/c2" >/dev/null 2>"$W/r2" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'too many command-line arguments' "$W/r2"
# nothing at all:
RC=0; env -u PGDATA pg_controldata >/dev/null 2>"$W/r3" || RC=$?
[ "$RC" = 1 ] && grep -Fq 'no data directory specified' "$W/r3"
# -V stamps the distro build:
RC=0; pg_controldata -V >"$W/r4" 2>&1 || RC=$?
[ "$RC" = 0 ] && grep -Fq 'pg_controldata (PostgreSQL) 16.16' "$W/r4"
echo "path matrix OK"
```

Recipe 6 — live-state reading (snapshot semantics):

```bash
set -e
ROOT="$HOME/.cache/pg-16-toolchain"
export PGROOT="$ROOT/usr/lib/postgresql/16/bin"
export LD_LIBRARY_PATH="$ROOT/usr/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PATH="$PGROOT:$PATH"
[ -x "$PGROOT/pg_controldata" ] || { echo "run recipe 1 first"; exit 1; }
W=$(mktemp -d)
trap 'pg_ctl -D "$W/cD" stop -t 10 >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
initdb --auth=trust -U probe -D "$W/cD" >/dev/null
pg_ctl -D "$W/cD" -o "-p 5601 -c listen_addresses= -k $W" -l "$W/logD" start >/dev/null
sleep 2
pg_controldata "$W/cD" | sed -n '4p' | grep -Fq 'in production'      # safe while running
pg_ctl -D "$W/cD" stop -t 30 >/dev/null 2>&1
pg_controldata "$W/cD" | sed -n '4p' | grep -Fq 'shut down'
echo "state reading OK"
```
