---
name: cut
description: "Use when a task needs column or field selection with cut: -d default TAB and single-char limit, the -f list grammar (N, N-, N-M, -M, comma ranges, merged and reordered), -s, --complement, --output-delimiter (empty-string NUL trap, joins -b/-c ranges too), -c being byte-based in 9.4, -z NUL records, empty -d meaning NUL, multi-file error behavior, and exit codes. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# cut — select fields, bytes or characters, with the measured edges

`cut` prints slices of each line: fields (`-f`) split on a delimiter, bytes (`-b`) or "characters"
(`-c`). It has mandatory list syntax and several quirks that bite scripts — byte-based `-c`, the
output delimiter joining `-b`/`-c` ranges, and empty strings that mean NUL. Measured live on GNU
coreutils `cut 9.4` (Ubuntu noble package coreutils 9.4-3ubuntu6.3).

## Invocation and the list contract

- Ships with coreutils: `cut --version` → `cut (GNU coreutils) 9.4`; `cut --help` (rc 0) shows the
  contract.
- Usage: `cut OPTION... [FILE]...`; no FILE or `-` reads stdin. **Exactly one** of `-b`, `-c`,
  `-f` is required: `cut` alone or `cut --complement` → `you must specify a list of bytes,
  characters, or fields`, rc 1; combining them (`cut -b1 -c2`) → `only one list may be
  specified`, rc 1.
- LIST grammar: `N`, `N-` (to end), `N-M` (inclusive), `-M` (from 1); commas join ranges.
  "Selected input is written in the same order that it is read, and is written exactly once":
  `-f2,1` prints field 1 then 2 (`a:b`), `-f1,2,2` dedupes, overlapping ranges merge (`-f1-2,2-3`
  → the whole line, `-c1-2,2-3` → `abc`).
- rc 1 usage errors: `-f0` → `fields are numbered from 1`; `-c0`/`-b0` → `byte/character
  positions are numbered from 1`; `-f3-2` or `-c2-1` → `invalid decreasing range`; `-f-` → `invalid
  range with no endpoint: -`; `-d '::'` → `the delimiter must be a single character`; a bad token
  (`cut -bc`) → `invalid byte/character position 'c'`; `cut -z` with no list → the must-specify
  message.
- `--complement` inverts the selection: `-d: -f2 --complement` → `a:c`; `-f2- --complement` →
  `a`; `-c1- --complement` → an empty line.

## Fields: delimiter rules

- Default delimiter is TAB (`printf 'a\tb\n' | cut -f2` → `b`). `-d` takes one character; attached
  and separated forms both work (`-d:`, `-d :`, `--delimiter=:`).
- **`-d ''` means NUL**: `printf 'a\0b\n' | cut -d '' -f1` → `a`. An empty `-d` is not an error;
  a multi-character `-d` is.
- Lines without the delimiter are printed whole unless `-s` is given: `a:b\nc` with `-f1` gives
  `a` and `c`; with `-s` gives only `a`. `-s` with `-b`/`-c` is refused (`suppressing
  non-delimited lines makes sense only when operating on fields`, rc 1).
- Empty fields are preserved: `a::c` with `-f2` prints an empty line; `a  b` with `-d ' ' -f2` is
  an empty field too — `cut` never collapses runs of delimiters. Normalize with `tr -s` first if
  the input uses variable whitespace.
- The delimiter itself is not output; selected fields are joined with the **output delimiter**,
  which defaults to the input delimiter (`-f1,3` on a TAB line prints `a<TAB>c`).
- `-f 2` / `-f2` and `--fields 1` all parse.
- Out-of-range fields print as an empty line (`-f99` → `\n`); every input line produces exactly
  one output line.
- `-z` / `--zero-terminated` switches the record delimiter to NUL. Newlines then belong to the
  record: `printf 'a:b\n' | cut -z -d: -f1` outputs `a\0` (the trailing newline is part of field
  2), and `a<TAB>b\0c<TAB>d\0` with `-z -f2` → `b\0d\0`.

## Bytes vs characters, and the output delimiter

- **`-c` is byte-based in coreutils 9.4** — the same as `-b`; the `-n` flag is documented
  "(ignored)". `printf 'café\n' | cut -c5` emits the lone byte `0xA9` (second byte of `é`), and
  `-c1-4` cuts mid-sequence (`caf` + `0xC3`). Count multibyte text in Python/awk, not with
  `cut -c`.
- `--output-delimiter=STRING` may be multiple characters (`-f1-3 --output-delimiter=::` → `a::b`).
  **An empty `--output-delimiter=` emits a NUL byte** between fields (`--output-delimiter=''` on
  `a,b;c` → `a\0b;c`), not an empty joiner.
- **`--output-delimiter` also joins non-contiguous `-b`/`-c` ranges**: `-c1,3,5
  --output-delimiter=-` on `abcdef` → `a-c-e`; `-b1,3` → `aXc`. A single contiguous range gets no
  delimiter (`-c1-2` → `ab`, `-b1-3` → `abc`).
- Output always ends with a newline even when the input line did not: `printf 'a:b' | cut -d: -f2`
  → `b\n`.

## Files and failures

- Several FILE operands are processed in order and concatenated (`cut -d: -f1 f1 f2` prints each
  file's lines).
- A missing file prints `cut: /nonexistent_cu: No such file or directory` to stderr, **continues
  with the remaining operands**, and exits 1 at the end. A directory operand: `cut: /tmp: Is a
  directory`, rc 1.
