---
name: xargs
description: "Use when turning a stream of items into command invocations — find -print0 | xargs -0, parallel fan-out with -P, batching with -n/-L, placeholder expansion with -I, or when you must interpret a wrapped command's exit code: GNU xargs 4.9 measured laws for the 123/124/125/126/127 exit taxonomy, quote/backslash grammar vs the -0/-d literal modes, -s byte accounting, always-run-on-empty and -r, option traps (-e/-i/-l take attached arguments only, -E matches a token, -L and -I imply -x)."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# xargs: item stream to command line, measured on GNU findutils 4.9.0

`xargs` reads items from stdin and builds one or more command lines from them. It
is the glue between `find`/`printf`-style producers and any command that takes
arguments, and nearly every pipeline bug involving it comes from a handful of
laws: the whitespace/quote grammar, the always-run-on-empty rule, a `-s` budget
that counts NUL terminators, or an exit code that says 123 when the child said
127.

Everything below was measured live on **GNU findutils xargs 4.9.0** (Ubuntu 24.04
`findutils 4.9.0-5build1`), cross-read against `xargs/xargs.c` at tag v4.9.0.
Upstream is GPL-3.0-or-later (xargs.c header, FSF copyright); this text is an
original write-up of probing, not vendored documentation. Check `xargs --version`
first — a POSIX-only build lacks most long options described here.

## Surface you script against

- `xargs --version` prints `xargs (GNU findutils) 4.9.0`, rc 0. `xargs --help`
  prints the option list to **stdout**, rc 0.
- **`-h` and `-v` do not exist**: `xargs -h` and `xargs -v` fail with
  `xargs: invalid option -- 'h'` / `'v'` plus `Try 'xargs --help' for more
  information.`, rc 1. (The 4.9 source has a `case 'v'`, but `v` is absent from
  the option string.) Only `--version` and `--help`.
- Diagnostics are prefixed with `argv[0]` verbatim — `/usr/bin/xargs: ...` when
  invoked by path, `xargs: ...` via PATH. Match the message tail.
- **Options must precede the command.** Parsing stops at the first non-option, so
  `xargs echo -n` hands `-n` to `echo`. Use `--` before a command whose name
  starts with `-`.
- Default command is `echo`.
- The child's stdin is **`/dev/null`** unless `-a FILE` (child inherits xargs's
  stdin) or `-o` (child gets `/dev/tty`).

## Default grammar: blanks, quotes, backslashes

- Items are separated by blanks — **space and tab only** — and by newlines.
  Leading whitespace (space, tab, CR, FF, VT) is skipped; blank lines are
  ignored; the final newline is optional. Other whitespace stays inside the
  item: a vertical tab between letters arrives as one argument, and CRLF input
  leaves the `\r` at the end of the last item.
- Single and double quotes group blanks into one item and are **stripped**:
  `'a b' "c d" e` yields the three items `a b`, `c d`, `e`. A quoted empty
  string (`''` or `""`) produces an empty argument.
