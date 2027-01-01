---
name: lsof
description: "Use when you need to find which process holds a file, directory, port, or socket open, or to script process file info: lsof selection rules (options OR unless -a), exit-code traps (rc 1 on no match, -Q, -V messages on stdout), -F field and NUL output, -t dedupe, +L1 deleted files, service-name resolution, -T state suppression, -K thread quirks. Measured live on lsof 4.95.0."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# lsof — which process has this file, port, or socket open

`lsof` walks `/proc` and lists every open file, directory, library, socket, and pipe per
process. It answers "who holds this file", "what is listening on this port", "which log is
still open after I deleted it" — and it is the tool you reach for before `fuser` or
`lsof`-less `/proc` hand-parsing. The hard parts are not finding the flag; they are the
selection model (everything ORs unless you pass `-a`), an exit code that says 1 for "nothing
matched", `-V` diagnostics that land on stdout, and `-F` field output that scripts must parse
by prefix rather than whitespace.

Everything below was measured live on **lsof 4.95.0** (Ubuntu 24.04 package
`lsof 4.95.0-1build3`, x86_64, "Anyone can list all files" build). Upstream is
`lsof-org/lsof`; its `COPYING` is a permissive Purdue-style notice (Copyright 2002 Purdue
Research Foundation, written by Victor A. Abell — credit the authors and Purdue University,
do not misrepresent origin), so this text is an original write-up of probing, not vendored
documentation. Install with your package manager (`apt install lsof`,
`dnf install lsof`, `pacman -S lsof`, or `brew install lsof`); macOS ships an older lsof.

## Default output and columns

- Header: `COMMAND PID USER FD TYPE DEVICE SIZE/OFF NODE NAME`. The header is printed only
  when at least one row is printed; a no-match run prints nothing at all.
- `FD` is a pseudo-fd or a number plus mode: `cwd`, `rtd`, `txt`, `mem` (mapped files), and
  `3r` / `4w` / `5u` (read / write / read+write). A deleted file's name ends with
  ` (deleted)`.
- `TYPE`: `REG`, `DIR`, `CHR`, `FIFO`, `IPv4`, `IPv6`, `unix`, `unknown`. For sockets
  `DEVICE` carries the inode, `SIZE/OFF` is `0t0`, `NODE` is `TCP`/`UDP` (or the inode for
  unix sockets), and `NAME` is `addr:port (LISTEN)`, `local->remote (ESTABLISHED)`, or a
  unix path plus `type=STREAM (LISTEN)`.
