---
name: diff
description: "Use when a task needs to compare files, directories or streams with GNU diff and the sharp edges matter: the 0/1/2 exit taxonomy (1 = differences found, 2 = could not compare - a missing operand is rc 2, not 1), normal vs unified vs context output, --label to strip timestamps, -r recursion with Only-in lines and -N treating an absent file as empty, -i/-w/-b normalization for near-matches, side-by-side -y -W, stdin as one operand. Measured live on GNU diffutils 3.10."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# diff — the 0/1/2 contract and output dialects

`diff` is the comparison half of every patch workflow: read its exit code before reading its
output, and know which dialect your consumer wants (patch(1)-compatible unified is the default
choice for machine reuse). Measured live on GNU diffutils `diff 3.10` (Ubuntu noble).

## Install and invocation basics

- Ships with diffutils. `diff --version` → stdout rc 0. Usage `diff [OPTION]... FILES`.
- **Exactly two operands**; `-` is a legal operand and reads stdin for that side. One side stdin,
  one side a named file is the common shape (`printf 'a\n' | diff - other`).
- Missing operand file → **exit 2** and `diff: /nonexistent: No such file or directory` on
  stderr — this is the "could not compare" band, distinct from "files differ".

## Exit codes

| rc | meaning | measured trigger |
| --- | --- | --- |
| 0 | identical (or matches after normalization flags) | `diff -q A/g A/g` (silent) |
| 1 | differences **or** recursion found any (also `Only in …` entries) | `diff A/f B/f` |
| 2 | could not compare: missing/unreadable operand | `diff mfile /nonexistent` |

- rc 1 is emitted even when the only finding is an `Only in B: solo` side note — a directory
  comparison that finds *exclusive files but no text differences* still exits 1.
- Pipelines eat the code (`diff ... | head` reports head's rc): check `$?` directly, or use
  `diff -q` in an `if` — its rc is the whole verdict.

## Output dialects

- **Default (normal/ed-style)**: `3c3`, `<`/`---`/`>` lines. Rarely what scripts want.
- **-u (unified)**: `--- A/f\tISO-time` / `+++ B/f` headers, `@@ -1,3 +1,3 @@` hunks with
  leading-space context lines. Patch(1) applies this. **--label** (one per file, in operand
  order) replaces the name+timestamp header — needed for reproducible patches:
  `diff -u --label a/f --label b/f A/f B/f`.
- **-c (context)**: `***`/`---` framing, `!` marks changed lines in both hunks.
- **-q (brief)**: only `Files A/f and B/f differ` (rc 1) or silence (rc 0).
- **-y (side-by-side)**: two columns joined by tabs with a gutter marker `|` for changes
  (`1\t\t…\t1`, `3\t      | 4`); **-W 30** caps total width.
- **/dev/null operand** shows pure additions/deletions: `diff B/f /dev/null` → `1,3d0` with
  `<` lines, rc 1.
- **-N** treats an absent file as empty — with `-r A B` it reports a missing-only-side file as a
  full add/delete hunk instead of `Only in …`.

## Directory recursion

- `diff -r A B` walks both trees, prefixing each comparison with `diff -r A/f B/f` and listing
  exclusive entries as `Only in B: g` / `Only in B: solo`; rc 1 when anything differs or is
  exclusive. **-rq** is the brief form (one line per finding).
- Plain `diff A B` (no `-r`) compares only top-level *files* sharing names and still lists
  `Only in …` for subdirectories.
- `-x PAT` excludes globs from recursion (manual); `--exclude-from FILE` for batch lists.

## Normalization flags for near-matches

- **-i** ignores case (`A\nb` vs `a\nb` → rc 0).
- **-w** ignores *all* whitespace; **-b** only collapses runs (both measured rc 0 on space-run
  differences). These flags change the *comparison*, but the printed hunks still show the
  original text.
- `-U0`/`-u -U0` = zero context lines (minimal hunks); `-F RE` attaches section labels to hunk
  headers (manual), `-a` forces text mode on binaries.

Patch pairing: produce with `diff -u --label a --label b a b > fix.patch`, apply with
`patch -p1 < fix.patch` (or `git apply` in repos). Re-verify after applying — diff's rc 1 is
findings, not an error.
