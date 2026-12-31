---
name: strace
description: "Use when you need to see what a program actually does at the syscall boundary: choose -e trace filters (openat vs open, %classes, /regex, !negation, and a later -e trace replaces the earlier one), keep trace output separate from the program's own (-o, -ff, -s exempts filenames), follow forks, attach under ptrace_scope, read -c histograms and -z/-Z status filters, and inject faults with -e inject to test error paths. Measured live on strace 6.8."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# strace — trace syscalls to verify what a program really does

`strace` runs a command under ptrace and prints every system call it makes, or attaches to a
running process. It is the ground truth for "which file did it open", "did it really write that",
"what failed with EACCES". Measured live on `strace 6.8` (Ubuntu noble package `strace 6.8-0ubuntu2`,
x86_64, built with `stack-trace=libunwind stack-demangle m32-mpers mx32-mpers`); upstream v7.4 exists
as source-only releases, so re-check flags when a newer binary is installed.

## Invocation and exit status

- `strace PROG [ARGS]` or `strace -p PID`. No program/PID → `strace: must have PROG [ARGS] or -p PID`,
  rc 1. `-h` and `-V` exit 0.
- Trace output goes to **stderr**; the program's stdout/stderr are untouched. If the program writes
  while the trace is on the same stream, a line can be split mid-call: `write(1, "hi\n", 3hi\n) = 3`
  (child output between the syscall text and its `= 3`). Use `-o FILE` whenever you parse output.
- **strace exits with the tracee's status**: `strace sh -c 'exit 7'` → rc 7; a signal death shows
  `+++ killed by SIGTERM +++` and rc 143 (= 128+15; SIGKILL → 137). Normal exit prints
  `+++ exited with N +++` and returns N. `strace -c false` still returns 1.
- Startup errors: unknown option → `strace: invalid option -- 'Q'`, rc 1; missing program →
  `strace: Cannot stat '...': No such file or directory`, rc 1; unwritable `-o` path →
  `strace: Can't fopen '...': No such file or directory`, rc 1.

## Choosing syscalls: `-e trace=SET`

Tokens are comma-separated; the default (no `-e trace`) is all syscalls.

- **`open` is not `openat`.** `strace -e trace=open,read cat file` shows zero `open(` lines on
  modern glibc — the loader uses `openat`/`newfstatat`. Use `openat` or a class such as `%file`.
- **A second `-e trace=` replaces the first — sets do not merge.** `-e trace=openat -e trace=read`
  traces only `read` (measured: `openat=0 read=3`); put both in one list: `-e trace=openat,read`.
- Classes: `%file %desc %memory %process %creds %signal %ipc %net` (alias `%network`), `%stat %lstat
  %fstat %%stat %statfs %fstatfs %%statfs %pure %clock`. Names are case-sensitive: `%FILE` and
  `WRITE` both → `strace: invalid system call '...'`. Legacy bare class names (`file`, `desc`,
  `memory`, `process`, `signal`, `ipc`, `network`, `all`, `none`) also parse.
- `%pure` = syscalls with no side effects (the only ones accepted by `:syscall=` injection).
- Negation: leading `!` inverts the whole set (`-e trace=!openat`); `!all` and `none` trace nothing
  but still print the `+++ exited with 0 +++` line. `all` equals `!none`.
- Unknown token → `strace: invalid system call 'bogus_syscall'`, rc 1. Prefix `?` tolerates
  unknown/unmatched tokens: `-e trace=?bogus,write` runs and traces `write`; `-e trace=?/nomatch`
  exits 0 with an empty set.
- Syscall numbers work: `-e trace=1` (x86_64 syscall 1 = `write`); numbers are architecture-specific.
  A `@64` / `@32` personality suffix is accepted (`write@64`).
- Regex: a token starting with `/` is a POSIX ERE matched against syscall names: `/write`,
  `/^openat`, `/open.*`, `/wr.te`, `/write$`. **A regex matching no syscall is a fatal error**
  (`strace: invalid system call '/write/'`, rc 1) — not an empty trace; the trailing `/` becomes
  part of the ERE. Commas split tokens before regex parsing, so an ERE cannot contain a comma.
- `-e trace-fds=SET` / `--trace-fds=SET` traces only syscalls that touch the listed fds (measured:
  `-e trace-fds=1 /bin/echo hi` showed `fstat(1, ...)` and `write(1, ...)`).
