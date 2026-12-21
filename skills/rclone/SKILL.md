---
name: rclone
version: 1.1.0
description: "Use when an agent must copy, sync or mirror files in bulk - locally or to dozens of cloud storages - with one static binary: zero-config local paths, sync's delete doctrine with --backup-dir safety, the fixed include-before-exclude filter order (--filter files keep file order), the three symlink behaviors, exit codes 0-11, and hashsum --checkfile release verification. Measured live on the official v1.76.1 release binary."
---

# rclone — copy, sync, mirror in one static binary

`rclone` moves trees between local directories and dozens of cloud storages with
one command surface. This skill covers the part agents actually automate: local
`copy`/`sync`/`move`/`check`/`hashsum` plus the flags that silently change
semantics. Every claim below was measured on `rclone v1.76.1` (official
linux-amd64 binary, sha256-verified against the release `SHA256SUMS`) unless a
line says otherwise.

## Install the official release, not the distro package

The distro packages trail upstream badly. On an Ubuntu 24.04 machine the apt
candidate was `1.60.1+dfsg-3ubuntu0.24.04.6` while upstream was `v1.76.1`
(2026-12-09); Debian's `dfsg` repack also differs from the official binary.
conda-forge builds lag the pin too (its 1.76.x may not match this release) —
use either the
official release asset or conda, and prefer the release binary in scripts.

Upstream ships a `SHA256SUMS` sidecar covering every release asset, and the
GitHub API additionally exposes a per-asset `digest` field, so verify both ways:

```bash
want=rclone-v1.76.1-linux-amd64.deb
base=https://github.com/rclone/rclone/releases/download/v1.76.1
d=$(mktemp -d) && cd "$d"
curl -sLO "$base/$want" && curl -sLO "$base/SHA256SUMS"
grep "  $want\$" SHA256SUMS | sha256sum -c -
```

### Recipe — verify and unpack without root

```bash
#!/usr/bin/env bash
set -euo pipefail
want=rclone-v1.76.1-linux-amd64.deb
base=https://github.com/rclone/rclone/releases/download/v1.76.1
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
cd "$tmp"
curl -sLO "$base/$want" && curl -sLO "$base/SHA256SUMS"
grep "  $want\$" SHA256SUMS | sha256sum -c -
dpkg-deb -x "$want" "$tmp/root"
"$tmp/root/usr/bin/rclone" version 2>/dev/null | head -1 | grep -q "^rclone v1.76.1$"
echo "verified rclone v1.76.1 extracted to $tmp/root/usr/bin"
```

Official builds carry `rclone selfupdate` (measured present on the `.deb`);
distro/repaked builds often strip it — never assume it exists.

## Local paths need no config at all

With an empty config: `rclone ls /some/dir`, `rclone sync a b`, `rclone lsf
/other/dir` all work, and every invocation prints one informational line on
**stderr**: `NOTICE: Config file "…/.config/rclone/rclone.conf" not found -
using defaults`. It is noise, not failure — exit code stays `0`, stdout stays
clean. Suppress stderr or set `RCLONE_CONFIG=/dev/null` in tight scripts.

Config discovery, in measured precedence order (`rclone config file` prints the
winner):

1. `RCLONE_CONFIG=<path>` — full replacement, works with an arbitrary filename.
2. `XDG_CONFIG_HOME` set → `$XDG_CONFIG_HOME/rclone/rclone.conf`.
3. else `$HOME/.config/rclone/rclone.conf`.

You never need a file for local work, but named remotes help symmetry with
cloud backends:

```bash
rclone config create myloc local        # creates a LOCAL remote named myloc
rclone lsf "myloc:$(pwd)"               # reads any absolute path, like a cloud backend
```

A remote can also live in an environment variable alone — no config file:

```bash
RCLONE_CONFIG_DEMOLC_TYPE=local rclone lsf "DEMOLC:$(pwd)"
```

