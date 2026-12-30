---
name: tr
description: "Use when text needs character-level mapping, deletion or squeezing with tr: ranges, escapes and character classes, SET2 padding and -t truncation, the -d single-set rule, -c complement (newline included), -s squeeze after translation, [c*n] repeat constructs, the byte-oriented UTF-8 trap, and the usage-error exit matrix. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# tr — character translation, deletion and squeezing with measured edges

`tr` maps, deletes or squeezes bytes of standard input according to two character arrays. It
reads **only** standard input (there are no file operands; redirect or pipe in), and its surprises
come from padding/truncation rules, complement defaults and its byte-level view of UTF-8. Measured
live on GNU coreutils `tr 9.4` (Ubuntu noble package coreutils 9.4-3ubuntu6.3).

## Invocation and exit codes

- Ships with coreutils: `tr --version` → `tr (GNU coreutils) 9.4` on stdout, rc 0. `tr --help`
  (rc 0) is the flag contract.
- Usage: `tr [OPTION]... STRING1 [STRING2]`. Options: `-c`/`-C`/`--complement`, `-d`/`--delete`,
  `-s`/`--squeeze-repeats`, `-t`/`--truncate-set1`.
- Errors print on stderr and exit **1**: no args → `tr: missing operand`; one string without `-d`
  → `tr: missing operand after 'a'` plus `Two strings must be given when translating.`; three
  strings → `tr: extra operand 'extra'`; `tr -d 'ab' 'x'` → `Only one string may be given when
  deleting without squeezing repeats.` (two strings are allowed only with `-d -s`).
- Success is rc 0 with the translated bytes on stdout.

## Mapping laws (two-array form)

| input | command | output | why |
| --- | --- | --- | --- |
| `hello` | `tr a-z A-Z` | `HELLO` | ranges expand in ascending order |
| `abc` | `tr 'abc' 'xy'` | `xyy` | SET2 shorter → its last char is repeated |
| `abc` | `tr 'xy' 'abc'` | `abc` | x→a, y→b; excess SET2 chars ignored |
| `abc` | `tr -t 'abc' 'xy'` | `xyc` | `-t` truncates SET1 to SET2's length |
| `aabb` | `tr 'ab' 'AB'` | `AABB` | plain pointwise map |
| `hello` | `tr 'el' 'ip'` | `hippo` | l→p, e→i |

- Reversed range is refused: `tr 'z-a' 'A-Z'` → rc 1
  `tr: range-endpoints of 'z-a' are in reverse collating sequence order`.
- A hyphen is literal at the end of a set (`tr 'a-' 'xy'` maps a→x, -→y). A leading hyphen must be
  protected with `--`: `tr -- '-b' 'xy'` works; without it getopt eats it (`tr: invalid option --
  'b'`, rc 1).
- Escapes understood: `\NNN` octal 1–3 digits, `\\`, `\a \b \f \n \r \t \v`. `\0` alone is NUL
  (`tr '\0' 'Z'` maps NUL bytes). **`\x41` is not an escape** — it is taken literally (no error, no
  mapping). A plain backslash in a set is `\\`.

## Sets, classes and repeat constructs

- Character classes: `[:alnum:] [:alpha:] [:blank:] [:cntrl:] [:digit:] [:graph:] [:lower:]
  [:print:] [:punct:] [:space:] [:upper:] [:xdigit:]`. Quote them in the shell.
- **Class order is unspecified** (the help says so). Measured under `C.UTF-8`: `[:alpha:]` expands
  A–Z then a–z, so `tr '[:alpha:]' 'xy'` turns `abc` into `yyy` (a is the 27th character) while
  the same command on `A` gives `x`. Only use the documented pair form for case conversion:
  `tr '[:lower:][:upper:]' '[:upper:][:lower:]'` swaps case correctly.
- **Repeat constructs**: in SET2, `[x*]` copies x until SET1's length (`tr 'abc' '[x*]'` → `xxx`);
  `[x*2]` is 2 copies, and REPEAT is octal when it starts with 0 (`[x*03]` = 3). `[c*]` without a
  count is refused **in SET1** (`tr: the [c*] repeat construct may not appear in string1`, rc 1) —
  but `[a*2]`/`[a*3]` are accepted there, expand to duplicates, and for duplicates **the last
  mapping wins**: `printf 'a' | tr '[a*3]' 'xyz'` → `z`, not `x`.
- Equivalence `[=a=]` is accepted: `tr '[[=a=]]' 'x'` maps a→x.

## The three modes and how they compose

- **Translate** (default): needs both strings. **-d** deletes characters in SET1 and takes one
  string only, unless `-s` is also given: `tr -ds 'a' 'b'` on `aabb` deletes a's, then squeezes
  b's → `b`.
- **-c complement**: `-c`/`-C` swap SET1 for its complement. Remember the newline: `printf 'ab\n'
  | tr -c 'a-z' 'X'` → `abX` (the newline is not in `a-z`, so it becomes X). `-c` with `-d` keeps
  only SET1: `tr -cd 'a-z'` drops digits and newlines alike (`a1b2` → `ab`).
- **-s squeeze**: squeezes runs of characters in the last specified array; "squeezing occurs after
  translation or deletion". One set: `tr -s '-'`. Two sets: `tr -s 'ab' 'AB'` turns `aabb` → `AB`.
  `tr -s '[:space:]' ' '` collapses whitespace runs to one space — and the trailing newline becomes
  a space too (`a  b<TAB>c` → `a b c `, no final newline).
- `-t` matters only while translating; `tr -t 'abc' ''` is a silent no-op (rc 0).
- `-c -s` with one set squeezes the complement: `tr -cs 'a' 'X'` on `aaabbb` → `aaaX` (translate
  the rest to X, then squeeze X).

## UTF-8: tr is byte-oriented

- `tr` works on bytes, not characters. `printf 'é' | tr 'é' 'e'` outputs `ee` — the two bytes of
  `é` each map to `e`. `tr -d 'é'` removes the character (both bytes), but
  `tr '[:upper:]' '[:lower:]'` leaves `É` untouched (its bytes `303 211` are not in the class).
- Do not use `tr` to case-fold or slugify non-ASCII text — reach for `sed`, `perl` or Python
  instead.
