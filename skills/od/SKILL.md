---
name: od
description: "Use when you need a byte-exact dump of binary or text data: od's default octal 2-byte words, the -t type grammar (sizes C/S/I/L, z trailers, default sizes), 16-byte blocks and -w width rules (including the 9.4 -w0 SIGABRT), -j/-N skip and limit with base-0 numbers and suffixes, '*' duplicate suppression vs -v, POSIX OFFSET/LABEL operands that modern options disable (and the broken trailing-dot form), -S string scanning, and the exit-code surface. Measured live on GNU coreutils 9.4."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# od — byte-exact dumps with measured edges

`od` (octal dump) prints an unambiguous representation of a byte stream: an address column plus
the bytes decoded in one or more formats. It is the standard tool for inspecting binary headers,
checking exact bytes in a pipeline, and answering "what is actually in this file". Its surprises
sit in the defaults (octal 2-byte words, not bytes), the `-t` type grammar, a width option that
crashes on zero, and a POSIX operand syntax that silently stops working once you add any modern
flag.

Everything below was measured live on **GNU coreutils 9.4** (Ubuntu 24.04 package
`coreutils 9.4-3ubuntu6.3`, x86_64 little-endian). It ships with coreutils; install with your
package manager (`apt install coreutils`, `dnf install coreutils`, `brew install coreutils` on
macOS — the BSD/macOS build has fewer options and different defaults, so re-check there).
`od --help` and `od --version` (rc 0) are the flag contract; `od (GNU coreutils) 9.4` is the
first line of `--version`. There is no `-V`; it is an invalid option.

## Defaults and output shape

- With no options, output is exactly **`-t o2`**: 2-byte octal words in native (little-endian)
  byte order, **16 input bytes per line**, 7-digit octal addresses, and one final line holding
  the end offset. For a 12-byte file containing `hello world\n`:

```text
0000000 062550 066154 020157 067567 066162 005144
0000014
```

- Empty input prints just `0000000` and exits 0 — the end-offset line is always the last line.
- Multiple FILE arguments are concatenated in order with no filename headers; `-` means stdin
  (a second `-` adds nothing because stdin is already consumed), and no FILE means stdin.
- Address radix: `-A o` (default), `-A d`, `-A x`, or `-A n` (no address). Padding is 7 digits
  for octal and decimal, 6 for hex; wider addresses expand (`100000000` octal after a 16 MiB
  skip). `-A n` removes the address column, but lines still start with one or more spaces
  (`od -An -t x1` gives ` 68 69`, not `68 69`).
- A partial final line leaves missing fields as spaces. When the last datum is narrower than
  its unit it is **zero-padded to the unit size and printed**: `printf abc | od -t x4` →
  `0000000 00636261`, and `printf abc | od -t x2` prints `6261 0063`. The final offset line
  always reports the true byte count (3), not the padded length.
- `-t c` prints printable characters raw, the usual escapes (`\0 \a \b \t \n \v \f \r`), and
  3-digit octal for everything else including high-bit bytes (`\377` shows as `377`). `-t a`
  prints names for 0–32 (`nul soh … us sp`) and `del` for 127, **masking the high bit**: 0x80
  prints `nul`, 0xff prints `del`.

## Type specifications (`-t`)

- A TYPE string is one or more concatenated specs: `a`, `c`, `d[SIZE]`, `o[SIZE]`, `u[SIZE]`,
  `x[SIZE]`, `f[SIZE]`, optionally followed by `z`. `-t x1c` is `x1` then `c`; multiple `-t`
  options accumulate in order.
- **Default sizes**: integral types without a size are 4 bytes (`-t x` = `x4`, `-t d` = `d4`);
  `-t f` is 8 bytes (`f8`). With a size digit, only type sizes this machine provides are
  accepted: 1, 2, 4, 8 for `d/o/u/x`; 4, 8, 16 for `f` (x86_64 has a 16-byte `long double`).
  Size letters: `C`=char(1), `S`=short(2), `I`=int(4), `L`=long(8) for integral types; `F`=float,
  `D`=double, `L`=long double for `f`.