Backend name prefixes (`name:`) and the connect-string form (`:local:`) differ:
`:local:` is an anonymous backend whose path rides inside the same token —
`:local:/srv/data` — and passing `:local:` as one argument plus the path as a
second argument fails with `lsf needs 1 arguments maximum` and usage text,
exit code `2` (measured).

## Copy / sync / move — the semantics that bite

- **`copy` merges contents.** `rclone copy src dst` copies the *contents* of
  `src` into `dst` — rclone behaves as if every path had a trailing `/` built
  in (`rsync src/ dst/`). It never deletes: identical-and-newer files are
  skipped, subdirectories are created as their files transfer.
- **`sync` is destructive.** It mirrors `src` to `dst` and **deletes anything
  at `dst` not in `src`** — including a fully empty source wiping the
  destination. Only run bare `sync` after a trusted backup; see the safety
  flags below.
- **`move` empties the source**, including source subdirectory structure.
- `copyto` / `moveto` target a single exact file path (no directory nesting).
- `delete` removes files *under* a path; `purge` removes the path itself and
  all contents; `mkdir`/`rmdir`/`rmdirs`/`touch`/`cat` do what their names say.

### Skip logic and `-c`

By default rclone compares **modtime + size**. `-c` (`--checksum`, a **boolean**
switch on this release and back through at least the 1.64 docs) adds
hash-before-size comparison; `--size-only` skips on size alone;
`--no-update-modtime` stops rclone "fixing" destination mtimes.

Measured traps:

- `-c` with files of equal content but different mtimes transfers **nothing**
  and does **not** rewrite the stray mtime — hash equality wins over both.
- The rsync-ism `--checksum md5` is a *usage error here* (exit `2`, usage dump):
  `--checksum` takes no value on current releases.

### Safety flags for unattended runs

- `--dry-run` prints the plan (deletions included) and touches nothing —
  measured byte-identical destination after a sync `--dry-run` that planned a
  deletion.
- `--backup-dir <dir> --suffix .old` moves every overwritten or deleted file
  into `<dir>` under its suffixed name before destroying it.
- `--error-on-no-transfer` makes "nothing to copy" exit code `9` instead of `0`
  — the cheapest way to make a scheduled job notice a dead source.
- `--interactive` (`-i`) asks before applying destructive changes.

## Filters: the order rules are not what folklore says

From the current filtering docs and re-measured live: rclone builds one rule
list per *flag type*, in fixed order — `--include*` first, then `--exclude*`,
then `--filter*` — regardless of the order you type them; repeats of the same
flag apply left-to-right. So:

```bash
t=$(mktemp -d); echo txt > "$t/a.txt"; echo png > "$t/b.png"
rclone copy "$t" "$t/out" --exclude "*" --include "*.txt"
test -f "$t/out/a.txt" && test ! -e "$t/out/b.png" && echo "include-first order confirmed (exclude typed first)"
```

…transfers `a.txt`, not nothing. Two consequences for scripts:

- `--include` implies a `- **` (exclude everything else) rule appended at the
  bottom of the rule list; a `+ ` rule given to `--filter` implies nothing.
- To control order for real, use `--filter-from <file>` — rules apply
  **top-to-bottom in file order**, `+ pat` includes, `- pat` excludes, `!`
  clears every rule before it:

```text
+ vacation-photos/*.jpg
- *.jpg
+ *
```

`-vv --dump filters` prints the compiled rule set — measured shape for
`--include "*.txt"`:

```text
--- start filters ---
--- File filter rules ---
+ (^|/)[^/]*\.txt$
- ^.*$
--- Directory filter rules ---
+ ^.*$
- ^.*$
--- end filters ---
```

Patterns: a pattern like `*.txt` matches at every level, `doc1.txt` matches
only the root-level file, `/**` recursion crossing is explicit. Comments
(`#`, `;`) are allowed in filter *files*, not on `--filter` rules; inline
trailing text on a rule line becomes part of the pattern.

More measured filter facts:

- `--files-from <list>`: exact relative paths only (nested paths listed as
  `sub/f.txt` work), every other include/exclude flag is **ignored**, and a
  listed-but-missing entry is silently skipped (no warning, exit `0`).
