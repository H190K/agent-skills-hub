---
name: tmux
description: "Use when an agent needs to keep shell state alive across separate calls, background long jobs, drive programs that need interactivity, or fan out parallel work in detached sessions: detached tmux lifecycle, pane send/capture I/O, exit-code capture with remain-on-exit, wait-for sync, the -C control protocol — laws measured live on tmux 3.4. Covers socket /tmp placement, target-grammar traps, the config/env model, and the capture-pane coordinate system."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# tmux with zero attached terminals

tmux gives an agent what a plain background process cannot: persistent shell state,
several parallel panes with separate history, programmatic keystroke injection
(`send-keys`), screen scraping (`capture-pane`), and a machine-readable control
protocol (`-C`). Most tmux documentation assumes a human at a terminal; everything
below was measured live on **tmux 3.4** (Ubuntu noble deb `3.4-1ubuntu0.3`; upstream
tmux/tmux is ISC-licensed and this text is an original write-up from probing, not
vendored docs). Check `tmux -V` on your box first — behaviour below the version line
is version-specific.

For an agent the core loop never involves attach: create a server-side session, feed
it input, scrape its screen, read its exit status. All of that works through plain
pipes.

## Ground rules measured first

- `tmux -V` prints `tmux 3.4`, rc 0. There is no `--help`: `tmux --help` prints the
  one-line usage to **stderr** and exits **1** — same for any bad flag (`tmux -Z`).
  An unknown command (`unknown command: boguscmd`) is stderr + rc 1 with no usage dump.
- Sockets live under `/tmp/tmux-$UID/`: the default socket is
  `/tmp/tmux-$UID/default`, and `-L probe1` is `/tmp/tmux-$UID/probe1`. **`TMPDIR`
  is ignored for socket placement** — setting it does not move the socket.
- Any command against a dead socket fails rc 1; most print
  `no server running on <socket>`, while `kill-server` on a dead socket prints
  `error connecting to <socket> (No such file or directory)`. Both name the socket
  path — use that to debug `-L` values.
- Success is rc 0; everything measured here that fails is rc 1. There is no richer
  exit-code taxonomy.

```bash
set -euo pipefail
tmx() { tmux -L b1 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s work
rc=0; tmx has-session -t work || rc=$?; echo "has_session_rc=$rc (want 0)"
tmx list-sessions | grep -q '^work: ' && echo "listed=1 (want 1)"
SP=$(tmx display-message -p '#{socket_path}')
case "$SP" in /tmp/tmux-*) echo "socket_under_tmp=1 (want 1)";; *) echo "socket_under_tmp=0 (want 1)";; esac
rc=0; tmx new-session -d -s work 2>/dev/null || rc=$?
echo "duplicate_rc=$rc (want 1)"
rc=0; tmx has-session -t phantom 2>/dev/null || rc=$?
echo "missing_session_rc=$rc (want 1)"
tmx kill-server
rc=0; tmx kill-server 2>/dev/null || rc=$?
echo "dead_killserver_rc=$rc (want 1)"
```

## Server lifecycle laws

- The server starts lazily on the first client and **dies when its last session
  closes** (`exit-empty` is on). Measured chain: one session, `kill-session` rc 0;
  `list-sessions` 0.2 s later → `no server running …` rc 1. Design the cascade: an
  exiting pane closes its window (default `remain-on-exit` off), a session whose last
  window closes dies, the last session's death stops the server.
- `start-server` returns 0 but does **not** keep an empty server alive — one second
  later the socket is gone. Scripts wanting a warm server should create a session,
  not start an empty server.
- `-A` reuses the session if it exists (`tmux new-session -A -s work` attaches or
  creates). But the attach half always needs a terminal: from a plain pipe it dies
  with `open terminal failed: not a terminal` rc 1 (measured for bare `attach`,
  `tmux` with no args, and `-A` on an existing session alike). In agent code use
  `new-session -d -s work` guarded by `has-session`; reserve `-A` for real terminals.