- Rejected type strings exit 1, print to stderr and dump **nothing**: `-t x3` →
  `invalid type string ‘x3’; this system doesn't provide a 3-byte integral type`;
  `-t f1` → the same shape for floating point; `-t q` → `invalid character 'q' in
  type string ‘q’` and `-t X1` → `invalid character 'X' in type string ‘X1’`. One bad spec
  anywhere fails the whole run even if other specs are valid.
- **Repeating a format prints the lines twice** — `-t x1 -t x1` (or `-c -c`) emits two
  identical lines per block; there is no dedupe of specs.
- Signedness: `d` is signed (`ff` → `-1` at `d1`, `ffff` → `-1` at `d2`), `u` unsigned
  (`255`, `65535`), `o` octal, `x` lowercase hex. Field widths are fixed per size so columns
  align: `x1` uses 2 hex digits, `x2` 4, `x4` 8, `x8` 16; `d1`/`u1` are right-aligned in
  their decimal width.
- **`z` suffix**: adds a `  >…<` trailer of the block's bytes with non-printables replaced by
  `.` (space is printable; `<` `>` are literal framing). It belongs to the spec it is attached
  to: in `-t x1 -t c -t x2z` only the `x2` line gets the trailer. Without addresses the
  trailer is still pushed to the right edge of the full block width.

## Old-style format flags

Traditional one-letter flags accumulate (`od -c -x file` prints both formats) and map onto
modern specs exactly as `--help` lists: `-a`=`a`, `-b`=`o1`, `-c`=`c`, **`-d`=`u2` (unsigned,
not signed)**, `-f`=`fF`, `-i`=`dI`, `-l`=`dL`, `-o`=`o2`, `-s`=`d2`, `-x`=`x2`.
Undocumented aliases exist and were probed: `-D`=`u4`, `-F` and `-e`=`fD`, `-H` and `-X`=`x4`,
`-O`=`o4`, `-I` and `-L`=`dL`, `-B`=`o2`, `-h`=`x2`. `-V` is not recognized.

## Width and block size (`-w`)

- Default block size is the smallest multiple of the LCM of the chosen type widths that is at
  least 16; with every legal type set that comes out as **16 bytes**. Mixing specs raises the
  LCM (`-t x2 -t x4` needs a multiple of 4; 16 still fits; `-t x8 -t fL` LCM is 16).
- `-w` takes an **optional, attached** argument: `-w8` works, `-w` alone means **32**, but
  `-w 8` makes `8` a FILE operand (`od: 8: No such file or directory`, rc 1, while still
  dumping the real file). `--width=8` works; `--width 8` has the same spaced-argument trap.
  `-w=8` → `invalid -w argument '=8'`.
- The value must be a positive multiple of the type-width LCM. Otherwise od warns on stderr
  and falls back to the LCM: `-w1 -t x2` → `od: warning: invalid width 1; using 2 instead`
  (rc 0, 2-byte blocks); `-w6 -t x4` → `… using 4 instead`.
- **`-w0` and `-w-1` abort with SIGABRT**: rc 134 in a shell, return code `-6` from a
  subprocess, no stdout and no error message at all. This is a coreutils 9.4 bug (`--width=0`
  too). Never pass a computed zero width; validate first. Other bad values do error cleanly:
  `-wx` → `invalid -w argument 'x'`, `-w1k` → `invalid suffix in -w argument '1k'`, and a huge
  number → `-w argument '…' too large`.

## Duplicate suppression and `-v`

- od abbreviates runs of identical **full** blocks: the first occurrence prints normally, a
  second consecutive equal block is replaced by a line containing `*`, and further repeats
  print nothing. A different block resets the run, so `A A B A A` yields `A`, `*`, `B`, `A`,
  `*`. The `*` line is printed once even when several formats are active.
- A partial last block is **never** suppressed (`A*32` then `A*8`: the 8-byte tail prints in
  full), because the comparison requires a full block. `-v` (`--output-duplicates`) disables
  the abbreviation and prints every block.
- `-j`/`-N` change where blocks start and how many bytes are read, so they change which blocks
  look "identical".

## Skipping and limiting (`-j`, `-N`)