- Backslash escapes the next character, including a newline: `a\<newline>b`
  becomes one argument containing a real newline. A trailing backslash at EOF is
  dropped with **no error** and the argument completes (`a\` becomes `a`).
- A quote cannot span a newline. An unmatched quote aborts with rc 1 and
  `xargs: unmatched single quote; by default quotes are special to xargs unless you use the -0 option`
  (or `double`). Batches flushed before the bad line have already run.
- A NUL byte in default mode prints one warning per run
  (`WARNING: a NUL character occurred in the input. ... Did you mean to use the --null option?`)
  and truncates the current item at the NUL. Use `-0` to carry NUL-separated data.

```bash
printf "'a b' \"c d\" e\n" | xargs -n1 printf '[%s]\n'   # [a b] [c d] [e]
printf "'' x\n"            | xargs -n1 printf '[%s]\n'   # [] [x]
printf 'a\\ b c\n'         | xargs -n1 printf '[%s]\n'   # [a b] [c]
printf 'a\\\nb\n'          | xargs -n1 printf '[%s]\n'   # [a<newline>b] as ONE item
```

## Literal modes: -0, -d, and the logical EOF

- `-0` (`--null`): NUL-terminated items; quotes and backslash are ordinary
  characters; empty items are kept; `-E` is disabled with a warning. Input
  `a b\0c\0\0d\n` yields four items: `a b`, `c`, an empty one, and `d<newline>`.
- `-d CHAR` (`--delimiter`): a single character **or** a C escape — `\n \t \r \v
  \f \a \b \\` plus octal (`\054`) and hex (`\x2c`, `\0`, `\x00`) forms. Quotes
  and backslash in the data stay literal. Rejected shapes, all rc 1:
  empty string (`Invalid input delimiter specification : ...`), two or more
  characters not starting with a backslash (`Invalid input delimiter
  specification ab: the delimiter must be either a single character or an escape
  sequence starting with \.`), unknown escape (`Invalid escape sequence \q in
  input delimiter specification.`). A lone `\` counts as a single character
  delimiter.
- `-0` and `-d` override each other: the last one on the command line wins.
- Empty items survive between delimiters (`a,b,,c` with `-d ,` gives `a`, `b`,
  ``, `c<newline>`), but a **trailing delimiter does not create a final empty
  item**: `a,b,` yields only `a` and `b`, and a trailing NUL behaves the same.
  Data after the last delimiter with no closing delimiter is still one item.
- `-E END` sets a logical EOF **token**: processing stops when an item equals END.
  Despite the manual's "line of input" wording, matching is per token — input
  `x END` runs `x` and stops before anything after END. `-eEND` is the attached
  spelling; `-e END` with a space leaves END as the command (rc 127). Bare `-e`
  or `--eof` disables EOF handling, and GNU has no default EOF string. With
  `-0`/`-d` the option is ignored and prints
  `xargs: warning: the -E option has no effect if -0 or -d is used.`

```bash
printf 'a b\0c\0\0d\n'  | xargs -0 -n1 printf '[%s]\n'      # [a b] [c] [] [d\n]
printf "'a b',c"        | xargs -d , -n1 printf '[%s]\n'    # ['a b'] [c] (quotes literal)
printf 'a b\nc d\n'     | xargs -d '\n' -n1 printf '[%s]\n' # [a b] [c d]
printf 'a\nEND\nb\n'    | xargs -E END -n1 printf '[%s]\n'  # [a]
printf 'x END\nb\n'     | xargs -E END -n1 printf '[%s]\n'  # [x] — token, not line
```

## Sizing and batching: -n, -L, -s, -x

- `-n N` (`--max-args`): at most N items per invocation. Initial args after the
  command do not count toward N.
- `-L N` (`--max-lines`): at most N non-blank input lines per invocation — lines,
  not items; blank lines do not count; a line ending in a blank is logically
  continued, so `a \nb\n` is one line (`-L1` gives one invocation with `a b`).
- `-s N` (`--max-chars`): byte budget for the whole command line, counting the
  command, the initial args, every item, **and each terminating NUL**. Measured:
  `echo` (5) plus three 3-char args (4 each) is exactly 17 — `-s 17` fits all
  three in one call, `-s 16` splits. Default is 128 KiB: `--show-limits` reports
  `Size of command buffer we are actually using: 131072`. A value above the
  system maximum warns `xargs: value 999999999 for -s option should be <= 2088839`
  (number is environment-dependent), clamps, and continues rc 0. A non-number is
  `xargs: invalid number "abc" for -s option` rc 1.
- `-x` (`--exit`): fail instead of splitting when the budget is hit —
  `xargs: argument list too long`, rc 1. **`-L` and `-I` imply `-x`.**
- A single item that cannot fit at all: `xargs: cannot fit single argument within
  argument list size limit`, rc 1 (same for `-s 1` with any command).
- `-n`, `-L` and `-I`/`-i` are mutually exclusive: **the last one wins** and the
  earlier one prints `warning: options --max-args and -L are mutually exclusive,
  ignoring previous --max-args value`. The exception is `-n1` after `-I`, which is
  silently ignored because it does not conflict.

```bash
printf 'a b c d e\n' | xargs -n2 echo TAG   # TAG a b / TAG c d / TAG e
printf 'a \nb\nc\n'  | xargs -L1 echo       # a b / c   (trailing blank continues)
printf 'aaa bbb ccc\n' | xargs -s 16 echo   # aaa bbb / ccc
```

## Placeholder expansion: -I and -i

- `-I R` (`--replace=R`): occurrences of R in every initial arg are replaced
  **textually** (also inside quotes and several times per arg). Each input line
  is one item — newline is the separator, unquoted blanks no longer split;
  leading whitespace is trimmed while interior and trailing spaces are kept;
  quotes in the line are still stripped; blank lines are skipped.
- `-I` implies `-L 1` and `-x`. With empty input it runs **nothing** (no `-r`
  needed) — unlike the default mode.
- `-i` is the deprecated alias: the replacement string defaults to `{}` and must
  be attached (`-i{}`); `-i {}` makes `{}` the command name (rc 127). `-I-` (dash
  as the placeholder) works.

```bash
printf 'a b\nc d\n' | xargs -I{} echo '[{}]'          # [a b] / [c d]
printf '  a  b  \n' | xargs -I{} printf '[%s]' {}     # [a  b  ]
printf 'a b\nc d\n' | xargs -I{} echo A{}B C{}D        # Aa bB Ca bD
printf ''           | xargs -I{} echo never           # (no output, rc 0)
```

## Parallel workers: -P, slot variables

- `-P N` (`--max-procs`): at most N children at a time; `-P 0` means as many as
  possible; default 1. Measured with four 0.5 s children: `-P1` 2.02 s, `-P4`
  0.51 s, `-P0` 0.51 s.
- Output order with `-P` is **completion order**, not input order — sort or write
  per-item files if order matters.
- While running, `SIGUSR1` raises the cap by one and `SIGUSR2` lowers it (never
  below 1, never kills running children). Measured: `-P1` with one `SIGUSR1` then
  one `SIGUSR2` finished the four children in 1.71 s instead of 2.02 s.
- `--process-slot-var=NAME` exports NAME as the child's slot number `0..P-1`,
  reused after a child exits (with `-P2` over four items: `0`, `1`, `1`, `0`).
  The variable is unset in xargs's own environment; a name containing `=` is
  rejected rc 1 (`xargs: option --process-slot-var may not be set to a value
  which includes '='`).

## Exit codes: 0, 1, 123, 124, 125, 126, 127

| code | meaning (source: xargs.c constants; all measured) |
| --- | --- |
| 0 | success |
| 123 | a child exited 1–125. xargs **continues** with the rest and prints nothing. Child exits of 126 or 127 also land here — the 126/127 codes below are xargs's own exec failures, not a child's. |
| 124 | a child exited 255. Prints `xargs: <cmd>: exited with status 255; aborting` and stops **immediately**, remaining input unread. |
| 125 | a child died from a signal: `xargs: <cmd>: terminated by signal N`; stops. |
| 126 | the command cannot be run — non-executable file or a directory (`Permission denied`) |
| 127 | the command was not found (`No such file or directory`) |
| 1 | any other xargs-side error (bad option, bad delimiter, budget exceeded, `-p` with no tty, …) |

- With `-P`, a 255 from any in-flight child aborts the run with 124 and each
  in-flight 255 prints its own `aborting` line; a plain failure aggregates to 123
  after all children run.
- So `xargs ... || true` hides 123 failures silently: check `$?` explicitly when
  the wrapped command's failures matter.

```bash
printf 'a b c\n' | xargs -n1 sh -c 'echo $1; exit 3' _ ; echo rc=$?     # a b c, rc 123
printf 'a b c\n' | xargs -n1 sh -c 'echo $1; exit 255' _ ; echo rc=$?   # a, rc 124
printf 'a\n'     | xargs nosuchcmd_xyz ; echo rc=$?                     # rc 127
```

## Seeing what will run: -t, -p, -o, -a, --show-limits

- `-t` (`--verbose`) prints each command line to **stderr** before running it,
  shell-escape quoted: `echo a`, `echo 'a b'`, `echo ''`, `echo "a'b"`,
  `echo 'a'$'\n''b'` (newline/tab become ANSI-C `$'...'` pieces). With `-I` it
  prints the substituted command. An empty input's always-run `echo` prints
  `echo`.
- `-p` (`--interactive`) implies `-t` and appends `?...` to the printed command
  (`echo a?...`), then reads a line from **`/dev/tty`**: only an answer whose
  first character is `y`/`Y` runs the command. Blank or any other answer skips
  it, and skipping still ends rc 0. Without a controlling terminal it prints the
  command and dies with `xargs: failed to open /dev/tty for reading: No such
  device or address`, rc 1.
- `-o` (`--open-tty`) reopens the child's stdin as `/dev/tty`. Without a
  controlling terminal 4.9.0 hits its own assertion — measured stderr:
  `xargs: ‘/dev/tty’: No such device or address`, then
  `xargs: xargs.c:1605: wait_for_proc_all: Assertion 'getpid () == parent' failed.`,
  and the parent reports the child as `terminated by signal 6`, **rc 125**.
  Do not use `-o` in CI or any context without a tty.
- `-a FILE` (`--arg-file`): read items from FILE instead of stdin; `-a -` means
  stdin. Children inherit xargs's stdin, so `printf 'x' | xargs -a list.txt sh -c cat`
  feeds `x` to the child. A missing file is rc 1 (`xargs: Cannot open input file
  ‘nope.txt’: No such file or directory`). A directory opens fine and yields
  empty input — the command still runs once (rc 0).
- `--show-limits` writes six lines to **stderr** and still runs the command
  (pair it with `-r` or `</dev/null`). Measured on a default environment:
  `Your environment variables take up 6265 bytes` / `POSIX upper limit on
  argument length (this system): 2088839` / `POSIX smallest allowable upper limit
  on argument length (all systems): 4096` / `Maximum length of command we could
  actually use: 2082574` / `Size of command buffer we are actually using: 131072`
  / `Maximum parallelism (--max-procs must be no greater): 2147483647`. The first
  and fourth numbers move with your environment.

## Recipes

**NUL-safe find pipeline, verified** (and the whitespace contrast):

```bash
set -euo pipefail
D=$(mktemp -d); trap 'rm -rf "$D"' EXIT
mkdir -p "$D/demo"; : > "$D/demo/a b.txt"; : > "$D/demo/c.txt"
cd "$D"
N=$(find demo -name '*.txt' -print0 | xargs -0 -n1 printf '%s\n' | wc -l)
echo "null_items=$N (want 2)"
M=$(find demo -name '*.txt' -print | xargs -n1 printf '%s\n' | wc -l)
echo "whitespace_items=$M (want 3)"
find demo -name '*.txt' -print0 | xargs -0 -r -n1 printf '%s|\n'
```

**Parallel fan-out over NUL-separated items:**

```bash
set -euo pipefail
D=$(mktemp -d); trap 'rm -rf "$D"' EXIT
cd "$D"
printf 'one\0two\0three\0' | xargs -0 -n1 -P4 sh -c 'sleep 0.05; echo "done $1"' _ | sort
printf '1\n2\n3\n' | xargs -n1 -P3 sh -c 'echo "slot=$SLOT item=$1"' _ 2>/dev/null || true
printf '1\n2\n3\n' | xargs -P3 -n1 --process-slot-var=SLOT sh -c 'echo "$SLOT"' _ | sort -u | paste -sd,
```

**Placeholder template with a shell body:**

```bash
set -euo pipefail
printf 'alpha\nbeta\ngamma\n' | xargs -I{} -P3 sh -c 'sleep 0.05; echo "job {}"' _ | sort
```

**Failing-children wrapper** (capture the 123/124 split instead of `|| true`):

```bash
rc=0
printf 'a b c\n' | xargs -n1 sh -c 'echo "got $1"; exit 3' _ || rc=$?
echo "many_failures_rc=$rc (want 123)"
rc=0
printf 'a b c\n' | xargs -n1 sh -c 'echo "got $1"; exit 255' _ || rc=$?
echo "abort_rc=$rc (want 124)"
```

## Behavioral spot-checks

Each block runs in a throwaway directory and prints `k=v (want w)` lines; confirm
every want matches. They re-verify the laws pinned above on your own xargs.

```bash
cd "$(mktemp -d)"
xargs --version >/dev/null 2>&1;                    echo "version_rc=$? (want 0)"
V=$(xargs --version | head -1);                     echo "version_head=$V (want xargs (GNU findutils) 4.9.0)"
xargs --help >/dev/null 2>&1;                       echo "help_rc=$? (want 0)"
rc=0; xargs -h </dev/null >/dev/null 2>&1 || rc=$?; echo "h_flag_rc=$rc (want 1)"
rc=0; xargs -v </dev/null >/dev/null 2>&1 || rc=$?; echo "v_flag_rc=$rc (want 1)"
rc=0; xargs --bogus </dev/null >/dev/null 2>e1 || rc=$?; echo "bogus_long_rc=$rc (want 1)"
grep -q 'unrecognized option' e1;                   echo "bogus_long_msg=$? (want 0)"
O=$(printf 'a b\nc\n' | xargs);                     echo "default_echo_out=$O (want a b c)"
N=$(printf '' | xargs | wc -c);                     echo "empty_echo_bytes=$N (want 1)"
N=$(printf '' | xargs -r | wc -c);                  echo "empty_with_r_bytes=$N (want 0)"
O=$(printf '' | xargs -t echo 2>&1 >/dev/null);     echo "empty_verbose_print=$O (want echo)"
O=$(printf '"a b" c\n' | xargs -n1 printf '<%s>');  echo "quoted_items=$O (want <a b><c>)"
O=$(printf "''\n" | xargs -n1 printf '<%s>');       echo "empty_quoted_item=$O (want <>)"
O=$(printf 'a\\ b c\n' | xargs -n1 printf '<%s>');  echo "backslash_space=$O (want <a b><c>)"
N=$(printf 'a\\\nb\n' | xargs -n1 sh -c 'echo one' | wc -l); echo "backslash_newline_items=$N (want 1)"
rc=0; printf "a 'b\n" | xargs -n1 echo >/dev/null 2>e2 || rc=$?; echo "unmatched_quote_rc=$rc (want 1)"
grep -q 'unmatched single quote' e2;                echo "unmatched_quote_msg=$? (want 0)"
rc=0; printf 'a\\' | xargs -n1 printf '<%s>' >out3 2>/dev/null || rc=$?; echo "trailing_backslash_rc=$rc (want 0)"
O=$(cat out3);                                      echo "trailing_backslash_item=$O (want <a>)"
N=$(printf 'a\r\n' | xargs -n1 printf '%s' | wc -c); echo "crlf_item_bytes=$N (want 2)"
N=$(printf 'a\x00b\n' | xargs -n1 sh -c 'echo one' 2>e4 | wc -l); echo "nul_warning_items=$N (want 1)"
grep -q 'WARNING: a NUL character occurred' e4;     echo "nul_warning_msg=$? (want 0)"
```

```bash
cd "$(mktemp -d)"
N=$(printf 'a b\0c\0\0d\n' | xargs -0 -n1 sh -c 'echo one' | wc -l); echo "null_items=$N (want 4)"
O=$(printf "'a b',c" | xargs -d , -n1 printf '[%s]'); echo "d_literal_quotes=$O (want ['a b'][c])"
O=$(printf 'a,b,' | xargs -d , -n1 printf '[%s]');   echo "d_trailing_no_empty=$O (want [a][b])"
N=$(printf 'a b\nc d\n' | xargs -d '\n' -n1 sh -c 'echo one' | wc -l); echo "d_newline_items=$N (want 2)"
O=$(printf 'a,b' | xargs -d '\x2c' -n1 printf '[%s]'); echo "d_hex_delim=$O (want [a][b])"
O=$(printf 'a,b' | xargs -d '\054' -n1 printf '[%s]'); echo "d_oct_delim=$O (want [a][b])"
rc=0; xargs -d '' echo </dev/null >/dev/null 2>&1 || rc=$?; echo "d_empty_rc=$rc (want 1)"
rc=0; printf 'a' | xargs -d ab echo >/dev/null 2>&1 || rc=$?; echo "d_multichar_rc=$rc (want 1)"
rc=0; printf 'a' | xargs -d '\q' echo >/dev/null 2>&1 || rc=$?; echo "d_bad_escape_rc=$rc (want 1)"
O=$(printf 'a,b' | xargs -0 -d , -n1 printf '[%s]'); echo "last_delimiter_wins=$O (want [a][b])"
O=$(printf 'a\nEND\nb\n' | xargs -E END -n1 printf '[%s]'); echo "E_stops=$O (want [a])"
O=$(printf 'x END\nb\n' | xargs -E END -n1 printf '[%s]');  echo "E_is_token=$O (want [x])"
O=$(printf 'a\n_\nb\n' | xargs -e_ -n1 printf '[%s]');     echo "e_attached=$O (want [a])"
rc=0; printf 'a\n' | xargs -e END >/dev/null 2>&1 || rc=$?; echo "e_spaced_cmd_rc=$rc (want 127)"
O=$(printf 'a\0END\0b' | xargs -0 -E END -n1 printf '[%s]'); echo "E_ignored_with_null=$O (want [a][END][b])"
O=$(printf 'aaa bbb ccc\n' | xargs -s 17 echo);      echo "s17_one_call=$O (want aaa bbb ccc)"
N=$(printf 'aaa bbb ccc\n' | xargs -s 16 echo | wc -l); echo "s16_splits=$N (want 2)"
rc=0; printf 'hello world\n' | xargs -L1 -s 12 echo >/dev/null 2>e5 || rc=$?; echo "L_implies_x_rc=$rc (want 1)"
grep -q 'argument list too long' e5;                 echo "L_implies_x_msg=$? (want 0)"
rc=0; printf 'a\n' | xargs -s 1 echo >/dev/null 2>&1 || rc=$?; echo "s1_rc=$rc (want 1)"
rc=0; xargs -s 999999999 echo </dev/null >/dev/null 2>e6 || rc=$?; echo "s_huge_rc=$rc (want 0)"
grep -q 'for -s option should be <=' e6;             echo "s_huge_warn=$? (want 0)"
rc=0; xargs -n 0 echo </dev/null >/dev/null 2>&1 || rc=$?; echo "n0_rc=$rc (want 1)"
rc=0; xargs -s abc echo </dev/null >/dev/null 2>&1 || rc=$?; echo "s_junk_rc=$rc (want 1)"
N=$(printf 'a b\nc\nd\ne\n' | xargs -n2 -L3 sh -c 'echo one' 2>e7 | wc -l); echo "last_option_wins=$N (want 2)"
grep -q 'mutually exclusive' e7;                     echo "mutex_warn=$? (want 0)"
```

```bash
cd "$(mktemp -d)"
O=$(printf 'a b\nc d\n' | xargs -I{} printf '[%s]' {} | paste -sd,); echo "I_one_line_per_item=$O (want [a b],[c d])"
O=$(printf '  a  b  \n' | xargs -I{} printf '[%s]' {}); echo "I_trims_lead_keeps_tail=$O (want [a  b  ])"
O=$(printf 'a b\n' | xargs -I{} echo A{}B C{}D);     echo "I_multi_and_bare=$O (want Aa bB Ca bD)"
N=$(printf '' | xargs -I{} echo never | wc -l);      echo "I_empty_runs_nothing=$N (want 0)"
O=$(printf 'a\n' | xargs -i printf '[%s]' {});       echo "i_default_braces=$O (want [a])"
rc=0; printf 'a\n' | xargs -i {} >/dev/null 2>&1 || rc=$?; echo "i_spaced_cmd_rc=$rc (want 127)"
O=$(printf 'a b c d e\n' | xargs -n2 echo TAG | paste -sd,); echo "n2_batches=$O (want TAG a b,TAG c d,TAG e)"
O=$(printf 'a \nb\nc\n' | xargs -L1 echo | paste -sd,);      echo "L_cont=$O (want a b,c)"
N=$(printf '\n\na\n\nb\n' | xargs -L1 sh -c 'echo one' | wc -l); echo "L_blank_lines_skipped=$N (want 2)"
O=$(printf '1\n2\n' | xargs -P2 -n1 --process-slot-var=SLOT sh -c 'echo "$SLOT"' _ | sort -u | paste -sd,); echo "slot_values=$O (want 0,1)"
rc=0; xargs --process-slot-var=FOO=BAR echo </dev/null >/dev/null 2>&1 || rc=$?; echo "slot_eq_rc=$rc (want 1)"
printf 'a b c\n' | xargs -n1 sh -c 'exit 3' _ >/dev/null 2>&1;   echo "child_fail_rc=${PIPESTATUS[1]} (want 123)"
N=$(printf 'a b c\n' | xargs -n1 sh -c 'echo $1; exit 255' _ 2>/dev/null | wc -l); echo "abort_runs_one=$N (want 1)"
printf 'a b c\n' | xargs -n1 sh -c 'exit 255' _ >/dev/null 2>e8; echo "child_255_rc=${PIPESTATUS[1]} (want 124)"
grep -q 'exited with status 255; aborting' e8;       echo "abort_msg=$? (want 0)"
printf 'a b\n' | xargs -n1 sh -c 'exit 127' >/dev/null 2>&1; echo "child_127_is_123=${PIPESTATUS[1]} (want 123)"
printf 'a\n' | xargs nosuchcmd_xyz >/dev/null 2>e9;  echo "not_found_rc=${PIPESTATUS[1]} (want 127)"
grep -q 'No such file or directory' e9;              echo "not_found_msg=$? (want 0)"
printf '#!/bin/sh\necho hi\n' > noexec.sh; chmod 644 noexec.sh
printf 'a\n' | xargs ./noexec.sh >/dev/null 2>e10;   echo "not_executable_rc=${PIPESTATUS[1]} (want 126)"
printf 'a\n' | xargs /tmp >/dev/null 2>&1;           echo "directory_cmd_rc=${PIPESTATUS[1]} (want 126)"
printf 'a\n' | xargs -n1 sh -c 'kill -TERM $$' >/dev/null 2>e11; echo "signal_rc=${PIPESTATUS[1]} (want 125)"
grep -q 'terminated by signal 15' e11;               echo "signal_msg=$? (want 0)"
O=$(printf '"a b"\n' | xargs -t -n1 echo 2>&1 >/dev/null); echo "t_space_arg=$O (want echo 'a b')"
O=$(printf "''\n" | xargs -t -n1 echo 2>&1 >/dev/null);    echo "t_empty_arg=$O (want echo '')"
printf 'x y\nz\n' > list.txt
O=$(xargs -a list.txt -n1 printf '[%s]');            echo "a_file_items=$O (want [x][y][z])"
rc=0; xargs -a nope.txt echo </dev/null >/dev/null 2>&1 || rc=$?; echo "a_missing_rc=$rc (want 1)"
O=$(printf 'STDIN\n' | xargs -a list.txt sh -c cat | tr -d '\n'); echo "a_child_inherits_stdin=$O (want STDIN)"
N=$(printf 'STDIN\n' | xargs sh -c cat | wc -c);     echo "no_a_child_stdin_bytes=$N (want 0)"
N=$(printf 'a\n' | xargs echo -n | wc -c);           echo "option_after_command_bytes=$N (want 1)"
xargs --show-limits -r </dev/null 2>lim >/dev/null;  echo "show_limits_rc=$? (want 0)"
grep -q 'Size of command buffer we are actually using: 131072' lim; echo "limits_buffer_128k=$? (want 0)"
```

## Most expensive traps, in one list

- `-e END`, `-i {}`, `-l 2` with a space: optional arguments attach only
  (`-eEND`, `-i{}`, `-l2`); otherwise the word becomes the command (rc 127).
- `-E` matches an item, not a line, and `-0`/`-d` disable it with a warning.
- `-s` counts the NUL after every argument; exact-fit arithmetic is
  `len(cmd)+1 + Σ(len(arg)+1)`.
- Empty input still runs the command once; `-r` suppresses it, `-I` never runs on
  empty input.
- `xargs cmd -flag` sends `-flag` to `cmd`, not xargs.
- A child exiting 126/127 gives xargs rc 123; 126/127 are xargs's own failures.
- `-p` and `-o` need a real terminal: without one they fail rc 1 and rc 125
  (assertion) respectively.
- A trailing delimiter (`,` or NUL) emits no final empty item; empty items in the
  middle of the stream are kept.
