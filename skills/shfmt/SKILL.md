---
name: shfmt
version: 1.0.0
description: "Use when an agent must format, parse, or syntax-check bash/posix/mksh/bats/zsh scripts or enforce a CI format gate - the default is TAB indent (not 2 spaces), any printer flag silently disables EditorConfig, -s simplifies in exactly six measured ways, the dialect auto-ladder pins .sh to bash on this release, parse-error files are never touched by -l -w walks, and shfmt can replace bash -n as a stricter parse check. Measured live on the official v3.14.1 release binary."
---

# shfmt (v3.14.1)

**shfmt** (the CLI from the mvdan/sh project, BSD-3-Clause) parses, formats, and
syntax-checks shell programs in five dialects: `bash`, `posix`, `mksh`, `bats`, and
`zsh`. Its parser is static and exhaustive (stricter than `bash -n`), its printer is
precise but never rewraps lines, and `--to-json` emits a typed syntax tree scripts
can walk.

Everything below was measured live on the official `v3.14.1` Linux release binary.
Where upstream's current docs say something this release does not do, the boundary
is stated explicitly.

## Install and verify

- **Official release binaries** at `github.com/mvdan/sh/releases` are per-arch bare
  executables (`shfmt_v3.14.1_linux_amd64`, plus darwin, 386, arm, arm64, and
  windows `.exe` siblings). Upstream ships **no checksums sidecar** for these - the
  only verification anchor is the `digest` field on each asset in the release API.
  Pinned here for v3.14.1 `linux_amd64`:
  `sha256:76e77641faa025814b77f153b29796b8e6fa2fca03e0c76a691608b86c7ea7bf`
- Build from source: `go install mvdan.cc/sh/v3/cmd/shfmt@latest` (module
  `mvdan.cc/sh/v3`, the project's repo is `mvdan/sh`).
- conda-forge package is **`go-shfmt`** at 3.14.1 - plain `shfmt` returns 404 from
  the conda API, so don't script `conda install shfmt`.
- Distro packages lag: Ubuntu 24.04 apt ships **3.8.0-1** (no `-mn`, no `bats`/`zsh`
  dialects). Docker, Homebrew, Alpine, Arch, Nix and friends are listed upstream.
- PyPI currently 404s for `shfmt` even though upstream's README still lists a PyPI
  channel - don't depend on it.

```bash
curl -fsSL -o shfmt https://github.com/mvdan/sh/releases/download/v3.14.1/shfmt_v3.14.1_linux_amd64
echo "76e77641faa025814b77f153b29796b8e6fa2fca03e0c76a691608b86c7ea7bf  shfmt" | sha256sum -c -
chmod +x shfmt && ./shfmt --version    # prints v3.14.1
```

## Defaults measured on v3.14.1

- **The default indent is TABS** (`-i` takes an unsigned int; `0` means tabs and is
  the default). The persistent folklore "shfmt defaults to 2 spaces" is wrong - the
  2-space look always comes from an EditorConfig or the Google-style flag combo.
- **No wrapping, no shortening.** Long lines stay long; shfmt only edits
  whitespace, indentation and operator placement. Multi-line continuations keep
  their `\`, with `&&`/`|`/`||` at line END by default; `-bn` moves binary ops to
  the START of the next line (nothing wraps by itself - the flag only repositions
  ops on lines that already continue).
- **One-liners are preserved**: `if true; then ok=1; fi` and `f() { :; }` stay
  single-line even under block-style flags.
- The default printer silently modernizes two syntaxes: obsolete `$[1+2]` becomes
  `$((1 + 2))`, and backticks become `$( )`.
- **Trailing comments in a contiguous run get re-aligned to one column**, and a
  long gap collapses (20 spaces of padding in front of `# far comment` shrank to
  3). `-kp` keeps the paddings you wrote byte-for-byte - but `-kp` is **deprecated
  at this pin** with removal planned in the next major (upstream issue 658);
  don't bake it into CI.
- `-fn` places a function's opening brace on its own line.
- `-mn` **minify** (implies `-s`): strips comments (comment lines included),
  collapses all printer padding (`x=$((1+2))`, `if [ -n "$v" ];then`, body
  indentation removed) and leaves heredoc **bodies verbatim**.