- Both apply to the **concatenated** input across all FILE operands: `-j1 -N2 f1 f2` reads
  byte 2 of `f1` and byte 1 of `f2` as one stream.
- `-j N` skips N bytes; skipping past the end of the combined input is fatal:
  `od: cannot skip past end of combined input`, rc 1, nothing on stdout. Skipping exactly to
  EOF is fine and prints only the end-offset line (`0000014`). On pipes the skip is done by
  reading.
- `-N 0` prints just the offset line `0000000` (and nothing at all with `-A n`). `-N` beyond
  EOF just dumps what exists and exits 0. `-j` plus `-N` overflowing the address space gives
  `od: skip-bytes + read-bytes is too large`, rc 1.
- **Files after the limit are never opened**: `od -N1 real.bin missing.bin` exits 0 with no
  error, while `od -N1 missing.bin real.bin` reports the missing file and exits 1. Do not use
  a small `-N` if you rely on od to validate the whole operand list.
- Numbers for `-j`, `-N` and `-S` are parsed with base detection plus GNU multiplier suffixes:
  `0x10` = 16, a leading `0` makes it octal (`010` = 8; `08` is rejected as `invalid suffix`),
  and otherwise decimal. Suffixes measured: `b` = 512; `k` and `K` = 1024; `kB`/`KB` = 1000;
  `kiB`/`KiB` = 1024; `m`/`M` = 1048576; `MB` = 1000000; `MiB` = 1048576; likewise `G`, `T`,
  `P`, `E` with `B`/`iB` forms. Uppercase `B` alone is **not** accepted for `-j`/`-N`
  (`-j 1B` → `invalid suffix in -j argument '1B'`), and `Z`, `Y`, `R`, `Q` overflow to
  `-j argument '1Z' too large`. Negative and fractional values are `invalid -j argument '-1'`
  / `invalid suffix in -j argument '1.5'`.

## Byte order: `--endian`

`--endian=big` / `--endian=little` is a required argument (`--endian big` with a space also
works); a bogus value lists the valid arguments and exits 1. The swap happens **per datum of a
multi-byte type only**: `-t x2` reverses each pair (`6865`), `-t x4` each 4 bytes, `-t x8`
each 8 bytes; `-t x1` and `-t c` are unaffected, and a mixed `-t x2 -t x1` shows the x2 line
swapped while the x1 line stays in file order. A partial final datum keeps the bytes it has
and zero-fills the rest: `\001\002` with `--endian=big -t x4` prints `01020000`, and three
bytes `abc` print `61626300`. `-S` ignores `--endian`.

## POSIX operand forms and `--traditional`

- When **no modern option** is present (modern = any of `-A -j -N -S -t -v -w`), or when
  `--traditional` is given, the old operands are recognized: with one operand starting with
  `+` it is an OFFSET; with two operands where the second begins with `+` or a digit, the
  second is an OFFSET. `od file +2` and `od file 2` both skip 2 bytes; `od +2` alone skips 2
  bytes of stdin. Without `--traditional`, three operands are all treated as files.
- **Any modern flag disables the old form**: `od -t x1 file +2` tries to open a file named
  `+2` → `od: +2: No such file or directory`, rc 1 (it still dumps `file`). Add
  `--traditional` to get both: `od --traditional -t x1 file +2` skips 2 bytes.
- Old offsets are parsed as: hex if prefixed `0x`/`0X`, otherwise **octal** (`10` = 8, `020` =
  16), with `b` = ×512 and `B` = ×1024. A string that fails this parse is treated as a
  filename (`od file 08` → `od: 08: No such file or directory`, rc 1, and the file still
  dumps). **The trailing-dot form is broken in 9.4**: despite the help text, `od file 10.`
  tries to open a file named `10.` (measured; the source intends a dot to select decimal but
  the parser rejects it as an invalid suffix).
- `--traditional FILE OFFSET LABEL` (or `FILE OFFSET LABEL` with `--traditional`) adds a
  pseudo-address: every address line becomes `addr (label + bytes-dumped-so-far)`, e.g.
  `0000002 (0000010)`; the final line shows the label advanced by the dumped length. With
  `-A n` only `(addr)` prints (radix forced to octal); with `-A x`/`-A d` the requested radix
  applies to both numbers.