- `-P PATH` / `--trace-path=PATH` keeps only syscalls accessing PATH; repeatable; a path that does
  not exist is not an error (only the exit line is printed). Applies in disjunction with
  `--trace-fds`. Measured `-P /etc/hostname` on `cat /etc/hostname` kept just that `openat`.

## Output shape

- Default line is `syscall(args) = return`, return column 40 (`-a N` moves it). `-i` prefixes
  `[00007f...]` instruction pointers; `-n` prefixes syscall numbers.
- **`-s N` limits string buffers but never filenames.** Default 32: a 40-byte write prints 32 chars
  plus `...` (count column still 41), and `-s 5` turns `abcdefghij` into `"abcde"...` (no closing
  quote). A 60-character path in `openat` prints in full at any `-s` — the man page says filenames
  are not strings and are always printed in full.
- String escaping: default prints non-ASCII in octal (`AB\377CD`); `-x` prints any string that
  contains non-ASCII entirely in hex (pure ASCII unchanged); `-xx` hexes every string
  (`"hi\n"` → `"\x68\x69\x0a"`); `--strings-in-hex=non-ascii-chars` escapes only the non-ASCII
  bytes (`"A\xffB\n"`).
- `-v` dereferences pointers: `execve(path, argv, 0x... /* 1 var */)` becomes `["FOO=bar"]`.
- `-X raw|abbrev|verbose`: constants as numbers, names (default), or both:
  `openat(-100, ..., 0)` / `openat(AT_FDCWD, ..., O_RDONLY)` /
  `openat(-100 /* AT_FDCWD */, ..., 0 /* O_RDONLY */)`.
- `-y` (same as `-e decode-fds=path`) appends resolved paths: `openat(...) = 3</etc/hostname>` and
  decodes `AT_FDCWD</current/dir>` too. `-yy` (= `decode-fds=all`) adds protocol detail such as
  `3<TCP:[715067]>` (socket inode). `-e decode-fds=` tokens: `dev path pidfd socket signalfd`;
  a bad token gives `strace: invalid decode-fds 'bogus'`, rc 1.
- Timestamps: `-t` `HH:MM:SS`; `-tt` adds microseconds; `-ttt` epoch seconds.microseconds; `-r`
  relative seconds with leading spaces; `-T` appends syscall duration `<0.000041>` after the return.
  Long forms take precision: `--absolute-timestamps=time,ms` (also `unix,ns`, `time,s,ms`, `none`),
  `--relative-timestamps=ms`, `--syscall-times=ns`. **The short flags cannot take a precision:**
  `-r ms` tries to exec a program named `ms`, `-r=ms` is `invalid option -- '='`, `-rms` is
  `invalid option -- 'm'`; use the long forms. (Bad value: `strace: invalid --absolute-timestamps
  argument: 'bogus'`, rc 1.)
- `-q` keeps the `+++ exited +++` line; `-qq` and `-qqq` drop it. Token form
  `-e quiet=attach|personality|exit|path-resolution|all`; `quiet=bogus` → `invalid quiet 'bogus'`,
  rc 1.

## Output files, forks, multiple processes

