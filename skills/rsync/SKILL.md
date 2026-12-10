---
name: rsync
version: 1.0.0
author: H190K
license: MIT
description: "Use when copying, syncing, mirroring or backing up files with rsync — locally or over ssh — or when --delete ate files, trailing slashes confuse a destination, --itemize-changes output needs decoding, include/exclude filters misfire, or an incremental snapshot scheme with --link-dest is wanted. Pins the measured truth: -a is -rlptgoD (no -A,-X,-U,-N,-H), link-dest matching needs size+mtime equality, and relative --link-dest/--backup-dir resolve against the destination path."
---

# rsync — the file synchronizer measured beyond its man page

`rsync` (https://rsync.samba.org) is the default file-copy/sync tool on every
Unix box. This page is original work; every behavioural claim was measured
live on **rsync 3.2.8** (protocol version 31 — check `rsync --version`).
Claims below that come from `rsync --help` text are flagged "help" in the
flag map; exit-code values not measured here are flagged "man"(ual).
For cloud/protocol backends see the `rclone` skill; for plain HTTP the
`curl` skill.

```bash
# install
sudo apt install rsync        # Debian/Ubuntu (3.2.x on noble)
sudo dnf install rsync        # Fedora/RHEL
```

## The two command shapes and the slash doctrine

`rsync [options] SRC... DEST` with a **trailing slash on the source** meaning
"the contents of this directory":

```bash
rsync -a src/ dst/     # copies CONTENTS: dst/file.txt
rsync -a src   dst/    # copies the DIRECTORY: dst/src/file.txt   [measured]
```

This single character decides whether you nest or merge. The slash on the
*destination* is cosmetic (same result, path normalised).

- **A missing DEST parent fails closed**: `rsync -a src out/sub` with no `out`
  refuses at rc **11** — stderr `rsync: [Receiver] mkdir "out/sub" failed: No
  such file or directory` [measured]. Pre-create with `mkdir -p`, or pass
  `--mkpath` (3.2.3+), which creates missing parents and prints
  `created 2 directories for out/sub` [measured].
- **Default (no `-r`) copies plain files only** — no recursion.
- **Bare `-r` silently omits symlinks**: without `-l`, each link prints
  `skipping non-regular file "name"` (on stdout) and is left behind
  [measured]. This is the quiet data loss of hand-rolled `rsync -r` scripts.
- `-R` (`--relative`) recreates given paths: `rsync -aR src/./deep/x dst/`
  produces `dst/deep/x` — the `./` marks the boundary; without it you get the
  full path `dst/src/deep/x` [measured].

## `-a` anatomy — and what archive mode does NOT carry

`--help` states the exact composition (3.2.8 wording): `-a` equals
**`-rlptgoD` and NOT `-A -X -U -N -H`**. Measured consequences:

- `-a` keeps file **symlinks** as links (same target string) and dir symlinks
  as links [measured]. `-L/--copy-links` instead copies the referenced
  content — file links become regular files, and a **dir symlink becomes a
  real directory** [measured].
- `-a` **splits hardlinks**: two linked source files become two independent
  files in the destination (nlink 1/1, different inodes) [measured]. Add
  `-H` to preserve: nlink 2/2, same inode [measured].
- Without `-t` (i.e. with plain `-r`), mtimes are **not** preserved — see the
  re-transfer trap below.
- Not in `-a`: ACLs `-A`, xattrs `-X`, atimes `-U`, crtimes `-N` (help).

## The no-`-t` re-transfer trap

Quick-check compares **mtime + size**. Without `--times`, the receive side
gets a fresh timestamp, so it never equals the source — every re-run re-sends
every file. Measured on a second `rsync -r` pass after an mtime change:

```
>f..T...... a.txt        # uppercase T = attribute differs and is NOT updated
```

The run *again transferred the file's bytes* (the `>f`) and still left the
mtime different. With `-t`/`-a` the second pass is a no-op and the
`--itemize-changes` dry-run prints nothing [measured — an empty dry-run is
your convergence proof].

- `--checksum` short-circuits that re-send: identical size and content with
  different mtimes itemizes only `.f..t...... f` — an mtime fix, no bytes
  [measured]. Use it when clocks are untrustworthy.
- `--update` skips files that are newer on the receiver [measured: empty
  output for a receiver-side newer mtime].
- The uppercase-vs-lowercase itemize rule: **lowercase = attribute will be
  updated, UPPERCASE = differs but is not updated** (no `-t` in that run)
  [measured]. `--size-only` relaxes quick-check to size alone (help).

## Reading `--itemize-changes` — the codes measured on 3.2.8

One line per update, first-run shapes [measured]:

| Line | Meaning |
| --- | --- |
| `>f+++++++++ file` | fresh regular file, whole transfer |
| `cd+++++++++ ./`, `cd+++++++++ sub/` | created directory |
| `cL+++++++++ link -> sub` | created symlink (target after the arrow) |
| `>f..T...... file` | re-transferred; time differs, not updated (no `-t`) |
| `.f..t...... file` | mtime-only fix (`--checksum` run) |
| `.f...p..... file` | mode-only fixup (permissions) |
| `*deleting junk.txt` | removal from receiver (`--delete` preview) |

The 13-character window: X type (`>` `f` `d` `L`), then per-slot letters
(`.` unchanged, lowercase = updated, uppercase = differs-but-not-updated,
`+` = new). For scripting, `-n --itemize-changes` is the diff-free preview.

## `--delete` — and the two ways your backups get eaten

`rsync` never deletes without `--delete`; receiver-side extras survive [measured].

```bash
rsync -av -n --delete src/ dst/      # preview prints *deleting lines
rsync -av    --delete src/ dst/      # then do it [measured]
```

1. **Excluded files are protected**: `--delete --exclude '*.cache'` leaves
   receiver files matching the pattern alone [measured]; add
   `--delete-excluded` to actually remove them [measured].
2. **`--backup` (`-b`) creates the next victim**: an overwritten `f` leaves
   `f~` behind [measured], and a *plain* later `rsync -a --delete src/ dst/`
   deletes that `f~` as an extraneous file [measured]. Pair `--backup`
   either with `--exclude '~*'`-style patterns or with `--backup-dir`:
   - `--backup-dir bak` (relative) lands **inside the destination** — the
     next sync sees it as an extraneous tree and `--delete` removes it
     [measured]. A later `--delete --exclude 'bak*'` preserves it
     [measured].
   - An *absolute* `--backup-dir` stays outside [measured].
   - `--suffix=` (empty) is refused at rc 1: `rsync: --suffix cannot be
     empty without a --backup-dir` [measured].

Timing variants (help): `--delete-before/-during/-delay/-after`.

## Filters: first-match-wins, basename-only for slashless patterns

Rules are evaluated **in the order given; the first match wins**
[measured — `--include a.txt --exclude '*.txt'` keeps both `a.txt` and
`sub/a.txt`, the reversed order keeps neither]:

- Patterns **without `/` match the basename at every depth**:
  `--exclude '*.txt'` removes `a.txt` *and* `sub/deep/c.txt`
  [measured]. That silent deep match is the usual "why did my nested file
  vanish" answer.
- Patterns **with an internal `/` match the full path relative to the
  transfer root**: `--exclude /sub` kills the whole subtree [measured];
  `/a.txt` matches only the root copy
  [measured]; `*` never crosses a `/` [measured].
- Include-style backups need the dirs: `--include '*/f.txt' --exclude '*'`
  copies **nothing** — `dir1/` is excluded before descending
  [measured]. The working trio:
  `--include '*/' --include 'f.txt' --exclude '*'` [measured].
- `--exclude-from FILE` works like repeated `--exclude` [measured].
- `-m/--prune-empty-dirs` drops dirs emptied by excludes [measured].
- `--max-size 1k` / `--min-size` take size suffixes [measured]; `--files-from
  FILE` takes newline-separated relative names and **auto-creates missing
  parent dirs** in the destination [measured].

## Snapshots with `--link-dest` — and its two traps

`rsync -a --link-dest=/abs/prev -n src/ dst` hardlinks unchanged files from
`prev` into `dst`, so a snapshot costs only changed bytes. Measured matrix
against a reference dir `prev` (absolute path):

| receiver file | outcome |
| --- | --- |
| same size, same mtime | **hardlink**: nlink 2, same inode [measured] |
| different size or mtime | fresh full copy, nlink 1 [measured] |
| new file | fresh copy, nlink 1 [measured] |

Two measured traps:

1. **Matching ignores content.** A file whose bytes changed but whose *size
   and mtime stayed equal* is hardlinked to the OLD version — the snapshot
   silently contains stale data, and `--itemize-changes` prints
   **nothing** for it [measured: an entry that matched prints no itemize
   line at all; verify snapshots by the link count, not the output].
2. **Relative `--link-dest` paths resolve against the destination path as
   typed.** `--link-dest rev1` for dest `out/snap` is looked up as
   `out/snap/rev1` — rsync prints
   `--link-dest arg does not exist: <dest>/rev1` on stderr and **still
   exits 0 with a complete plain copy** [measured]. The snapshot silently
   degrades to a full-size copy. Always pass an absolute path, and treat
   `does not exist` in stderr as a snapshot failure even though the rc
   is 0.

Mtime must genuinely match: a content-identical file pushed two years
forward in time is *copied again* with only a `.f..t......` attr fix
[measured] — which is exactly why both trees should be written from the
same `-a`-synced source.

## Interrupted transfers, `--partial`, and what survives

Measured on a throttled 16 MB local transfer killed mid-flight:

- Mid-transfer the destination holds only a hidden temp file
  (`.data.bin.XXXXXX`); the final name never appears early [measured].
- Kill -9 the client: the surviving receiver side reports
  `connection unexpectedly closed (N bytes received so far) [generator]`
  plus `error in rsync protocol data stream` (shared stderr), and the
  destination ends **empty** — the temp is cleaned and the created dir is
  removed [measured, several rounds]. Python-side observation of the
  killed process reads -9 (signal death).
- SIGTERM: the client's own shutdown line is
  `received SIGINT, SIGTERM, or SIGHUP (code 20) at rsync.c(895)` [measured;
  the observable rc read 20 in one run, 23 in another — timing-dependent].
- `--partial` did **not** leave the temp behind in two local 3.2.8 rounds
  [measured]. Its help contract ("keep partially transferred files") is
  real for interrupted *network* transfers; do not rely on it for local
  runs on this version — re-running the sync is the recovery. `-P` is
  `--partial --progress` (help).
- For resumed delivery of *appending* streams see `--append/--append-verify`,
  `--inplace` (reuses the destination inode instead of temp-and-rename
  [measured]). Both are content-tampering tools: know the source before
  using them.

## Exit codes [measured] plus the man-page grid

| rc | measured trigger |
| --- | --- |
| 0 | clean sync — and any `--link-dest does not exist` warning (see trap) |
| 1 | `--bogus-flag: unknown option`; no args; `--suffix=` empty; daemon push to a read-only module |
| 5 | daemon auth failed without a password in a non-tty: `@ERROR: auth failed on module X` |
| 11 | missing DEST parent (`mkdir "out/sub" failed`) |
| 20 / 23 | SIGTERM shutdown (see above — both observed) |
| 23 | missing source: `link_stat "/nope" failed: No such file or directory`; unreadable file: `send_files failed to open "/path": Permission denied` |
| 255 | ssh-level failure passes through unchanged (default `-e ssh` refused on localhost) |

Errors go to **stderr; stdout stays clean** [measured]. rc 24 (vanished
source files) and the full 0–30 grid are documented in the man page, not
measured here.

## Remote transport: ssh, `-e`, and `--secluded-args`

`localhost:` paths switch rsync into remote mode via the default remote
shell (`ssh`) [measured: without sshd, `ssh: connect to host localhost
port 22: Connection refused` + `connection unexpectedly closed`, rc 255].
Swap the wire with `-e CMD` (`--rsh`, help) and inspect what crosses it —
measured with a logging stub shell:

- **Without `-s`**: rsync auto-escapes the paths it puts on the shell
  command line — a destination `my dir/` arrives as the single escaped arg
  `my\ dir/`, and the transfer succeeds [measured on 3.2.8]. `--old-args`
  disables that modern protection (help).
- **`-s` is `--secluded-args`** (renamed from the older `--protect-args`):
  the paths are **removed from the shell command entirely** and sent over
  the protocol — the command line then carries no path at all and the
  server flag string gains an `s` marker [measured wire log]. Because no
  shell sees the path, tilde/quote/glob questions disappear — but so does
  any shell expansion you were *relying* on.
- **Tilde is never expanded by rsync itself**: `~/rtl1/` crosses the wire
  verbatim in both modes [measured]; whether it becomes `$HOME` depends on
  the remote login shell re-parsing it. A transport that does not re-parse
  (e.g. a stub or `-s`) creates a literal `~` directory — the receiver even
  attempted `mkdir ".../~/rtl2"` [measured]. Prefer absolute remote paths.
- `--rsync-path=PROGRAM` chooses the remote-side binary (help).

## The daemon (`rsync://`) measured

Serve a module tree with `rsync --daemon --config FILE --no-detach`
(background the process yourself). Config: `pid file`, `port`, per-module
`path`, `comment`, `read only = false` to allow writes, `auth users` +
`secrets file`. Measured client truth:

- `rsync rsync://127.0.0.1:8730/` lists modules — one line
  `modulename<TAB>comment` each, rc 0 [measured].
- Pull `rsync -a rsync://host:port/mod/ dst/` works with the default
  read-only module [measured].
- Push to a read-only module: rc 1, `ERROR: module is read only`
  [measured].
- `--password-file` must not be group/other-readable: chmod 777 → rc 1
  `ERROR: password file must not be other-accessible`; chmod 600 → the
  authenticated pull succeeds [measured].
- No password available in a non-tty: rc 5 with `@ERROR: auth failed on
  module X` [measured]. Secret entries are `user:password` lines, chmod 600.

## Quick flag map (help text where not otherwise marked)

| Flag | Effect |
| --- | --- |
| `-a` | `-rlptgoD` (no `-A -X -U -N -H`) |
| `-r`, `-l`, `-p`, `-t`, `-g`, `-o`, `-D` | recurse, links, perms, times, group, owner (root-only), specials/devices |
| `-n`, `-v`, `-i`, `-q` | dry run, verbose, itemize, quiet |
| `--delete`, `-b`, `--backup-dir`, `--suffix` | above |
| `--link-dest=DIR` | hardlink unchanged files from DIR (absolute!) |
| `--exclude/include(,-from)`, `-m` | filter family (first match wins) |
| `--max-size/--min-size`, `--files-from` | size/name filters |
| `-L`, `-K` | copy symlinked targets / treat receiver dir-symlink as dir |
| `--hard-links -H`, `--acls -A`, `--extended-attributes -X` | metadata beyond `-a` |
| `-W` | copy whole (no delta algorithm) |
| `-x` | stay on one filesystem |
| `--chmod=CHMOD`, `-S`, `--numeric-ids`, `--iconv` | perms override, sparse, id mapping, charset |
| `--inplace`, `--append(-verify)` | reuse/extend destination data |
| `--checksum`, `--size-only`, `--update`, `--ignore-existing` | quick-check variants |
| `-P`, `--partial(-dir)`, `--info=progress2` | progress: single refreshed line `1,081,344 12% 1024.00kB/s 0:00:07 [measured]` |
| `--stats` | one summary block: created/deleted/regular counts, `Total file size`, `Literal/Matched data`, bytes sent/received [measured] |
| `--rsh -e`, `--rsync-path`, `-s`, `--old-args` | transport |

## Recipes

### Recipe: trailing slash + `-a` anatomy basics

```bash
set -eu
T=$(mktemp -d); cd "$T"
mkdir -p src/sub && printf 'alpha\n' > src/f.txt && printf 'x\n' > src/sub/inner.txt
ln -s f.txt src/link_to_file && printf 'h\n' > src/one && ln src/one src/two
chmod 755 src/f.txt
rc=0
rsync -a src d1 < /dev/null; test -f d1/src/f.txt || { echo "FAIL: no-slash"; rc=1; }
rsync -a src/ d2 < /dev/null; test -f d2/f.txt || { echo "FAIL: slash"; rc=1; }
test -L d2/link_to_file || { echo "FAIL: symlink lost"; rc=1; }
test "$(stat -c '%a' d2/f.txt)" = 755 || { echo "FAIL: mode"; rc=1; }
n1=$(stat -c '%h' d2/one); n2=$(stat -c '%h' d2/two)
test "$n1" = 1 -a "$n2" = 1 || { echo "FAIL: -a must split hardlinks"; rc=1; }
rsync -aH src/ d3 < /dev/null
h1=$(stat -c '%i' d3/one); h2=$(stat -c '%i' d3/two)
test "$h1" = "$h2" || { echo "FAIL: -H must preserve hardlinks"; rc=1; }
echo "recipe1 rc=$rc"; exit $rc
```

### Recipe: `--delete` preview, execution and exclusion safety

```bash
set -eu
T=$(mktemp -d); cd "$T"
mkdir -p src dst && printf 'a\n' > src/keep.txt && printf 'x\n' > dst/junk.txt && printf 'c\n' > dst/junk.cache
rc=0
rsync -a -n --itemize-changes --delete src/ dst/ < /dev/null | grep -F '*deleting   junk.txt' > /dev/null || { echo "FAIL: preview"; rc=1; }
rsync -a src/ dst/ < /dev/null; test -f dst/junk.txt || { echo "FAIL: junk must survive without --delete"; rc=1; }
rsync -a --delete --exclude '*.cache' src/ dst/ < /dev/null
test ! -f dst/junk.txt || { echo "FAIL: --delete must remove junk"; rc=1; }
test -f dst/junk.cache || { echo "FAIL: excluded receiver file must be protected"; rc=1; }
rsync -a --delete-excluded --exclude '*.cache' src/ dst/ < /dev/null; test ! -f dst/junk.cache || { echo "FAIL: delete-excluded"; rc=1; }
test -f src/keep.txt || { echo "FAIL: src touched"; rc=1; }
echo "recipe2 rc=$rc"; exit $rc
```

### Recipe: filters — first match, basename depth, include companion

```bash
set -eu
T=$(mktemp -d); cd "$T"
mkdir -p t/sub/deep && printf 'a' > t/a.txt && printf 'a' > t/sub/a.txt && printf 'c' > t/sub/deep/c.txt && printf 'l' > t/b.log
rc=0
rsync -a --exclude '*.txt' t/ f1 < /dev/null
test ! -e f1/a.txt -a ! -e f1/sub/a.txt -a ! -e f1/sub/deep/c.txt && test -f f1/b.log || { echo "FAIL: basename-anywhere"; rc=1; }
rsync -a --include '/a.txt' --exclude '*' t/ f2 < /dev/null
test -f f2/a.txt -a ! -e f2/sub/a.txt || { echo "FAIL: anchored"; rc=1; }
rsync -a --include '*/' --include 'a.txt' --exclude '*' t/ f3 < /dev/null
test -f f3/a.txt -a -f f3/sub/a.txt -a ! -e f3/b.log || { echo "FAIL: include trio"; rc=1; }
rsync -a --exclude '*.txt' --include 'a.txt' t/ f4 < /dev/null
test ! -e f4/a.txt -a ! -e f4/sub/a.txt || { echo "FAIL: first-match-wins"; rc=1; }
rsync -a -m --exclude '*.txt' t/ f5 < /dev/null
test ! -e f5/sub || { echo "FAIL: -m prune"; rc=1; }
echo "recipe3 rc=$rc"; exit $rc
```

### Recipe: `--link-dest` snapshot with the mtime trap proved

```bash
set -eu
T=$(mktemp -d); cd "$T"
mkdir -p r1 r2
printf 'OLD-C\n' > r1/f1; printf 'keep\n' > r1/f2
printf 'NEW-C\n' > r2/f1; printf 'keep\n' > r2/f2
ts=$(( $(date +%s) - 100000 )); touch -d @$ts r1/f1 r1/f2
touch -d @$ts r2/f2                     # same size+content+mtime
rc=0
rsync -a --link-dest "$T/r1" --mkpath r2/ snap1 < /dev/null
test "$(stat -c '%h' snap1/f2)" = 2 || { echo "FAIL: f2 must be linked"; rc=1; }
test "$(stat -c '%h' snap1/f1)" = 1 || { echo "FAIL: f1 must be rewritten"; rc=1; }
test "$(cat snap1/f1 2>/dev/null)" = 'NEW-C' || { echo "FAIL: new content missing"; rc=1; }
out=$(rsync -a -n --link-dest "$T/r1" r2/ snap2 2>&1 </dev/null | grep -c 'does not exist' || true)
test -n "$out" -a "$out" = 0 || { echo "FAIL: abs link-dest must exist"; rc=1; }
echo "recipe4 rc=$rc"; exit $rc
```

### Recipe: backup flags and the eaten-backup hazard

```bash
set -eu
T=$(mktemp -d); cd "$T"
mkdir -p s d && printf 'ORIGINAL\n' > s/f1 && cp s/f1 d/f1
rc=0
printf 'NEW\n' > s/f1
rsync -a -b s/ d/ < /dev/null; test -f d/f1~ || { echo "FAIL: -b suffix"; rc=1; }
rsync -a --delete s/ d/ < /dev/null
test ! -f d/f1~ || { echo "FAIL: plain --delete should remove f1~ (documented hazard)"; rc=1; }
printf 'NEW2\n' > s/f1
rsync -a --delete -b --backup-dir bak s/ d/ < /dev/null
test -f d/bak/f1 || { echo "FAIL: bak content"; rc=1; }
test -d d/bak || { echo "FAIL: relative bak resolves inside dest (documented)"; rc=1; }
rsync -a --delete --exclude 'bak*' s/ d/ < /dev/null
test -d d/bak || { echo "FAIL: exclude must protect bak"; rc=1; }
echo "recipe5 rc=$rc"; exit $rc
```

### Recipe: exit-code battery (ssh-independent triggers)

```bash
set -eu
T=$(mktemp -d); cd "$T"
mkdir -p s d && printf 'x\n' > s/f
rc=0
rsync -a s/ d/ < /dev/null || { echo "FAIL: clean sync"; rc=1; }
r1=0; rsync -a /definitely/not/here d1 < /dev/null 2>/dev/null || r1=$?
test "$r1" = 23 || { echo "FAIL: missing src rc (got $r1)"; rc=1; }
r2=0; rsync --bogus-flag a b < /dev/null 2>/dev/null || r2=$?
test "$r2" = 1 || { echo "FAIL: unknown option rc (got $r2)"; rc=1; }
r3=0; rsync -a s/ no/parent < /dev/null 2>/dev/null || r3=$?
test "$r3" = 11 || { echo "FAIL: missing parent rc (got $r3)"; rc=1; }
echo "recipe6 rc=$rc"; exit $rc
```