- `--traditional` accepts at most one file: a second operand gives `od: extra operand ‘…’`,
  `od: compatibility mode supports at most one file`, the try-help line and rc 1.

## Strings mode (`-S`, `--strings`)

- `-S BYTES` on the **short** form requires an argument (`-S4` or `-S 4` both work; `-S` alone
  followed by a filename gives `invalid -S argument 'file.bin'`). The long form has an
  optional argument: `--strings` alone means 3, `--strings=4` works, but `--strings 4` leaves
  `4` as a FILE operand (`od: 4: No such file or directory`, rc 1).
- Output is one matched string per line: the address of the string's **first character**, a
  space, then the string. `-A n` prints bare strings. `-w` and `-v` are ignored. A string is a
  NUL-terminated run of at least `BYTES` printable ASCII characters (C-locale `isprint`), so
  high-bit bytes break a run (UTF-8 text is not a string) and so do `\t`, `\n`, and other
  controls. A run that reaches EOF without a terminating NUL is dropped silently (rc 0).
- `-S0` is accepted and matches **empty strings**: `printf 'a\0\0b\0' | od -S0` prints `a` at
  offset 0, a blank line at offset 2, and `b` at offset 3; `-S1` skips the empty one. The
  default is 3 (`ab\0` prints nothing). `-S` with `-j` keeps absolute offsets; with `-N` only
  strings that end inside the limit count (`-N5 -S3` shows a 3-byte string at 0 but not the
  5-byte string starting at 4).
- `-S` cannot be combined with any type: `-S4 -t x1` → `od: no type may be specified when
  dumping strings`, rc 1, no output.

## Exit status, streams, and error shapes

- rc 0 on success including empty input, `--help` and `--version`. Dumped data goes to stdout
  only; every diagnostic goes to stderr.
- rc 1 with no output at all for argument-level failures: invalid option (`-V` → `invalid
  option -- 'V'` plus try-help), invalid radix (`-Aq` → `invalid output address radix 'q'; it
  must be one character from [doxn]`, only the first character of the argument is examined so
  `-Adx` means `-Ad` and `-AD` fails), invalid `-t`, `-S`+`-t`, `cannot skip past end`,
  skip+limit overflow.
- A file that cannot be opened is **not** fatal: `od: NAME: No such file or directory` (or
  `Permission denied`) on stderr, other files still dump, exit code 1. A directory operand
  prints `Is a directory`, then the offset line, rc 1.
- The abort exception: `-w0`/`-w-1`/`--width=0` die on SIGABRT (rc 134 / `-6`) with no
  message. Everything else in the error surface is a clean rc 0 or 1.

## Recipes

Each block runs in a fresh temp directory, prints `name=value (want expected)` lines, and
cleans up after itself.

```bash
d=$(mktemp -d) && printf 'hello world\n' > "$d/hw.bin"
echo "default_line=$(od "$d/hw.bin" | head -1) (want 0000000 062550 066154 020157 067567 066162 005144)"
echo "default_end=$(od "$d/hw.bin" | tail -1) (want 0000014)"
echo "default_words=$(od "$d/hw.bin" | head -1 | wc -w) (want 7)"
echo "empty_shape=$(printf '' | od | tr '\n' '|') (want 0000000|)"
echo "x1_trim=$(od -An -t x1 "$d/hw.bin" | sed 's/^ //') (want 68 65 6c 6c 6f 20 77 6f 72 6c 64 0a)"
echo "c_line=$(od -t c "$d/hw.bin" | head -1) (want 0000000   h   e   l   l   o       w   o   r   l   d  \n)"
echo "x4_partial=$(printf 'abc' | od -t x4 | head -1) (want 0000000 00636261)"
echo "x2_partial=$(printf 'abc' | od -t x2 | sed -n 1p) (want 0000000 6261 0063)"
echo "x2_end=$(printf 'abc' | od -t x2 | tail -1) (want 0000003)"
echo "ax_end=$(od -Ax -t x1 "$d/hw.bin" | tail -1) (want 00000c)"
echo "ad_end=$(od -Ad -t x1 "$d/hw.bin" | tail -1) (want 0000012)"
echo "sixteen_bytes_per_line=$(printf '0123456789abcdefX' | od -t x1 | grep -c '^0000020') (want 1)"
rm -rf "$d"
```