- **`COMMAND` is truncated to 9 characters** by default. `+c 0` shows the full name (the
  kernel's `comm`, 15 chars on Linux), `+c N` sets the width; `-F c` always gives the full
  name.
- Name conversion is ON by default: `-n` stops host-name lookups (`127.0.0.1:port` instead
  of `localhost:port`) and `-P` stops port-name lookups (`:2811` instead of `:gsiftp`).
  Both make lsof faster; use them in scripts.
- `-l` prints numeric UIDs in the USER column. `-g` without a value only adds a `PGID`
  column; `-g PGID` selects by process group. `-R` adds a `PPID` column.
- `-s` switches `SIZE/OFF` to `SIZE`; `-o` switches it to `OFFSET`. They are mutually
  exclusive (`lsof: -o and -s are mutually exclusive`, rc 1).
- `-F` field output and `-t` are mutually exclusive (`lsof: -F and -t are mutually
  exclusive`, rc 1).
- **Other users' processes**: on Linux the kernel still hides `/proc` details. Rows for a
  process you cannot inspect show `TYPE` `unknown` and a name like
  `/proc/1/cwd (readlink: Permission denied)` or `NOFD ... (opendir: Permission denied)`.
  The `Anyone can list all files` build note does not bypass `/proc` permissions — run as
  root for full detail on other users' processes.

## Exit status and diagnostics

- **Exit 0** when rows were listed and every search item was located. **Exit 1** when any
  search item was not located (PID, command, user, file name, internet address) or when a
  search produced no rows. No output goes to stdout on a miss.
- `-Q` turns search misses into exit 0 and silences the "not located" message — use it in
  scripts such as `if pid=$(lsof -Q -t /path/to/file); then ...`.
- A filter that is not a search item does not affect the exit code: `lsof -a -p PID -d 999`
  on an existing PID with no fd 999 prints nothing and exits **0**.
- **`-V` messages go to STDOUT, not stderr.** Measured exact texts:
  `lsof: process ID not located: 999999`, `lsof: command not located: NAME`,
  `lsof: user ID not located: 65000`, `lsof: no file use located: /path`,
  `lsof: Internet address not located: :65000`. Piping `lsof -V` output therefore mixes
  diagnostics into the listing.
- Warnings go to stderr, e.g. `lsof: WARNING: can't stat() tracefs file system ...` plus
  `Output information may be incomplete.` on systems with tracefs/debugfs mounted. `-w`
  suppresses warning messages; `-t` implies `-w`; `+w` re-enables them.
- Error messages on stderr (all rc 1): unknown option `lsof: illegal option character: j`;
  `-p` with no value `lsof: no process ID specified`; non-numeric PID
  `lsof: illegal process ID: abc`; `-p 1-5` is rejected the same way (no PID ranges, no
  spaces); `lsof: unknown protocol name (bogus) in: -i bogus`; bare `-i 80` gives
  `unknown protocol name (80)` (a bare number before `:` is a protocol, not a port);
  mixed `-d` list `lsof: exclude in an include -d list: ^1`; `lsof: -x must accompany +d or
  +D`; `lsof: -i is useless when -X is specified.`; `lsof: -Z limited to SELinux`;
  `lsof: regexp error: /[/: Invalid regular expression`; `lsof: can't get UID for NAME`;
  `lsof: no number may follow -L`; `lsof: status error on PATH: No such file or directory`.

## The selection model: options OR unless `-a`

Every selection option builds a set; sets are **ORed** by default. `-a` ANDs **all**
selection options, regardless of where you put it in the command line.

- `lsof -p 1234 -i` lists every file of PID 1234 **OR** every internet file on the machine
  (hundreds of rows). Add `-a`: `lsof -a -p 1234 -i`.
- `lsof -p 1234 -d cwd` lists all of 1234's files **OR** the cwd of every process. With
  `-a -p 1234 -d cwd` you get exactly the one cwd row.
- Items of the same kind are ORed into one set before ANDing: `-i A -i B -a -u x` means
  (A or B) and user x.
- `-a -i -U` is empty by construction: no single file is both an internet file and a unix
  socket. Use `lsof -i -U` (no `-a`) to list both kinds.
- Negated items (`^` on `-p`, `-u`, `-g`, `-c`, `-d`, and `-s` state lists) are applied as
  exclusions before the other criteria.

## Selecting processes and files

- `-p 1234` or `-p 1234,5678` selects PIDs; `-p ^1234` excludes a PID. No ranges, no
  spaces. A missing PID alone produces no rows and rc 1.
- `-c name` matches the command name **prefix** (`-c pytho` matches `python3`); repeatable;
  `-c ^name` excludes; `-c /ERE/` is a regular expression (`i` modifier: `/PYTHON/i`).
- `-u login` or `-u UID` (comma list) selects by user; `-u ^root` excludes; an unknown name
  fails with `lsof: can't get UID for …`.
- `-g PGID` selects a process group (find it with `ps -o pgid= -p PID`); `-g` still adds the
  PGID column to the output.
- `-d LIST` selects file descriptors by name or number: include form `cwd`, `0-2`, `3`, or
  exclusion form `^cwd`, `^0-2`, `^mem,^txt,^rtd`. All entries must share the direction
  (mixed is a fatal error). A bogus fd name in `-d` (`-d bogus`) matches nothing, is not an
  error, and with other selectors returns rc 0 — never rely on rc to detect an empty fd
  filter. Typical noise cut: `lsof -a -p PID -d '^mem,^txt,^rtd'`.
- **Positional names**: `lsof /path/file` matches by device + inode (so hard links match);
  a directory path lists processes holding that directory open (cwd/root/fd). A path that
  does not exist is `lsof: status error on ...` rc 1; an existing file nobody has open
  produces no output and rc 1. Use `--` before names that start with `-`.
- `+d DIR` lists open files in DIR itself and its **top level** (including a unix socket
  file bound there); `+D DIR` descends the whole tree (help marks it `*SLOW?*`). `+d` on a
  non-directory: `lsof: WARNING: not a directory: ...`, rc 1; missing dir:
  `lsof: WARNING: can't stat(...): No such file or directory`, rc 1. `-x [fl]` lets the
  scan cross symlinks (`l`) or mount points (`f`) and is refused without `+d`/`+D`.
- **Deleted-but-open files**: `+L1` lists only files with link count < 1 and adds an
  `NLINK` column; in `-F` output the link count is field `k` (deleted file shows `k0` and
  its name still carries ` (deleted)`). `+L0` lists nothing. `-L` bare does not suppress
  deleted files, and `-L1` is an error — do not reach for `-L` in 4.95.

## Network selection

`-i` takes `[46][protocol][@host|addr][:service|port]` **with no spaces between the parts**:

- `-i` all internet files; `-i :8080` any protocol on port 8080 (matches either the local
  **or** the remote port: one listener plus both ends of an established loopback pair gives
  three rows); `-i TCP:8080`, `-i UDP:53`, lowercase `tcp` accepted.
- `-i @127.0.0.1:8080`, `-i @localhost:8080`; ranges `-i :8000-8010`; service names
  `-i :gsiftp` (resolved through `/etc/services`).
- `-i4` / `-i6` restrict the IP version; `-i4:PORT` attached works. **With a space,
  `-i6 :PORT` is a parse error** — the leftover `:PORT` becomes a file name
  (`lsof: status error on :PORT: ...`). Write `-i6:PORT` or plain `-i :PORT`.
- Bare `-i 80` is rejected (`unknown protocol name (80)`) — the `:` is required for ports.
- A port with no match is rc 1 and silent. `-i TCP:PORT` where the socket is UDP is rc 1.
- `-U` selects unix-domain sockets, `-N` NFS files; `-i -U` ORs them.
- **State filter `-s p:state`**: `-sTCP:LISTEN`, `-sTCP:ESTABLISHED`, `-sTCP:^LISTEN`.
  Without `-i`, lsof still lists regular files (and unix sockets) and only filters the TCP
  rows — an inclusion list like `-sTCP:LISTEN` also drops the UDP row. To list only
  listeners use `-iTCP -sTCP:LISTEN`. Unknown protocol/state names are rc 1 with
  `lsof: unknown -s protocol: "..."` / `lsof: unknown TCP state name: ...`.
- **`-T` without an argument turns TCP/TPI info OFF** — the `(LISTEN)` state disappears.
  Default shows the state; `-T fqs` adds queue fields (`QR=0 QS=0`) after the state.
- `-X` (Linux) skips all TCP/UDP/IPv6 reporting; combining it with `-i` is an error.
- `-Z` is SELinux-only; on a non-SELinux kernel it fails with `lsof: -Z limited to SELinux`.
- `-E` / `+E` request socket endpoint info; on a lone unix listener there was no extra row.

## Machine-readable output: `-F` and `-t`

- `-t` prints only PIDs, one per line, **deduplicated per process**; it implies `-w`.
- `-F chars` prints one field per line as the identifier character followed by its value:
  `p` PID (always), `c` command (full comm), `f` fd, `n` name/address, `a` access mode
  (`a r`, `a w`, `a u`; blank prints as `a ` with a trailing space), `t` type (`REG`, `DIR`,
  `IPv4`, `unix`, …), `s` size, `o` offset, `i` inode, `k` link count, `g` PGID, `R` PPID,
  `u` UID, `L` login, `P` protocol (`PTCP`/`PUDP`), `T` TCP/TPI info prefixed `TST=LISTEN`,
  `TQR=0`, `TQS=0`, `D` device as `0x…`.
- `-F` with no characters selects all standard fields. A trailing `0` (or `-F0`) makes the
  field terminator NUL instead of NL; **process and file sets are still ended by a single
  NL**, so a NUL-mode stream looks like `p123\0cname\0\nf3\0n/path\0\n`.
- `-F?` prints the field-character help. `-F p` is the cheapest way to get just PIDs without
  `-t`'s dedupe side effects; `-t` and `-F` cannot be combined.
- Field order: process set `p c g R u L` (plus whatever you asked for), then per file
  `f` followed by the file's fields. Paths containing spaces are emitted **raw** in `n` —
  split on the leading field letter, never on whitespace.
- `-F` requires asking for `f` explicitly in 4.95: with only `-F n` you get names but no fd,
  so you cannot tell file sets apart.

## Repeat mode, threads, and width

- `-r [t]` repeats every `t` seconds (default 15) until killed; `+r` repeats until a cycle
  lists nothing. Each cycle ends with a marker line: `=======` (seven `=`; or `m` in `-F`
  mode), or a `strftime` format given as `m<fmt>` (e.g. `-r1c2m%H:%M:%S`). `+r` exits 0 if
  any cycle listed and 1 if none ever did.
- The count suffix works attached or after a space: `+r 1c2` and `+r1c2` each produced two
  cycles (with rows) and rc 0, and `-r 1c2m<fmt>` printed two cycles too. **`-r1c2` /
  `-r 1c2` without an `m<fmt>` marker format printed only the `=======` banners, no listing,
  and exited 1** in 4.95 — attach a marker format or use `-r` without a count.
- `-K` lists tasks/threads: the header gains `TID TASKCMD` and a threaded process emits one
  row per thread plus a main-process row with a blank TID. On a single-threaded process
  `-K -a -p PID` produced **zero rows** in 4.95. `-Ki` ignores tasks and restores the
  normal per-process listing; omit `-K` unless you actually want threads.
- `+c 0` un-truncates COMMAND; `-F c` always carries the full command name.

## Recipes

Start with a fixture you own, so the output is predictable. Every block prints
`name=value (want expected)` lines and cleans up its own child process by exact PID.

```bash
d=$(mktemp -d) && echo hello > "$d/held.txt" && mkdir "$d/sub" && echo nested > "$d/sub/nested.txt"
sleep 60 3<"$d/held.txt" 4<"$d/sub/nested.txt" & p=$!
for i in $(seq 1 50); do lsof -t -p "$p" >/dev/null 2>&1 && break; sleep 0.1; done
echo "basic_fd=$(lsof -n -P -a -p "$p" -d 3 -F n | grep -c 'held.txt') (want 1)"
echo "terse=$(lsof -t -p "$p") (want $p)"
echo "and_rows=$(lsof -n -P -a -p "$p" -d cwd | tail -n +2 | wc -l) (want 1)"
echo "or_wider=$([ "$(lsof -n -P -p "$p" -d cwd | wc -l)" -gt 2 ] && echo yes || echo no) (want yes)"
echo "field_f3=$(lsof -n -P -F pcfn -a -p "$p" -d 3 | grep -c '^f3$') (want 1)"
echo "nul_pc0=$(lsof -n -P -F pc0 -a -p "$p" -d 3 > "$d/n.bin"; tr -cd '\000' < "$d/n.bin" | wc -c) (want 2)"
echo "missing_pid_rc=$(lsof -p 999999 >/dev/null 2>&1; echo $?) (want 1)"
echo "quiet_pid_rc=$(lsof -Q -p 999999 >/dev/null 2>&1; echo $?) (want 0)"
echo "v_on_stdout=$(lsof -V -p 999999 2>/dev/null | grep -c 'process ID not located') (want 1)"
echo "top_level_only=$(lsof -n -P +d "$d" | grep -c 'nested.txt') (want 0)"
echo "recursive_tree=$(lsof -n -P +D "$d" | grep -c 'nested.txt') (want 1)"
echo "positional=$(lsof -n -P "$d/held.txt" | grep -c 'held.txt') (want 1)"
kill "$p" 2>/dev/null; wait "$p" 2>/dev/null
rm -rf "$d"
```

Deleted files and the `-d` / name traps:

```bash
d=$(mktemp -d) && f=$(mktemp "$d/gone.XXXXXX") && echo hi > "$d/f.txt"
sleep 60 5<"$f" & q=$!
for i in $(seq 1 50); do lsof -t -p "$q" >/dev/null 2>&1 && break; sleep 0.1; done
rm -f "$f"
echo "deleted_name=$(lsof -n -P -a -p "$q" -d 5 | grep -c '(deleted)') (want 1)"
echo "plusL1=$(lsof -n -P +L1 -a -p "$q" | grep -c 'gone') (want 1)"
echo "plusL1_nlink=$(lsof -n -P -F k +L1 -a -p "$q" | grep -c '^k0$') (want 1)"
echo "plusL0=$(lsof -n -P +L0 -a -p "$q" | tail -n +2 | wc -l) (want 0)"
echo "mixed_d_rc=$(lsof -d cwd,^1 >/dev/null 2>&1; echo $?) (want 1)"
echo "bogus_d_rows=$(lsof -n -P -a -p "$q" -d bogus | wc -l) (want 0)"
echo "bogus_d_rc=$(lsof -n -P -a -p "$q" -d bogus >/dev/null 2>&1; echo $?) (want 0)"
echo "missing_file=$(lsof -n -P "$d/nope" 2>&1 | grep -c 'status error on') (want 1)"
touch "$d/idle"
echo "unopen_rc=$(lsof -n -P "$d/idle" >/dev/null 2>&1; echo $?) (want 1)"
kill "$q" 2>/dev/null; wait "$q" 2>/dev/null
rm -rf "$d"
```

Network fixture (TCP listener + accepted pair + UDP + unix socket):

```bash
d=$(mktemp -d)
python3 - "$d" >/dev/null 2>&1 <<'PY' &
import sys, socket, os, time
d = sys.argv[1]
t = socket.socket(); t.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
t.bind(("127.0.0.1", 0)); t.listen(1)
c = socket.socket(); c.connect(("127.0.0.1", t.getsockname()[1])); acc = t.accept()[0]
u = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); u.bind(("127.0.0.1", 0))
us = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM); us.bind(os.path.join(d, "u.sock")); us.listen(1)
open(os.path.join(d, "ports"), "w").write("%d %d\n" % (t.getsockname()[1], u.getsockname()[1]))
time.sleep(120)
PY
np=$!
for i in $(seq 1 50); do [ -f "$d/ports" ] && break; sleep 0.1; done
read -r tp up < "$d/ports"
echo "i_port_rows=$(lsof -n -P -i :"$tp" | grep -c '^python3') (want 3)"
echo "i_tcp_rows=$(lsof -n -P -i TCP:"$tp" | grep -c '^python3') (want 3)"
echo "i_udp_rows=$(lsof -n -P -i UDP:"$up" | grep -c '^python3') (want 1)"
echo "wrong_proto_rc=$(lsof -n -P -i TCP:"$up" >/dev/null 2>&1; echo $?) (want 1)"
echo "listeners=$(lsof -n -P -iTCP -sTCP:LISTEN -a -p "$np" | grep -c '(LISTEN)') (want 1)"
echo "s_no_i_estab=$(lsof -n -P -sTCP:LISTEN -a -p "$np" | grep -c ESTABLISHED) (want 0)"
echo "T_off=$(lsof -n -P -T -a -p "$np" -i | grep -c '(LISTEN)') (want 0)"
echo "T_fqs=$(lsof -n -P -T fqs -a -p "$np" -i | grep -c 'QR=0') (want 4)"
echo "unix_sock=$(lsof -n -P -U -a -p "$np" | grep -c 'u.sock') (want 1)"
echo "i6_none_rc=$(lsof -n -P -i6 -a -p "$np" >/dev/null 2>&1; echo $?) (want 1)"
echo "i6_space_msg=$(lsof -n -P -i6 :"$tp" 2>&1 | grep -c 'status error on :') (want 1)"
echo "F_proto=$(lsof -n -P -F fPT -a -p "$np" -i | grep -c '^PTCP$') (want 3)"
echo "F_state=$(lsof -n -P -F fPT -a -p "$np" -i | grep -c '^TST=LISTEN$') (want 1)"
echo "bare_i_80=$(lsof -i 80 2>&1 | grep -c 'unknown protocol name (80)') (want 1)"
kill "$np" 2>/dev/null; wait "$np" 2>/dev/null
rm -rf "$d"
```

Threads, columns, and the error surface:

```bash
d=$(mktemp -d)
python3 - "$d" <<'PY' &
import sys, os, time, threading
def f(): time.sleep(60)
ts = [threading.Thread(target=f, daemon=True) for _ in range(2)]
[t.start() for t in ts]
open(os.path.join(sys.argv[1], "tp"), "w").write(str(os.getpid()))
time.sleep(60)
PY
kp=$!
for i in $(seq 1 50); do [ -f "$d/tp" ] && break; sleep 0.1; done
echo "K_rows=$(lsof -n -P -K -a -p "$kp" -d cwd | tail -n +2 | wc -l) (want 3)"
echo "K_taskcmd=$(lsof -n -P -K -a -p "$kp" -d cwd | head -1 | grep -c TASKCMD) (want 1)"
echo "Ki_rows=$(lsof -n -P -Ki -a -p "$kp" -d cwd | tail -n +2 | wc -l) (want 1)"
echo "pgid_col=$(lsof -n -P -g -a -p "$kp" -d cwd | head -1 | grep -c PGID) (want 1)"
echo "ppid_col=$(lsof -n -P -R -a -p "$kp" -d cwd | head -1 | grep -c PPID) (want 1)"
echo "numeric_uid=$(lsof -n -P -l -a -p "$kp" -d cwd | sed -n 2p | awk '{print $3}') (want $(id -u))"
echo "SIZE_col=$(lsof -n -P -s -a -p "$kp" -d cwd | head -1 | grep -c SIZE) (want 1)"
echo "OFFSET_col=$(lsof -n -P -o -a -p "$kp" -d cwd | head -1 | grep -c OFFSET) (want 1)"
echo "o_s_msg=$(lsof -o -s -p "$kp" 2>&1 | grep -c 'mutually exclusive') (want 1)"
echo "t_F_msg=$(lsof -t -F p -p "$kp" 2>&1 | grep -c 'mutually exclusive') (want 1)"
echo "bad_option=$(lsof -j 2>&1 | grep -c 'illegal option character: j') (want 1)"
echo "p_noarg=$(lsof -p 2>&1 | grep -c 'no process ID specified') (want 1)"
echo "bad_pid=$(lsof -p abc 2>&1 | grep -c 'illegal process ID: abc') (want 1)"
echo "x_alone=$(lsof -x 2>&1 | grep -c 'must accompany +d or +D') (want 1)"
echo "X_with_i=$(lsof -X -i 2>&1 | grep -c 'useless when -X') (want 1)"
echo "d_mixed=$(lsof -d cwd,^1 2>&1 | grep -c 'exclude in an include') (want 1)"
kill "$kp" 2>/dev/null; wait "$kp" 2>/dev/null
rm -rf "$d"
```

Repeat mode with a marker format:

```bash
d=$(mktemp -d) && echo hi > "$d/f.txt"
sleep 60 3<"$d/f.txt" & p=$!
for i in $(seq 1 50); do lsof -t -p "$p" >/dev/null 2>&1 && break; sleep 0.1; done
timeout 10 lsof -n -P -a -p "$p" -d 3 -r1c2mMARK > "$d/r1" 2>/dev/null
echo "r_markers=$(grep -c '^MARK$' "$d/r1") (want 2)"
timeout 10 lsof -n -P -a -p "$p" -d 3 +r1c2 > "$d/r2" 2>/dev/null
echo "plus_r_markers=$(grep -c '^=======$' "$d/r2") (want 2)"
echo "plus_r_rows=$(grep -c 'f.txt' "$d/r2") (want 2)"
kill "$p" 2>/dev/null; wait "$p" 2>/dev/null
rm -rf "$d"
```

## Pitfalls to remember

- `lsof -p PID -i` without `-a` scans the whole machine's sockets — the single most common
  cause of "why is lsof so slow and noisy".
- Scripts should branch on `-Q -t`: `pid=$(lsof -Q -t /var/log/app.log)` is empty + rc 0
  when nobody holds the file, and one PID per line otherwise.
- Parsing `-V` output mixes search diagnostics into stdout; parsing plain output on stderr
  catches warnings only.
- `-d` matches by FD name/number; a typo yields an empty result with rc 0, not an error.
- `-F` fields are newline (or NUL) delimited with the letter glued to the value; a path with
  spaces needs prefix-based parsing.
- `-T` alone is "turn state reporting off", not "on"; `-T fqs` is the verbose form.
- `-sTCP:LISTEN` alone still lists non-network files; pair it with `-iTCP`.
- On `/proc`-restricted kernels check permissions first when rows say `unknown` and
  `Permission denied`; the fix is `sudo`, not another flag.