- Session names are **sanitized on creation**: `-s 'x:y'` stores `x_y`, `-s 'p.q'`
  stores `p_q` (each of `:` and `.` replaced by `_`), rc 0, no warning. Target the
  stored name: `has-session -t 'x:y'` fails (`can't find session: x:y`) while
  `-t x_y` finds it. Spaces survive: `-s 'a b'` stores `a b` intact. Empty is refused
  loudly: `-s ''` → `invalid session: ` rc 1.
- `rename-session new` retargets immediately; `kill-session` closes all its windows.

## The detached pane loop: send, capture, repeat

Fix the geometry at creation so screen scraping is deterministic; then drive the pane:

```bash
set -euo pipefail
tmx() { tmux -L b2 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s job -x 120 -y 30 -c "$PWD"
sleep 0.3
tmx send-keys -t job:0.0 'echo HELLO_42' Enter
sleep 0.4
tmx capture-pane -p -t job:0.0 | grep -q HELLO_42 && echo "captured=1 (want 1)"
tmx send-keys -l -t job:0.0 'echo LIT_Enter' Enter   # -l types literally
sleep 0.4
tmx capture-pane -p -t job:0.0 | grep -q 'LIT_Enter' && echo "literal_ok=1 (want 1)"
# without -l, 'Enter' as a text key would type five characters: measured output
# of 'send-keys -l "echo H2LIT" Enter' shows the shell line  echo H2LITEnter
tmx send-keys -t job:0.0 'printf AAAA' Enter; tmx send-keys -t job:0.0 -N 3 X
sleep 0.3
tmx capture-pane -p -t job:0.0 | grep -q XXX && echo "repeat_ok=1 (want 1)"
tmx send-keys -t job:0.0 C-c; sleep 0.3
tmx capture-pane -p -t job:0.0 | grep -qF '^C' && echo "ctrl_c_ok=1 (want 1)"
RC=$(tmx display-message -p '#{no_such_placeholder}'); [ -z "$RC" ] && echo "unknown_placeholder_empty=1 (want 1)"
tmx kill-server
```

- `send-keys` interprets keys by name unless `-l` (literal). `'echo hi' Enter` runs
  the line; `send-keys -l 'echo hi' Enter` types the text `echo hi Enter` (measured
  capture: `echo hiEnter` glued to the prompt). `-N 3 X` repeats `X` three times.
  `send-keys -t t C-c` sends a real interrupt — the capture shows `^C`.
- `capture-pane -p` prints the visible pane. Its coordinates are relative to the
  **top of the visible view**: `0` is the first visible row, negatives climb into
  scrollback above it, and the capture spans `-S start -E end` (default: whole view).
  Measured on a 12-line pane in a 10-row window: plain → lines `4..12`; `-S -3` →
  `1..12` (three above the top); `-S -3 -E -1` → `1..3` (the scrollback tail only);
  `-E -2` alone → `2..4` — inverted spans are swapped silently, not rejected.
  **The last N scrollback lines are `-p -S -N -E -1`.**
- Plain capture strips control sequences; `capture-pane -e` writes SGR attributes
  back as escapes (a pane that printf-ned `\e[41mREDBG\e[0m` captures as
  `\e[41mREDBG\e[49m` — tmux rewrites the reset into `49m`). `-J` joins wrapped
  lines; `-H` prints a hex dump.
- `display-message -p` is the scriptable print: always pass `-p` — without it, in a
  client-less context it prints nothing and exits 0. Unknown placeholders
  (`#{no_such_placeholder}`) expand to **empty**, not an error.
- Detached default geometry is 80x24 (`-x 120 -y 30` pins it; detached sessions are
  never resized by a client). `resize-window -x 60 -y 20 -t j:0` works server-side rc 0.

## Reading exit codes from dead panes