```bash
d=$(mktemp -d) && printf '\377\377' > "$d/ff2.bin" && printf '\377' > "$d/ff1.bin" && printf '\0\t\n\r \177\200\377' > "$d/na.bin"
echo "old_d_unsigned=$(od -d -An "$d/ff2.bin" | tr -d ' ') (want 65535)"
echo "old_s_signed=$(od -s -An "$d/ff2.bin" | tr -d ' ') (want -1)"
echo "t_d2=$(od -t d2 -An "$d/ff2.bin" | tr -d ' ') (want -1)"
echo "t_u2=$(od -t u2 -An "$d/ff2.bin" | tr -d ' ') (want 65535)"
echo "t_d1=$(od -t d1 -An "$d/ff1.bin" | tr -d ' ') (want -1)"
echo "t_u1=$(od -t u1 -An "$d/ff1.bin" | tr -d ' ') (want 255)"
echo "named=$(od -t a -An "$d/na.bin" | tr -s ' ' | sed 's/^ //;s/ $//') (want nul ht nl cr sp del nul del)"
echo "c_high_byte=$(od -t c -An "$d/ff1.bin" | tr -d ' \n') (want 377)"
echo "d_default_fields=$(printf '%016d' 0 | od -t d | head -1 | wc -w) (want 5)"
echo "f_default_fields=$(printf '%016d' 0 | od -t f | head -1 | wc -w) (want 3)"
echo "bad_type_rc=$(od -t x1q "$d/ff1.bin" >/dev/null 2>&1; echo $?) (want 1)"
echo "bad_size_msg=$(od -t x3 "$d/ff1.bin" 2>&1 | grep -c '3-byte integral') (want 1)"
echo "dup_spec_lines=$(od -t x1 -t x1 "$d/ff2.bin" | wc -l) (want 3)"
rm -rf "$d"
```

```bash
d=$(mktemp -d)
python3 - "$d" <<'PY'
import sys
d = sys.argv[1]
open(d + "/rep.bin", "wb").write(b"A" * 48 + b"B" * 8)
open(d + "/ab.bin", "wb").write(b"A" * 32 + b"B" * 16 + b"A" * 32)
PY
echo "star_lines=$(od -t x1 "$d/rep.bin" | grep -c '^\*$') (want 1)"
echo "default_lines=$(od -t x1 "$d/rep.bin" | wc -l) (want 4)"
echo "v_lines=$(od -v -t x1 "$d/rep.bin" | wc -l) (want 5)"
echo "ab_stars=$(od -t x1 "$d/ab.bin" | grep -c '^\*$') (want 2)"
echo "ab_lines=$(od -t x1 "$d/ab.bin" | wc -l) (want 6)"
rm -rf "$d"
```

```bash
d=$(mktemp -d) && printf 'hello world\n' > "$d/hw.bin"
echo "j2n3=$(od -j2 -N3 -t x1 "$d/hw.bin" | tr '\n' '|') (want 0000002 6c 6c 6f|0000005|)"
echo "j_octal=$(od -j 010 -N1 -Ad -t x1 "$d/hw.bin" | head -1) (want 0000008 72)"
echo "j_hex=$(od -j 0x2 -N1 -Ad -t x1 "$d/hw.bin" | head -1) (want 0000002 6c)"
echo "j_suffix=$(od -j 1k -N1 -A d -t x1 /dev/zero | head -1 | cut -d' ' -f1) (want 0001024)"
echo "n0=$(od -N0 -t x1 "$d/hw.bin") (want 0000000)"
echo "j_past_rc=$(od -j99 "$d/hw.bin" >/dev/null 2>&1; echo $?) (want 1)"
echo "j_past_msg=$(od -j99 "$d/hw.bin" 2>&1 | grep -c 'cannot skip') (want 1)"
echo "w8_lines=$(od -w8 -t x1 "$d/hw.bin" | wc -l) (want 3)"
echo "w8_first=$(od -w8 -t x1 "$d/hw.bin" | head -1) (want 0000000 68 65 6c 6c 6f 20 77 6f)"
echo "w_space_file=$(od -w 8 -t x1 "$d/hw.bin" 2>&1 | head -1) (want od: 8: No such file or directory)"
echo "w1_warn=$(od -w1 -t x2 "$d/hw.bin" 2>&1 | head -1) (want od: warning: invalid width 1; using 2 instead)"
echo "w0_rc=$(python3 -c "import subprocess;print(subprocess.run(['od','-w0','/dev/null']).returncode)") (want -6)"
echo "big_endian=$(printf '\001\002\003\004' | od --endian=big -t x2 -An | sed 's/^ //') (want 0102 0304)"
echo "little_endian=$(printf '\001\002\003\004' | od --endian=little -t x2 -An | sed 's/^ //') (want 0201 0403)"
rm -rf "$d"
```