- `-s` **simplify** applies exactly six transforms (each measured):
  1. `$(( (1 + 2) ))` → `$((1 + 2))` - useless parens inside arithmetic
  2. `(( x = $y + $z ))` → `(( x = y + z ))` - dollars dropped in arithmetic; array
     indexes are exempt (`x[$i]` and `x[i]` differ for associative arrays)
  3. `$( (echo a) )` → `$(echo a)` - duplicate subshell inside a substitution
  4. `[[ "$v" == "str" ]]` → `[[ $v == "str" ]]` - redundant quotes only where the
     content is a simple word (glob-sensitive targets keep quotes); `=` inside
     `[[ ]]` is also normalized to `==`
  5. `[[ ! -n $v ]]` → `[[ -z $v ]]` and `[[ ! -z $w ]]` → `[[ -n $w ]]` - negation
     merged with unary operators
  6. `"\$foo"` → `'$foo'` - single quotes to shorten literals

  `-s` does **not** touch `${x}` brace removal (it keeps `${x}`), `$(echo ...)`,
  or `[ ... ]` → `[[ ... ]]`.
- Google's shell style ≈ `shfmt -i 2 -ci -bn` (upstream's own recommendation).

## Modes and the exit-code matrix

- Plain run (`shfmt file…`, or `-` for stdin): prints formatted source to stdout
  and exits **0 even when it changed the file** - reformatting is not a failure in
  stdout mode.
- `-l` lists files whose formatting differs and exits **rc 1**; clean trees exit 0.
  `-l=0` separates paths by NUL instead of newline (pair with `xargs -0`).
- `-d` prints one unified diff per file with `diff <path>.orig <path>` headers and
  exits **rc 1**; `--filename` renames the stdin file for error and diff labels
  (otherwise they read `<standard input>`).
- `-w` rewrites files in place and exits 0. `-w` combined with stdin exits **rc 1**
  with `-w cannot be used on standard input`.
- **rc 1 is overloaded**: formatting differences (`-l`/`-d`), parse errors, *and*
  missing files all exit 1. Distinguish by error text - parse errors carry a
  `<path>:<line>:<col>:` prefix (`if ( }` → `` `}` can only be used to close a
  block``), missing files read `lstat …: no such file or directory`. Unknown flags
  exit **rc 2** and print the usage text.
- A directory argument walks it recursively and, in stdout mode, prints every
  found file's formatted source in sequence. A parse-error file does not abort the
  walk - other files are still processed.
- `shfmt -l -w .` on a dirty tree with one parse-error file: good files rewritten
  in place, the bad file left **byte-identical**, the good file listed by `-l`, the
  parse error on stderr, overall rc 1. Safe to run, but gate scripts on rc.
- An empty directory is rc 0 with no output. `--version` prints `v3.14.1`, rc 0.

Upstream's own examples: `shfmt -l -w .` to normalize a tree; `shfmt -d .` as the
CI variant that reports diffs without writing.

## EditorConfig mode

With **no parser/printer flags**, shfmt discovers an `.editorconfig` from each
file's own directory walking upward (measured: a file in `cfg/sub/` picked up the
settings defined one level above, up past `root = true`). Supported keys at
v3.14.1: `indent_style`, `indent_size`, `shell_variant` (`posix`, `bash`, `mksh`,
`bats`, `zsh`), `simplify`, `binary_next_line`, `switch_case_indent`,
`space_redirects`, `keep_padding`, `function_next_line`, `minify`, `ignore`.
Sections `[[shell]]`, `[[bash]]`, `[[zsh]]` also match by dialect (upstream notes
this extension is outside the spec).

- **The sharpest trap: any parser or printer flag disables EditorConfig processing
  entirely.** `shfmt -i 2 .` does not *combine* `-i 2` with the project's
  `.editorconfig` - it silently drops the configured case indent, dialect,
  `ignore` rules, everything (measured: `-bn` alone restored default indentation
  and brace style in a directory that had set both). Generic flags (`-l`, `-d`,
  `-w`, `-f`, `--apply-ignore`, `--to-json`) keep EditorConfig on.
- `indent_size` alone does nothing - the EditorConfig `indent_style` prefix rules
  apply (measured: `indent_size = 4` without `indent_style` left the default tabs;
  add `indent_style = space`).
- `ignore = true` sections are honored when the file is encountered by a directory
  walk, and **skipped** when a file is named directly or piped via stdin - unless
  `--apply-ignore` is given (measured in all four combinations; an ignored file
  produces no output at all).