The highest-value law for agents: a finished pane reports its exit status if dead
panes are kept.

```bash
set -euo pipefail
tmx() { tmux -L b3 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s demo -x 100 -y 24 -c "$PWD"
tmx set-option -g remain-on-exit on
tmx new-window -t demo -d 'bash -c "echo WORKLINE; exit 7"'
ST=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  ST=$(tmx display-message -p -t demo:1.0 '#{pane_dead_status}')
  [ "$ST" = "7" ] && break
  sleep 0.3
done
echo "status=$ST (want 7)"
DEAD=$(tmx display-message -p -t demo:1.0 '#{pane_dead}')
echo "pane_dead=$DEAD (want 1)"
tmx capture-pane -p -S -50 -t demo:1.0 | grep -q WORKLINE && echo "output_in_scrollback=1 (want 1)"
tmx capture-pane -p -t demo:1.0 | grep -qF 'Pane is dead (status 7' && echo "notice_in_view=1 (want 1)"
tmx respawn-pane -k -t demo:1.0 'sleep 60'
sleep 0.2
ND=$(tmx display-message -p -t demo:1.0 '#{pane_dead}')
echo "after_respawn=$ND (want 0)"
tmx kill-server
```

- `#{pane_dead}` is `1`/`0`; `#{pane_dead_status}` holds the **normal exit code**
  (`7`). A pane killed by a signal also reports `dead=1` with `pane_dead_status`
  **empty** — only the normal-exit band is stored. If signal detail matters, wrap
  the command: `bash -c 'cmd; echo $? > /tmp/rc'`.
- **At death the pane's grid moves into scrollback** and tmux writes
  `Pane is dead (status 7, <time>)` into the now-empty view: the default
  `capture-pane -p` shows the notice, not the output; the command's output is in
  scrollback (`capture-pane -p -S -50` reaches it, measured twice on a 24-row
  view). If the output matters more than the status, capture before the pane
  finishes — or have the command write it out itself:
  `bash -c 'cmd > /tmp/out; echo $? > /tmp/out.rc'`.
- With `remain-on-exit` off (default), a pane's exit closes the window immediately
  and the exit-empty cascade runs. `-A`-free scripts that must not lose sessions
  set `remain-on-exit on` on their own `-L` socket only.
- `respawn-pane -k -t t 'cmd'` rebinds the pane (rc 0; `#{pane_dead}` back to 0,
  `#{pane_current_command}` updated).

## Synchronization: wait-for and side channels

- `tmux wait-for CH` blocks until any client runs `tmux wait-for -S CH`. Channels
  are independent (signalling `chz` leaves a `chy` waiter blocked); `-S` on a
  never-waited channel is an instant rc 0. This lets a recipe sleep until a pane
  itself signals, with no polling.
- `run-shell` never prints its command's output — stdout stays empty rc 0 **even
  with `-t`**. Results go through the filesystem:
  `tmux run-shell -t job:0.0 'env > /tmp/envdump.txt'` — the child runs with the
  **server's environment** (see the options section), so customizations present at
  server start propagate.