```bash
d=$(mktemp -d) && printf 'hello world\n' > "$d/hw.bin" && printf 'abc\0defgh\0\001\002hello\0tail' > "$d/s.bin"
echo "old_off10=$(od "$d/hw.bin" 10 | head -1) (want 0000010 066162 005144)"
echo "old_plus2=$(od "$d/hw.bin" +2 | head -1) (want 0000002 066154 020157 067567 066162 005144)"
echo "old_hex=$(od "$d/hw.bin" 0x2 | head -1) (want 0000002 066154 020157 067567 066162 005144)"
echo "modern_disables=$(od -t x1 "$d/hw.bin" +2 2>&1 | head -1) (want od: +2: No such file or directory)"
echo "trad_label=$(od --traditional "$d/hw.bin" +2 +10 | head -1) (want 0000002 (0000010) 066154 020157 067567 066162 005144)"
echo "dot_suffix=$(od "$d/hw.bin" 10. 2>&1 | head -1) (want od: 10.: No such file or directory)"
echo "s3_lines=$(od -S3 "$d/s.bin" | wc -l) (want 3)"
echo "s4_lines=$(od -S4 "$d/s.bin" | wc -l) (want 2)"
echo "s_default_first=$(od --strings "$d/s.bin" | head -1) (want 0000000 abc)"
echo "s_noarg_rc=$(od -S "$d/s.bin" >/dev/null 2>&1; echo $?) (want 1)"
echo "s_with_t_rc=$(od -S4 -t x1 "$d/s.bin" >/dev/null 2>&1; echo $?) (want 1)"
echo "s_unterminated_lines=$(printf 'abcdef' | od -S4 | wc -l) (want 0)"
echo "s0_empty=$(printf 'a\0\0b\0' | od -An -S0 | tr '\n' ',') (want a,,b,)"
rm -rf "$d"
```

## Pitfalls to remember

- Default output is 2-byte octal words, not bytes. For raw bytes say `-t x1`; for ASCII-ish
  inspection say `-t c`.
- `-w 8` is a file named `8`; attach the value (`-w8`) or use `--width=8`. `-w0` kills od with
  SIGABRT and no diagnostic.
- Adding `-t`/`-A`/`-j`/`-N`/`-S`/`-v`/`-w` turns `od file +OFFSET` into "open a file called
  +OFFSET". Use `--traditional` when you need both, and never rely on the trailing-dot offset
  form (`10.`) in 9.4 — it is treated as a filename.
- `-j`/`-N` parse numbers with base detection: `010` is octal 8, `0x10` is 16, `1k` is 1024,
  `1KB` is 1000. `-j 1B` is rejected even though old-style `1B` (1024) works.
- `-N 1 real missing` exits 0 because files past the limit are never opened; put missing files
  first if you need od to notice them.
- `-S` is ASCII isprint plus NUL-termination: UTF-8 text yields nothing; `-S0` matches empty
  strings and prints blank lines.
- In scripts, prefer `-A n` plus fixed-width `-t` fields; mixed formats and `z` trailers pad
  lines to the widest block, so whitespace counts vary.
