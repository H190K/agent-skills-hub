---
name: jc
version: 1.0.0
author: H190K
license: MIT
platforms: [linux, macos, windows]
description: "Use when a script or agent needs structured output from standard Unix commands or file formats - `jc` converts `dig`/`ls`/`df`/`ps`/CSV/`/proc` files and dozens more into typed JSON in one step; magic syntax runs the command, line slices pre-cut messy headers, parsing is best-effort (junk coerces silently, so validate shape), stream variants emit NDJSON, and exit codes split 0/1/100 three ways. Measured live on 1.26.3."
---

# jc

`jc` converts the output of many commands, `/proc` files and file formats into
JSON (or YAML) so a script or agent can consume them without writing a parser
per tool. It has 256 built-in parsers (measured via the machine-readable
metadata dump, below) covering command output, file formats and plain strings.

Everything below is measured live on **jc 1.26.3** (`pip install jc` into a
fresh venv); conda-forge published **1.26.2** at write time. The recipes use
`jq` for assertions - install it separately if you do not have it.

## Install

- `pip install jc` (the package is plain `jc`; no extras needed)
- `conda install -c conda-forge jc` (1.26.2 there at write time - one patch
  behind PyPI)

Verify with `jc -v`: it prints the jc version, the interpreter version and its
path, plus the project URL and a copyright line.

## The two input syntaxes

**Standard syntax** - you command, jc parses the pipe:

```bash
dig www.google.com | jc --dig
cat /proc/meminfo | jc --proc
echo 'user:x:1000:1000::/users/user:/bin/bash' | jc --passwd
```

**Magic syntax** - jc runs the command (or reads the `/proc` file) itself:

```bash
jc --dig www.google.com
jc --pretty /proc/meminfo
jc -p ls -la
```

Magic is measured strict about what it accepts:

- it takes the raw argv, **not a shell line** - shells fail: `jc -p 'ps aux |
  head'` is rejected with rc 100 and `"..." cannot be used with Magic
  syntax. Use "jc -h" for help.` Run plain commands and their args only.
- a command jc cannot wrap (never installed or unknown) fails the same way,
  rc 100 - this is a *selection* error, not a parse error.
- an inner command that exists but fails propagates the tool's failure:
  `jc -p df --bogus` prints df's stderr, emits `[]` (empty input for the
  parser) and returns rc **1** - the wrapped tool's status, not jc's own.
- direct `/proc` file names work (`/proc/meminfo` parsed to a typed dict,
  every value like `MemTotal` an int); `jc -p /proc/self/meminfo` fails rc
  100 with a "file could not be opened" error even though `/proc/self/...`
  exists - use the concrete path (or pipe it through standard syntax with
  `cat /proc/self/meminfo | jc --proc`).

## Piped input, line slices, and typed vs raw

Before the parser runs, you can cut the input to a zero-based line window
with the slice argument (first non-flag token, in `[start]:[end]` form):

- `jc 2:4 --passwd` parses only lines 2 and 3 (end-exclusive);
- negative indices count from the end: `jc -2: --passwd` keeps the last two
  lines; omitting a bound keeps from start / to end.
- The applied slice is recorded in the `-M` metadata (`slice_start`,
  `slice_end`), so downstream code can prove it was honored.

Default parsers are **typed**: `ls` output's `size` becomes an int, `passwd`
file's `uid` becomes an int (`0`), `/proc/meminfo` values are ints. With
`-r`/`--raw` every value stays a string (`uid`: `"0"`). Two measured
exceptions agents should know:

- the **CSV parser keeps every value a string** - `amount,ok` rows come out
  as `"3"`, `"4.5"`, `"false"`, never numbers or booleans;
- **unparseable content is coerced, not rejected**. Feeding garbage to a
  line parser (measured: one `total garbage line` into `--passwd`) returns
  rc **0** with no warning and a dict of `{"username": "total garbage
  line", "uid": null, ...}` - the line went to the first field, everything
  else null. A ragged CSV row puts its extra columns under a `"null"` key
  silently; an unclosed quote glues the rest of the row into one field.

So rc 0 does **not** mean the data parsed as you assumed: validate the shape
(downstream keys, non-null values) instead of trusting the exit code.

## Exit codes

- `0` - jc itself succeeded, including best-effort weirdness above;
- `1` - the wrapped command failed (magic syntax); inner stderr passes
  through, the parser still emits whatever it got (frequently `[]`);
- `100` - jc selection/usage errors: unknown parser flag, an invalid magic
  command, an unopenable magic `/proc` path. A distinct code agents can
  branch on: do not treat 100 as "data problem", treat 1 as "tool problem".

## Machine-friendly output options

- `-p` pretty, default is compact single-line JSON;
- `-y` emits YAML instead of JSON;
- `-M` embeds an `_jc_meta` object in **every** emitted record (including
  each array item and, for a single object, a trailing key): `parser`,
  `timestamp`, `slice_start`, `slice_end`. Strip it before treating the
  output as data, or use it to assert which parser produced what;
