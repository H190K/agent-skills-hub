---
name: pg-rewind
version: 1.0.0
author: Hasan Albehadili
description: "Resynchronize a diverged PostgreSQL 16 cluster with pg_rewind - rewind a promoted standby back to its old primary after a failover you want to undo. Covers the WAL-retention trap (could not find previous WAL record) with the wal_keep_size + replication-slot remedy, the checksums-or-wal_log_hints gate that lives in pg_control, the config-file overwrite that erases target-side settings and rewires replication, and -R reattachment vs the detached no-wiring restart. Measured live on 16.15."
---

# pg-rewind — rewind a forked cluster to another copy, measured on 16.15

`psql` runs SQL (see the psql skill), `pg_dump` writes logical archives (see the
pg-dump skill) and `pg_basebackup` clones a running primary (see the
pg-basebackup skill). This skill covers the fourth sibling: **pg_rewind**
resynchronizes a PostgreSQL data directory ("the target") to another copy of the
same system ("the source") after their timelines diverged — the classic case
being a standby you promoted for failover, took writes on, and now want fused
back against the old primary. It diffs the two clusters against their last
common checkpoint from WAL and copies exactly the changed files. Everything
below was measured live on the PostgreSQL 16.15 distro toolchain on Ubuntu
noble (`pg_rewind (PostgreSQL) 16.15 (Ubuntu 16.15-0ubuntu0.24.04.1)`) with
two-node scratch labs (primary + promoted clone, trust auth, distinct socket
dirs and ports per node). Flags shift between majors — re-measure on yours.

## Tool layout and a no-root install

