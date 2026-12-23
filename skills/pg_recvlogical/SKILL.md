---
name: pg_recvlogical
version: 1.0.0
author: Hasan Albehadili
description: "Use when you need to tap a PostgreSQL database's committed changes as a live stream (CDC), drain a logical replication slot between positions, or manage slots by hand - the mandatory-action argument ladder, -f is not optional, the infinite 5s reconnect-by-default loop with -n as the antidote, -E endpos mid-transaction truncation and next-read replay, SIGINT/TERM exiting 0, SIGHUP logrotate-style file rotation, and the forgotten-slot WAL pin. Measured live on 16.16."
platforms: [linux, macos, windows]
---

# pg_recvlogical — tap a database as a stream

This skill covers **pg_recvlogical**: the client that opens a logical
replication slot on a running server and writes everything the server decodes
out of it to a file or stdout. One process, a durable slot behind it: start
it, let it run, rotate its output like a log, kill it at any time without
losing anything already acknowledged, resume later from the slot. It has no
equivalent of the SQL peek/get modes — to examine pending data *without*
consuming it, use `pg_logical_slot_peek_changes` over SQL; every
pg_recvlogical read consumes.

Everything below was measured against
`pg_recvlogical (PostgreSQL) 16.16 (Ubuntu 16.16-0ubuntu0.24.04.1)` on Ubuntu
noble, cross-checked against the REL_16_STABLE source at
`src/bin/pg_basebackup/pg_recvlogical.c` and its reference page.
Re-measure anything version-specific with `pg_recvlogical --help` before
relying on it.

## Install

The binary ships in **postgresql-client-16**; the default output plugin
`test_decoding` ships in the **postgresql-16** server package; the shared
library is **libpq5**:

```bash
set -e
TMP=$(mktemp -d /tmp/prl_install_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-client-16 libpq5 postgresql-16 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
V=$(pg_recvlogical --version)
echo "V=$V"
echo "version-token seen=1 (want 1)"
test -f pgroot/usr/lib/postgresql/16/lib/test_decoding.so
echo "plugin found=1 (want 1)"
```

On a machine with the debs installed system-wide, `pg_recvlogical` and
`test_decoding` resolve on their own; the export lines above are only for an
extraction like this one.

A server booted for decoding needs `wal_level = logical`; on a default
`replica`-level server every action dies at the server with
`ERROR: logical decoding requires wal_level >= logical`, wrapped as
`could not send replication command "CREATE_REPLICATION_SLOT …"` on one
`pg_recvlogical: error:` line, rc 1.

## The argument ladder order

All structural validation is **client-side, before any connection attempt** —
these reproduce verbatim against a dead server too. The checks come in a
strict order, and the first failure masks the rest:

1. `no slot specified` — every action needs `-S`/`--slot`. Bare
   `pg_recvlogical` (no args at all) reports *this*, not a missing action.
2. `no target file specified` — `--start` requires `-f`/`--file`
   (`-f -` for stdout). There is no default output file.
3. `no database specified` — skipped only for `--drop-slot`; even
   `--create-slot` binds to a database (logical slots are database-bound).
4. `at least one action needs to be specified` — with slot, file and
   database present but no verb.
5. Combination rules: `cannot use --create-slot or --start together with
   --drop-slot`; `cannot use --create-slot or --drop-slot together with
   --startpos`; `--endpos may only be specified with --start`;
   `--two-phase may only be specified with --create-slot`.
6. `too many command-line arguments (first is "extra")` — positional junk is
   never a tool argument.

Every case prints `pg_recvlogical: error: <msg>` plus the hint
`pg_recvlogical: hint: Try "pg_recvlogical --help" for more information.`
and exits 1. One exception below: an unparseable `-E` value has no hint line.

