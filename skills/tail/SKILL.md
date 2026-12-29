---
name: tail
description: "Use when a task needs the tail end of files or a live log: -n +K (from line K) vs -n -K vs -n K, -c byte forms and their +N from-byte variant, multi-file ==> headers with -q/-v control, missing operand rc 1, -f vs -F under truncation and rename (F re-opens by name and survives truncation), --pid that only matters while following, -z NUL records, directory operands error-and-continue. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# tail — the end-of-stream contract, -f vs -F

`tail` reads an offset backward from the end — the K/`+K` grammar, the byte forms, and the
follow-mode difference between `-f` and `-F` are where correctness lives. Every claim below was
measured live on GNU coreutils `tail 9.4` (Ubuntu noble); entries derived from the manual rather
than the terminal are marked as such.

## Install and invocation basics

- Ships with coreutils. `tail --version` → stdout rc 0; `tail --help` → stdout rc 0 with
  `Usage: tail [OPTION]... [FILE]...`.
- No operand = stdin. `-n K` and `tail -K` are the same shape (`tail -2`).

## Line and byte arithmetic

- `-n 2` → last two lines; **`-n +3` → from line 3 onward** (1-based line K itself included);
  **`-n -2` is the two-line tail** (`-` is parsed and then ignored — same as `-n 2`).
- **`-n 0` → empty output, rc 0.** **`-n +5` on a 2-line input → empty, rc 0** (no error for
  offsets past EOF; a short input under `-n 5` simply prints everything).
- `-c 4` = last 4 **bytes** (`4\n5\n`); **`-c +4` = from the 4th byte onward** — output begins
  mid-file (the newline that closes line 2 comes first: `\n, 3, 4, 5`).
- `-n +0` = the whole stream (offset 0 is clamped; nothing is "before line 1").
- **-z** switches the record separator from newline to NUL (measured: NUL-padded bytes pass
  through unharmed; pairs with `sort -z | tail -z` pipelines).

## Operand behaviors and exit codes

- **Multiple operands** switch on `==> file <==` headers automatically; **-q** removes them,
  **-v** forces them even for a single file.
- **Missing operand → rc 1** with `tail: cannot open '...' for reading: No such file or
  directory` (this is 1, not 2 — different family from sort's 2).
- **A directory operand prints `tail: error reading '/tmp': Is a directory` and other operands
  still process; the run exits 1** (measured multi-operand rc 1).
- One-operand-with-stdin (`tail -n +3 -`) is legal; `-` reads stdin.

## Follow mode: -f vs -F

- `-f` re-waits after printing and streams appended content (a background writer's `w1 w2 w3`
  all landed); it exits only when killed or `--pid`'s watcher dies (timeout rc 124 belongs to
  `timeout(1)`, not tail).
- **--pid PID only means anything while following** — without `-f` you get
  `tail: warning: PID ignored; --pid=PID is useful only when following` (rc 0). With `-f`, tail
  exits when that process dies (manual).
- **-F follows through truncation AND renames** (measured with the file being truncated to a
  shorter body mid-follow: the fresh `trunc` line appears; and on rename-plus-recreate, tail
  warns `'file' has become inaccessible` and then keeps streaming the *new* file by name —
  `after-rename` arrived). Plain `-f` sticks to the open file descriptor and would have missed
  both; use `-F` for log-rotation targets (manual for plain `-f`'s non-follow).
- Rotation patterns (`rename` + recreate): `-F` is the safe default for `tail -F app.log` in
  agents; it costs nothing when nothing rotates.
- `-s SEC` adjusts the sleep between follow polls (accepted here rc 0; `-n 1 -s 1` measured).

## Recipes that survive the laws

```bash
tail -n 200 app.log                       # last 200 lines
tail -n +5 app.log                        # everything from line 5
tail -F app.log &                         # rotation-proof follow (log agents)
tail -cn +1K big.bin > head_1K.bin        # from byte 1024 — careful: -c +N starts at byte N
printf '%s\0' "$a" "$b" | tail -z -n1      # NUL-terminated record streams
```

`-r` does not exist for tail (that's `sort -r` / `tac`); to reverse a stream use `tac`.