- `-C` forces ANSI color even into pipes (piped output is monochrome by
  default), `-m` forces monochrome.

## Streaming and slurp

- Parsers suffixed `-s` are the **streaming** variants: `--csv-s` emits one
  JSON object per line (NDJSON, no brackets) instead of an array - pair
  with `-u`/`--unbuffer` when feeding a long-running producer like
  `tail -f`.
- Plain `-s` is **slurp**: it packs its input into an array; it is not the
  streaming flag. This is the easiest flag to confuse (`-s` vs parser
  suffix `-s`) in scripts.
- A common log/error pattern `-q` (suppress warnings; double `-qq` also
  ignores streaming errors) exists, but the measured failure cases above
  warn on nothing - `-q` is not a substitute for validating output shape.

## Parser discovery

- `jc -a` dumps **machine-readable JSON metadata**: name, version, author,
  and a 256-entry `parsers` array with each parser's `argument`,
  `description`, supported platforms and whether magic syntax applies. Use
  it in scripts to check a parser exists before calling it.
- `jc --help --<parser>` prints that parser's documentation, including its
  parser-specific options (e.g. `--dig` accepts dig's `+noall +answer`
  filtering).
- `jc -hh` lists hidden parsers too; `jc -hhh` groups parsers by category
  tags.

## Recipes

Typed and raw modes, asserted (needs `jq`):

```bash
set -e
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
printf 'root:x:0:0:root:/root:/bin/bash\nuser:x:1000:1000::/users/user:/bin/zsh\n' > "$tmp/p.txt"
jq -e '.[0].uid == 0 and .[0].shell == "/bin/bash"' <<< "$(jc --passwd < "$tmp/p.txt")" > /dev/null
jq -e '.[0].uid == "0"' <<< "$(jc -r --passwd < "$tmp/p.txt")" > /dev/null
echo "recipe-1-ok"
```

Exit taxonomy: selection errors 100, tool errors 1, best-effort 0:

```bash
set -e
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
if jc -p definitely-not-a-command-xyz > /dev/null 2> "$tmp/err"; then
  echo "unexpected success" >&2; exit 1
fi
test "$(cat "$tmp/err" | grep -c 'cannot be used with Magic syntax')" = 1
out=$(jc -p df --bogus --df 2> /dev/null || true)
test "$out" = "[]"
echo "recipe-2-ok"
```

Line slices, both directions, with the shape validated:

```bash
set -e
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
for i in 0 1 2 3 4 5 6 7 8 9; do
  printf "user%s:x:100%s:10:::/users/u%s:/bin/sh\n" "$i" "$i" "$i"
done > "$tmp/list.txt"
test "$(jc 2:4 --passwd < "$tmp/list.txt" | jq -r '.[].username' | tr '\n' ' ')" = "user2 user3 "
test "$(jc -2: --passwd < "$tmp/list.txt" | jq -r '.[].username' | tr '\n' ' ')" = "user8 user9 "
echo "recipe-3-ok"
```

CSV quirks: string values, ragged rows under a "null" key, silence:

```bash
set -e
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
printf 'name,amount,ok\nalpha,3,true\nbeta,4.5,false\n' > "$tmp/t.csv"
jq -e '.[1].amount == "4.5" and .[1].ok == "false"' <<< "$(jc --csv < "$tmp/t.csv")" > /dev/null
printf 'a,b\n1,2\nextra,2,third\n' > "$tmp/r.csv"
jq -e '.[1].null == ["third"]' <<< "$(jc --csv < "$tmp/r.csv")" > /dev/null
out=$(jc --csv < "$tmp/r.csv")
test "$out" != ""
test -z "$(jc --csv < "$tmp/r.csv" 2>&1 > /dev/null)"
echo "recipe-4-ok"
```

Metadata embedding and streaming NDJSON, counted:

```bash
set -e
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
printf 'root:x:0:0:root:/root:/bin/bash\n' > "$tmp/p.txt"
jq -e '.[0]._jc_meta.parser == "passwd"' <<< "$(jc -M --passwd < "$tmp/p.txt")" > /dev/null
printf 'a,b\n1,2\n3,4\n5,6\n' | jc --csv-s > "$tmp/ndjson.txt"
test "$(wc -l < "$tmp/ndjson.txt")" = 3
jq -e '.a == "3"' <<< "$(sed -n 2p "$tmp/ndjson.txt")" > /dev/null
echo "recipe-5-ok"
```

## Notes

- `pip install jc` puts a `jc` launcher on PATH; the parser suite is pure
  Python, so the same CLI works wherever Python runs (including macOS
  command output formats and Windows parsers like `--netstat`).
- Output pairs well with `jq` for post-processing and with `yq` when the
  consumer wants YAML; both are sibling skills.

## Also useful here

- `jq` - post-process jc's JSON (filter, assert, aggregate).
- `yq`/`dasel` - route the same data into YAML and back.