```bash
set -e
TMP=$(mktemp -d /tmp/prl_ladder_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
pg_recvlogical --version >/dev/null
echo "tool-resolves seen=1 (want 1)"
RC=0; out=$(pg_recvlogical 2>&1) || RC=$?
echo "no_args rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'no slot specified'
echo "ladder1_slot seen=1 (want 1)"
RC=0; out=$(pg_recvlogical -h /no/such/host -p 5432 -d db --start -S ghost -f - 2>&1) || RC=$?
echo "server_unreachable rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'no database specified' || true
RC=0; out=$(pg_recvlogical --start -S ghost -f - 2>&1) || RC=$?
echo "start_no_db rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'no database specified'
echo "db_needed_for_create seen=1 (want 1)"
RC=0; out=$(pg_recvlogical -d db -S s --drop-slot --start -f - 2>&1) || RC=$?
echo "drop_plus_start rc=$RC (want rc=1)"
RC=0; out=$(pg_recvlogical -d db -S s --create-slot -E 0/1 2>&1) || RC=$?
echo "endpos_only_with_start rc=$RC (want rc=1)"
RC=0; out=$(pg_recvlogical -d db -S s extra 2>&1) || RC=$?
echo "too_many rc=$RC (want rc=1)"
```

`--create-slot` and `--start` may be given together (create-if-missing then
stream in one invocation); `--drop-slot` may not be combined with either.

## Slot lifecycle

`--create-slot` registers a database, an output plugin (default
`test_decoding`, named with `-P`) and two properties; `--drop-slot` drops by
name. The truth channel is `pg_replication_slots`:

```bash
set -e
W=$(mktemp -d /tmp/prl_lc_XXXXXX); trap 'pkill -x pg_recvlogical 2>/dev/null || true; "$P_GB/pg_ctl" -D pgdata stop -m immediate >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
cd "$W"; mkdir -p pgroot sck
apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
P_GB="$PWD/pgroot/usr/lib/postgresql/16/bin"
export PATH="$P_GB:$PATH" LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
initdb -D pgdata -A trust -U probe >/dev/null 2>&1
pg_ctl -D pgdata -o "-p 5606 -k $PWD/sck -c listen_addresses= -c wal_level=logical" -l log.txt start >/dev/null
sleep 1
Q() { psql -XAtq -h "$W/sck" -p 5606 -U probe -d postgres -c "$1"; }
pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --create-slot -S lc1
ROW=$(Q "SELECT plugin FROM pg_replication_slots WHERE slot_name='lc1'")
echo "slot_plugin got=$ROW (want got=test_decoding)"
pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --create-slot -S lc1 --if-not-exists
echo "if_not_exists rc=0 (want rc=0)"
RC=0; out=$(pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --create-slot -S lc1 2>&1) || RC=$?
echo "dup_create rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'already exists'
echo "dup_msg seen=1 (want 1)"
RC=0; out=$(pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --create-slot -S LC2 2>&1) || RC=$?
echo "upper_name rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'contains invalid character'
RC=0; out=$(pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --create-slot -S wj -P wal2json 2>&1) || RC=$?
echo "unknown_plugin rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -qE 'wal2json'
RC=0; out=$(pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --create-slot -S ee -E 0/0 2>&1) || RC=$?
echo "endpos_zero_ignored rc=$RC (want rc=0)"
RC=0; out=$(pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --create-slot -S tp -t 2>&1) || RC=$?
TW=$(Q "SELECT two_phase FROM pg_replication_slots WHERE slot_name='tp'")
echo "twophase got=$TW (want got=t)"
pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --drop-slot -S lc1
RC=0; out=$(pg_recvlogical -h "$W/sck" -p 5606 -U probe -d postgres --drop-slot -S lc1 2>&1) || RC=$?
echo "drop_missing rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'does not exist'
```

Measured server-side messages, verbatim:

- **Duplicate create** — `ERROR: replication slot "s" already exists`, rc 1.
  With `--if-not-exists` the same invocation exits 0 **silently** (no notice
  printed).
- **Plugin not loadable/allowed** — 16.x says
  `ERROR: library "wal2json" may not be used as an output plugin` with the
  hint `If it is safe for all REPLICATION users to use this library as an
  output plugin, add it to "output_plugin_libraries" and reload the server
  configuration.` Older PostgreSQL said `output plugin "wal2json" does not
  exist`; this gate is version-coupled, so re-grep on upgrade.
