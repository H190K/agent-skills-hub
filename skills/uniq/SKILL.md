---
name: uniq
description: "Use when a task needs adjacent-line deduplication with uniq: -c counts in a 7-wide field, -d/-D/-u selection, --all-repeated and --group blank-line grouping, -i, -f skip-fields (leading blanks count), -s/-w are byte counts, -z records and the one-record trap, obsolete +N, and uniq f f silently truncating the file. Adjacent-only matching — sort first. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# uniq — adjacent-line deduplication, counts and grouping

`uniq` collapses **adjacent** identical lines (or, with options, counts, groups or selects them).
Its name suggests set deduplication, but it never compares non-adjacent lines — the tool's own help
ends with "Note: 'uniq' does not detect repeated lines unless they are adjacent." Measured live on
GNU coreutils `uniq 9.4` (Ubuntu noble package coreutils 9.4-3ubuntu6.3).

## Invocation, files, exit codes

- Ships with coreutils: `uniq --version` → `uniq (GNU coreutils) 9.4`; `uniq --help` (rc 0) lists
  every flag.
- Usage: `uniq [OPTION]... [INPUT [OUTPUT]]`. No file → stdin; `-` is stdin explicitly.
  `uniq in.txt out.txt` writes the filtered output to out.txt.
- **`uniq f f` (the same path as input and output) silently truncates f to zero bytes and exits
  0** — measured. It does not detect the collision. Write to a temp file and move it.
- Errors are rc 1 on stderr: missing file (`uniq: /nonexistent_u: No such file or directory`),
  `unrecognized option`, extra operand (`uniq a b c` → `extra operand 'c'`), negative numerics
  (`-f -1` → `invalid number of fields to skip`; `-w -1` → `invalid number of bytes to compare`),
  and the semantic refusals below.
- Output is always newline-terminated: input `a\na` with no trailing newline → `a\n`.
- Empty lines are ordinary lines and are counted: `a\n\n\na` with `-c` → `1 a`, `2 `, `1 a`.

## Selection matrix

| flag | prints | notes |
| --- | --- | --- |
| (none) | first line of each adjacent group | `a a b a` → `a b a` |
| `-c` | count + line | count right-aligned in a **7-column** field: `      2 a`, `     12 a` |
| `-d` | one line per duplicated group | `-d -c` prints the counts of duplicates only |
| `-u` | only lines that occur once | `-u -c` counts 1 only; `-u -d` together → empty output, rc 0 |
| `-D` | every line of every duplicated group | |
| `--all-repeated[=METHOD]` | like `-D`, with groups split by empty lines | METHOD `none` (default) / `prepend` / `separate` only — `append` and `both` are rejected, rc 1 |

- **`--all-repeated` implies `-D`** (measured without `-D`: `a\na` with `=prepend` prints a blank
  line then both lines).
- **`-D` cannot be counted**: `uniq -D -c` → rc 1 `uniq: printing all duplicated lines and repeat
  counts is meaningless` (same for `--all-repeated=... -c`).
- **`--group[=METHOD]`** is different: it prints *all* lines, inserting a blank line between
  groups. METHODS: `separate` (default: blank lines between groups only), `prepend`, `append`,
  `both` (both ends, including a trailing blank line for the last group). It is **mutually
  exclusive with -c/-d/-D/-u**: `uniq: --group is mutually exclusive with -c/-d/-D/-u`, rc 1.
- `-i`: case-insensitive compare; the first spelling is printed (`a A a` → `3 a` with `-c`); with
  `-u`, `a` and `A` count as duplicates so nothing prints.

## Field and character windows (-f, -s, -w)

- `-f N` skips N fields; a field is "a run of blanks, then non-blank characters" — so **leading
  blanks belong to the first skipped field**: `  b x` and ` b x` are equal under `-f1`. But the
  blanks *after* the skipped field are NOT skipped: `a b` vs `a  b` under `-f1` are two different
  groups.
- Skipped fields are ignored entirely, including for counting: `uniq -f1 -c` over `x\na\na` prints
  `      3 x` (every line has one field, so all compare equal as empty).
- `-s N` skips N characters and `-w N` compares at most N characters; fields are skipped before
  chars. **Both count bytes, not characters**, despite the help wording: `-s2` on `éa`/`éb` leaves
  `a` vs `b` and does not merge them; `-w2` on `éa`/`éb` compares only `é` (2 bytes) and merges
  them. `-w0` means no limit. `-s1 -w1` composes (skip 1, compare 1).
- `-z` switches the record delimiter to NUL: `a\0a\0b\0` → `a\0b\0`. **Trap:** a newline file fed
  to `uniq -z` is one single record — `a\na\n` comes out unchanged plus a trailing NUL.

## Obsolete syntax and the adjacency rule

- The obsolete `+N` form is still accepted and behaves like `-s N`: `uniq +1` on `a\na\nb` treats
  every line as empty after skipping one char and prints only `a`.
- `uniq` only merges **adjacent** groups; `b\na\nb` stays untouched. Sort first (`sort | uniq -c`
  for counts, `sort -u` to dedupe outright). `sort | uniq -c` also makes the counted output's
  order deterministic.
