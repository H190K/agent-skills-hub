---
name: pg_ctl
version: 1.0.0
author: Hasan Albehadili
description: "Drive a PostgreSQL server from the shell with pg_ctl plus the pg_isready probe — start/initdb, the shutdown-mode ladder (smart/fast/immediate), restart, reload, promote, logrotate. Measured on 16.16: the full exit-code contract (status 3 via LSB, 4 only for status on a bad data directory), status is exclusively pidfile-mediated and a forged or clobbered pidfile makes it lie on a live server, start warns on any pre-existing pidfile, a start without -l captures the server's whole-lifetime output in the launcher's stdout, and promote semantics. Use when starting/stopping clusters from scripts or when a status or stop result does not match reality."
---

# pg_ctl — the cluster driver, measured on 16.16

`pg_ctl` starts, stops, restarts, reloads, promotes and status-checks a
PostgreSQL data directory without going near a client protocol. It works
through two files in the data directory — `postmaster.pid` (also called the
data-directory lock file) and `postmaster.opts` (the server options of the
last start) — and its verdicts are only as good as those files. `pg_isready`
is the companion process-liveness probe: it connects enough to know whether
the server is accepting connections, rejecting them (recovery or shutdown),
or not there at all, and it never needs a password or a database to exist.

Everything below was measured live on PostgreSQL 16.16 (Ubuntu noble,
`postgresql-16 16.16-0ubuntu0.24.04.1`) against scratch trust-auth clusters
driven through clean and dirty stops, live clients, socket-port collisions,
real `pg_basebackup`-derived standbys, promotion and signal kills, with
source checks against the `REL_16_STABLE` tree where the strings came from
`pg_ctl.c`, `postmaster.c` and the `pg_isready` reference page. Flag surfaces
are version-build bound — re-read `--help` on your build before trusting an
unmeasured flag.

## Tool layout and install

`pg_ctl`, `pg_isready`, `initdb` and `postgres` ship in the **server**
package (`postgresql-16`, under `usr/lib/postgresql/16/bin/`); `psql` ships
in the client package. Without root:

```bash
apt-get download postgresql-16 postgresql-client-16 libpq5
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
pg_ctl --version
```

## The exit-code contract

| rc | meaning | shapes measured |
| - | - | - |
| 0 | success | start/stop/restart done, `status` on a running server, `promote` done |
| 1 | everything else | usage errors, failed start/stop, stop on a stopped cluster, promote refusals, bad `PGDATA` for non-status commands |
| 3 | `status` on a stopped server | `pg_ctl: no server running` |
| 4 | `status` on a missing/mangled `PGDATA` | `directory "X" does not exist` |

rc 3 and rc 4 come from the Linux Standard Base init-script contract that the
source cites directly (`status()` returns 3 when the program is not running;
the data-directory check returns 4 for status, 1 for other operations —
`exit(is_status_request ? 4 : 1)` in `get_pgpid()`). The rc-4 branch is
status-only: `pg_ctl -D /nonexistent stop` reports the same message but rc 1.

Only `status` ever leaves rc 3/4. Every other subcommand is binary.

## Start, stop, restart, reload

```bash
pg_ctl -D "$DATA" -l "$LOG" start -o "-p 5617 -k /abs/socket/dir -c listen_addresses=''"
pg_ctl -D "$DATA" status        # rc 0 running / rc 3 stopped
pg_ctl -D "$DATA" stop          # -m fast is the default mode
pg_ctl -D "$DATA" reload        # 'server signaled', SIGHUP
pg_ctl -D "$DATA" restart -m fast
```

The `status` output on a running server is the PID line plus the exact server
command line copied from `postmaster.opts`:

```
pg_ctl: server is running (PID: 1820804)
/usr/.../postgres "-D" "P" "-p" "5617" "-k" "/abs/socket/dir" "-c" "listen_addresses="
```

Measured message shapes: start prints `waiting for server to start.... done`
then `server started`; stop prints `waiting for server to shut down.... done`
then `server stopped`; `reload` and `logrotate` print `server signaled` /
`server signaled to rotate log file`. The dots advance once per second of
waiting — five dots means five polls.

### restart falls back to start, noisily