- The upstream fallback file at `$XDG_CONFIG_HOME/shfmt/editorconfig` - a per-user
  default style layer - is documented on master but **not present in this
  release** (measured: it had no effect on the pinned binary). Same for the
  `language_dialect`/`case_indent`/`block_next_line` key names in current docs:
  this release uses `shell_variant`/`switch_case_indent`, and `-bl` is rejected
  with rc 2 ("flag provided but not defined").

## Dialects and the `-ln` auto ladder

`-ln` accepts `bash`, `posix`, `mksh`, `bats`, `zsh`; default **auto**. The
measured ladder:

1. A shell extension selects the dialect - `.bats`, `.mksh`, `.zsh` all measured
   live (`@test` bodies under bats, `${(l:5:)X}` expansion flags only as zsh).
2. The man page at this tag claims `.sh` implies posix - **the release binary does
   not do that**: an extension-only `.sh` file with a bash-only construct parsed
   as bash (rc 0), and the error text for foreign syntax names the fallback:
   `parsed as bash via -ln=auto`. Don't rely on `.sh`-implies-POSIX in scripts
   until a release actually ships it.
3. A shebang is honored: `#!/bin/sh` → posix (a zsh-only expression rejected with
   `parsed as posix via -ln=auto`), `#!/bin/zsh` → zsh (rc 0).
4. Extensionless, shebang-less input auto-tries dialects until one parses:
   `@test "x" { run :; }` rc 0 (bats guess), zsh parameter-expansion flags rc 0
   (zsh guess), with bash as the named fallback when nothing else applies.

`-p`/`--posix` (= `-ln posix`) is **parse-strictness, not a POSIX linter**:
`[[ -z $v ]]`, `local x=1`, and `${x}` all parse rc 0 under `-p`. It rejects
dialect-only syntax with a named error: `foo=(1 2)` →
`arrays are a bash/mksh/zsh feature; tried parsing as posix`, and the `function`
keyword → a bash-feature error. Gate with it when a script must run on a bare
POSIX shell - expect rc 1 + a `<path>:<line>:<col>:` message as the finding.