`pg_rewind` ships in the **server** package, not the client one (measured
package listing: `postgresql-16` carries it; `postgresql-client-16` carries
`pg_basebackup` and `psql`). Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" ./pgroot ; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
$PWD/pgroot/usr/lib/postgresql/16/bin/pg_rewind --version
```

## The contract

`pg_rewind -D <target-data-dir>` plus exactly one source flag:
`--source-server=CONNSTR` (a **running** source; required for `-R`) or
`--source-pgdata=DIR` (a source directory that must be **cleanly shut down**).
Success is rc 0 with the story on stderr:

```text
pg_rewind: servers diverged at WAL location 0/3000060 on timeline 1
pg_rewind: rewinding from last common checkpoint at 0/2000060 on timeline 1
pg_rewind: Done!
```

`-n`/`--dry-run` runs the same divergence/mapping and prints the same lines,
but modifies nothing — measured: after a dry run the target had no
`standby.signal`, its `pg_control` and config files were untouched. The other
flags: `-R`/`--write-recovery-conf` writes replication config (needs
`--source-server`), `-N`/`--no-sync`, `-P`/`--progress`, `-v`,
`--config-file=FILENAME` (used when running the target's crash fix-up),
`--debug`, `--no-ensure-shutdown`.

Measured refusals — all rc 1, all on stderr:

| Situation | stderr (verbatim) |
| --- | --- |
| `-R` with `--source-pgdata` | `no source server information (--source-server) specified for --write-recovery-conf` |
| `-D` path does not exist | `could not read permissions of directory "...": No such file or directory` |
| target running, default run | `postgres single-user mode in target cluster failed` (the auto-fix's single-user run cannot lock the directory) |
| any non-clean target state, run with `-n` or `--no-ensure-shutdown` | `target server must be shut down cleanly` |
| crashed cluster still carrying `standby.signal`, default run | `postgres single-user mode in target cluster failed` over the server's own `FATAL:  standby mode is not supported by single-user servers` |
| `--source-pgdata` with a running source | `source data directory must be shut down cleanly` |
| clusters from different `initdb`s | `source and target clusters are from different systems` |
| no data checksums and `wal_log_hints = off` in the target's control | `target server needs to use either data checksums or "wal_log_hints = on"` |

Notes from those measurements:

- **`-D` is not created for you.** Unlike `pg_basebackup` (which builds missing
  parents — see that skill), pg_rewind needs a directory that already exists.
- The `-D nonexistent` probe also shows the sanity-check order: the
  system-identifier check fires **before** the checksums/`wal_log_hints` check
  (a cross-system rewind is refused even when the target is unwoundable).
- The auto-fix: by default pg_rewind runs `postgres --single -F -D ... <target>
  template1` when the target's control state is not a clean shutdown
  (`executing "..." for target server to complete crash recovery` in your
  stderr). Measured on a crashed cluster: the standalone backend banner, a
  final `lsn=...` line, the control state flips `in archive recovery` →
  `shut down`, and the rewind proceeds. Two boundaries measured: **`-n` and
  `--no-ensure-shutdown` skip the fix** (the former still prints the
  `executing ...` info line — the run itself does not happen), and the fix
  **cannot run against a crashed standby** because single-user mode does not
  support standby mode — remove `standby.signal` first (or accept the refusal).

## The WAL-retention trap — the failure that burns clusters

pg_rewind's first stage walks the target's WAL *backward* from its fork point
to find the last common checkpoint. For that it needs both clusters to still
hold the **parent-timeline WAL**: the old timeline's segments (and the
`tl.history` file) on the **target** side. Measured, twice, on a
primary→clone→promote→stop lab:

```text
pg_rewind: error: could not open file ".../pg_wal/000000010000000000000002": No such file or directory
pg_rewind: error: could not find previous WAL record at 0/2000598
```

The promoted clone **recycles its own parent-timeline segments at its next
checkpoint** — a clean `pg_ctl stop` (whose shutdown checkpoint is a
checkpoint) removed `000000010000000000000002` while the later segment
`...000003` survived; restarting the clone and stopping it again removed the
same segment again. The source recycles too: its own checkpoint past that
range dropped the segment from its `pg_wal`. Once lost on both sides, the
rewind is impossible without an archive.

Remedies, both measured:

- **Before the divergence**: put `wal_keep_size = '64MB'` (or more) in
  **both clusters' config** and take the clone with a replication
  slot (`pg_basebackup -R --slot=resync --create-slot ...)`. A lab with both
  keepers retained every needed segment on both sides and rewound cleanly.
- **After the fact**, only if the source still holds the segments: copy the
  missing parent-timeline files (`cp <source>/pg_wal/<seg> <target>/pg_wal/`)
  and re-run — this recovered a clone that had already recycled them (twice
  measured). It cannot resurrect WAL the source has also recycled.

And a false alarm worth defusing: an idle source needs **no explicit
`CHECKPOINT`** after the divergence — measured rewind succeeded with no
post-divergence checkpoint at all (`rewinding from last common checkpoint at
0/2048928 on timeline 1`). The error class above is about *missing segment
files*, not checkpoint freshness; if you hit it, look at segment retention
(`wal_keep_size`, the slot), not at checkpointing.

## The rewind-eligibility gate: checksums or `wal_log_hints`, at the control level

The gate refuses with `target server needs to use either data checksums or
"wal_log_hints = on"` if the target's `pg_control` says checksums `0` and
`wal_log_hints` `off`. That is a **control-file** setting, measured to
matter more than the config file:

- `wal_log_hints = on` written into `postgresql.conf` alone did **not** clear
  the refusal — control still said `off`.
- It cleared only after the setting was carried into `pg_control` by a
  checkpoint performed by the normal checkpointer process: measured armed at
  the **promote's end-of-recovery checkpoint**; measured **not** armed by a
  standby's start + clean stop, and **not** armed by pg_rewind's own
  single-user auto-boot (it has no checkpointer process — conf edits stayed
  out of `pg_control` while its shutdown checkpoint ran). So: set the GUC,
  then make the cluster checkpoint — the promote that makes the clone a
  primary, or `CHECKPOINT;` on a running primary — or init with
  `--data-checksums` from the start (a checksummed primary's clones are
  rewindable by construction, and cross-checksum-version clones are refused).
- **The rewind resets the gate**: after a rewind from a hints-off source,
  control measured `wal_log_hints setting: off` — pg_rewind writes a
  source-derived control file into the target. Re-apply `wal_log_hints = on`
  (or have checksums) and force a checkpoint **after every rewind**, or the
  *next* rewind refuses.

## pg_rewind overwrites the target's config files

Measured directly (distinct marker lines planted on both sides): after the
rewind the target's `postgresql.conf` and `pg_hba.conf` are the **source's**
files. The target's own lines were gone — including its
`wal_log_hints = on`, its `shared_buffers` tuning and its custom `pg_hba`
rules — while the source's marker lines appeared in the target's
`postgresql.conf` and its hba markers in the target's `pg_hba.conf`.
Consequences to script
for, after every rewind:

- Re-apply everything the target had that the source does not (tuning,
  `pg_hba` entries, the `wal_log_hints` arm from the section above).
- `postgresql.auto.conf`: `-R` **rewrites** `primary_conninfo` from the
  `--source-server` string you passed (the full parsed field set lands there:
  `user`, `host`, `port`, `sslmode=prefer`, ...). Measured: the clone's
  previous `primary_slot_name` **vanished in the rewrite** — the slot still
  existed on the source, but this standby no longer referenced it. Re-pin it
  (`ALTER SYSTEM SET primary_slot_name = 'resync';`) if slot-based retention
  matters to the rewound standby.

## What the rewound cluster is afterwards

- **With `-R`**: `standby.signal` was created and the directory started into
  recovery with no further edits. Measured: `pg_stat_wal_receiver` answers
  `streaming`, the source's `pg_stat_replication` shows `state = streaming`
  (16 has no `wait_event` columns — prove streaming with `state`/LSN columns,
  as in the pg-basebackup skill), and the standby is **read-only** (`ERROR:
  cannot execute INSERT in a read-only transaction`).
- **Without `-R`, without `-c`**: measured, the rewound directory **still
  started on its own** — pg_rewind had copied the whole replay window into
  `pg_wal/` (the parent segments plus an `*.backup` history sidecar), the
  start replayed locally up to the rewind checkpoint and came up
  **read-write** (`pg_is_in_recovery` = `f`, `INSERT` runs) and **detached**
  — it follows nothing. So `-R` is the only wiring that keeps the target
  attached to the source; without it you get a standalone fork of the
  source's current state. Choose deliberately.
- **`-c`/`--restore-target-wal`**: fetches replay WAL through the target's
  `restore_command` (its `--help` contract: "use restore_command in target
  configuration to retrieve WAL files from archives") — the form to reach for
  when the needed segments live only in an archive and no `--source-server`
  connection supplies them live.
- Timelines: right after a promotion the control file can still report the
  **old** timeline as the latest checkpoint's (measured: `TimeLineID: 1`
  while timeline-2 segments already existed — the promotion checkpoint lags;
  pg_rewind checks `minRecoveryPointTLI` as well). After a successful rewind
  the target measured back on the source's timeline (`TimeLineID: 1`).
- A rewound directory sits with control state `in archive recovery` until it
  starts. Measured consequence: the **next** pg_rewind run against it
  auto-boots it once via the single-user fix-up (standalone backend banner in
  stdout, shutdown-checkpoint lines in the server log) leaving control
  `shut down`, before doing anything else.
- Re-running pg_rewind on a directory that is already on the source's
  timeline is a measured no-op: `pg_rewind: source and target cluster are on
  the same timeline` then `pg_rewind: no rewind required`, rc 0 — with the
  auto-fix still running first when the directory needed a clean-up.

## Recipes

Each recipe is self-cleaning and assumes a running local primary reachable on
`PGPORT` (default 5432) with superuser trust access for a physical replication
connection; scratch paths live under `/tmp`, and the clone recipes append
`wal_log_hints = on` before their promote (the end-of-recovery checkpoint
arms the gate into `pg_control` on any chain — checksummed or not). `A` is
the clone (the promoted standby you are fusing back). Ports derive from the
primary's.

### Recipe R1 — the full resync: promote, diverge, rewind, reattach

```bash
P1="${PGPORT:-5432}"; U="${PGUSER:-postgres}"; SOCK="/tmp/pgrew_sock.$P1"; A=/tmp/pgrew_r1
psql -X -d postgres -c "SELECT pg_drop_replication_slot('pgrew_r1') WHERE EXISTS (SELECT 1 FROM pg_replication_slots WHERE slot_name='pgrew_r1')"
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgrew_r1_src'
psql -X -d postgres -c 'CREATE DATABASE pgrew_r1_src'
psql -X -d pgrew_r1_src -c 'CREATE TABLE t(v int PRIMARY KEY); INSERT INTO t VALUES (1),(2)'
rm -rf "$A"
pg_basebackup -U "$U" -D "$A" -X stream -R --slot=pgrew_r1 --create-slot
printf "\nwal_keep_size = '64MB'\nwal_log_hints = on\n" >> "$A/postgresql.conf"
mkdir -p "$SOCK"
pg_ctl -D "$A" -o "-p $((P1+1)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start
sleep 3
pg_ctl -D "$A" promote -w
psql -X -At -p $((P1+1)) -h "$SOCK" -d pgrew_r1_src -c 'INSERT INTO t VALUES (7)'   # divergent write, must vanish
pg_ctl -D "$A" -m fast stop -w
psql -X -d pgrew_r1_src -c 'INSERT INTO t VALUES (4)'                                # source write, must survive
pg_rewind --source-server="user=$U dbname=postgres" -D "$A" -R
ls "$A/standby.signal"
pg_ctl -D "$A" -o "-p $((P1+1)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start
sleep 3
psql -X -At -p $((P1+1)) -h "$SOCK" -d postgres -c 'SELECT status FROM pg_stat_wal_receiver'
psql -X -At -p $((P1+1)) -h "$SOCK" -d pgrew_r1_src -c 'SELECT string_agg(v::text,chr(44)) FROM t'
psql -X -d pgrew_r1_src -c 'INSERT INTO t VALUES (9)'
sleep 3
psql -X -At -p $((P1+1)) -h "$SOCK" -d pgrew_r1_src -c 'SELECT string_agg(v::text,chr(44)) FROM t'
pg_ctl -D "$A" -m fast stop -w
psql -X -d postgres -c 'DROP DATABASE pgrew_r1_src'
psql -X -d postgres -c "SELECT pg_drop_replication_slot('pgrew_r1')"
rm -rf "$A" "$A.log" "$SOCK"
```

Expected: after the rewind, `standby.signal` exists; the receiver answers
`streaming`; the row list is `1,2,4` — the clone's divergent `7` is gone, the
source's `4` rode in — and after the source inserts `9`, the rewound standby
catches up to `1,2,4,9`: it is attached, streaming, and carrying exactly the
source's state.

### Recipe R2 — dry-run parity: the promise vs the modification

```bash
P1="${PGPORT:-5432}"; U="${PGUSER:-postgres}"; SOCK="/tmp/pgrew_sock2.$P1"; A=/tmp/pgrew_r2
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgrew_r2_src'
psql -X -d postgres -c 'CREATE DATABASE pgrew_r2_src'
psql -X -d pgrew_r2_src -c 'CREATE TABLE t(v int PRIMARY KEY); INSERT INTO t VALUES (1)'
rm -rf "$A"
pg_basebackup -U "$U" -D "$A" -X stream -R --slot=pgrew_r2 --create-slot
printf "\nwal_keep_size = '64MB'\nwal_log_hints = on\n" >> "$A/postgresql.conf"
mkdir -p "$SOCK"
pg_ctl -D "$A" -o "-p $((P1+2)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start >/dev/null
sleep 3; pg_ctl -D "$A" promote -w >/dev/null
psql -X -At -p $((P1+2)) -h "$SOCK" -d pgrew_r2_src -c 'INSERT INTO t VALUES (7)' >/dev/null
pg_ctl -D "$A" -m fast stop -w >/dev/null
psql -X -d pgrew_r2_src -c 'INSERT INTO t VALUES (4)' >/dev/null
pg_rewind --source-server="user=$U dbname=postgres" -D "$A" -n 2>&1 | grep -m1 'rewinding from last common checkpoint'
ls "$A/standby.signal" 2>/dev/null || echo "no standby.signal after dry-run (as measured)"
pg_rewind --source-server="user=$U dbname=postgres" -D "$A" -R 2>&1 | grep -m1 'Done!'
ls "$A/standby.signal"
pg_ctl -D "$A" -o "-p $((P1+2)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start >/dev/null
sleep 3
psql -X -At -p $((P1+2)) -h "$SOCK" -d pgrew_r2_src -c 'SELECT string_agg(v::text,chr(44)) FROM t'
pg_ctl -D "$A" -m fast stop -w >/dev/null
psql -X -d postgres -c 'DROP DATABASE pgrew_r2_src'
psql -X -d postgres -c "SELECT pg_drop_replication_slot('pgrew_r2')"
rm -rf "$A" "$A.log" "$SOCK"
```

Expected: the dry-run prints
`rewinding from last common checkpoint ... on timeline 1` and leaves **no
`standby.signal`**; the real run prints `Done!` and creates the signal; the
started standby reads `1,4` — the divergent `7` is gone, the source's `4`
rode in. Same story, rc 0 both, artifacts only after the real run.

### Recipe R3 — the refusal battery

```bash
P1="${PGPORT:-5432}"; U="${PGUSER:-postgres}"; SOCK="/tmp/pgrew_sock3.$P1"; A=/tmp/pgrew_r3
pg_basebackup -R -D "$A" >/dev/null 2>&1
printf "\nwal_log_hints = on\n" >> "$A/postgresql.conf"
mkdir -p "$SOCK"
pg_ctl -D "$A" -o "-p $((P1+3)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start >/dev/null
sleep 2
pg_ctl -D "$A" promote -w >/dev/null
pg_rewind --source-server="user=$U dbname=postgres" -D "$A" -n 2>&1 | grep -m1 'shut down cleanly'
pg_rewind --source-pgdata="/tmp" -D "$A" -R 2>&1 | grep -m1 'no source server information'
pg_ctl -D "$A" stop -w >/dev/null
pg_rewind --source-server="user=$U dbname=postgres" -D /tmp/pgrew_nodir 2>&1 | grep -m1 'could not read permissions of directory'
rm -rf "$A" "$A.log" "$SOCK"
```

Expected: with the clone **running**, the dry-run refuses
`target server must be shut down cleanly` (`-n` skips the auto-fix; the
recipe promotes the clone first — the conf edit arms nothing alone, a
standby start+stop writes no checkpoint, and the promote's end-of-recovery
checkpoint is the arm; eligibility precedes the state check in pg_rewind's
sanity pass, so an un-armed chain answers the hints refusal instead, as
measured); `-R` on
the wrong source flag prints
`no source server information (--source-server) specified for --write-recovery-conf`;
the nonexistent `-D` prints
`could not read permissions of directory "...": No such file or directory`.

### Recipe R4 — the lost-WAL trap and the copy-back remedy

```bash
P1="${PGPORT:-5432}"; U="${PGUSER:-postgres}"; SOCK="/tmp/pgrew_sock4.$P1"; A=/tmp/pgrew_r4; SRC="${PGDATA:?export PGDATA to the primary data dir; the remedy copies from it}"
psql -X -d postgres -c 'DROP DATABASE IF EXISTS pgrew_r4_src'
psql -X -d postgres -c 'CREATE DATABASE pgrew_r4_src'
psql -X -d pgrew_r4_src -c 'CREATE TABLE t(v int PRIMARY KEY); INSERT INTO t VALUES (1),(2)'
rm -rf "$A"
pg_basebackup -U "$U" -D "$A" -X stream -R --no-slot >/dev/null   # standby, but slotless (-R --no-slot) and keepless: nothing pins the source WAL
printf "\nwal_log_hints = on\n" >> "$A/postgresql.conf"
mkdir -p "$SOCK"
pg_ctl -D "$A" -o "-p $((P1+4)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start >/dev/null
sleep 2; pg_ctl -D "$A" promote -w >/dev/null
psql -X -At -p $((P1+4)) -h "$SOCK" -d pgrew_r4_src -c 'INSERT INTO t VALUES (7)' >/dev/null
psql -X -At -p $((P1+4)) -h "$SOCK" -d pgrew_r4_src -c "CREATE TABLE b(v text); INSERT INTO b SELECT md5(g::text) FROM generate_series(1,850000) g; DROP TABLE b;" >/dev/null
psql -X -p $((P1+4)) -h "$SOCK" -d postgres -c 'CHECKPOINT' >/dev/null   # ~70MB past the fork puts the redo 4 segments ahead; the checkpoint recycles everything behind redo-4
pg_ctl -D "$A" -m fast stop -w >/dev/null
psql -X -d pgrew_r4_src -c 'INSERT INTO t VALUES (4)' >/dev/null
BAD=$(pg_rewind --source-server="user=$U dbname=postgres" -D "$A" -n 2>&1)
echo "$BAD" | grep -m1 'could not find previous WAL record' && echo TRAP-FIRED
for m in $(echo "$BAD" | sed -n 's|.*/pg_wal/\([0-9A-F]*\).*|\1|p' | sort -u); do cp -n "$SRC/pg_wal/$m" "$A/pg_wal/$m" && echo "restored $m"; done
pg_rewind --source-server="user=$U dbname=postgres" -D "$A" 2>&1 | grep -m1 'Done!' && echo REMEDY-WORKED
pg_ctl -D "$A" -o "-p $((P1+4)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start >/dev/null
sleep 3
psql -X -At -p $((P1+4)) -h "$SOCK" -d pgrew_r4_src -c 'SELECT string_agg(v::text,chr(44)) FROM t'
pg_ctl -D "$A" -m fast stop -w >/dev/null
psql -X -d postgres -c 'DROP DATABASE pgrew_r4_src'
rm -rf "$A" "$A.log" "$SOCK"
```

Expected: `TRAP-FIRED` — the ~70MB differential plus the checkpoint supply
the WAL pressure a real busy chain generates: the redo lands four segments
past the fork, the recycle point sits at `redo - 4` segments, so the
checkpoint recycles the parent-timeline segment still fronting the common
history (the checkpointer's own log line counts it under `1 recycled`) and
the rewind's backward walk dies with `could not open file
".../pg_wal/<segment>": No such file or directory` + `could not find previous
WAL record at ...`. After copying the named segment back from the source's
`pg_wal` — the named one is a parent-timeline file the source still holds —
the re-run reaches `Done!` (`REMEDY-WORKED`) and the started directory reads
`1,2,4` — the divergent `7` vanished with the rewind. A deeper differential
recycles the fork-timeline tail itself, and cp-back cannot resurrect a
segment the source never had — the burned case; restore the WAL from an
archive instead.

### Recipe R5 — the eligibility gate: the refusal on an un-armed clone

```bash
P1="${PGPORT:-5432}"; U="${PGUSER:-postgres}"; SOCK="/tmp/pgrew_sock5.$P1"; A=/tmp/pgrew_r5
rm -rf "$A"; pg_basebackup -D "$A" >/dev/null 2>&1
CH=$(pg_controldata "$A" | sed -n 's/Data page checksum version:  *//p')
echo "clone checksum version: $CH (0 = the gate applies)"
if [ "$CH" = "0" ]; then
  pg_rewind -D "$A" --source-server="user=$U dbname=postgres" 2>&1 | grep -m1 'data checksums' && echo GATE-REFUSED