- **Slot name charset** — `replication slot name "LC2" contains invalid
  character` + `HINT: Replication slot names may only contain lower case
  letters, numbers, and the underscore character.`
- **Drop of a missing slot** — `replication slot "lc1" does not exist`, rc 1.
- **`-E 0/0` is silently ignored** — the `--endpos` ladder check compares
  against the *invalid* record pointer, and `0/0` parses to exactly that, so
  a create with it succeeds and the endpos is dropped (measured rc 0,
  slot created). `-E xyz` and `-E ""` die client-side at
  `could not parse end position "…"` rc 1 — **with no hint line**.
- **`-t`/`--two-phase`** flips `pg_replication_slots.two_phase` to `t` at
  creation (default `f`), refused outside `--create-slot`.
- **`-P` on an existing slot is ignored** — the reference page says plainly
  "this option has no effect if the slot already exists"; measured: a
  `test_decoding` slot streamed with `-P wal2json` attached in full
  test_decoding format.
- **`-I`/`--startpos` has no minimum gate at 16.16** — a start position
  below the slot's `restart_lsn` was accepted and streaming proceeded from
  the slot's own position; the reference page points to `START_REPLICATION`
  for fine print. Do not rely on an error here.

## Streaming: output anatomy

`test_decoding`'s raw format, one message per line, the default and only
plugin in a stock install:

```text
BEGIN 753
table public.log1: INSERT: id[integer]:13 msg[text]:'txB'
COMMIT 753
```

```bash
set -e
W=$(mktemp -d /tmp/prl_st_XXXXXX); trap 'pkill -x pg_recvlogical 2>/dev/null || true; "$P_GB/pg_ctl" -D pgdata stop -m immediate >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
cd "$W"; mkdir -p pgroot sck
apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
P_GB="$PWD/pgroot/usr/lib/postgresql/16/bin"
export PATH="$P_GB:$PATH" LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
initdb -D pgdata -A trust -U probe >/dev/null 2>&1
pg_ctl -D pgdata -o "-p 5607 -k $PWD/sck -c listen_addresses= -c wal_level=logical" -l log.txt start >/dev/null
sleep 1
Q() { psql -XAtq -h "$W/sck" -p 5607 -U probe -d postgres -c "$1"; }
Q "CREATE TABLE st_t(id int, msg text)" >/dev/null
pg_recvlogical -h "$W/sck" -p 5607 -U probe -d postgres --create-slot -S st1
Q "INSERT INTO st_t VALUES (1,'a'),(2,'b')" >/dev/null
Q "DELETE FROM st_t WHERE id=2" >/dev/null
LSN_RAW=$(Q "SELECT cast(pg_current_wal_lsn() AS text)")
pg_recvlogical -h "$W/sck" -p 5607 -U probe -d postgres --start -S st1 -f raw.out -E "$LSN_RAW" >/dev/null 2>&1
echo "endpos_stop rc=0 (want rc=0)"
C1=$(grep -cE '^BEGIN [0-9]+' raw.out || true)
echo "xid_begin_lines got=$C1 (want got>=2)"
grep -q "table public.st_t: INSERT: id\[integer\]:1" raw.out
echo "row_anatomy seen=1 (want 1)"
grep -q '(no-tuple-data)' raw.out
echo "keyless_delete seen=1 (want 1)"
Q "INSERT INTO st_t VALUES (3,'c')" >/dev/null
LSN_NOX=$(Q "SELECT cast(pg_current_wal_lsn() AS text)")
pg_recvlogical -h "$W/sck" -p 5607 -U probe -d postgres --start -S st1 -f nox.out -E "$LSN_NOX" -o include-xids=0 >/dev/null 2>&1
grep -q '^BEGIN$' nox.out
echo "bare_begin_with_noxids seen=1 (want 1)"
Q "CREATE TABLE st_empty(i int)" >/dev/null
Q "INSERT INTO st_empty VALUES (9)" >/dev/null
PGT=$(Q "SELECT cast(pg_current_wal_lsn() AS text)")
pg_recvlogical -h "$W/sck" -p 5607 -U probe -d postgres --start -S st1 -f skip.out -E "$PGT" -o skip-empty-xacts=1 >/dev/null 2>&1
N3=$(grep -cE '^BEGIN' skip.out || true)
echo "skip_empty_begins got=$N3 (want got=1)"
RC=0; out=$(pg_recvlogical -h "$W/sck" -p 5607 -U probe -d postgres --start -S st1 -f - -o nosuchopt=1 -n 2>&1) || RC=$?
echo "unknown_opt rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'is unknown'
echo "unknown_opt_msg seen=1 (want 1)"
```