`pg_ctl restart` on a stopped cluster prints the same "PID file does not
exist / Is server running?" notice that a bare `stop` would, adds
`trying to start server anyway`, and boots the server. Measured rc 0. So a
restart that "works" on a down cluster does not prove the cluster was up
before — check `status` first if that distinction matters.

### start warns on ANY pre-existing pidfile

`pg_ctl start` reads `postmaster.pid` and, if a nonzero pid is there at all,
writes to stderr:

```
pg_ctl: another server might be running; trying to start server anyway
```

Measured with a pid for a process that died days ago and with a numeric
nonsense pid: the warning fires because **start performs no liveness check**
(source: `do_start()` warns whenever `get_pgpid()` returns nonzero, before
any `kill(pid, 0)`). It then overwrites the file and boots normally, rc 0.
The warning is noise on every restart-after-crash start; do not script
around it by grepping for success text — check rc.

### Two refusal surfaces when the server is already running

Starting a second server into a busy data directory fails in one of two
places, both measured, both fatal in the *server log*, not in pg_ctl output:

- data-directory lock: `FATAL: lock file "postmaster.pid" already exists`
  with a `HINT: Is another postmaster (PID ...) running in data directory ...?`
- socket-directory lock: `FATAL: lock file "/abs/dir/.s.PGSQL.5617.lock"
  already exists` with a corresponding hint.

pg_ctl then reports `waiting for server to start.... stopped waiting`,
`pg_ctl: could not start server`, `Examine the log output.` and rc 1.
The original cluster is unharmed and keeps serving.

A **port collision alone does not stop a second cluster**: two clusters with
`listen_addresses=''` and the same `-p` in *different* `-k` socket
directories start fine side by side (measured, both accepting). Unix-socket
ports are per-directory; TCP ports are the global ones.

### initdb mode: `-o` flags go to initdb, not to postgres

`pg_ctl -D DIR initdb -o "OPTIONS"` passes OPTIONS to `initdb`. Server-only
flags are refused by initdb's own option parser, and pg_ctl wraps it as
`pg_ctl: database system initialization failed`, rc 1. Measured:
`-o "-p 5700 -k dir ..."` fails with `initdb: invalid option -- 'p'`.
Port and socket directory are start-time options (`start -o`), not init-time
options.

### Where the server's output goes: the `-l` trap

This is the sharpest operational trap in the tool:

- **Without `-l`**, the server's stdout+stderr are redirected to pg_ctl's
  stdout for the *entire lifetime of the server*. Because the postmaster
  outlives pg_ctl, log lines from unrelated later events (a shutdown
  triggered by a later `-s` stop, background errors) print to whatever
  terminal or pipe captured the original `pg_ctl start`. Measured twice:
  a failed start's boot errors appeared inline in `pg_ctl`'s stdout after
  `waiting for server to start....`, and a later shutdown's log lines
  (`received fast shutdown request` ... `database system is shut down`)
  spewed into a completely different later command.
- `-s/--silent` silences only pg_ctl's own messages; it changes nothing
  about where the *server's* output lands.
- **With `-l FILE`**, all server output goes to FILE — and on a failed
  start pg_ctl does NOT dump the log tail. Measured: the only diagnostics on
  the failure are `pg_ctl: could not start server` and `Examine the log
  output.` on stderr, rc 1; the actual `FATAL: lock file ... already exists`
  lines are in the log file only. Read the file.

Always pass `-l` for anything daemonized or scripted, and when a start fails
look there first.

## Shutdown modes and the timing traps

```bash
pg_ctl -D "$DATA" stop -m smart     # wait for clients to leave
pg_ctl -D "$DATA" stop              # -m fast: disconnect clients, checkpoint
pg_ctl -D "$DATA" stop -m immediate # SIGQUIT: no clean shutdown
```

- `-m fast` is the default and what you usually want: it disconnects sessions
  and checkpoints cleanly. Measured: shuts down under a second on idle
  clusters even with open idle sessions.
- `-m smart` waits for clients to disconnect on their own and has no timeout
  of its own beyond `-t`: with a live `SELECT pg_sleep(20)` client and
  `-t 2`, measured output is `waiting for server to shut down..... failed`,
  then `pg_ctl: server does not shut down` plus the HINT recommending
  `-m fast` to force session disconnects, rc 1. **pg_ctl gives up; the
  server does not**: the smart shutdown continues server-side and completes
  when the client leaves (measured: status rc 3 a few seconds later).