fi
rm -rf "$A" "$A.log" "$SOCK"
```

Expected: on a checksums-off chain (the default), the run against the
un-armed clone — a clean copy of the primary, never started — prints
`target server needs to use either data checksums or "wal_log_hints = on"`
(`GATE-REFUSED`) and touches nothing. The measured cures, in order of
realism: init the chain with `--data-checksums`; or write
`wal_log_hints = on` into the **clone's** config and make that cluster
checkpoint — measured armed by the end-of-recovery checkpoint of a
`promote`, and measured NOT armed by a clean standby stop nor by pg_rewind's
single-user pass (control kept `off` through both).

### Recipe R6 — crash auto-fix vs `--no-ensure-shutdown`

```bash
P1="${PGPORT:-5432}"; U="${PGUSER:-postgres}"; SOCK="/tmp/pgrew_sock6.$P1"; A=/tmp/pgrew_r6
rm -rf "$A"
pg_basebackup -U "$U" -D "$A" -X stream -R
printf "\nwal_keep_size = '64MB'\nwal_log_hints = on\n" >> "$A/postgresql.conf"
mkdir -p "$SOCK"
pg_ctl -D "$A" -o "-p $((P1+6)) -k $SOCK -c listen_addresses=''" -l "$A.log" -w start >/dev/null
sleep 3; pg_ctl -D "$A" promote -w >/dev/null
psql -X -At -p $((P1+6)) -h "$SOCK" -d postgres -c 'CREATE DATABASE pgrew_r6_d' >/dev/null
pg_ctl -D "$A" -m immediate stop >/dev/null 2>&1
pg_rewind --source-server="user=$U dbname=postgres" -D "$A" --no-ensure-shutdown 2>&1 | grep -m1 'shut down cleanly' && echo NOENSURE-REFUSED
pg_rewind --source-server="user=$U dbname=postgres" -D "$A" 2>&1 | grep -m1 'Done!'
pg_controldata "$A" | grep -m1 'Database cluster state'
rm -rf "$A" "$A.log" "$SOCK"
```

Expected: `NOENSURE-REFUSED` — `--no-ensure-shutdown` skips the fix and the
sanity pass refuses `target server must be shut down cleanly` (measured rc
1); the default run auto-fixes first (the `PostgreSQL stand-alone backend`
banner appears in its stdout) and then completes: `Done!` with the divergence
lines, leaving `Database cluster state: in archive recovery` — the rewound
directory replays on its next start. One measured boundary to keep in mind:
if the crashed cluster still carries `standby.signal`, even the default
auto-fix dies — `FATAL:  standby mode is not supported by single-user
servers`; remove the signal before rewinding.

## Version hygiene

- Measured on **16.15** (`pg_rewind (PostgreSQL) 16.15
  (Ubuntu 16.15-0ubuntu0.24.04.1)`, package `postgresql-16`). Version-coupled
  claims to re-measure on other majors: the `wal_log_hints`-in-`pg_control`
  behavior (13+), the config-file copy-over with its consequences, `-R`'s
  `primary_conninfo` rewrite dropping `primary_slot_name`, the recycled-parent-segment
  failure at map stage, and the `-X`-style boundary lines in the refusal table.
- Help text quoted from `pg_rewind --help` on 16.15; refusal lines are
  verbatim measured stderr with paths elided as `"..."`.