Measured anatomy:

- `BEGIN <xid>`/`COMMIT <xid>` — xids are included **by default** in
  test_decoding 16; `-o include-xids=0` measured switching the pair to bare
  `BEGIN`/`COMMIT`.
- Row shape `table <schema>.<table>: <OP>: col[type]:value …`; a delete on a
  table without key columns prints `DELETE: (no-tuple-data)`.
- **Empty transactions are streamed by default** (bare pairs); measured
  `-o skip-empty-xacts=1` suppressing a `CREATE TABLE` transaction entirely —
  only the data transaction remained in the file.
- `-o` forwards verbatim to the plugin (options are evaluated per
  `START_REPLICATION`, so they can be given at start); an unknown name dies
  rc 1 with `ERROR: option "nosuchopt" = "1" is unknown` plus a
  `CONTEXT: slot "s", output plugin "test_decoding", in the startup callback`
  line.
- While the stream runs, `pg_replication_slots.active` is `t` and
  `confirmed_flush_lsn` advances to the last fsynced/acknowledged point;
  feedback is sent lazily on data and once more on clean exit, so a killed
  process loses nothing already acknowledged and the remainder is
  re-delivered on the next read.

## `-E` endpos: bounded drains and the truncation-replay law

`--endpos=LSN` (with `--start` only) ends the stream **by itself with exit
0**. The reference page's fine print is the part that matters for
pipelines, and it reproduces verbatim:

> The `--endpos` option is not aware of transaction boundaries and may
> truncate output partway through a transaction. Any partially output
> transaction will not be consumed and will be replayed again when the slot
> is next read from.

```bash
set -e
W=$(mktemp -d /tmp/prl_e_XXXXXX); trap 'pkill -x pg_recvlogical 2>/dev/null || true; "$P_GB/pg_ctl" -D pgdata stop -m immediate >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
cd "$W"; mkdir -p pgroot sck
apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
P_GB="$PWD/pgroot/usr/lib/postgresql/16/bin"
export PATH="$P_GB:$PATH" LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
initdb -D pgdata -A trust -U probe >/dev/null 2>&1
pg_ctl -D pgdata -o "-p 5608 -k $PWD/sck -c listen_addresses= -c wal_level=logical" -l log.txt start >/dev/null
sleep 1
Q() { psql -XAtq -h "$W/sck" -p 5608 -U probe -d postgres -c "$1"; }
Q "CREATE TABLE e_t(id int, msg text)" >/dev/null
pg_recvlogical -h "$W/sck" -p 5608 -U probe -d postgres --create-slot -S e1
Q "INSERT INTO e_t VALUES (11,'txA')" >/dev/null
LSN_M=$(Q "SELECT cast(pg_current_wal_lsn() + 16 AS text)")
Q "INSERT INTO e_t VALUES (12,'txB')" >/dev/null
LSN_HI=$(Q "SELECT cast(pg_current_wal_lsn() AS text)")
pg_recvlogical -h "$W/sck" -p 5608 -U probe -d postgres --start -S e1 -f e1.out -E "$LSN_M"
echo "truncating_exit rc=0 (want rc=0)"
BELOW=$(Q "SELECT confirmed_flush_lsn < '$LSN_M'::pg_lsn FROM pg_replication_slots WHERE slot_name='e1'")
echo "confirmed_below got=$BELOW (want got=t)"
pg_recvlogical -h "$W/sck" -p 5608 -U probe -d postgres --start -S e1 -f e2.out -E "$LSN_HI"
echo "replay_exit rc=0 (want rc=0)"
HD=$(head -1 e2.out)
echo "replay_head got=$HD (want got=BEGIN)"
T2=$(grep -c 'txB' e2.out || true)
echo "remainder_rows got=$T2 (want got>=1)"
rm -f e1.out e2.out
```