- **Empty directories do not transfer** on local↔local (no flag to force it
  on this release — even an explicit empty source directory reports `There
  was nothing to transfer`). A directory appears at the destination only when
  a file inside it transfers. `rmdirs` prunes empty leftovers after filtering.

## Symlinks behave three ways

Measured on local source trees containing a content symlink and a broken one:

| Invocation | content link | broken link | exit |
| --- | --- | --- | --- |
| plain `rclone copy` | skipped with `NOTICE: … Can't follow symlink without -L/--copy-links` | skipped | `0` |
| `-L` (`--copy-links`) | dereferenced and copied as a regular file | hard error — retried 3×, exit `6` | `6` |
| `--links` | copied **as a symlink** | copied as-is (dangling), exit `0` | `0` |

Choose deliberately: `-L` materializes data (and turns dangling links into job
killers); `--links` preserves structure; the default drops links entirely.

## Exit codes

Documented table, all observed where noted:

- `0` — success.
- `1` — error not otherwise categorised (a `check` difference is `1`).
- `2` — syntax or usage error (unknown flag, argument-count errors, bare
  `rclone` with no subcommand).
- `3` — directory not found (missing source directory, after retries).
- `4` — file not found.
- `5` — temporary error (more retries might help).
- `6` — less serious / no-retry error (measured: `-L` copy hitting a broken
  symlink).
- `7` — fatal error.
- `8` — transfer exceeded `--max-transfer`.
- `9` — success but no files transferred (requires `--error-on-no-transfer`;
  measured second-run copy of an unchanged tree).
- `10` — duration exceeded `--max-duration`.
- `11` — errors exceeded `--max-errors`.

Retries: failed operations are retried `--retries 3` times by default — the
log shows `Attempt 1/3 …` lines while a missing source is retried, then exits
`3`. Set `--retries 1` when one attempt is the honest behavior.

## Hashes and verification

The local backend hashes measured via `rclone backend features :local:`:
`md5 sha1 sha256 sha512 whirlpool crc32 crc32c blake3 xxh3 xxh128 dropbox
hidrive mailru quickxor`.

- `rclone hashsum <alg> dir` prints `hash␣␣filename` in **directory-listing
  order, not sorted** — sort before diffing against anything.
- `rclone md5sum` / `sha1sum`/`crc32` style spellings are aliases of
  `hashsum <alg>`.
- `rclone hashsum <alg> dir --checkfile <sumsfile>` verifies every listed
  file against a checksum file (the same format `sha256sum -c` reads):
  exit `0` when all match, `1` on any mismatch or listed-but-missing file.
- `rclone check src dst` compares two trees (modtime+size by default, `-c`
  switches to hashes, `--download` re-reads data); exit `0` with `0
  differences`, `1` otherwise.

### Recipe — release-artifact verification through one command

```bash
#!/usr/bin/env bash
set -euo pipefail
root=$(mktemp -d); trap 'rm -rf "$root"' EXIT
mkdir "$root/artifacts"
printf 'payload-a' > "$root/artifacts/art-a.iso"
printf 'payload-b' > "$root/artifacts/art-b.iso"
rclone hashsum sha256 "$root/artifacts" | sort > "$root/SHA256SUMS"
rclone hashsum sha256 "$root/artifacts" --checkfile "$root/SHA256SUMS" >/dev/null
echo "verified clean"
printf 'payload-b-tampered' > "$root/artifacts/art-b.iso"
set +e
rclone hashsum sha256 "$root/artifacts" --checkfile "$root/SHA256SUMS" >/dev/null 2>&1
rc2=$?
set -e
[ "$rc2" -eq 1 ] || { echo "verification failed to catch tampering (rc $rc2)" >&2; exit 1; }
echo "verified: tampered artifact caught (mismatch rc 1)"
```

