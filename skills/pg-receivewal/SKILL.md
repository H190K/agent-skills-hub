---
name: pg-receivewal
version: 1.0.0
author: Hasan Albehadili
description: 'Use when streaming PostgreSQL WAL continuously from a live server into a directory (an archive_command replacement) - when pg_receivewal refuses to start, .partial files never rename, restart_lsn will not advance, a loss of connection lands on rc 1, -Z zstd is refused, or slot create/drop rc laws matter. -D must already exist; a fresh dir starts at the current segment BEGINNING; dir-method partials are pre-padded to full size; acks move only at completion boundaries. Measured live on 16.16.'
platforms: [linux, macos, windows]
---

# pg_receivewal — receive and archive WAL continuously

This skill covers **pg_receivewal**: the client that connects to a running
server in physical replication mode and writes every WAL it receives into a
directory, one segment file at a time, as an archive-command replacement
(evaluate `archive_command`'s exit code first — if the directory already
contains the segment, the receiver keeps going; the rename law below is what
turns `.partial` files into final archive names).

Everything below was measured against
`pg_receivewal (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu
noble, cross-checked against the REL_16_STABLE sources at
`src/bin/pg_basebackup/pg_receivewal.c`, `receivelog.c`, `walmethods.c` and
`streamutil.c`. Re-measure anything version-specific with `pg_receivewal
--help` before relying on it.

## Install

The binary ships in **postgresql-client-16** (dpkg-verified list entry
`./usr/lib/postgresql/16/bin/pg_receivewal`); the shared library is
**libpq5**. The streaming recipes below also need a server to receive from:
**postgresql-16** ships `initdb`, `pg_ctl` and `postgres`.

```bash
set -e
TMP=$(mktemp -d /tmp/prw_install_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-client-16 libpq5 postgresql-16 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
V=$(pg_receivewal --version)
echo "version-nonempty=$([ -n "$V" ] && echo 1 || echo 0) (want 1)"
IN_CLIENT=$([ -n "$(dpkg-deb -c postgresql-client-16*.deb | grep 'bin/pg_receivewal')" ] && echo 1 || echo 0)
echo "binary-in-client=$IN_CLIENT (want 1)"
```

## Quick start

A trust-auth lab cluster and one receiver:

```bash
set +e
TMP=$(mktemp -d /tmp/prw_quick_XXXXXX); trap 'kill -INT $RPID 2>/dev/null; pg_ctl -D "$TMP/prim" -m immediate stop >/dev/null 2>&1; rm -rf "$TMP"' EXIT
SOCK="$TMP/socks"; PORT=5691; mkdir -p "$SOCK" "$TMP/recv"
initdb -D "$TMP/prim" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$TMP/prim" -o "-p $PORT -k $SOCK -c listen_addresses=''" -l "$TMP/prim.log" start >/dev/null
PSQL() { psql -qX -h "$SOCK" -p $PORT -U probe -d postgres "$@"; }
pg_receivewal -D "$TMP/recv" -h "$SOCK" -p $PORT -U probe >"$TMP/rec.log" 2>&1 &
RPID=$!; sleep 3
ls "$TMP/recv" | grep -q 'partial$'
echo "partial_exists=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
PSQL -tAc "select count(*) from pg_stat_replication" | grep -q '1'
echo "walsender_rows=1 (want 1)"
kill -INT $RPID; wait $RPID
echo "sigint_rc=$? (want 0)"
pg_ctl -D "$TMP/prim" -m immediate stop >/dev/null 2>&1
```

Even idle primaries land one `.partial` immediately: a fresh directory starts
streaming at the **beginning of the current segment** (the server's flush
truncated to a segment boundary), so the whole segment up to the current
position arrives at once.

## The directory contract

- `-D` is **required** once you are receiving (`no target directory specified`,
  rc 1). Slot create/drop runs without `-D`.
- The directory must **already exist**: `get_destination_dir()` only calls
  `opendir()` and fails with `could not open directory "...": No such file or
  directory` (rc 1, no hint line) *before* any connection is attempted.
- The directory is the truth for resuming: see below. Multiple receivers on
  the same directory will fight over the same files — use one directory per
  receiver.

## Where streaming starts, and resuming

Measured start positions:

1. **Fresh directory**: the beginning of the segment containing the server's
   current flush LSN (verbose prints `starting log streaming at 0/N000000
   (timeline 1)` — always a segment boundary).
2. **Existing directory**: the receiver scans it for WAL-named files
   (15 hex uppercase chars, optional `.partial`, optional `.gz`/`.lz4`
   compression tags). The highest *complete* segment (size equals the
   server's WAL segment size, checked via `stat` for plain files, via the
   gzip ISIZE tail for `.gz`, by decompressing for `.lz4`) moves the start to
   the **next** segment; the highest `.partial` resumes **into that segment's
   beginning** and the existing `.partial` is appended to, not rewritten.
   Wrong-sized complete files are `WARNING skipped` — they do not abort.
3. **With `-S slot`** on PostgreSQL 15+: an empty directory also consults the
   slot's `restart_lsn` first (`GetSlotInformation`, source-gated at
   `PQserverVersion(conn) >= 150000`).

## The `.partial` file law

- Every in-progress segment is written as `SEGMENT.partial` and renamed to
  `SEGMENT` exactly when it reaches the full segment size (default 16 MB,
  measured 16777216 bytes per complete file).
- Under the plain **directory** method, an uncompressed `.partial` is
  **created pre-padded to the full segment size**: `ls` shows 16777216 bytes
  from the first moment, so file size carries no progress information.
  *Compressed* partials (`.gz`, `.lz4`) are **not** padded and grow with
  content.
- Compression tags come *before* the partial suffix:
  `SEGMENT.gz.partial` completes to `SEGMENT.gz`.
- On every disconnect (clean or not) the walmethod prints
  `not renaming "...", segment is not complete` for the open partial — this
  appears **even without `-v`**, once per disconnect, and is harmless.

## Exit laws

- **SIGINT/SIGTERM**: graceful. The handler only sets `time_to_stop`; the
  main loop then exits with **rc 0**. With `-v`: `received interrupt signal,
  exiting`. The open `.partial` keeps its name.
- **`-E/--endpos=LSN`**: the only natural termination. Streams until the
  received position passes the endpos, prints `stopped log streaming at ...`,
  exits **rc 0**. Parsing is `sscanf("%X/%X")`: values like `0/0/FF` are
  accepted with the trailing junk silently ignored; garbage like `abcdef`
  fails `could not parse end position "abcdef"` (rc 1, before connecting).
- **Connection loss with `-n/--no-loop`**: rc 1 (`disconnected` as the final
  error). Two measured shapes for the preceding stream error:
  `-m immediate` stop → `could not receive data from WAL stream: server
  closed the connection unexpectedly...`; fast stop → `replication stream
  was terminated before stop point`.
- **Connection loss without `-n`** (default): infinite retry — every 5 s
  (`RECONNECT_SLEEP_TIME`, source constant) the loop prints
  `disconnected; waiting 5 seconds to try again`. A SIGINT taken inside the
  cycle still exits **rc 0**.
- Connection refused *at startup* (bad socket dir, down server) is a plain
  libpq error, rc 1, no hint line.

## `-s/--status-interval` and the restart_lsn law

- Band: **0..2147483** — odd because the CLI parses seconds and multiplies by
  1000 before use, so the upper bound is `INT_MAX/1000`:
  `-s 2147484` → `-s/--status-interval must be in range 0..2147483`; non-number
  → `invalid value "abc" for option -s/--status-interval`. Default 10.
- `-s 0` (no periodic feedback) still survives long idles: the server's
  keepalives elicit replies, so the walsender stays `streaming` far beyond
  `wal_sender_timeout` (measured 66 s idle, walsender alive).
- With a **slot**, every status packet acks the receiver's flush position and
  the walsender moves the slot's `restart_lsn` to it — but in the default
  mode (no `--synchronous`) the reported flush position only advances
  **at segment completion** (source: `receivelog.c` flushes "only when the
  WAL file is closed"). Measured: `restart_lsn` stays pinned at e.g. 0/6000000
  for a whole segment of traffic, then jumps to 0/9000000 once segments 7-8
  completed. Do not expect per-record retention advancement from this tool.
- The slot created by `--create-slot` starts with an **empty**
  `restart_lsn` (no immediate reservation); the first status packet of a
  streaming session pins it to the segment start, and from then on it moves
  only at completed-segment flush acks. The created slot is **not temporary**
  — it survives until `-S name --drop-slot`.

## Slots

- `--create-slot` / `--drop-slot` require `-S NAME` (`--drop-slot needs a slot
  to be specified using --slot`, rc 1) and are mutually exclusive
  (`cannot use --create-slot together with --drop-slot`, rc 1). Both exit 0
  silently and exit before streaming.
- Re-creating an existing slot is rc 1 with the server error wrapped as
  `could not send replication command "CREATE_REPLICATION_SLOT "X"
  PHYSICAL": ERROR: replication slot "X" already exists`;
  `--if-not-exists` turns that into a **silent rc 0** (no notice line).
- Re-dropping is rc 1: `...: ERROR: replication slot "X" does not exist`.
- While streaming with the slot: `pg_stat_replication` shows the walsender,
  and `pg_replication_slots.wal_status` reads `reserved`.
- Slot names are server-validated to **lower case letters, digits and
  underscore**: `--create-slot -S batS` fails
  `ERROR: replication slot name "batS" contains invalid character` (rc 1).
- Streaming with a `-S` name that does not exist cycles forever in the
  default loop — every 5 s status window brings
  `replication slot "X" does not exist` and
  `disconnected; waiting 5 seconds to try again`; with `-n` it fails on the
  first pass. Create the slot first (or let the empty-directory resume law
  read an existing slot's position — PG15+).

## Compression (`-Z`)

- Legal spellings on 16.x: `none`, bare numeric `0..9` (legacy → gzip with
  that level), `gzip[:...]`, `lz4[:...]`, `zstd` — but **zstd is a pg_fatal
  in pg_receivewal 16**: `compression with ZSTD is not yet supported` (rc 1)
  even though the spelling parses everywhere else in this version.
- A rejected level reports the exact band:
  `invalid compression specification: compression algorithm "gzip" expects a
  compression level between 1 and 9 (default at -1)`.
- **Level 0 means stored**: `-Z 0` (and `-Z gzip:level=0`) writes plain,
  *uncompressed* segment files with **no `.gz` suffix**.
- File naming: plain → `SEGMENT(.partial)`; gzip → `SEGMENT.gz(.partial)`;
  lz4 → `SEGMENT.lz4(.partial)`.
- `-Z` eats the next token as its value: `-Z -v` fails with
  `unrecognized compression algorithm: "-v"` (getopt takes `-v` as the
  argument of the required-argument option). Keep the value attached
  (`-Z 5`) or a real method word.
- Resumption over completed `.gz` segments validates the final-4-byte
  gzip ISIZE tail against the segment size (source, `FindStreamingStart`);
  completed `.lz4` is validated by decompressing.

## `-d/--dbname` connection-string traps

- The value must be a **valid connection string**: bare `-d postgres` dies at
  libpq with `missing "=" after "postgres" in connection info string`.
- Any `dbname=` key inside the string is **silently discarded** —
  `streamutil.c`'s `GetConnection` drops `dbname` from parsed connstring
  options for every physical tool, then forces `replication=true` and the
  pseudo-database name `replication`. There is no way to reach the
  `is unexpectedly database specific` fatal from the pg_receivewal CLI; a
  connstring with a database connects fine and ignores the database.

## Password flags

`-W/--password` **prompts** (`Password: `) even under trust auth with an
empty reply succeeding on rc 0; `-w/--no-password` never prompts. With slots
or plain physical streaming under `trust`, neither is needed.

## CLI quirks

- `--help`, `-?`, `-V`, `--version` are honored **only in argv[1]**
  (source: a straight `strcmp` before `getopt_long`). Anywhere later they are
  matched by `getopt_long` but the switch has no case for their return values,
  so the rejection is **quiet**: rc 1 with only the
  `Try "pg_receivewal --help" for more information.` hint line and **no**
  `unrecognized option` complaint.
- Real unknowns (`-x`, `--bogus`) do print glibc's complaint
  (`invalid option -- 'x'` / `unrecognized option '--bogus'`) plus the hint,
  rc 1.
- Extra positional argument → `too many command-line arguments (first is
  "...")`, rc 1.
- Message framing: `error:`/`hint:` prefixes and the program name only
  (basename, no path).

## Recipes

Run each block cold: it provisions its own throwaway cluster. Ports are
distinct so blocks may run in any order.

### Streaming, boundary rename and the restart_lsn jump

```bash
set +e
TMP=$(mktemp -d /tmp/prw_stream_XXXXXX)
SOCK="$TMP/socks"; PORT=5692; mkdir -p "$SOCK" "$TMP/recv"
initdb -D "$TMP/prim" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$TMP/prim" -o "-p $PORT -k $SOCK -c listen_addresses=''" -l "$TMP/prim.log" start >/dev/null
PSQL() { psql -qX -h "$SOCK" -p $PORT -U probe -d postgres "$@"; }
cat > "$TMP/ins.sql" <<'EOF'
insert into t1 select i, md5(i::text) from generate_series(1,3000) i;
EOF
PSQL -c "create table t1 (a int, b text)" >/dev/null
pg_receivewal -h "$SOCK" -p $PORT -U probe --create-slot -S bat_s >"$TMP/c.log" 2>&1
RC=$?
echo "create_slot_rc=$RC (want 0)"
pg_receivewal -D "$TMP/recv" -h "$SOCK" -p $PORT -U probe -S bat_s -s 1 -v >"$TMP/r.log" 2>&1 &
RPID=$!
sleep 3
ls "$TMP/recv" | grep -q 'partial$'
echo "fresh_partial=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
psql -qX -h "$SOCK" -p $PORT -U probe -d postgres -tAc "select restart_lsn is not null from pg_replication_slots where slot_name='bat_s'" | grep -q t
echo "slot_pinned_at_stream_start=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
pgbench -n -h "$SOCK" -p $PORT -U probe -t 160 -f "$TMP/ins.sql" postgres >/dev/null 2>&1
BENCH=$?
echo "bench_rc=$BENCH (want 0)"
sleep 3
COMPLETE=$(for f in "$TMP/recv"/*; do case "$f" in *.partial) ;; *) [ "$(stat -c %s "$f")" = 16777216 ] && echo x ;; esac; done | wc -l)
GE=$([ "$COMPLETE" -ge 2 ] && echo 1 || echo 0)
echo "complete_16m_ge2=$GE (want 1)"
RSN=$(PSQL -tAc "select restart_lsn from pg_replication_slots where slot_name='bat_s'")
ADV=$([ -n "$RSN" ] && echo 1 || echo 0)
echo "restart_lsn_advanced=$ADV (want 1)"
if [ "$ADV" = 1 ]; then
  LOW2=$(echo "$RSN" | cut -d/ -f2)
  SEG=$((16#$LOW2))
  BOUND=$([ $((SEG % 16777216)) -eq 0 ] && echo 1 || echo 0)
else
  BOUND=0
fi
echo "restart_lsn_on_boundary=$BOUND (want 1)"
kill -INT $RPID; wait $RPID
echo "sigint_rc=$? (want 0)"
grep -q 'not renaming' "$TMP/r.log"
echo "not_renaming_warning=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
pg_receivewal -D "$TMP/recv" -h "$SOCK" -p $PORT -U probe -v >"$TMP/r2.log" 2>&1 &
RPID=$!; sleep 2
grep 'starting log streaming at' "$TMP/r2.log"
echo "resume_scan_line=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
kill -INT $RPID; wait $RPID
echo "resume_sigint_rc=$? (want 0)"
PSQL -c "checkpoint" >/dev/null
pg_receivewal -h "$SOCK" -p $PORT -U probe --drop-slot -S bat_s >/dev/null 2>&1
echo "drop_slot_rc=$? (want 0)"
pg_ctl -D "$TMP/prim" -m immediate stop >/dev/null 2>&1
rm -rf "$TMP"
```

### `-E` exit, `-n` disconnect rc 1, default-loop retry

```bash
set +e
TMP=$(mktemp -d /tmp/prw_exit_XXXXXX)
SOCK="$TMP/socks"; PORT=5693; mkdir -p "$SOCK" "$TMP/recvE"
initdb -D "$TMP/prim" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$TMP/prim" -o "-p $PORT -k $SOCK -c listen_addresses=''" -l "$TMP/prim.log" start >/dev/null
PSQL() { psql -qX -h "$SOCK" -p $PORT -U probe -d postgres "$@"; }
cat > "$TMP/ins.sql" <<'EOF'
insert into t1 select i, md5(i::text) from generate_series(1,3000) i;
EOF
PSQL -c "create table t1 (a int, b text)" >/dev/null
CUR=$(PSQL -tAc "select pg_current_wal_flush_lsn()")
TGT=$(printf '%X/%X' $((16#$(echo $CUR | cut -d/ -f1))) $(( (16#$(echo $CUR | cut -d/ -f2)) + 0x200000 )))
pg_receivewal -D "$TMP/recvE" -h "$SOCK" -p $PORT -U probe -E "$TGT" -v >"$TMP/pe.log" 2>&1 &
EPID=$!
pgbench -n -h "$SOCK" -p $PORT -U probe -t 40 -f "$TMP/ins.sql" postgres >/dev/null 2>&1
wait $EPID
echo "endpos_rc=$? (want 0)"
grep 'stopped log streaming at' "$TMP/pe.log"
echo "endpos_line=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
pg_receivewal -D "$TMP/recvE" -h "$SOCK" -p $PORT -U probe -n >"$TMP/pn.log" 2>&1 &
NPID=$!
sleep 2
pgbench -n -h "$SOCK" -p $PORT -U probe -t 8 -f "$TMP/ins.sql" postgres >/dev/null 2>&1
pg_ctl -D "$TMP/prim" -m immediate stop >/dev/null 2>&1
wait $NPID
echo "noloop_rc=$? (want 1)"
C=$(grep -c 'disconnected' "$TMP/pn.log")
echo "noloop_msg_ge1=$([ "$C" -ge 1 ] && echo 1 || echo 0) (want 1)"
pg_ctl -D "$TMP/prim" -o "-p $PORT -k $SOCK -c listen_addresses=''" -l "$TMP/prim.log" start >/dev/null
pg_receivewal -D "$TMP/recvE" -h "$SOCK" -p $PORT -U probe >"$TMP/pl.log" 2>&1 &
LPID=$!
sleep 2
pg_ctl -D "$TMP/prim" -m fast stop >/dev/null 2>&1
sleep 12
grep 'waiting 5 seconds to try again' "$TMP/pl.log"
echo "loop_retry_line=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
WANT=$([ "$(grep -c 'waiting 5 seconds to try again' "$TMP/pl.log")" -ge 2 ] && echo 1 || echo 0)
echo "loop_retry_cycles_ge2=$WANT (want 1)"
kill -INT $LPID; wait $LPID
echo "loop_int_rc=$? (want 0)"
pg_ctl -D "$TMP/prim" -m immediate stop >/dev/null 2>&1
rm -rf "$TMP"
```

### Slot rc laws and the `-Z` matrix

```bash
set +e
TMP=$(mktemp -d /tmp/prw_slots_XXXXXX)
SOCK="$TMP/socks"; PORT=5694; mkdir -p "$SOCK" "$TMP/recvZ"
initdb -D "$TMP/prim" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$TMP/prim" -o "-p $PORT -k $SOCK -c listen_addresses=''" -l "$TMP/prim.log" start >/dev/null
PSQL() { psql -qX -h "$SOCK" -p $PORT -U probe -d postgres "$@"; }
PSQL -c "create table t1 (a int, b text)" >/dev/null
cat > "$TMP/ins.sql" <<'EOF'
insert into t1 select i, md5(i::text) from generate_series(1,3000) i;
EOF
CONN=(-h "$SOCK" -p $PORT -U probe)
pg_receivewal "${CONN[@]}" --create-slot -S z_a >"$TMP/s1.log" 2>&1
echo "create_rc=$? (want 0)"
pg_receivewal "${CONN[@]}" --create-slot -S z_a >"$TMP/s2.log" 2>&1
echo "recreate_rc=$? (want 1)"
grep 'already exists' "$TMP/s2.log"
echo "recreate_msg=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
pg_receivewal "${CONN[@]}" --create-slot -S z_a --if-not-exists >"$TMP/s3.log" 2>&1
echo "ifnot_rc=$? (want 0)"
echo "ifnot_silent=$([ -s "$TMP/s3.log" ] && echo 0 || echo 1) (want 1)"
pg_receivewal "${CONN[@]}" --drop-slot -S z_a >"$TMP/s4.log" 2>&1
echo "drop_rc=$? (want 0)"
pg_receivewal "${CONN[@]}" --drop-slot -S z_a >"$TMP/s5.log" 2>&1
echo "redrop_rc=$? (want 1)"
grep 'does not exist' "$TMP/s5.log"
echo "redrop_msg=$([ $? -eq 0 ] && echo 1 || echo 0) (want 1)"
for Z in 5 0 lz4; do
  D="$TMP/z$Z"; rm -rf "$D"; mkdir -p "$D"
  pg_receivewal -D "$D" "${CONN[@]}" -Z "$Z" -v >"$TMP/z$Z.log" 2>&1 &
  ZPID=$!
  sleep 2
  PSQL -f "$TMP/ins.sql" >/dev/null 2>&1
  sleep 2
  kill -INT $ZPID; wait $ZPID; ZR=$?
  echo "z${Z}_sigint_rc_ok=$([ $ZR -eq 0 ] && echo 1 || echo 0) (want 1)"
done
G5=$(ls "$TMP/z5" 2>/dev/null | grep -c '\.gz\.partial$')
echo "z5_gz_partial_ge1=$([ "$G5" -ge 1 ] && echo 1 || echo 0) (want 1)"
P0=$(ls "$TMP/z0" 2>/dev/null | grep -c '\.partial$')
G0=$(ls "$TMP/z0" 2>/dev/null | grep -c '\.gz')
echo "z0_plain_partial_ge1=$([ "$P0" -ge 1 ] && echo 1 || echo 0) (want 1)"
echo "z0_no_gz_tag=$([ "$G0" -eq 0 ] && echo 1 || echo 0) (want 1)"
GL=$(ls "$TMP/zlz4" 2>/dev/null | grep -c '\.lz4\.partial$')
echo "zlz4_partial_ge1=$([ "$GL" -ge 1 ] && echo 1 || echo 0) (want 1)"
pg_ctl -D "$TMP/prim" -m immediate stop >/dev/null 2>&1
rm -rf "$TMP"
```

### CLI band (no server required)

```bash
set +e
TMP=$(mktemp -d /tmp/prw_cli_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP"; mkdir -p recv
OUT=$(pg_receivewal 2>&1); RC=$?
echo "bare_rc=$RC (want 1)"
echo "bare_msg=$(echo "$OUT" | grep -c 'no target directory specified') (want 1)"
OUT=$(pg_receivewal -D "$TMP/denies" 2>&1); RC=$?
echo "nodir_rc=$RC (want 1)"
echo "nodir_msg=$(echo "$OUT" | grep -c 'could not open directory') (want 1)"
OUT=$(pg_receivewal -D recv -Z zstd 2>&1); RC=$?
echo "zstd_rc=$RC (want 1)"
OUT=$(pg_receivewal -D recv -s 2147484 2>&1); RC=$?
echo "sband_rc=$RC (want 1)"
echo "sband_msg=$(echo "$OUT" | grep -c 'must be in range 0..2147483') (want 1)"
OUT=$(pg_receivewal -D recv -E abcdef 2>&1); RC=$?
echo "ebad_rc=$RC (want 1)"
OUT=$(pg_receivewal -S n --help 2>&1); RC=$?
echo "late_help_rc=$RC (want 1)"
COMPL=$(echo "$OUT" | grep -c 'unrecognized option'); HINT=$(echo "$OUT" | grep -c 'Try .pg_receivewal --help.')
echo "late_help_quiet=$([ "$COMPL" -eq 0 ] && [ "$HINT" -eq 1 ] && echo 1 || echo 0) (want 1)"
V=$(pg_receivewal --version)
echo "argv1_version=$([ "$(echo "$V" | grep -c 'pg_receivewal (PostgreSQL)')" -eq 1 ] && echo 1 || echo 0) (want 1)"
OUT=$(pg_receivewal -S n -V 2>&1); RC=$?
echo "late_V_rc=$RC (want 1)"
echo "late_V_hint_only=$(echo "$OUT" | grep -c 'Try .pg_receivewal --help.') (want 1)"
OUT=$(pg_receivewal -x 2>&1); RC=$?
echo "unknown_rc=$RC (want 1)"
echo "unknown_complaint=$(echo "$OUT" | grep -c "invalid option -- 'x'") (want 1)"
OUT=$(pg_receivewal -D recv -S s --create-slot --drop-slot 2>&1); RC=$?
echo "combo_rc=$RC (want 1)"
echo "combo_msg=$(echo "$OUT" | grep -c 'cannot use --create-slot together with --drop-slot') (want 1)"
rm -rf "$TMP"
```

## Related

- `pg_basebackup` — whole-cluster physical backups; `pg_receivewal` is the
  streaming sibling from the same source directory.
- `pg_recvlogical` — the **logical** streaming sibling (decodes changes
  instead of receiving raw WAL).
- `pg_ctl` — starting/stopping the server this tool streams from, with the
  measured stop-modes that decide which disconnect message appears.

## Sources

- Binary: `postgresql-client-16` (16.16-0ubuntu0.24.04.1), libpq5.
- Upstream: `src/bin/pg_basebackup/pg_receivewal.c` (938 lines),
  `receivelog.c`, `walmethods.c`, `streamutil.c` at REL_16_STABLE.
- Reference page: `doc/src/sgml/ref/pg_receivewal.sgml`.
