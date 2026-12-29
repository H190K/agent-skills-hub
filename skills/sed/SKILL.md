---
name: sed
description: "Use when a task needs stream editing with GNU sed: -n p selection, s/// occurrence flags (bare, g, and N or Ng), -E vs the default BRE where parens are literal, backrefs like \\1, -e chaining order, -i in-place with -i.bak backups, address forms (N, ranges, /re/, $), -z NUL records, l-mode visualization, and the exit-code law: 1 script/option errors, 2 unreadable operand, 4 I/O failures like a missing w-file. Measured live on GNU sed 4.9."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# sed — substitution law, addressing, exit codes

GNU `sed` is the line-oriented editor every agent reaches for; the laws are about what the
*script argument* is (the first non-option token is a script, not a file), which flags change
occurrence targeting, and the exit-code families. Measured live on GNU sed `4.9` (Ubuntu
noble).

## Install and invocation basics

- Ships with sed. `sed --version` → stdout rc 0; `sed --help` usage lists on this build go to
  **stdout** (rc 0).
- **The first non-option token is the script; remaining tokens are input files.** With no file
  operand, stdin is read. `sed /nonexistent_s` does not open a file — it parses
  `/nonexistent_s` as an address regex missing its closing `/` →
  `sed: -e expression #1, char 14: unterminated address regex`, **exit 1**. The same
  unterminated-regex family (`printf 'a\n' | sed '\'`) → exit 1.
- Unknown option: `sed: unrecognized option '--bad-opt'`, **exit 1**.
- Unreadable operand with `-i`: `sed: can't read /tmp/sed_f: No such file or directory`,
  **exit 2**.

## s/// flags and grouping

- `s/a/X/` replaces the **first occurrence per line**; `/g` all; **an index N targets exactly
  the Nth occurrence** (`s/a/X/2` on `aaa` → `aXa`), **Ng = every one from the Nth on**
  (`s/a/X/3g` → `aaX`). An index beyond the count is a quiet no-op.
- **Default BRE: parens are literal.** `sed 's/([a-z])[0-9]/X/'` matches nothing on `a1`.
  **-E (ERE, alias -r on GNU)** unbrackets: `sed -E 's/([a-z])[0-9]/\1X/g'` on `a1\nb2` →
  `aX\nbX` — and `\1` backrefs work in the replacement (…`s/b(c)/X\1/` on `abc` → `aXc`).
- **-e scripts chain in command-line order**: `-e s/one/A/ -e s/A/B/` → the second script sees
  the first's output (`two` → `A` → `B`).
- Replacement text escapes: `&` is the whole match, `\1…\9` groups; literal `&` needs `\&`.
- `-n p` prints selected lines only; combining `-n` twice with `-e p` still prints explicitly.

## Addresses

- Line numbers (`2d`), ranges (`1,2d`), `/re/` (`/b/,$d`), and `$` (last line; `-n '$p'` needs
  shell-quoting care). `sed 2d` on a 1-line input is a quiet no-op for the missing address.
- **-z** switches record handling to NUL: substitutions stay inside their record —
  `printf 'a\0b\0' | sed -z s/b/BB/` → `a\0BB\0` (no cross-NUL bleed).
- `-n l` visualizes the pattern space: tabs render as `\t`, non-printing bytes as octal
  (`a\260b$`), line end marked `$` — the safe way to see invisible bytes.

## In-place: -i

- **-i edits in place with no backup by default** (GNU); **-i.bak (or any suffix) writes the
  pre-edit copy** next to it — measured `sed -i.bak s/n/N/ f` leaves `f.bak` behind. Use the
  suffix form whenever the edit is not provably reversible.
- `-i` on a missing operand aborts that operand ("can't read", rc 2) and leaves the target
  untouched.
- GNU `-i` without a suffix is unlike BSD/macOS sed, which requires `-i ''` — skills that need
  portability say which they target.

## Exit codes (the GNU family)

| rc | trigger | measured |
| --- | --- | --- |
| 0 | success (including no substitutions) | `sed s/one/two/` with no match → rc 0 |
| 1 | script parse error, unknown option, usage | `sed --bad-opt`, `sed '\'` |
| 2 | operand unreadable (`can't read`) | `sed -i s/x/Z/ /missing` |
| 4 | I/O failure at runtime | `s/a//w/nonexistent_w` → `couldn't open file …`, rc 4 |

- **No match is not an error** (rc 0) — scripts that "wait for failure" on an unreplaced
  pattern hang silently; verify by content/diff instead.
- `w FILE` failing mid-script is the measured rc-4 case: the command keeps processing but the
  final code reports the I/O failure.
- `--debug` annotates pattern-space execution (present on this build's usage; helpful when a
  composed script misbehaves).