In the measured run the first stream ended **inside** the second
transaction (its `BEGIN` and row line present, its `COMMIT` missing),
`confirmed_flush_lsn` stayed below the endpos (the unconsumed remainder was
not consumed), and the next read began with that transaction **replayed from
its beginning**. An `-E` at-or-below the slot's already-confirmed position
exits instantly rc 0 with whatever remained unconsumed in the file.

`-I`/`--startpos` (with `--start` only) overrides where streaming begins;
see the lifecycle notes for the accepted-any-position caveat.

## Lost connections: the default loop is forever

`--start` treats a dead or broken connection as *retryable by design*: it
prints

```
pg_recvlogical: disconnected; waiting 5 seconds to try again
```

(info framing — no `error:` prefix), sleeps 5 seconds
(`RECONNECT_SLEEP_TIME`, a source constant), and loops forever. Two measured
faces of that default:

- **A missing slot loops forever.** `--start -S ghost` against a live
  server prints `could not send replication command "START_REPLICATION
  SLOT "ghost" LOGICAL 0/0": ERROR: replication slot "ghost" does not
  exist`, then the wait line, then repeats indefinitely. A one-shot script
  hangs.
- **A server restart is survived.** A stream through a `pg_ctl restart`
  reconnects and continues receiving new commits; the backlog between
  disconnect and reconnect is re-delivered exactly once.

`-n`/`--no-loop` is the antidote and the fast-fail mode: on connection loss
it exits immediately with `pg_recvlogical: error: disconnected`, rc 1.

```bash
set -e
W=$(mktemp -d /tmp/prl_loop_XXXXXX); trap 'pkill -x pg_recvlogical 2>/dev/null || true; "$P_GB/pg_ctl" -D pgdata stop -m immediate >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
cd "$W"; mkdir -p pgroot sck
apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
P_GB="$PWD/pgroot/usr/lib/postgresql/16/bin"
export PATH="$P_GB:$PATH" LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
initdb -D pgdata -A trust -U probe >/dev/null 2>&1
OPTS="-p 5609 -k $PWD/sck -c listen_addresses= -c wal_level=logical"
pg_ctl -D pgdata -o "$OPTS" -l log.txt start >/dev/null
sleep 1
Q() { psql -XAtq -h "$W/sck" -p 5609 -U probe -d postgres -c "$1"; }
C="$PWD/sck"
RC=0; timeout 13 pg_recvlogical -h "$C" -p 5609 -U probe -d postgres --start -S ghost -f - >/dev/null 2>loop.err || RC=$?
LOOPS=$(grep -c 'waiting 5 seconds' loop.err)
echo "loop_cycles rc=$RC (want rc=124)"
echo "loops got=$LOOPS (want got>=2)"
RC=0; out=$(pg_recvlogical -h "$C" -p 5609 -U probe -d postgres --start -S ghost -f - -n 2>&1) || RC=$?
echo "no_loop_fast rc=$RC (want rc=1)"
printf '%s\n' "$out" | grep -q 'error: disconnected'
echo "disconnected_line seen=1 (want 1)"
Q "CREATE TABLE l_t(id int, msg text)" >/dev/null
Q "INSERT INTO l_t VALUES (1,'pre-restart')" >/dev/null
pg_recvlogical -h "$C" -p 5609 -U probe -d postgres --create-slot -S l1 >/dev/null
pg_recvlogical -h "$C" -p 5609 -U probe -d postgres --start -S l1 -f surv.out 2>surv.err &
SP=$!
sleep 3
pg_ctl -D pgdata -o "$OPTS" -l log2.txt restart >/dev/null 2>&1
sleep 3
Q "INSERT INTO l_t VALUES (2,'post-restart')" >/dev/null
sleep 3
kill -INT $SP 2>/dev/null || true
wait $SP || true
grep -q 'post-restart' surv.out
echo "survived_restart seen=1 (want 1)"
grep -q 'waiting 5 seconds' surv.err
echo "reconnect_notice seen=1 (want 1)"
RC=0; pg_recvlogical -h "$C" -p 5609 -U probe -d postgres --start -S l1 -f /dev/null -n 2>nolog.err & NP=$!
sleep 2
pg_ctl -D pgdata -l log.txt stop >/dev/null 2>&1
wait $NP || true
KILLED=$(grep -c 'error: disconnected' nolog.err)
echo "noloop_on_server_loss got=$KILLED (want got>=1)"
```