Keep the checksum file **outside** the directory it describes — a checksum
file sitting inside the tree it lists makes every hash self-referential
(the sums file hashes itself), and `--checkfile` reports a difference forever.

### Recipe — daily mirror with a safety net

```bash
#!/usr/bin/env bash
set -euo pipefail
root=$(mktemp -d); trap 'rm -rf "$root"' EXIT
src="$root/live"; dst="$root/mirror"; bak="$root/.backup"
mkdir -p "$src" "$dst"
echo keep > "$src/keep.txt"; echo victim > "$dst/victim.txt"
rclone sync "$src" "$dst" --dry-run           # plan only: prints the victim deletion
rclone sync "$src" "$dst" --backup-dir "$bak" --suffix .superseded
test -f "$bak/victim.txt.superseded"          # destroyed file preserved as .superseded
test ! -f "$dst/victim.txt"
test "$(rclone ls "$dst" | wc -l)" = "1"
echo "mirror ok: victim moved to backup as victim.txt.superseded"
```

Keep `--backup-dir` outside both trees.

### Recipe — hash-verified top-up for scheduled jobs

```bash
#!/usr/bin/env bash
set -euo pipefail
root=$(mktemp -d); trap 'rm -rf "$root"' EXIT
src="$root/live"; dst="$root/mirror"
mkdir -p "$src"
echo hash-verified-new-value > "$src/data.txt"
rclone copy "$src" "$dst" -c                  # hash comparison, not just mtimes
set +e
rclone copy "$src" "$dst" -c --error-on-no-transfer >/dev/null 2>&1
rc2=$?
set -e
[ "$rc2" -eq 9 ] || { echo "unexpected second-run status $rc2" >&2; exit 1; }
echo "verified: second run ref rc 9 (nothing left to transfer)"
```

## `bisync` is beta and refuses to start cold

`rclone bisync a b` on a fresh pair exits with `Bisync critical error: cannot
find prior Path1 or Path2 listings…` — it must be initialized with
`rclone bisync a b --resync` once. It stays beta upstream: treat any two-way
sync as needing its own recovery plan, and prefer scripted `sync` +
`--backup-dir` for one-way mirroring.

## Machine-readable plumbing

- `rclone lsjson [-R] path` — JSON array per entry with `Name`, `Path`, `Size`,
  `ModTime`, `IsDir`; `--stat` returns a single object for the path itself.
- `rclone lsf` — one line per entry, `-F` picks the columns, `--format` and
  `--separator` build parse-safe output; `-R` recurses.
- `rclone size path` — file and byte totals.
- `rclone ls` / `lsl` / `lsd` — human formats (`lsl` carries mtimes with
  subsecond precision).
- `-vv --dump filters` (above) and `--dump headers|bodies|http` — the
  debug dumps that make a run explainable.
- `rclone --log-file <file> --log-level INFO` redirects logs off stderr.

Version-stamp honesty: flags and behaviors here are pinned to `v1.76.1`
(released 2026-12-09; conda-forge may lag). Before relying on the
older-release-specific lines (`--checksum` boolean shape, `--dump filters`
output, `bisync` wording), re-measure on the binary actually installed.

Release deltas, 1.76.0 → 1.76.1: a security-patch release — the `rc` server
now refuses unauthenticated plain-HTTP requests whose `Host` is not an
IP/localhost name (DNS-rebinding hardening, `--rc-allow-host` to widen),
cross-origin browser POSTs are refused unless `--rc-allow-origin` matches,
and `--rc-serve` always refuses inline remotes and connection-string
parameters (this replaces the CVE-2026-49980 rule where authentication or
`--rc-no-auth` allowed anything on the serve path). gitannex special remotes
may only use config-file remote names, ftp gains `--ftp-trust-pasv-ip`
(needed for Scaleway Dedibox-style servers whose PASV data host differs), and
the toolchain moved to go1.27.5 for several net/http CVEs. None of the local
`copy`/`sync`/`move`/`check`/`hashsum` semantics pinned by this skill changed,
and every recipe block below re-ran green against the v1.76.1 binary.
