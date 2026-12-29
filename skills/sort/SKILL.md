---
name: sort
description: "Use when a task needs sorted, merged or deduplicated lines and the traps matter: collation is locale-dependent (LC_ALL=C for byte order), -n vs -g vs -h vs -V key types, -kF,C field addressing and its char offsets, -u dedupes on the key when a key is given and treats whitespace-distinct whole lines as different, last-resort compare under -n, stability -s, multi-character -t rejection, -z NUL records, -c/-C sortedness checks and their exit codes. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# sort — ordering laws the man page understates

`sort` looks like a one-liner utility; in practice its default collation is locale-shaped, its
key grammar has a comma rule that changes what `-u` dedupes, and `-n` falls back to whole-line
comparison in ways nobody expects. Every claim below was measured live on GNU coreutils
`sort 9.4` (Ubuntu noble).

## Install and invocation basics

- Ships with coreutils (already on every normal image). `sort --version` → stdout rc 0;
  `sort --help` → stdout rc 0 (`Usage: sort [OPTION]... [FILE]...`).
- No file argument = stdin. Multiple file arguments concatenate before the run — duplicates of
  the same file are allowed (`sort f f f` sorts three copies).
- `-o out` writes in place safely (same file as input is legal): `sort -o f f` works.

## The default order is your locale's, not your bytes'

- `printf 'b10\nb9\nB2\na3\n' | sort` on this host yields `a3, b10, B2, b9` — `B2` sorts
  *before* `b9` because the environment collation folds case ahead of the digit comparison.
  Under `LC_ALL=C sort`, byte order rules: space first, then `B`, then `b`
  (`'B\nE\n a\n'` → ` a`, `B`, `E`).
- **Pin `LC_ALL=C` (or `--stable` plus explicit keys) whenever a script's downstream parser
  expects byte order.** `-r` reverses the chosen order (`LC_ALL=C sort -r` → `y`, `x`).
- **-i** (`--ignore-nonprinting`) exists here and only ignores non-printing characters.
- **--stable** (`-s` spelled out) preserves equal-key input order without changing ordering.

## Key types: -n, -g, -h, -V, -M

- `-n` compares leading numeric strings: `2, 10, 1` → `1, 2, 10`; **words without a leading
  number compare equal (0)** and fall back to whole-line last-resort compare — `b10, b9, B2, a3`
  under `-n` came out `a3, b10, B2, b9` (a3=3 beats the zero-group; the zeros keep their
  locale-ordered relative sequence). **-n does not sort floats**: use `-g` for general numeric
  (`1.10 < 1.5 < 2`, and `999 < 1e3`).
- `-h` = human sizes (`1k`, `1m`, `900` → `1m, 900, 1k`); **invalid units still order
  lexicographically instead of erroring** (`k2/k10` under `-h` → `k10, k2`, rc 0, no warning).
- `-V` versions (`v1.9, v1.10, v2` → correct); `-M` months (`jan, feb, dec` ascending January-first).
- **-n on alphabetical lines is silent** (`k1 v/k2 v | sort -n -k1` → rc 0, input order kept via
  the zero-tie) — never assume numeric flags validate their input.
- Numeric parsing ignores blanks: `' 1 '` sorts like `1` (trailing spaces stay in fields).

## Field addressing: -t and -kF[,C]

- **-t takes exactly one byte** (multi-character escapes are rejected: passing a quoted `\\t`
  gives `sort: multi-character tab '\t'` and **exit 2** — use bash's `$'\t'`).
- **-k2 with a blank key is silent**: `sort -t: -k2,2n` on colonless lines → rc 0, near-input
  order (empty numeric = 0 tie, last-resort compare).
- **-k1,1 -k2,2n** chains full keys: `a:2, a:10, a:1` → `a:1, a:2, a:10`.
- Character offsets inside a key count from the field's **first non-blank after separators**
  (`sort -k1.2`): `b 2, aa 1, aaa 3` → `b 2, aa 1, aaa 3` on this build (blank fields tie at 0).
- `-k1.2`-style numeric positions on short fields also tie at 0 — test the real corpus.

## -u dedupe semantics — the surprise

- **-u with an explicit key dedupes on that key only**: `b x, b y, a z` under `-k2,2 -u` →
  **all three lines survive** (the second key differs); with plain `-u` (whole line) `b x/b y`
  collapse. `sort -k2,2 -u` does *not* mean "unique by column 2 and print first of each".
- Whole-line `-u` treats *whitespace-distinct* lines as different: `1 2`, `1  2`, `1 2 ` are
  three different rows (no field normalization happens for `-u`).

## Stability, checks, random

- **-s** keeps equal-key blocks in input order: `c 1, b 1, a 1` under `-k2,2 -s` → unchanged.
- **-R** random order; `-m` merges *pre-sorted* inputs cheaply (empty merge → rc 0; mixed
  unsorted input into `-m` is undefined — sort in stages instead).
- **-c** checks sortedness and exits **1** on the first disorder with rc 0 nothing printed on
  stdout; the diagnostic goes to stderr: `sort: -:3: disorder: b` (the `-:N` is stream and
  1-based line). **-C** is the quiet variant (exit code only; `0` if sorted). `sort -c` on a
  genuinely sorted file → rc 0.
- **-z** switches the record separator to NUL (pairs with `sort -z | xargs -0`).
- `sort /nonexistent` → **exit 2** (`sort: cannot read: ...` on stderr); a pipe consumer's rc is
  its own unless you propagate it (`sort ... | head` loses sort's rc — check `$?` before
  the pipe only when sort is the last command, or use PIPESTATUS).
- `--parallel=N` is accepted (rc 0) and only matters on large corpora; `-S` caps memory.