- `-W/--no-wait` fires the signal and returns immediately: `stop -W -m fast`
  measured `server shutting down` rc 0, with the actual stop completing in
  the background.
- `-m immediate` aborts postmaster and backends via SIGQUIT. Measured rc 0
  and the usual `server stopped` message; `pg_controldata` read immediately
  after still shows **`in production`** — an immediate stop does not rewrite
  the control state (the "crashed" record is the missing clean shutdown, not
  a state string). The next start replays WAL and logs
  `database system was interrupted; last known up at <ts>` and `redo is not
  required` (or `redo starts at / redo done at ...` when WAL was in flight);
  state returns to `in production` after the clean restart.

### `kill`: raw signals by explicit PID, skipping the pidfile

```bash
pg_ctl kill TERM 1234
```

Allowed signal names (measured from `--help`): `ABRT HUP INT KILL QUIT TERM
USR1 USR2`. Invalid names refuse at once: `pg_ctl: unrecognized signal name
"BOGUS"`, rc 1; a missing process gives `pg_ctl: could not send signal 15
(PID: 999999): No such process`, rc 1. A real kill validates the semantics:
`pg_ctl kill TERM <real postmaster pid>` shut a live server down cleanly,
removed both socket files, and left `status` at rc 3.

The postmaster maps signals to shutdown modes (source: `postmaster.c`,
shutdown-request handler): **SIGTERM = smart** ("smart is implied if the
other two flags aren't set"), **SIGINT = fast**, **SIGQUIT = immediate**.
So `pg_ctl kill TERM` is a smart shutdown that no `-t` can bound — with a
stubborn client it waits for that client forever.

## postmaster.pid anatomy

Eight newline-terminated lines while a server runs (both unix-socket and TCP
variants measured; TCP differs only in line 6):

```
1  1820804                                  postmaster PID
2  /abs/path/to/data                        data directory
3  1797404509                               start time, seconds since epoch
4  5617                                     port
5  /abs/socket/dir                          first unix-socket directory
6  localhost                                listen_addresses (empty line when '')
7   40790889    426029                       SysV shared-memory key and id
8  ready                                    status: ready / starting... 
```

Line 3 verifies as an epoch stamp (`date -d @1797404509` reproduced the
postmaster's actual start minute, measured). Line 7's id changes between
restarts. Line 8 is written with trailing spaces (`ready   `) and flips to
`stopping` (source: `PM_STATUS_STOPPING`) once a shutdown request is being
processed. `postmaster.opts`, next to it, holds the exact server command
line of the last start — that is what `status` echoes — and
`postmaster.opts.old` preserves the previous one across `restart`.

On a clean stop postmaster removes the pidfile, the unix socket and the
`.s.PGSQL.<port>.lock` files (measured: the socket directory is empty after
`stop`). A killed or crashed postmaster leaves them behind; the next bind
tolerates a leftover socket lock because the pid recorded inside it is
checked for liveness (a rebind into the same directory after `kill -9`
succeeded, measured).

## status is pidfile-mediated — and it lies

`pg_ctl status` is a two-step read (source: `do_status()` +
`postmaster_is_alive()`): read the first line of `postmaster.pid`, then
decide that pid is alive. The liveness test has exactly three exclusions,
all deliberate (source comments verbatim): the pid is not pg_ctl's own pid,
not its parent's — and an `EPERM` from `kill(pid, 0)` counts as **not alive**
("a different user's process is not the postmaster we are after"). Anything
else with a live pid is reported as running. Measured consequences:

- A forged pidfile naming any **other live same-user process** (a random
  daemon or sleep) returns `pg_ctl: server is running (PID: N)` rc 0, with
  the stale `postmaster.opts` line printed underneath — a complete false
  positive.
- A pidfile naming a **dead** pid returns `no server running` rc 3 even when
  the *real* server is still running, because the pidfile was overwritten
  after boot.
- An **empty** pidfile on a live server: `pg_ctl: the PID file
  "P/postmaster.pid" is empty`, rc 1. A pidfile holding only a newline:
  `pg_ctl: invalid data in PID file "P/postmaster.pid"`, rc 1. Both are
  `get_pgpid()` parse failures, not status verdicts.
- `pid 1` and other foreign-uid pids read as not running (EPERM rule).

Script against `status` accordingly: treat rc 0 as a claim backed only by the
pidfile, and cross-check the ones that matter with `pg_isready` (a real
connection probe) or find the truth with `ps -eo pid,cmd | grep "postgres
-D <dir>"`. The recovery path for a lying pidfile is the same pair:
`pg_ctl kill` takes its pid as an argument and never consults the pidfile
(measured: it stopped a live server whose pidfile had been clobbered to a
dead pid, after which `status` was honest again).

## Promote: needs a standby, verifies by timeline

Promote only applies to a cluster actually in recovery. The setup measured
end to end: take a base backup of a primary with `pg_basebackup -R` (writes
an empty `standby.signal` and a `primary_conninfo` into
`postgresql.auto.conf`, measured contents), start it, and the standby is
indistinguishable from a primary to the stock probes — `status` reports
`server is running` and `pg_isready` reports `accepting connections` even
while `SELECT pg_is_in_recovery()` is `t` (a hot standby accepts read-only
connections).

```bash
pg_ctl -D "$STANDBY" promote
# waiting for server to promote.... done
# server promoted
psql -c "SELECT pg_is_in_recovery();"                    # f
psql -c "SELECT timeline_id FROM pg_control_checkpoint();"  # 1 -> 2
```

Measured refusal shapes, all rc 1:

- promoting a running primary (or an already-promoted former standby):
  `pg_ctl: cannot promote server; server is not in standby mode`
- promoting a stopped cluster: the familiar `PID file ... does not exist /
  Is server running?`

The default wait (`-w`) blocks until recovery has actually ended — measured
`server promoted` with `pg_is_in_recovery()` already `f` on return. `-W`
detaches and `-t SECS` bounds the wait (same seconds family as stop; the
default comes from `PGCTLTIMEOUT` when set, else the built-in default).
One measured nuance: a standby with `recovery_min_apply_delay=15s` that had
already replayed everything promoted in about three seconds with
`-t 3` — apply delay holds only WAL whose commits are behind the clock; a
caught-up standby promotes instantly.

## pg_isready — the four-code probe

```
-h HOST      host or unix-socket directory   -p PORT
-t SECS      connect timeout, default 3, 0 disables
-q           print nothing, rc still tells the truth
```

Measured exit codes, matching the manual's exit-status wording:

| rc | reported line | measured case |
| - | - | - |
| 0 | `... - accepting connections` | running primary, running standby, live hot standby in recovery |
| 1 | `... - rejecting connections` | crash-recovery restart window (poll loop caught 3×`rejecting` before `accepting`) |
| 2 | `... - no response` | stopped server (socket dir), closed TCP port (instant, no wait), nonexistent socket directory — note the default port 5432 echoed for a bare `-h dir` miss |
| 3 | usage error | `--bogus`: `unrecognized option` + hint, rc 3 |

Details worth scripting around:

- The probe does not authenticate and does not care about the database:
  `-d nonexistentdb` against a healthy server still returns accepting rc 0
  (measured). rc 0 means the postmaster answers, not that your app can read
  or write.
- A closed TCP port returns immediately (connect refused needs no timeout —
  measured wall time 0 s with the default `-t 3`). A silent/unreachable host
  is where `-t` actually costs time.
- `-t bogus` is silently accepted (no error, no warning) and behaves like a
  disabled/zero timeout, rc 2 like `-t 0` — the option is parsed without
  validation. Do not use `-t` to catch arg typos; only rc 3 catches
  unrecognized *flags*.
- rc mappings differ from pg_ctl's: pg_isready's usage error is rc 3, pg_ctl's
  is rc 1. Do not share a shell `||` convention between the two.
- `-q` outputs nothing on success; rely on rc alone.

## Environment and precedence

- `PGDATA` is honored everywhere `-D` is (`-D` omitted → PGDATA is used; the
  help page states this). Measured: `PGDATA=DIR pg_ctl start` boots like
  `-D DIR`. With both set, `-D` wins — measured: `PGDATA=/nonexistent-x` +
  `-D <existing>` reads the `-D` directory (rc 3 verdict, not the rc 4
  missing-directory error; contrast `pg_resetwal`, which ignores `PGDATA`
  entirely).
- No `-D` and no `PGDATA`: `pg_ctl: no database directory specified and
  environment variable PGDATA unset`, rc 1 (usage error, like the rest).
- Invalid `-m`: `pg_ctl: unrecognized shutdown mode "bogus"` rc 1. Accepted
  names are exactly `smart`, `fast`, `immediate`.
- `PGCTLTIMEOUT` overrides the default wait seconds for the `-w` loops
  (source: read with `atoi`, no validation — set a sane integer); a `-t`
  flag wins over the environment.
- pg_ctl refuses to run as root (source: `cannot be run as root` — it must
  be the user that will own the server process).
- `-p PATH` points at a nonstandard server binary; `-o OPTIONS` accumulates
  server options; `-c` allows core dumps on start/restart (docs flag;
  unmeasured).

## Recipes

Each recipe is self-contained: it downloads the server packages (skip the
`apt-get` block if the binaries already exist), builds scratch clusters on
private ports with absolute socket directories, and asserts measured shapes.
Ports 5617-5622 are used; pick another private range if they are taken.
Run with `bash <file>`.

### Recipe 1 — bootstrap, start with a log, verify the rc contract

```bash
set -e
T="$(pwd)/pgctl-recipe1"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v pg_ctl >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
initdb -D "$T/data" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$T/data" -l "$T/server.log" start \
  -o "-p 5617 -k $T/sock -c listen_addresses=''" >/dev/null
test "$(pg_ctl -D "$T/data" status >/dev/null 2>&1; echo $?)" = "0"
pg_isready -q -h "$T/sock" -p 5617
test "$(pg_ctl -D "$T/data" stop >/dev/null 2>&1; echo $?)" = "0"
test "$(pg_ctl -D "$T/data" status >/dev/null 2>&1; echo $?)" = "3"
test "$(pg_isready -h "$T/sock" -p 5617 >/dev/null 2>&1; echo $?)" = "2"
echo OK1
```

### Recipe 2 — the shutdown ladder, including the immediate-stop residue

```bash
set -e
T="$(pwd)/pgctl-recipe2"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v pg_ctl >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
OPTS="-p 5618 -k $T/sock -c listen_addresses=''"
initdb -D "$T/data" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$T/data" -l "$T/server.log" start -o "$OPTS" >/dev/null
# immediate stop: rc 0, control state still reads in production
pg_ctl -D "$T/data" stop -m immediate >/dev/null
pg_controldata "$T/data" | grep 'Database cluster state:[[:space:]]*in production' >/dev/null
# next start recovers
pg_ctl -D "$T/data" -l "$T/server.log" start -o "$OPTS" >/dev/null
grep -q 'database system was interrupted' "$T/server.log"
grep -Eq 'redo is not required|redo starts at' "$T/server.log"
# -W stop returns before the stop completes
pg_ctl -D "$T/data" stop -W -m fast | grep -q 'server shutting down'
for i in $(seq 1 30); do
  test "$(pg_isready -h "$T/sock" -p 5618 >/dev/null 2>&1; echo $?)" = "2" && break
  sleep 0.5
done
test "$(pg_ctl -D "$T/data" status >/dev/null 2>&1; echo $?)" = "3"
echo OK2
```

### Recipe 3 — promote a real standby

```bash
set -e
T="$(pwd)/pgctl-recipe3"; rm -rf "$T" "$T/pri" "$T/std"; mkdir -p "$T/sock"
if ! command -v pg_ctl >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
initdb -D "$T/pri" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$T/pri" -l "$T/pri.log" start -o "-p 5619 -k $T/sock -c listen_addresses=''" >/dev/null
psql -qAt -h "$T/sock" -p 5619 -U probe -d postgres -c 'ALTER ROLE probe REPLICATION;' >/dev/null
pg_basebackup -h "$T/sock" -p 5619 -U probe -D "$T/std" -X stream -R >/dev/null 2>&1
test -f "$T/std/standby.signal"
grep -q primary_conninfo "$T/std/postgresql.auto.conf"
pg_ctl -D "$T/std" -l "$T/std.log" start -o "-p 5620 -k $T/sock -c listen_addresses=''" >/dev/null
sleep 2
test "$(psql -qAt -h "$T/sock" -p 5620 -U probe -d postgres -c 'SELECT pg_is_in_recovery();')" = "t"
pg_isready -q -h "$T/sock" -p 5620
pg_ctl -D "$T/std" promote | grep -q 'server promoted'
test "$(psql -qAt -h "$T/sock" -p 5620 -U probe -d postgres -c 'SELECT pg_is_in_recovery();')" = "f"
TL="$(psql -qAt -h "$T/sock" -p 5620 -U probe -d postgres -c 'SELECT timeline_id FROM pg_control_checkpoint();')"
test "$TL" -ge 2
RC="$(pg_ctl -D "$T/std" promote >/dev/null 2>&1; echo $?)"; test "$RC" = "1"
pg_ctl -D "$T/std" stop >/dev/null; pg_ctl -D "$T/pri" stop >/dev/null
echo OK3
```

### Recipe 4 — the pg_isready state matrix

```bash
set -e
T="$(pwd)/pgctl-recipe4"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v pg_ctl >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
initdb -D "$T/data" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$T/data" -l "$T/server.log" start -o "-p 5621 -k $T/sock -c listen_addresses=''" >/dev/null
IR() { pg_isready "$@" >/dev/null 2>&1; echo $?; }
test "$(IR -h "$T/sock" -p 5621)" = "0"
test "$(IR -h "$T/sock" -p 5621 -d db_that_does_not_exist)" = "0"
test "$(IR --definitely-bogus-flag)" = "3"
test "$(IR -h "$T/nowhere" -p 5621)" = "2"
pg_ctl -D "$T/data" stop >/dev/null
test "$(IR -h "$T/sock" -p 5621)" = "2"
echo OK4
```

### Recipe 5 — the pidfile traps (forged, empty, clobbered) and the kill remedy

```bash
set -e
T="$(pwd)/pgctl-recipe5"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v pg_ctl >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
initdb -D "$T/data" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$T/data" -l "$T/server.log" start -o "-p 5622 -k $T/sock -c listen_addresses=''" >/dev/null
ST() { pg_ctl -D "$T/data" status "$@" >/dev/null 2>&1; echo $?; }
# empty pidfile on a LIVE server: parse failure, rc 1
cp "$T/data/postmaster.pid" "$T/pid.bak"; : > "$T/data/postmaster.pid"
test "$(ST)" = "1"
# newline-only pidfile: invalid data, rc 1
printf '\n' > "$T/data/postmaster.pid"
test "$(ST)" = "1"
# dead-pid pidfile on a LIVE server: status lies, rc 3
printf '999999\n' > "$T/data/postmaster.pid"
test "$(ST)" = "3"
# honest status restored by the real pid; kill never consults the pidfile
cp "$T/pid.bak" "$T/data/postmaster.pid"
test "$(ST)" = "0"
REAL="$(ps -eo pid=,cmd= | grep "postgres -D $T/data -p 5622" | head -1 | awk '{print $1}')"
test -n "$REAL"
pg_ctl kill TERM "$REAL"
sleep 2
test "$(ST)" = "3"
echo OK5
```

### Recipe 6 — a status false positive from a live unrelated pid

```bash
set -e
T="$(pwd)/pgctl-recipe6"; rm -rf "$T"; mkdir -p "$T/sock"
if ! command -v pg_ctl >/dev/null 2>&1; then
  cd "$T" && mkdir -p pgroot && apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
initdb -D "$T/data" -A trust -U probe >/dev/null 2>&1
pg_ctl -D "$T/data" -l "$T/server.log" start -o "-p 5623 -k $T/sock -c listen_addresses=''" >/dev/null
pg_ctl -D "$T/data" stop >/dev/null
# pretend the server is running: plant the pid of a live unrelated same-user process
sleep 300 &
HOG=$!
echo "$HOG" > "$T/data/postmaster.pid"
pg_ctl -D "$T/data" status > "$T/bogus.out" 2>&1 && echo 'rc0 false positive'
grep -q "server is running (PID: $HOG)" "$T/bogus.out"
grep -q 'postgres "-D"' "$T/bogus.out"   # stale postmaster.opts echoed
kill "$HOG" 2>/dev/null || true
rm -f "$T/data/postmaster.pid"
echo OK6
```

## Related

- `pg-basebackup` — take the base backup and build the standby that promote
  operates on.
- `pg_controldata` — the offline control read for the crash-recovery state
  (`in production` after an immediate stop, checked in recipe 2).
- `pg_waldump` — read the WAL that immediate-stop recovery will replay.
- `psql` — the client half; `pg_is_in_recovery()` here is its SQL probe.