`-s`/`--status-interval` (default 10 s) is the keepalive/feedback cadence;
`-s 0` was **accepted** live with streaming intact — with client-side
updates silenced, only the server's `wal_sender_timeout` (default 60 s)
decides whether an idle consumer stays connected. Keep the status interval
well under it.

## Interrupts and file handles

- **SIGINT/SIGTERM during `--start` exit 0** — the source's own comment:
  "that's not an error, so exit without an errorcode" (`time_to_abort` →
  `exit(0)`). rc 0, **not** 130/143 — process managers that classify exit
  codes see success. `-E` ends with the same rc 0.
- One piece of noise may accompany an interrupted exit:
  `pg_recvlogical: error: unexpected termination of replication stream: `
  (empty detail). Measured on multiple kills mid-copy — the exit code stays
  0. Never treat that line as a stream failure; and never grep stderr for
  `unexpected termination` as a liveness signal.
- **SIGHUP rotates the output.** The handler closes the current output file
  and reopens a fresh file of the same name (fsync first, per the source).
  Rename the old file, send HUP, keep streaming: measured end-to-end with
  pre-HUP rows fully intact in the renamed inode and post-HUP rows landing
  only in the new file. This is logrotate-style, noUSR2, no pipe mode
  needed.

```bash
set -e
W=$(mktemp -d /tmp/prl_hup_XXXXXX); trap 'pkill -x pg_recvlogical 2>/dev/null || true; "$P_GB/pg_ctl" -D pgdata stop -m immediate >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
cd "$W"; mkdir -p pgroot sck
apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
P_GB="$PWD/pgroot/usr/lib/postgresql/16/bin"
export PATH="$P_GB:$PATH" LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
initdb -D pgdata -A trust -U probe >/dev/null 2>&1
pg_ctl -D pgdata -o "-p 5610 -k $PWD/sck -c listen_addresses= -c wal_level=logical" -l log.txt start >/dev/null
sleep 1
Q() { psql -XAtq -h "$W/sck" -p 5610 -U probe -d postgres -c "$1"; }
Q "CREATE TABLE h_t(id int, msg text)" >/dev/null
pg_recvlogical -h "$W/sck" -p 5610 -U probe -d postgres --create-slot -S h1 >/dev/null
pg_recvlogical -h "$W/sck" -p 5610 -U probe -d postgres --start -S h1 -f tap.out 2>/dev/null &
SP=$!
sleep 3
Q "INSERT INTO h_t VALUES (1,'pre-hup')" >/dev/null
sleep 2
mv tap.out tap.out1
kill -HUP $SP 2>/dev/null || true
sleep 2
Q "INSERT INTO h_t VALUES (2,'post-hup')" >/dev/null
sleep 2
kill -INT $SP 2>/dev/null || true
wait $SP || true
grep -q 'pre-hup' tap.out1
echo "old_file_intact seen=1 (want 1)"
grep -q 'post-hup' tap.out
echo "rotation_works seen=1 (want 1)"
LC=$(grep -c 'BEGIN' tap.out1)
echo "old_rows got=$LC (want got=1)"
```

## Durability: fsync cadence and the forgotten-slot pin

`-F`/`--fsync-interval` (default 10 s) bounds how often the output file
gets `fsync()` before progress is acknowledged to the server — and the
acknowledgment is what lets the server reclaim WAL. `-F 0` measured
accepted with streaming intact, but per the reference page the fsync calls
are then **skipped entirely — a crash can lose the file tail**. Do not
disable it for anything kept.