- `pipe-pane` streams a pane's bytes to a process: `tmux pipe-pane -t j:0.0 -o
  'cat >> /tmp/pp.log'` logs everything the pane tty emits — including the local
  **echo of `send-keys` input**. Stop it with a bare `pipe-pane -t j:0.0`.

```bash
set -euo pipefail
tmx() { tmux -L b4 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s sync -x 100 -y 10 -c "$PWD" 'bash -c "seq 1 12; sleep 60"'
sleep 0.5
tmx capture-pane -p -t sync:0.0 | grep -q '^12$' && echo "view_last=1 (want 1)"
TV=$(tmx capture-pane -p -t sync:0.0 | grep -c '^[0-9]'); echo "view_rows=$TV (want 9)"
TW=$(tmx capture-pane -p -t sync:0.0 -S -3 -E -1 | grep -c '^[1-3]'); echo "tail_rows=$TW (want 3)"
rc=0; timeout 2 tmux -L b4 wait-for blk >/dev/null 2>&1 || rc=$?
echo "unsig_waiter_rc=$rc (want 124)"
tmx wait-for -S latch1
rc=0; timeout 2 tmux -L b4 wait-for latch1 >/dev/null 2>&1 || rc=$?
echo "latched_waiter_rc=$rc (want 0)"
rc=0; timeout 2 tmux -L b4 wait-for latch1 >/dev/null 2>&1 || rc=$?
echo "consumed_waiter_rc=$rc (want 124)"
rc=0; tmx wait-for -S never1 || rc=$?
echo "instant_sig_rc=$rc (want 0)"
tmx kill-server
```

`seq 1 12` in a 10-row window leaves three scrollback lines: the view shows rows
`4..12` (9 numbered rows) and the `-S -3 -E -1` tail is exactly `1..3`. The wait-for
assertions encode the signal model measured here — `-S` is **not a counter**:

- fresh channel + one `-S` → exactly one waiter passes; a second waiter on that
  channel blocks (`124` under `timeout`);
- two `-S` with no waiter in between destroy the pending signal — the next waiter
  blocks;
- a waiter killed while waiting (e.g. by `timeout`) **poisons the channel for
  latching**: a later `-S` on the same channel does not satisfy a new waiter.

Treat channels as single-use: signal once, wait once, fresh name after any abort.

## Target grammar, and the two ways it lies

```bash
set -euo pipefail
tmx() { tmux -L b5 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s alpha -c "$PWD"; tmx new-session -d -s alphabet -c "$PWD"
rc=0; tmx has-session -t alp 2>/dev/null || rc=$?
echo "ambiguous_prefix_rc=$rc (want 1)"
tmx kill-session -t alphabet
rc=0; tmx has-session -t alp || rc=$?
echo "unique_prefix_rc=$rc (want 0)"
tmx kill-server 2>/dev/null || true
tmx new-session -d -s 'x:y'
rc=0; tmx has-session -t 'x_y' || rc=$?
echo "sanitized_name_found_rc=$rc (want 0)"
rc=0; tmx has-session -t 'x:y' 2>/dev/null || rc=$?
echo "colon_target_rc=$rc (want 1)"
OUT=$(tmx display-message -p -t none_such '#{session_name}')
[ -z "$OUT" ] && echo "bad_target_silent=1 (want 1)"
rc=0; tmx select-window -t x_y:9 2>/dev/null || rc=$?
echo "bad_window_rc=$rc (want 1)"
rc=0; tmx display-message -p -t '%0' '#{pane_id}' >/dev/null || rc=$?
echo "paneid_target_rc=$rc (want 0)"
tmx kill-server
```

- A pane target is `session:window.pane` (`job:0.0`, `job:1`, `job:`), or a raw id:
  `-t %0` addresses pane id `%0` (panes `%N`, windows `@N`, sessions `$N` — global
  per-server counters).
- Sessions resolve exact-name first, then **unique prefix**: with `alpha` and
  `alphabet` both live, `has-session -t alp` is rc 1 `can't find session: alp` —
  ambiguous prefixes are errors, not first-match. After one dies, the prefix
  matches. Use full names in scripts.
- **`display-message` lies politely**: a bad or ambiguous target produces empty
  output with rc 0 and no error. Existence checks belong to `has-session` /
  `list-sessions`; `display-message` reads formats of targets you already validated.
- Window errors are loud: `select-window -t j:9` → `can't find window: 9` rc 1.
- **`-c` eats its argument on `new-session`/`new-window`**: it is "start directory",
  so `new-window -t j -d bash -c 'echo hi; exit 0'` passes the whole command as a
  *directory* and runs only `bash`. Put compound commands in one quoted tail
  argument after all flags: `new-window -t j -d 'bash -c "echo hi; exit 0"'`.
- Chained commands join on a literal `;` argument — shell-wise, backslash-escape or
  quote it: `tmux -L b5 display-message -p -t x_y 'A' \; display-message -p -t x_y
  'B'` runs both in order (measured one rc 0 per command), while an unescaped `;`
  would end the shell command instead.

## Geometry, zoom, layouts

```bash
set -euo pipefail
tmx() { tmux -L b6 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s geo -x 100 -y 30 -c "$PWD"
W=$(tmx display-message -p '#{window_width}'); echo "width=$W (want 100)"
tmx split-window -h -t geo:0.0
P=$(tmx display-message -p '#{window_panes}'); echo "panes=$P (want 2)"
Z0=$(tmx display-message -p '#{window_zoomed_flag}'); echo "zoom_before=$Z0 (want 0)"
tmx resize-pane -Z -t geo:0.0
Z1=$(tmx display-message -p '#{window_zoomed_flag}'); echo "zoom_after=$Z1 (want 1)"
tmx resize-pane -Z -t geo:0.0
Z2=$(tmx display-message -p '#{window_zoomed_flag}'); echo "zoom_again=$Z2 (want 0)"
tmx resize-window -x 60 -y 20 -t geo:0
W2=$(tmx display-message -p '#{window_width}'); echo "resized_w=$W2 (want 60)"
tmx select-layout -t geo:0 tiled
L=$(tmx display-message -p '#{window_layout}')
case "$L" in *,60x20,0,0*) echo "layout_ok=1 (want 1)";; *) echo "layout_ok=0 (want 1)";; esac
tmx kill-server
```

- `resize-pane -Z -t w:0.0` toggles zoom — the zoomed pane takes the whole window;
  `#{window_zoomed_flag}` goes `1`/`0` (repeat the same command to unzoom).
- `select-layout tiles` names: `even-horizontal even-vertical main-horizontal
  main-vertical tiled` (measured `tiled`); `#{window_layout}` shows the layout id
  plus geometry string.
- `resize-window -x/-y` resizes server-side (rc 0); detached windows never resize to
  fit a foreign client.

## Options, scopes, config, environment — the measured model

- Scopes: server (`set-option -s`), global (`-g`), window (`-w`), pane (`-p`), plus
  the session scope (bare `set-option`). Read back with `show-options` + the same
  flags; `show-options -gv NAME` prints just the value. A fresh server lists 56
  default-expanded options under `show-options -g`.
- Missing reads are errors, not blanks: `show-options -gv nosuch` → rc 1
  (`unknown option: nosuch`); same for an unset user option. So `@user` options are
  natural feature flags: `set-option -g @myflag 1`, read
  `show-options -gv @myflag` or `#{@myflag}` in formats.
- **`exit-empty` is not in `show-options -g`** — it is server-scope. Grep there and
  you will wrongly conclude it is unset; use `show-options -s` (`exit-empty on`).
- `update-environment` defaults to `DISPLAY KRB5CCNAME SSH_ASKPASS SSH_AUTH_SOCK
  SSH_AGENT_PID SSH_CONNECTION WINDOWID XAUTHORITY` — the variables copied from an
  attaching client's environment at attach time.
- **Environment model**: the server inherits the full environment of the client that
  started it, and pane processes carry it verbatim (measured: a custom
  `MYVAR=hello42` on the server-starting client appears in every pane).
  `set-environment -g NAME val` changes what tmux tracks and what **sessions created
  afterwards** hand to their panes (measured), and `show-environment -t sess` prints
  that tracked session environment — for detached-created sessions a short list
  (about the `update-environment` set), not the full server environment. Asking for
  an unknown name answers `unknown variable: FOO`. Rule of thumb: a pane must see a
  variable either at server start, or via `set-environment -g` before its session is
  created, or passed explicitly in the command.
- `~/.tmux.conf` (or `-f FILE`) is read **once, at server start** — by whoever
  happens to start the server. Measured with a canary: `set -g @confcanary 1` in the
  starting client's `HOME` appears right after the first `new-session -d`; editing
  the file later changes nothing on the live server; `-f /dev/null` skips it; and a
  **missing `-f` file is silently tolerated** — rc 0, session created, no message.
  Never rely on conf errors failing loudly.
- `default-shell` (measured default `/bin/bash`) applies to panes created after the
  set: `set-option -g default-shell /bin/sh`, then a new window runs `sh`.
- Numbering: `base-index 0` / `pane-base-index 0` defaults; setting them affects
  **windows/panes created after** (existing keep their index; the next
  `new-window` lands on `1`). `list-windows` prints the real numbering:
  `name: 0: sleep* (2 panes) [80x24]`; `list-panes` prints
  `name: 0.0: [80x24] [history 0/2000, 960 bytes] %0 (active)` — note the
  per-pane history budget (default `history-limit 2000`).
- Window names: `automatic-rename` tracks the pane command (a `sleep` window is
  named `sleep`) until a manual `rename-window` — then the name sticks across
  respawns (measured: renamed to `manual`, pane respawned to `top`, name stayed
  `manual`). `new-window -n fixed` sets a permanent name up front.

```bash
set -euo pipefail
tmx() { tmux -L b7 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s opt -c "$PWD"
tmx set-option -g @b7_canary 1
V=$(tmx show-options -gv @b7_canary); echo "user_option=$V (want 1)"
rc=0; tmx show-options -gv @never_set >/dev/null 2>&1 || rc=$?
echo "unset_user_option_rc=$rc (want 1)"
tmx show-options -s | grep -q '^exit-empty on' && echo "exit_empty_server_scope=1 (want 1)"
if tmx show-options -g | grep -q '^exit-empty'; then echo "exit_empty_missing_from_global=0 (want 1)"
else echo "exit_empty_missing_from_global=1 (want 1)"; fi
mkdir -p "$PWD/.b7home"; printf 'set -g @b7_confcanary 1\n' > "$PWD/.b7home/.tmux.conf"
HOME="$PWD/.b7home" tmux -L b7x new-session -d -s conf -c "$PWD"
CV=$(tmux -L b7x show-options -gv @b7_confcanary); echo "conf_canary=$CV (want 1)"
tmux -L b7y -f /dev/null new-session -d -s noconf -c "$PWD"
rc=0; tmux -L b7y show-options -gv @b7_confcanary >/dev/null 2>&1 || rc=$?
echo "f_null_skips_conf_rc=$rc (want 1)"
tmx set-environment -g B7VAR later
tmx new-session -d -s envchk -c "$PWD" "env > $PWD/.b7env; true"
sleep 0.5
grep -q 'B7VAR=later' "$PWD/.b7env" && echo "env_reaches_late_pane=1 (want 1)"
tmux -L b7x kill-server; tmux -L b7y kill-server
rm -rf "$PWD/.b7home" "$PWD/.b7env"
tmx kill-server
```

## Control mode: a protocol, not a terminal

`tmux -C` switches the client to a line protocol — the shape programmatic drivers
talk. Measured on this build:

```text
$ tmux -C -L probe3 attach-session -t job
%begin 1798441610 268 0
%end 1798441610 268 0
%session-changed $0 job
```

- Commands typed on stdin run server-side; each reply is wrapped in
  `%begin <epoch> <cmdnum> <flag>` … `%end …` lines. Session changes stream as
  `%session-changed`, `%window-add`, `%sessions-changed`.
- Pane output arrives as notifications: `%output %0 <octal-escaped bytes>` — control
  bytes are escaped (`\015\012` for CRLF).
- `list-clients` shows the control client as
  `client-<pid>-…: job [120x unknown] (attached,focused,control-mode,UTF-8)`.
- Closing stdin exits the client rc 0. `tmux -C` without `attach` still executes
  stdin commands — a bare protocol shell with no geometry.
- Practical split: send/capture/describe (above) for polling loops; `-C` when you
  need streamed output instead of re-capturing.

```bash
set -euo pipefail
tmx() { tmux -L b8 "$@"; }
tmx kill-server 2>/dev/null || true
tmx new-session -d -s ctl -c "$PWD"
python3 - <<'PY' && echo "ctrl_protocol_ok=1 (want 1)" || echo "ctrl_protocol_ok=0 (want 1)"
import os, subprocess, time, select, re
p = subprocess.Popen(["tmux", "-L", "b8", "-C", "attach-session", "-t", "ctl"],
                     stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True, bufsize=1)
buf = ""
deadline = time.time() + 4
while time.time() < deadline and ("%" not in buf or "%session-changed" not in buf):
    rl, _, _ = select.select([p.stdout.fileno()], [], [], 0.2)
    if rl:
        buf += os.read(p.stdout.fileno(), 65536).decode(errors="replace")
p.stdin.write("list-sessions\n"); p.stdin.flush()
deadline = time.time() + 4
while time.time() < deadline and not re.search(r"%end", buf):
    rl, _, _ = select.select([p.stdout.fileno()], [], [], 0.2)
    if rl:
        buf += os.read(p.stdout.fileno(), 65536).decode(errors="replace")
p.stdin.write("send-keys -t ctl:0.0 'echo CTRL_MARK' Enter\n"); p.stdin.flush()
deadline = time.time() + 4
while time.time() < deadline and "CTRL_MARK" not in buf:
    rl, _, _ = select.select([p.stdout.fileno()], [], [], 0.2)
    if rl:
        buf += os.read(p.stdout.fileno(), 65536).decode(errors="replace")
ok = ("%begin" in buf and "%session-changed" in buf and "CTRL_MARK" in buf and "ctl" in buf)
p.stdin.close(); p.wait(timeout=5)
raise SystemExit(0 if ok else 1)
PY
tmx capture-pane -p -t ctl:0.0 | grep -q CTRL_MARK && echo "ctrl_sent_keys=1 (want 1)"
tmx kill-server
```

## Format variables worth scripting (all measured)

- `#{socket_path}` — `/tmp/tmux-<uid>/probe1`
- `#{session_name}` / `#{session_id}` — `job` / `$0`
- `#{window_id}` / `#{pane_id}` — `@0` / `%0`
- `#{window_index}` / `#{pane_index}` — `0` / `0` (base-index laws above)
- `#{window_panes}` / `#{session_windows}` — `1` / `1`
- `#{window_width}x#{window_height}` — `80x24` detached default, `-x/-y` pins it
- `#{pane_width}x#{pane_height}` — matches window when unsplit, splits halve it
- `#{pane_current_command}` — `bash` or your command
- `#{pane_current_path}` — the `-c` directory
- `#{pane_dead}` / `#{pane_dead_status}` — `1` / `7` with remain-on-exit
- `#{window_zoomed_flag}` — `1` after `resize-pane -Z`
- `#{version}` — `3.4`; `#{pid}` — the **server** pid
- `#{pane_pid}` / `#{pane_tty}` — pane process pid / `/dev/pts/N`
- `#{session_attached}` — attached client count
- Conditionals: `#{?pane_dead,DEAD,ALIVE}`, `#{?window_zoomed,Z,N}`

## A robust run-and-capture loop, end to end

Each recipe above is idempotent: its own `-L` socket, its own canaries, ending in
`kill-server` — safe to drop straight into a script with the socket names renamed.
The one extra rule to keep in mind: everything that needs a live server answers
rc 1 with a socket-naming message when the server is gone, so check `has-session`
before `display-message`, and never decide existence from `display-message` output
(it silently returns empty on bad targets).
