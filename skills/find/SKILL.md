---
name: find
description: "Use when a task needs to locate files on disk with GNU find and the sharp edges matter: -L/-P and -maxdepth must precede the paths, implicit -a vs -o precedence needs parens, a failing -exec child never changes find's exit code, -size defaults to 512-byte blocks with suffix-specific rounding, -mtime rounds to 24-hour chunks, -prune stops the descent, -delete implies -depth and must come last, -printf gives the structured views -ls only sketches. Measured live on GNU findutils 4.9.0."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# find — position law, exit law, and the unit traps

GNU `find` evaluates an expression tree over the starting paths; most agent bugs come from three
places: options placed *after* the paths, the implicit `-a` precedence, and the assumption that
`-exec`'s failure shows up in the exit code (it does not). Every claim below was measured live on
GNU findutils `find 4.9.0` (Ubuntu noble).

## Install and invocation basics

- Ships with findutils. `find --version` → stdout rc 0. Usage `find [options] [paths]
  [expression]` — note the split: `-H`/`-L`/`-P`, `-O`, `-D` are **options and only legal
  before the paths**.
- **`-L` after the paths is an "unknown predicate"** (`find: unknown predicate '-L'`), and
  `find: '/nonexistent': No such file or directory` with **exit 1** for a missing start point.
- **`-badop` after paths** → `find: unknown predicate '-badop'`, **exit 1**. Unknown
  expressions are hard errors, not warnings.

## Symlinks: -P, -L, -H

- **-P (default)** never follows links: `-type l` matches the link itself.
- **-L** follows everything: under `-L`, the same link stops being `-type l` and appears
  among regular files; `-type f` sees link *targets*.
- `-H` follows only the start-point arguments themselves (command-line links dereference,
  tree links do not).

## Expression logic: implicit -a, -o, parens

- Tests are joined by an **implicit -a**: `find SB -name '*.txt' -o -name '*.log'` prints
  *both* `.txt` and `.log` names only because each arm is its own conjunction with `-print`;
  the surprising part is *when the arms intermix with actions* — **put parens around every
  OR group** when anything besides `-print` follows: `\( -name '*.txt' -o -name '*.log' \)`.
- **-o with implicit -a means `a AND (b OR c)` binds the other way around what most people
  write on their first try** — when in doubt parenthesize (the expression is `expr1 -a
  ( expr2 -o expr3 )` for `expr1 expr2 -o expr3`).
- `!` / `-not` negates its single following test.
- **-prune with no further filter prints only the starting point and stops descending**
  (`find SB -prune` → just `SB`); the classic keep-pattern is
  `find . \( -name node_modules -prune \) -o -type f -print0`. A trailing `-prune` alone in an
  OR arm is the usual "why is my tree empty" cause — pair it with `-o ... -print`.

## -exec: success is invisible in the find exit code

- **find exits 0 even when every `-exec` child fails.** `find SB -exec false \;` → **0**;
  `find SB -name 'x.txt' -exec false \;` → **0**. find's exit status reports *its own* errors
  (path traversal, bad predicates); an exec'd program's failure is only knowable from that
  program's output or a wrapper. `-exec sh -c 'cmd || echo FAIL >&2' \;` (or `-exec ... \+`
  collecting paths) is the auditable form.
- No matches + `-exec rm {} \;` → **0** (the child never runs; rm's absence is not an error).
- **{} \;** runs one child per match; **{} +** appends many paths per child (fewer forks); with
  `+`, the `{}` must be the last item before `+`.
- `-print -quit` stops after printing the first match (fast existence checks) — rc 0.

## -size and -mtime units

- **-size without suffix counts 512-byte blocks; bare `-size +1` therefore misses a 700-byte
  file** on this build (+1 = >512 bytes; 500+700 test matched only via `+500c`).
- Suffixes: **c bytes, b 512-byte blocks (default), k/M/G**; a directory "has size" of its
  directory entry (4096 here) — **`-size +100c` matched directories, not the 0-byte files**;
  always pair size tests with `-type f`.
- **-mtime +N means "older than N*24 hours" with per-day rounding** — a 2020 file matched
  `-mtime +1000`; `-mtime -1000` matched the same-day files. Combine with `-newermt "date"`
  (`-newermt 2021-01-01 -type f`) for exact windows, and chain two `-newermt` with `!` for a
  between-range.
- `-links N`, `-perm -u+w`, `-user`, `-xdev` all behave as documented (measured with sane
  fixtures); `-xdev` prevented nothing here but limits cross-filesystem descent.

## Output shapes: -ls, -printf, -print0

- **-printf is the structured view**: `%p` path, **%y type (f/d/l)**, %s size, %i inode,
  `%TY-%Tm-%Td` date fields, `%n` literal-newline trap does not apply (printf interprets
  escapes). `-print0` emits NUL records (pipe to `xargs -0`).
- `-ls` prints ls-style columns (inode, blocks, mode, owner, date) — fine for humans, brittle
  for parsers.
- **-maxdepth/-mindepth must be a global option, effectively first**; placed mid-expression it
  changes what earlier tests already saw. Effective order: `find PATH -maxdepth 1 -type f`.
- `-delete` implies `-depth` (children before parents) and **must be the last-ish action**;
  rehearsal is always ` ... -print` first, then swap in `-delete`. `-delete` on a
  *matching* path set runs immediately — rehearse on a scratch copy first.
- `-quit` exits at the first match (paired above), `-print0`-based pipelines are the safe
  interface for anything with odd filenames.