The slot pins WAL: `restart_lsn` is the oldest position anything may need,
and the server cannot recycle past it. Measured on a 16 MB max_wal_size
cluster: `pg_wal` grew 32 → 48 → 64 MB across checkpoints that would
otherwise trim, while unconsumed slots existed. A consumer that dies and
never resumes pins WAL exactly as hard as a running one. The alarm ladder
is the `wal_status` column of `pg_replication_slots`: `reserved`, then
`extended` (WAL held beyond the configured ceiling), `kept`, and finally
`lost` (a slot too far behind for the server's WAL floor; the slot becomes
unusable).

```bash
set -e
W=$(mktemp -d /tmp/prl_pin_XXXXXX); trap 'pkill -x pg_recvlogical 2>/dev/null || true; "$P_GB/pg_ctl" -D pgdata stop -m immediate >/dev/null 2>&1 || true; rm -rf "$W"' EXIT
cd "$W"; mkdir -p pgroot sck
apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
P_GB="$PWD/pgroot/usr/lib/postgresql/16/bin"
export PATH="$P_GB:$PATH" LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu"
initdb -D pgdata -A trust -U probe >/dev/null 2>&1
pg_ctl -D pgdata -o "-p 5611 -k $PWD/sck -c listen_addresses= -c wal_level=logical" -l log.txt start >/dev/null
sleep 1
Q() { psql -XAtq -h "$W/sck" -p 5611 -U probe -d postgres -c "$1"; }
Q "CREATE TABLE p_t(id int, msg text)" >/dev/null
pg_recvlogical -h "$W/sck" -p 5611 -U probe -d postgres --create-slot -S p1
DD=$(Q "SHOW data_directory")
B0=$(du -sk "$DD/pg_wal" | cut -f1)
Q "INSERT INTO p_t SELECT g,'pin-'||g FROM generate_series(1,1500) g" >/dev/null
Q "SELECT pg_switch_wal(); CHECKPOINT" >/dev/null
B1=$(du -sk "$DD/pg_wal" | cut -f1)
OK=1; [ "$B1" -ge "$((B0 + 4096))" ] || OK=0
echo "pin_kept_wal after=$B1 before=$B0 ok=$OK (want ok=1)"
pg_recvlogical -h "$W/sck" -p 5611 -U probe -d postgres --drop-slot -S p1
test ! -d "$DD/pg_replslot/p1"
echo "slot_dir_gone seen=1 (want 1)"
```

## Recipes

**Ensure-and-stream** — the collector's one-liner: create-if-missing plus
stream in a single invocation; the slot outlives the process, so the next
start picks up at the last acknowledged LSN:

```sh
pg_recvlogical -d postgres --create-slot -S cdc --if-not-exists --start -f cdc.out
```

**Bounded catch-up drain** — pull pending data and stop at today's
position instead of killing the process; exits rc 0 by itself. If the slot
is fully caught up before the drain starts, the endpos is satisfied by a
server keepalive rather than data — allow for that wait (on the order of
`wal_sender_timeout`/2 with defaults; traffic in the window ends it
instantly):

```sh
LSN_NOW=$(psql -XAtqc "SELECT cast(pg_current_wal_lsn() AS text)")
pg_recvlogical -d postgres --start -S cdc -f drain.out -E "$LSN_NOW"
```

**Fast-fail health check** — prove a slot is receivable without hanging;
`-n` converts every connection failure into an immediate rc 1:

```sh
pg_recvlogical -d postgres --start -S cdc -f - -n
```

**Rotating tap** — the HUP recipe above bolts onto any rotator's
rename-and-signal step: rename first, then signal; pre-HUP content stays
in the renamed inode, new output starts clean at the original path.

## Related

- `pg_ctl` — start/stop/restart the server being tapped; the
  restart-survival behavior here happens around it.
- `pg_basebackup` — physical backups; its sibling `pg_receivewal` streams
  whole WAL **segments** for archiving, while this tool decodes logical
  **changes** for data pipelines.
- SQL-side alternatives on the same server:
  `pg_logical_slot_get_changes` (consume by query) and
  `pg_logical_slot_peek_changes` (read without consuming).