- `-o FILE` writes the trace to FILE (stderr stays clean; rc is still the tracee's). It truncates on
  every run; `-A` opens in append mode (measured 31 lines → rerun 31 → with `-A` 62).
  `-o '|cmd'` pipes the trace into a shell command (`-o '|wc -l'` printed 31).
  **`-o -` does not mean stdout — it creates a file literally named `-`** (measured 2123 bytes).
- `-f` follows forks. On stderr child lines get `[pid N] ` prefixes; with `-o FILE` the prefix is a
  bare `N ` (no brackets, no `pid`), so parse accordingly.
- `-ff` = `-f` plus output separation: with `-o PREFIX` each process gets `PREFIX.PID`
  (`-ff -o tr` produced `tr.150146` and `tr.150147` for a shell and its subshell). `-ff` without
  `-o` behaves like plain `-f` (no files). `--output-separately -o sep` also splits a single
  process into `sep.PID`.
- `-b execve` detaches at the next execve: the child's `execve(...)` line is followed by
  `strace: Process N detached` and `<detached ...>`; the program still runs (rc 0).
- `--syscall-limit=N` detaches after `N` **captured** syscalls (syscalls filtered out by
  `--trace`/`--status`/`--trace-path` do not count, per man). With `-e trace=write` and N=1, only
  the first of two writes was traced, then `strace: System call limit has been reached, detaching
  tracees` and `strace: Process N detached` appeared; rc stayed 0. With `-e trace=none` the limit
  never triggers.
- `-D` (daemonize, with `-DD`/`-DDD` for pgroup/session) runs the tracer detached; traced output
  and rc are unaffected. `-I 1|2|3|4` selects which signals are blocked while decoding (4 = fatal
  signals and SIGTSTP always blocked, useful with `-o FILE PROG`).

## Statistics: `-c` and friends

- `-c` prints a histogram instead of the trace (to stderr, or into the `-o` file — stderr stays
  empty then); `-C` prints the trace and the histogram. Header:
  `% time seconds usecs/call calls errors syscall`, then rows and a `total` row. The `errors`
  column is blank when zero and shows the count otherwise. rc is the tracee's.
- Default sort is by time, descending; `-S calls` is descending by call count, `-S name` is
  alphabetical; other keys: `time min-time max-time avg-time errors nothing` (aliases exist per
  `-h`). `-S bogus` → `strace: invalid sortby: 'bogus'`, rc 1.
- `-U calls,name` picks and orders the columns; `-w` reports wall-clock time instead of system
  time; `-O` sets an overhead value used for accounting.

## Filtering on results

- `-z` = only successful syscalls, `-Z` = only failed ones (identical to `-e status=successful` /
  `-e status=failed`; measured on `cat /nonexistent`: `-z` kept 4 `openat` lines, `-Z` kept 13).
  Status set also accepts `unfinished`, `unavailable`, `detached`; `status=bogus` →
  `strace: invalid status 'bogus'`, rc 1. The man page warns the status filter waits for returns,
  so concurrent syscalls may print in exit order rather than entry order.
- `-e read=FD` / `-e write=FD` dumps the bytes of matching calls as hex rows like
  ` | 00000  68 65 6c 6c 6f 0a ...  hello. |`.
- `-k` collects a stack trace per syscall (libunwind build): lines ` > /path/libc.so.6(__write+0x14)
  [0x11c484]` under the syscall. `--stack-trace-frame-limit=N` prints N frames then
  ` > too many stack frames` (measured 1→1+marker, 2→2+marker, 5→5+marker; default 256).
- `--seccomp-bpf` works with `-f` to filter in the kernel (measured rc 0, writes still traced).

## Attaching to a running process

- `strace -p PID` uses ptrace. Under Ubuntu's default `kernel.yama.ptrace_scope=1` attaching to a
  process that is not your child fails: `strace: attach: ptrace(PTRACE_SEIZE, N): Operation not
  permitted`, rc 1 (measured on a self-spawned sleep). A process that calls
  `prctl(PR_SET_PTRACER, PR_SET_PTRACER_ANY)` is attachable: stderr shows
  `strace: Process N attached`, and on exit also `... detached`; `-q` suppresses both. The
  process keeps running after strace exits. A nonexistent PID gives `No such process`, rc 1.
  `--kill-on-exit` is documented as incompatible with `-p`.

## Tampering: `-e inject` and `-e fault`

`-e inject=SET[:error=ERRNO|:retval=VALUE][:signal=SIG][:delay_enter=DELAY][:delay_exit=DELAY]
[:syscall=PURE][:when=EXPR]` alters matching syscalls; `-e fault=SET` is the same with default
`ENOSYS`. `--inject` is the long alias. SET uses the `-e trace` grammar and accepts classes
(`%file` measured). Effects are marked `(INJECTED)` on the return.

- `error=` or `retval=` (mutually exclusive — both → `invalid inject argument '...'`, rc 1);
  `error=EBOGUS` invalid. `retval=5` makes `write(1, "hi\n", 3)` return `5 (INJECTED)` while the
  3 bytes were still written. `retval=-1` warns `Inadvertent injection of error 1 is possible for
  retval=18446744073709551615`.
- `:when=FIRST[..LAST][+[STEP]]` picks occurrences: `when=2` on three `printf` writes injected only
  the second (output `ac`, 1 × INJECTED); `when=2..3` injects the 2nd and 3rd; `when=2+1` injects
  every call from the 2nd on; `when=0` and `when=1..2:step=1` are rejected (`invalid inject
  argument`; the step form is `+STEP`, not `:step=`).
- **The counter counts every matching syscall, including the tracee's own error handling.**
  `when=2..3` over three `printf` writes injected `write(1, "b")` and then the shell's
  error-message `write(2, ...)`, so `c` still printed (`out=ac`, 2 × INJECTED).
- `:signal=SIG` delivers a signal on the call: injecting `SIGTERM` into the first `write` of
  `echo hi` printed the `hi` then `--- SIGTERM {si_signo=SIGTERM, si_code=SI_KERNEL} ---` and
  `+++ killed by SIGTERM +++`, rc 143.
- `:delay_enter=200ms` (or `:delay_exit=`) sleeps per matching call; measured +0.21 s wall time.
  Units: bare number = microseconds, or `s`/`ms`/`us`/`ns` suffix.
- `:syscall=X` replaces the failed call with a `%pure` syscall (`syscall=write` is rejected because
  write is not pure; `syscall=getpid` is accepted) instead of returning -1.

## Environment, identity, debugging

- `-E VAR=VAL` adds/changes an environment variable for the tracee; `-E VAR` removes one. Verified
  with `strace -e trace=none -E FOO=bar -E HOME /usr/bin/env`: output had `FOO=bar` and no `HOME=`.
- `--argv0=NAME` sets argv[0] only: `execve("/bin/true", ["zzz"], ...)` while the path stays
  `/bin/true`.
- `-u USERNAME` requires root: as a normal user `strace: You must be root to use the
  -u/--username option`, rc 1.
- `--tips` prints a random ASCII-art tip to stderr when strace exits; `-d` prints debug lines like
  `strace: ptrace_setoptions = 0x51` to stderr; `--decode-pids=comm` / `-Y` appends command names to
  pids (`[pid 150571<sh>]`), `--decode-pids=pidns` runs unprivileged.

## Gotchas in one place

- `-e trace=open,read` misses `openat`; a second `-e trace=` replaces the first.
- `/regex` that matches nothing is a fatal error; `?` prefix tolerates it; regexes cannot contain
  commas.
- Filenames ignore `-s`; string buffers do not, and truncation drops the closing quote.
- `-o -` writes a file named `-`; `-o` truncates unless `-A`.
- `-f` prefixes `[pid N]` on stderr but bare `N ` inside an `-o` file; `-ff -o P` makes `P.PID`.
- `-c` hides the trace and goes to stderr (or the `-o` file); `-C` gives both.
- Exit code is the tracee's, including 128+signal; `+++ killed by SIG... +++` says which.
- `-r`/`-T` precision only via `--relative-timestamps=` / `--syscall-times=`.
- Injection indices count the tracee's own syscalls, so failing a call can shift later `when`
  matches.
- strace adds latency and can change timing-sensitive behavior; treat timestamps under strace as
  upper bounds and re-run without it for real performance numbers.

## Recipes

```bash
# 1. open vs openat: the first filter misses openat completely
T=$(mktemp -d); cd "$T"; printf 'hi\n' > f
strace -e trace=open,read -o a.log cat f >/dev/null 2>&1
strace -e trace=openat -o b.log cat f >/dev/null 2>&1
echo "open_seen=$([ "$(grep -c '^open(' a.log)" -gt 0 ] && echo 1 || echo 0) (want 0)"
echo "openat_seen=$([ "$(grep -c '^openat(' b.log)" -gt 0 ] && echo 1 || echo 0) (want 1)"
```

```bash
# 2. a later -e trace= replaces the earlier set
T=$(mktemp -d); cd "$T"; printf 'hi\n' > f
strace -e trace=openat -e trace=read -o multi.log cat f >/dev/null 2>&1
echo "openat_lines=$(grep -c '^openat(' multi.log) (want 0)"
echo "read_seen=$([ "$(grep -c '^read(' multi.log)" -gt 0 ] && echo 1 || echo 0) (want 1)"
```

```bash
# 3. -s truncates strings but never filenames
T=$(mktemp -d); cd "$T"; long=aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa; printf 'x\n' > "$long"
strace -s 5 -e trace=openat -o n.log cat "$long" >/dev/null 2>&1
strace -s 5 -e trace=write -o s.log /bin/echo abcdefghij >/dev/null 2>&1
echo "filename_full=$(grep -c "$long" n.log) (want 1)"
echo "string_truncated=$([ "$(grep -cF '"abcde"...' s.log)" -gt 0 ] && echo 1 || echo 0) (want 1)"
```

```bash
# 4. fork prefixes: file output uses a bare PID, -ff splits per PID
T=$(mktemp -d); cd "$T"
strace -f -o f.log -e trace=write sh -c 'echo a; (echo b) & wait' >/dev/null 2>&1
strace -ff -o p -e trace=write sh -c 'echo a; (echo b) & wait' >/dev/null 2>&1
echo "file_pid_prefix=$(grep -cE '^[0-9]+ write\(' f.log) (want 2)"
echo "split_files=$(ls p.* | wc -l) (want 2)"
```

```bash
# 5. -c histogram goes to -o, hides the trace, and keeps the tracee's rc
T=$(mktemp -d); cd "$T"
strace -c -o c.txt -e trace=write /bin/echo hi > out.txt
echo "stdout=$(cat out.txt) (want hi)"
echo "total_row=$(grep -cE '^100\.00.* total$' c.txt) (want 1)"
strace -c false >/dev/null 2>/dev/null; echo "c_false_rc=$? (want 1)"
```

```bash
# 6. inject an EIO on the first write: rc 1, empty stdout, INJECTED line
T=$(mktemp -d); cd "$T"
strace -e inject=write:error=EIO:when=1 /bin/echo hi > o.txt 2> e.txt; rc=$?
echo "rc=$rc (want 1)"
echo "injected=$(grep -c INJECTED e.txt) (want 1)"
echo "stdout_bytes=$(wc -c < o.txt) (want 0)"
```

```bash
# 7. inject when=2 over three prints hits only the middle one
T=$(mktemp -d); cd "$T"
strace -e inject=write:error=EIO:when=2 /bin/sh -c 'printf a; printf b; printf c' > o.txt 2> e.txt
echo "out=$(cat o.txt) (want ac)"
echo "injected=$(grep -c INJECTED e.txt) (want 1)"
```

```bash
# 8. exit codes pass through, including 128+signal
strace -e trace=none sh -c 'exit 7' >/dev/null 2>/dev/null; echo "exit7_rc=$? (want 7)"
strace -e trace=none sh -c 'kill -TERM $$' >/dev/null 2> sig.log; echo "sigterm_rc=$? (want 143)"
echo "killed_line=$(grep -c 'killed by SIGTERM' sig.log) (want 1)"
```

```bash
# 9. a regex that matches nothing is an error, a matching one is fine
strace -e trace='/write/' true >/dev/null 2> r.log; echo "slash_rc=$? (want 1)"
echo "slash_msg=$(grep -c 'invalid system call' r.log) (want 1)"
strace -e trace=/write true >/dev/null 2>&1; echo "regex_rc=$? (want 0)"
```

```bash
# 10. -z keeps successes, -Z keeps failures
T=$(mktemp -d); cd "$T"
strace -z -e trace=openat -o z.log cat /nonexistent_strace_demo >/dev/null 2>&1
strace -Z -e trace=openat -o Z.log cat /nonexistent_strace_demo >/dev/null 2>&1
echo "z_enoent=$(grep -c ENOENT z.log) (want 0)"
echo "Z_has_enoent=$([ "$(grep -c ENOENT Z.log)" -gt 0 ] && echo 1 || echo 0) (want 1)"
```

```bash
# 11. -o - creates a file named -, it does not write to stdout
T=$(mktemp -d); cd "$T"
strace -o - true > stdout.txt 2> stderr.txt
echo "stdout_bytes=$(wc -c < stdout.txt) (want 0)"
echo "dash_file=$([ -f ./- ] && echo 1 || echo 0) (want 1)"
```

```bash
# 12. -A appends to the trace file; a plain -o truncates it
T=$(mktemp -d); cd "$T"
strace -o tr.log -e trace=write /bin/echo hi >/dev/null 2>&1
strace -o tr.log -e trace=write /bin/echo hi >/dev/null 2>&1; a=$(wc -l < tr.log)
strace -A -o tr.log -e trace=write /bin/echo hi >/dev/null 2>&1; b=$(wc -l < tr.log)
echo "appended=$([ "$b" -eq "$((2*a))" ] && echo 1 || echo 0) (want 1)"
```

```bash
# 13. -k stack frames and the frame-limit marker
strace -k --stack-trace-frame-limit=1 -e trace=write -o k.log /bin/echo hi >/dev/null 2>&1
echo "frame_lines=$(grep -c '^ > ' k.log) (want 2)"
echo "marker=$(grep -c 'too many stack frames' k.log) (want 1)"
```