The parser is also a **stricter `bash -n`**: it rejects `${foo:1 2}` (arithmetic)
that `bash -n` passes (`not a valid arithmetic operator: \`2\``, rc 1), parses
everything statically, and requires valid UTF-8 input (upstream's own comparison).

## Finding scripts, walking, JSON trees

- `-f`/`--find` lists detected shell files recursively; `-f=0` separates by NUL.
- `--detect` governs walk and find: `default` = shell extensions plus
  extensionless files with a shell shebang; `exec` = additionally read shebangs of
  executable files (one extra stat per skipped file); `all` = read the shebang of
  **every** regular file. Measured: a `weird.txt` carrying a shell shebang is
  listed only under `all`; a plain-text `foo bar baz` file is listed under none.
- `--to-json` / `--from-json`: typed JSON syntax tree. The roundtrip (to-json →
  from-json → to-json) is byte-stable (measured); the schema is published upstream
  as a CUE/JSON schema for the same version.
- `--filename` gives stdin a path for error labels, diff headers, and EditorConfig
  discovery.

## Recipes

### Recipe 1 - CI format gate with rc-1 triage

Formatting diffs, parse errors, and missing files all exit 1 - triage by text.

```bash
set -eu
d=$(mktemp -d); trap 'rm -rf "$d"' EXIT
printf 'if true; then\n  x=1\nfi\n' > "$d/a.sh"     # 2-space input, tab default
printf 'if ( }\n' > "$d/broken.sh"                  # parse error
diffs=$(shfmt -d "$d" 2>"$d/err.txt" || true)
if grep -qE '[^ ]+[.][^.]*:[0-9]+:[0-9]+:' "$d/err.txt"; then
  echo "PARSE ERRORS:"; cat "$d/err.txt"
elif [ -n "$diffs" ]; then
  echo "FORMAT DIFFS (fix with shfmt -w):"
else
  echo "clean"
fi
case "$diffs" in *"a.sh.orig"*) : ;; *) echo "expected diff header missing"; exit 1;; esac
grep -q "can only be used to close a block" "$d/err.txt" || { echo "parse error not flagged"; exit 1; }
echo "OK-recipe-1"
```

### Recipe 2 - Normalize a tree in place and prove idempotence

```bash
set -eu
d=$(mktemp -d); trap 'rm -rf "$d"' EXIT
mkdir -p "$d/src"
printf 'if true; then\n  x=1\nfi\n' > "$d/src/a.sh"
printf 'case $x in\nk) echo one ;;\nesac\n' > "$d/src/b.sh"
before=$(shfmt -l "$d" || true)
case "$before" in *"src/a.sh"*) : ;; *) echo "list should contain a.sh"; exit 1;; esac
shfmt -w "$d"
after=$(shfmt -l "$d" || true)
[ -z "$after" ] || { echo "tree not normalized: $after"; exit 1; }
grep -q "$(printf '\tx=1')" "$d/src/a.sh" || { echo "tab indent not applied"; exit 1; }
echo "OK-recipe-2"
```

### Recipe 3 - bash -n replacement, POSIX-strict gate

```bash
set -eu
d=$(mktemp -d); trap 'rm -rf "$d"' EXIT
printf 'local x=1\n' > "$d/ok.sh"     # local passes even under -p
printf 'foo=(1 2)\n' > "$d/arrays.sh" # arrays are not POSIX
bash -n "$d/arrays.sh"                # proves bash -n is blind to this
pout=$(shfmt -p "$d/arrays.sh" 2>&1 >/dev/null || true)
case "$pout" in *"arrays are a bash/mksh/zsh feature"*) : ;; *) echo "posix gate silent"; exit 1;; esac
kok=$(shfmt -p "$d/ok.sh" 2>&1 >/dev/null || true); [ -z "$kok" ] || { echo "ok.sh flagged: $kok"; exit 1; }
echo "OK-recipe-3"
```

### Recipe 4 - Project style via .editorconfig (run with NO flags)

Any parser/printer flag would disable the whole file - test both facts.

```bash
set -eu
d=$(mktemp -d); trap 'rm -rf "$d"' EXIT
printf '%s\n' 'root = true' '[*.sh]' 'indent_style = space' 'indent_size = 4' \
  'switch_case_indent = true' 'binary_next_line = true' > "$d/.editorconfig"
printf 'case $x in\nk) echo one ;;\nesac\nfoo &&\necho bar\n' > "$d/proj.sh"
o=$(shfmt "$d/proj.sh")
printf '%s\n' "$o" | grep -Fq '    k) echo one ;;' || { echo "EC case indent missing"; exit 1; }
printf '%s\n' "$o" | grep -Fq '&& echo bar' || { echo "EC binary_next_line missing"; exit 1; }
o2=$(shfmt -i 2 "$d/proj.sh")   # one flag -> EditorConfig fully off
[ "$(printf '%s\n' "$o2" | sed -n 2p)" = "k) echo one ;;" ] || { echo "disabler proof failed"; exit 1; }
echo "OK-recipe-4"
```

### Recipe 5 - Dialect-aware inventory and the NUL pipeline

```bash
set -eu
d=$(mktemp -d); trap 'rm -rf "$d"' EXIT
mkdir -p "$d/kit"
printf '@test "unit" {\nrun :\n}\n' > "$d/kit/t.bats"
printf 'echo ${(l:5:)X}\n' > "$d/kit/z.zsh"
printf 'echo plain\n' > "$d/kit/s.sh"
n=$(shfmt -f "$d" | wc -l); [ "$n" -eq 3 ] || { echo "find should list 3"; exit 1; }
shfmt -f=0 "$d" | xargs -0 -n1 test -f
shfmt "$d/kit/t.bats" >/dev/null   # bats dialect via extension, rc 0
shfmt "$d/kit/z.zsh" >/dev/null    # zsh dialect via extension, rc 0
printf 'echo ${(l:5:)X}\n' > "$d/kit/foreign.sh"
so=$(shfmt "$d/kit/foreign.sh" 2>&1 >/dev/null || true)
case "$so" in *"zsh feature"*) : ;; *) echo ".sh should pin bash on this release"; exit 1;; esac
echo "OK-recipe-5"
```

## Version-boundary notes (master versus this release)

Features documented in upstream's current man page that the v3.14.1 binary lacks:
the `--block-next-line`/`-bl` flag (rc 2 here; `-fn` is the only brace-placement
flag), the `$XDG_CONFIG_HOME/shfmt/editorconfig` fallback layer, the
`language_dialect`/`case_indent`/`block_next_line` key renames, and the
`.sh`-implies-posix rule. The `-kp` deprecation warning, however, is already in
the v3.14.1 tag's man page - treat `-kp` as scheduled for removal.
