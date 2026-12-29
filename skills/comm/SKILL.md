---
name: comm
description: "Use when a task needs set operations on two sorted line sets with comm: the three-column tab layout (column 2 prefixed with one tab, column 3 with two), -1/-2/-3 column suppression (intersection, symmetric difference, membership), sortedness as a hard prerequisite whose violation warns on stderr AND exits 1, --nocheck-order, NUL records with -z, --output-delimiter replacing the tab, stdin as -. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# comm — sorted set intersection without surprises

`comm` compares two **already-sorted** files as sets and prints up to three columns: lines only
in file 1, only in file 2, and common to both. Its only hard prerequisite — sortedness — is
also its most silent trap, because an unsorted input still exits 0 while its output collapses.
Measured live on GNU coreutils `comm 9.4` (Ubuntu noble).

## Install and invocation basics

- Ships with coreutils. `comm --version` → stdout rc 0. Usage `comm [OPTION]... FILE1 FILE2`;
  `-` reads stdin for either side (`printf 'x\n' | comm - other`).
- Missing operand → **exit 1** (`comm: /nonexistent: No such file or directory` on stderr).
- Column layout, shown with `cat -A` (`^I` = tab):

| operand | output | cat -A |
| --- | --- | --- |
| col 1 (file1 only) | `a` | `a$` |
| col 2 (file2 only) | tab + `b` | `^Ib$` |
| col 3 (common) | 2 tabs + `c` | `^I^Ic$` |

## The -N suppression matrix

- **-1** hides col 1, **-2** hides col 2, **-3** hides col 3 (measured `-1` → `^Ib`, `^Ic`, `d`).
- **-12 = intersection** (`comm -12 a b` → `b`, `c`); **-23** = lines only in file 1; **-13**
  = lines only in file 2. Membership tests in scripts: `comm -12 f1 f2 | grep -qx "$line"`.
- **-3 with the first column** is the file1-only view: `comm -3 a b | cat -A` → `a$`, `^Id$`
  (the col-2 rows keep their tab — strip with `tr -d '\t'` when feeding another command).
- **--output-delimiter=DELIM replaces the tab**, so column 3 carries it *twice*
  (`--output-delimiter=:` → `::b`) — split on doubled delimiter or use `-13`/`-23` singles
  downstream.
- **-z** switches input and output records to NUL: mixed newline/NUL inputs merge through the
  shared separator (measured byte-level); pair with `sort -z`/`tr '\n' '\0'`.

## Sortedness — the prerequisite and the silent failure

- Inputs must be sorted with the **same collation rule** (practically: `LC_ALL=C sort f1 f2`);
  locale-mismatched sorts merge garbage.
- **An unsorted file warns on stderr AND exits 1** — measured twice in one run on 9.4:
  `comm: file 1 is not in sorted order` (name-specific) followed by
  `comm: input is not in sorted order` (generic), rc **1**. The partially-garbage output is
  still emitted, so a downstream consumer that ignores `$?` swallows corrupted set results.
  Treat unsorted-ness as data corruption, not an error you'll catch by luck.
- **--nocheck-order** skips the check silently; **--check-order** forces it (manual). Neither
  fixes unsorted data — sort first.

## Set semantics worth knowing

- Comparison is **lexicographic on lines**, not numeric: `10 < 9` as text. Pre-sort with
  `sort -n` only if you also compare numerically (comm itself stays lexical).
- Duplicates are carried per-file — `a a b` vs `b b b` intersects oddly (line-level multiset
  semantics: paired positions); dedupe upstream with `sort -u` for clean-set behavior.
- Faster than `grep -Fxf` and exact on the three-way membership question; for *unsorted* huge
  inputs the cost of two sorts usually still wins over repeated greps.
