---
name: stat
description: "Use when a task needs file or filesystem metadata from GNU stat: --printf interprets \\n while -c prints it literally, the default does NOT follow symlinks (-L does), %N arrow-quotes, %y %z %w timestamps and %Y %Z epoch forms, %b/%B/%o block arithmetic, -f filesystem stats with %T type names, multi-operand continue-on-error with exit 1, and the %C security-context caveat on non-SELinux systems. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# stat — metadata laws and format-string traps

GNU `stat` is the scripted view of inode metadata: one format string beats parsing the default
output — once you know `-c` refuses to interpret escapes while `--printf` does, and that the
plain form does **not** dereference symlinks. Measured live on GNU coreutils `stat 9.4` (Ubuntu
noble).

## Install and invocation basics

- Ships with coreutils. `stat --version` → stdout rc 0; `stat --help` → stdout rc 0
  (`Usage: stat [OPTION]... FILE...`).
- Default format prints File/Size/Blocks/IO Block, Device, Inode, Links, `Access: (0664/
  -rw-rw-r--) Uid/Gid`, then Access/Modify/Change (and Birth where the fs has one) — parseable
  but brittle; scripts should always pin `-c`/`--printf`.
- Missing operand → **exit 1** with `stat: cannot statx 'path': No such file or directory`
  ("statx" is this build's syscall name, not user error).

## Format strings: -c vs --printf

- **-c prints `\\n` literally** — `stat -c '%n\n' f1 f2` outputs `/tmp/tailf\n` as the two
  characters backslash+n. Use **--printf** when you need real newlines, and note that
  **--printf adds no trailing newline** anywhere: `stat --printf '%n\n'` per-operand newlines
  are yours to write.
- Escapes/width support per the manual (`%[width]type`) applies in both.

## The field cheat-sheet (measured values)

| spec | meaning | measured sample |
| --- | --- | --- |
| `%n` | name as given | `/tmp/tailf` |
| `%F` | human type | `regular file`, `symbolic link`, `directory` |
| `%s` | size bytes | `10` (dir: `20480`) |
| `%a` / `%A` | mode octal / string | `664` / `-rw-rw-r--` (dir also shows `1777`) |
| `%i` | inode | `1572907` |
| `%h` | hard links | `1` (dir: `27`) |
| `%u:%g` / `%g` | owner/group ids | `1000:1000`, dir `0` |
| `%y` / `%z` / `%w` | modify / change / birth (human) | ISO with zone `+0300` |
| `%Y` / `%Z` / `%W` | same, epoch seconds | integers (`0` = unknown birth) |
| `%b` / `%B` / `%o` | blocks / block size / IO block | `8`, `512`, `4096` |

- `%y`-vs-`%z`: ctime changes on *any* metadata write, not just content — a permissions chmod
  moves `%z` without touching `%y`; use `%z` for "did anything change about this inode".
- **%w/%W birth time requires fs support**; on filesystems without it you get `-` / `0`.
- **%N arrow-quotes and dereferences the target**: `'/tmp/statlink' -> '/tmp/tailf'` — the only
  `%`-type that shows the link target in default (non-`-L`) mode.

## Symlinks: no -L, no truth about the target

- **By default stat does NOT follow symlinks**: on a link, `%F` says `symbolic link` and `%s`
  is the target path's length (10 for `/tmp/tailf`). **-L follows to the referent**
  (`regular file`, the referent's size). Mirror find's `-L` mental model; `stat -L` on a broken
  link errors (exit 1).
- `stat -c '%F'` is the cheap `file -b` alternative when you only need f/d/l types.

## -f: the filesystem form

- `stat -f PATH` prints fs-wide fields: `ID`, `Namelen 255`, **`Type: ext2/ext3`** label,
  Block size, Fundamental block size, and Blocks Total/Free/Available.
- **`%T` is the type name string** (`ext2/ext3`), `%b` total blocks, `%a` available blocks,
  `%c` total inodes (manual), %t/%T-hex device ids (`0 0` here) — always pass `-c` forms with
  `-f`; the plain filesystem layout differs from the file layout.
- Disk-free plumbing should still prefer `df` for human-first columns; stat -f wins when you need
  inode counts and per-mount precision in one line.

## Multi-operand behavior

- Operands process **in order, continuing past failures**: with one missing file among good
  ones, the good outputs print and the run ends **exit 1** (missing file alone also exit 1 —
  never 2).
- `%C` (SELinux security context) fails on non-SELinux systems with
  `stat: failed to get security context of '...': No data available` on stderr — guard scripts
  that use it.
- Exit-code families (measured): success 0; missing/unstatable operand 1. Unknown format
  directive → stderr complaint and non-zero (manual).
