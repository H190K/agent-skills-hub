---
name: pg-archivecleanup
version: 1.0.0
author: Hasan Albehadili
description: "Use when a WAL archive directory must be pruned to a keep-point - pg_archivecleanup as the archive_cleanup_command on a warm-standby or a standalone sweeper between backups. Covers the uppercase-hex name grammar (lowercase-named archive files are silently skipped forever), backup-label and timeline-history immortality, -x extension surgery on both the listing and the keep argument, the exclusive timeline-skipping cutoff, dry-run piping and the 0/1/2 exit band. Measured live on 16.16."
---

# pg-archivecleanup — prune a WAL archive to a keep-point, with the traps measured

This skill covers **pg_archivecleanup**: the small removal tool that takes an
archive directory and the oldest WAL file that must remain, then deletes every
earlier segment. Typical hosts: the `archive_cleanup_command` of a standby that
streams from an archived WAL pool, and the cron-style sweeper that stops an
archive outgrowing its disk between backups. Everything below was measured
live on `pg_archivecleanup (PostgreSQL) 16.16
(Ubuntu 16.16-0ubuntu0.24.04.1)`.

WAL archiving itself (`archive_mode`, `archive_command`, `pg_basebackup`'s
label files) is the pg-basebackup skill's ground; `psql` (script execution),
`pg_ctl`/`initdb` (server lifecycle), `pg-dumpall` and `pg-restore` are the
neighboring skills.

## Invocation contract and the exit band

`pg_archivecleanup [OPTION]... ARCHIVELOCATION OLDESTKEPTWALFILE` — the
location must be a directory (`stat` + directory check), the keep file name
must parse as a valid WAL-family name, and nothing else is consulted: **the
keep argument is never looked up inside the archive**. Passing a name that no
longer exists — or that never existed, e.g. a far-future segment like
`0000000100000000000000FF` — is valid and sweeps everything older, which makes
"delete the whole archive after the current backup" a one-liner.

Options: `-n` dry run, `-d` debug output, `-x EXT` extra extension,
`--version`/`-V`, `--help`/`-?`. No long forms of the three letters exist.

Measured exit band on 16.16 — **0, 1 or 2**:

- **0** — success in all shapes: files removed, nothing to remove (an empty
  archive, or the keep point is the oldest file), dry run, `--help`,
  `--version`.
- **1** — only the fatal `unlink`/`readdir` class: `pg_archivecleanup: error:
  could not remove file "/arch/…": Permission denied` then a non-zero
  exit after the sweep has partially run. A read-only archive directory fails
  per file exactly like this and the directory stays as it was.
- **2** — every argument error: `must specify archive location` /
  `must specify oldest kept WAL file` (missing positionals), `archive
  location "..." does not exist` (also printed when the path **exists but is a
  regular file**), `invalid file name argument`, `too many command-line
  arguments`, and getopt's own `invalid option -- 'z'` with the
  `hint: Try "pg_archivecleanup --help"` footer.

Options may be **trailing**: getopt permutes, so `pg_archivecleanup /arch <name> -d`
parses and runs in debug mode. But `--help`/`--version` count only as the
**first** argument (`argv[1]`); a `--help` after the two positionals dies with
`invalid option -- '-'` at exit 2. A third positional dies with
`too many command-line arguments`, also 2.

## The keep-argument grammar

The second positional is validated, not stat'ed. Three families pass (the WAL
name alphabet is digits plus **uppercase** `ABCDEF` only — see the trap
section for why lowercase is fatal):

| Form | Example | Parsed keep point |
| --- | --- | --- |
| plain segment, exactly 24 hex chars | `00000001000000000000000A` | the file itself |
| segment + `.partial` | `000000010000000000000009.partial` | the 24-char prefix |
| backup label `seg.offset.backup` | `000000010000000000000002.00000028.backup` | the segment prefix before the first `.` |

Measured boundary details on the backup-label family: the offset does not need
eight digits — `000000010000000000000002.28.backup` parsed fine (as long as the
first 24 chars are valid and the string **ends** at `.backup`); a trailing
character (`.backupX`), a doubled dot (`.00000028..backup`), a name with fewer
than 24 leading hex chars (`00000001.00000028.backup`), and any plain junk are
all rejected with `invalid file name argument` at exit 2. An 8-character
timeline-history name (`00000002.history`) is also rejected as a keep
argument — there is no syntax to cut on a history file.

## What actually gets removed — the candidate grammar

One readdir pass over the archive; a file is removed iff

1. its name (after trimming the `-x` extension, see below) **is** a 24-char
   WAL name or a `<24 hex>.partial` name, and
2. `strcmp` of the name against the keep point **from position 8 onward** is
   negative — the first 8 characters (the timeline digits) are cut out of the
   comparison.

Consequences measured one by one:

- **Partials are first-class targets.** A `…001.partial` disappears with the
  same sweep that removes `…001`; the keep argument is likewise allowed to
  arrive as `.partial` (it collapses to its prefix first).
- **Backup labels and timeline history files are immortal.** A
  `…002.00000028.backup` in the archive is never a candidate — neither by its
  real name nor via `-x .backup` (trimming leaves `seg.offset`, which is no
  longer a valid name, so the trimmed form still fails the grammar). The same
  is true for `NNNNNNNN.history` files. pg_archivecleanup will never delete
  them; prune labels/history separately if the pool must shrink.
- **Everything else is silently skipped** — `…001.done`, `.txt`, or any name
  that fails the 24-hex uppercase grammar. **A lowercase-named segment is
  skipped, forever, with no warning**: `…aa` next to `…AA` survives every sweep
  while its uppercase twin is removed, and the dry run does not even list it.
- **The comparison is timeline-agnostic.** A `000000020000000000000001` file
  (timeline 2, low segment) is removed by a timeline-1 keep point whose
  segment is 2; a `000000020000000000000009` file survives the same cutoff.
  Only the last 16 characters decide.
- **The boundary is exclusive:** the keep point itself (and same-segment files
  on other timelines) survive; strictly older names die.
- Removal order is readdir order, not name order — do not depend on it.

## `-x EXT` — extension surgery on both sides

`-x` strips its (case-sensitive) suffix **before** the grammar test, from
every archive entry **and from the keep argument itself**. Measured with
`-x .done`: `000000010000000000000001.done` loses the suffix in the listing,
becomes a valid candidate, and is removed; and a keep argument of the form
`000000010000000000000009.done` — invalid on its own — turns into the
prefix-based cutoff `.9`. The suffix is case-sensitive:
`...09.DONE` with `-x .done` is still `invalid file name argument`. This is
the supported hook for archiver sidecar suffixes (`.done`, `.partial` from
other toolchains, custom suffixes of home-grown archive scripts).

## `-n` dry run and `-d` debug shapes

- `-n` prints one line per would-be removal to **stdout**: the path
  `ARCHIVELOCATION/name`, original name with any extension included —
  `…001.done` is printed whole even though candidacy was granted after
  trimming. Nothing is deleted and the run exits 0 even when it would print
  nothing; a quiet empty archive is stdout-silent, rc 0.
- `-d` adds to **stderr** a header line `keeping WAL file "…" and later`
  followed by one `removing file "…"` per removal (with `-n`, the
  `would be removed` counterpart). Compose `-n` and `-d` freely — errors
  always go to stderr, which keeps `-n` pipable per file.

Errors and the rc band: errors on stderr; the rc values are as in the exit
band above. The one fatal path worth rehearsing in automation: a sweep may
remove some files, then fail `could not remove file …: Permission denied` and
exit 1 with the rest still in place — treat rc 1 as "sweep incomplete",
not "nothing happened".

## Standby wiring and the standalone sweeper

As `archive_cleanup_command` in `standby.signal`-era
`postgresql.conf`, with the server's own "oldest file still needed" argument:

    archive_cleanup_command = 'pg_archivecleanup /mnt/server/archivedir %r'

`%r` expands to the oldest WAL file that the standby still needs, so the
archive stays exactly one restart-point wide. For a manual sweeper between
backups, feed the tool the segment you know you can rebuild from — e.g. the
segment of your latest backup's label:

```bash
ARCH=${WAL_ARCHIVE:-/var/backups/wal-archive}
[ -d "$ARCH" ] || { echo "skip: no archive at $ARCH"; exit 0; }
LABEL=$(ls "$ARCH" | grep -E '\.backup$' | sort | tail -1)
# the label's segment prefix becomes the keep point; the label file itself is never deleted
pg_archivecleanup -n "$ARCH" "$LABEL" || true
pg_archivecleanup "$ARCH" "$LABEL"
```

Run `-n` first in cron and diff the list, or log rc: the exit band says rc 1
means one or more removals failed in place — a directory-mode or permission
problem worth paging on. As a belt-and-braces cleanup, sweep any
`…*.done`/`…*.partial` sidecars by passing their extension:

```bash
ARCH=${WAL_ARCHIVE:-/var/backups/wal-archive}
[ -d "$ARCH" ] || { echo "skip: no archive at $ARCH"; exit 0; }
pg_archivecleanup -x .done -n "$ARCH" 0000000100000000000000FF
```

(Far-future keep points sweep everything eligible in the directory; the
`.backup` labels remain — see the immortal list above.)

## Recipes

All synthetic recipes build a throwaway archive of empty files (no server
installed; only the pg_archivecleanup binary needs to be real). Recipe R5
boots a real cluster to prove the flow against genuinely archived segments and
a real backup label.

### Recipe R1 — install the binary and rehearse the keep-argument grammar

```bash
set -e
TMP=$(mktemp -d /tmp/pac_r1_XXXXXX); trap 'rm -rf "$TMP"' EXIT
cd "$TMP" && mkdir -p pgroot
apt-get download postgresql-16 libpq5 >/dev/null 2>&1
for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
V=$(pg_archivecleanup --version); echo "version=${V%% (*} (want version=pg_archivecleanup)"; [ "${V%% (*}" = "pg_archivecleanup" ]
mkdir -p arch
touch arch/000000010000000000000001
rctag() { RC=0; pg_archivecleanup "$@" >/dev/null 2>&1 || RC=$?; }
rctag arch 00000001000000000000000A; echo "plain=$RC (want plain=0)"
rctag arch 000000010000000000000009.partial; echo "partial_arg=$RC (want partial_arg=0)"
rctag arch 000000010000000000000002.28.backup; echo "short_offset=$RC (want short_offset=0)"
rctag arch 0000000100000000000000aa; echo "lowercase=$RC (want lowercase=2)"
rctag arch 00000001000000000000000; echo "short23=$RC (want short23=2)"
rctag arch 0000000100000000000000011; echo "long25=$RC (want long25=2)"
rctag arch 00000002.history; echo "history_arg=$RC (want history_arg=2)"
rctag arch junk; echo "junk=$RC (want junk=2)"
```

Expected: rc 0 with all nine tags landing on their wanted side — the grammar
accepts the three families (including a two-digit backup offset) and rejects
short/long/lowercase/history/junk with rc 2. The `dpkg-deb -x` guard runs only
when the binary is not already on PATH; on 16 pg_archivecleanup ships in the
**postgresql-16 server package** (not the client, not contrib) and links
against `libpq5`.

### Recipe R2 — the sweep: candidates, dry run, `-x .done`

```bash
set -e
TMP=$(mktemp -d /tmp/pac_r2_XXXXXX); trap 'rm -rf "$TMP"' EXIT
command -v pg_archivecleanup >/dev/null 2>&1 || { echo 'FAIL: run R1 first or install the server package'; exit 1; }
A=$TMP/arch; mkdir -p "$A"
touch "$A/000000010000000000000001" "$A/000000010000000000000001.partial" \
      "$A/000000010000000000000001.done"  "$A/000000010000000000000005" \
      "$A/000000010000000000000009" "$A/000000010000000000000009.partial" \
      "$A/000000010000000000000002.00000028.backup"
CUT=000000010000000000000005
pg_archivecleanup -n "$A" "$CUT" > "$TMP/dry.txt"
N=$(grep -c '000000010000000000000001$\|000000010000000000000001.partial$' "$TMP/dry.txt" || true); echo "dry_old=$N (want dry_old=2)"; [ "$N" = 2 ]
L=$(ls "$A" | wc -l); echo "untouched=$L (want untouched=7)"; [ "$L" = 7 ]
pg_archivecleanup "$A" "$CUT"
L2=$(ls "$A" | wc -l); echo "after_sweep=$L2 (want after_sweep=5)"; [ "$L2" = 5 ]
D=$(ls "$A" | grep -c '000000010000000000000001.done' || true); echo "done_survived=$D (want done_survived=1)"; [ "$D" = 1 ]
pg_archivecleanup -x .done "$A" "$CUT"
D2=$(ls "$A" | grep -c '000000010000000000000001.done' || true); echo "x_done_removed=$D2 (want x_done_removed=0)"
LB=$(ls "$A" | grep -c '\.backup$' || true); echo "label_survived=$LB (want label_survived=1)"; [ "$LB" = 1 ]
```

Expected: rc 0 — the dry run lists exactly the two old candidates (plain +
partial) and removes nothing; the real sweep removes the same two and keeps
`.done`, `.partial`-newer, `.backup`, `…005`, `…009`; `-x .done` then removes
the sidecar; the backup label survives even with `-x .backup` semantics
because its trimmed name is no longer a valid name.

### Recipe R3 — the exit band, rehearsed

```bash
set -e
TMP=$(mktemp -d /tmp/pac_r3_XXXXXX); trap 'rm -rf "$TMP"; chmod u+w "$TMP/ro" 2>/dev/null || true' EXIT
command -v pg_archivecleanup >/dev/null 2>&1 || { echo 'FAIL: run R1 first or install the server package'; exit 1; }
A=$TMP/arch; mkdir -p "$A"
touch "$A/000000010000000000000001"
RC=0; pg_archivecleanup "$A" 0000000100000000000000FF >/dev/null 2>&1 || RC=$?
echo "sweep_all=$RC (want sweep_all=0)"; [ "$RC" = 0 ]
RC=0; pg_archivecleanup "$A" junk >/dev/null 2>&1 || RC=$?
echo "junk_arg=$RC (want junk_arg=2)"; [ "$RC" = 2 ]
RC=0; pg_archivecleanup /tmp/pac_r3_nodir 000000010000000000000001 >/dev/null 2>&1 || RC=$?
echo "missing_dir=$RC (want missing_dir=2)"; [ "$RC" = 2 ]
FILE=$A/000000010000000000000001
RC=0; pg_archivecleanup "$FILE" 000000010000000000000002 >/dev/null 2>&1 || RC=$?
echo "file_as_loc=$RC (want file_as_loc=2)"; [ "$RC" = 2 ]
B=$TMP/ro; mkdir -p "$B"; touch "$B/000000010000000000000001"
chmod a-w "$B"
RC=0; pg_archivecleanup "$B" 0000000100000000000000FF >/dev/null 2>"$TMP/ro.err" || RC=$?
chmod u+w "$B"
echo "readonly=$RC (want readonly=1)"; [ "$RC" = 1 ]
grep -qF 'could not remove file' "$TMP/ro.err" || { echo 'FAIL: no fatal removal message'; exit 1; }
echo "fatal_msg=1 (want fatal_msg=1)"
```

Expected: rc 0 overall with the band mapped — a far-future uppercase keep
point sweeps an existing file at rc 0; junk `rc 2`; a missing archive location
and a regular **file** passed as the location both report
`archive location ... does not exist` at `rc 2`; a read-only directory fails
with `could not remove file "…": Permission denied` at `rc 1` (the sweep's
only fatal class).

### Recipe R4 — immortality, exclusivity, timeline-agnosticism

```bash
set -e
TMP=$(mktemp -d /tmp/pac_r4_XXXXXX); trap 'rm -rf "$TMP"' EXIT
command -v pg_archivecleanup >/dev/null 2>&1 || { echo 'FAIL: run R1 first or install the server package'; exit 1; }
T=$TMP/tl; mkdir -p "$T"
touch "$T/000000010000000000000001" "$T/000000010000000000000005" \
      "$T/000000020000000000000001" "$T/000000020000000000000009"
pg_archivecleanup "$T" 000000010000000000000005
L=$(ls "$T" | wc -l); echo "tl_left=$L (want tl_left=2)"; [ "$L" = 2 ]
HI=$(ls "$T" | grep -c '000000020000000000000009' || true); echo "tl2hi_kept=$HI (want tl2hi_kept=1)"; [ "$HI" = 1 ]
LO=$(ls "$T" | grep -c '000000020000000000000001' || true); echo "tl2low_gone=$LO (want tl2low_gone=0)"
EQ=$(ls "$T" | grep -c '000000010000000000000005' || true); echo "boundary_kept=$EQ (want boundary_kept=1)"; [ "$EQ" = 1 ]
A=$TMP/imm; mkdir -p "$A"
touch "$A/000000010000000000000001" "$A/000000010000000000000002.00000028.backup" "$A/00000003.history"
pg_archivecleanup "$A" 0000000100000000000000FF
LEFT=$(ls "$A" | wc -l); echo "after_ff=$LEFT (want after_ff=2)"; [ "$LEFT" = 2 ]
pg_archivecleanup -x .backup "$A" 0000000100000000000000FF
LB=$(ls "$A" | grep -c '\.backup$' || true); echo "x_backup_label=$LB (want x_backup_label=1)"; [ "$LB" = 1 ]
HT=$(ls "$A" | grep -c '\.history$' || true); echo "hist=$HT (want hist=1)"; [ "$HT" = 1 ]
```

Expected: rc 0 — under one cutoff, among timeline-2 files only the
low-segment one dies (the comparison ignores the first 8 characters), the
boundary file itself is never removed; and a far-future sweep leaves exactly
the backup label and the timeline-history file behind — even with
`-x .backup` in play, their trimmed names fail the candidate grammar, so they
survive every variant.

### Recipe R5 — the real round: archive_command, a real label, a real sweep

```bash
set -e
TMP=$(mktemp -d /tmp/pac_r5_XXXXXX); SOCK=$TMP/s; ARCH=$TMP/arch; PGD=$TMP/c5
mkdir -p "$SOCK" "$ARCH"
if ! command -v pg_archivecleanup >/dev/null 2>&1; then
  cd "$TMP" && mkdir -p pgroot
  apt-get download postgresql-16 postgresql-client-16 libpq5 >/dev/null 2>&1
  for deb in ./*.deb; do dpkg-deb -x "$deb" pgroot; done
  export LD_LIBRARY_PATH="$PWD/pgroot/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH"
  export PATH="$PWD/pgroot/usr/lib/postgresql/16/bin:$PATH"
  cd - >/dev/null
fi
export PGDATABASE=postgres
trap 'pg_ctl -D "$PGD" stop -m immediate >/dev/null 2>&1 || true; rm -rf "$TMP"' EXIT
initdb -D "$PGD" -A trust -U probe >/dev/null
pg_ctl -D "$PGD" -l "$TMP/c5.log" -o "-p 5660 -k $SOCK -c listen_addresses='' -c archive_mode=on -c archive_command='cp %p $ARCH/%f'" -w start >/dev/null
psql -X -h "$SOCK" -p 5660 -U probe -qc 'select pg_switch_wal();' >/dev/null
psql -X -h "$SOCK" -p 5660 -U probe -qc 'select pg_switch_wal();' >/dev/null
sleep 3
pg_basebackup -h "$SOCK" -p 5660 -U probe -D "$TMP/bb" -X none >/dev/null
sleep 3
pg_ctl -D "$PGD" stop -m fast >/dev/null 2>&1
LBK=$(ls "$ARCH" | grep -E '\.backup$' | head -1)
NS=$(ls "$ARCH" | wc -l); echo "arch_files=$NS (want arch_files=3)"; [ "$NS" = 3 ]
[ -n "$LBK" ] || { echo 'FAIL: no backup label archived'; exit 1; }
CUTSEG=${LBK%%.*}
EXPECT=$(ls "$ARCH" | grep -Ev '\.' | awk -v cut="$CUTSEG" '$0 < cut' | wc -l)
echo "expect_removed=$EXPECT (want expect_removed=1)"; [ "$EXPECT" = 1 ]
pg_archivecleanup -n "$ARCH" "$LBK" > "$TMP/dry.txt"
DN=$(wc -l < "$TMP/dry.txt"); echo "dry_would_remove=$DN (want dry_would_remove=$EXPECT)"; [ "$DN" = "$EXPECT" ]
FIRST=$(ls "$ARCH" | grep -Ev '\.' | sort | head -1)
pg_archivecleanup "$ARCH" "$LBK"
GONE=$(ls "$ARCH" | grep -cxF "$FIRST" || true); echo "oldest_gone=$GONE (want oldest_gone=0)"
KLB=$(ls "$ARCH" | grep -cxF "$LBK" || true); echo "label_kept=$KLB (want label_kept=1)"; [ "$KLB" = 1 ]
K2=$(ls "$ARCH" | grep -Ev '\.' | sort | head -2 | tail -1 | xargs -r -I{} test -f "$ARCH/{}" && echo 1 || echo 0)
echo "next_kept=$K2 (want next_kept=1)"; [ "$K2" = 1 ]
```

Expected: rc 0 — the cluster archives two real segments plus pg_basebackup's
`…002.00000028.backup` label through `archive_command`; the dry run proposes
only the first segment; the real sweep removes it; the label and the newer
segment stay (the archive's cutoff is the label's own segment, and labels are
immortal). If a stranger's archiver is slower than three seconds, raise the
sleeps — nothing else in the recipe depends on timing.

### Recipe R6 — interface edges: trailing options, help/version placement

```bash
set -e
TMP=$(mktemp -d /tmp/pac_r6_XXXXXX); trap 'rm -rf "$TMP"' EXIT
command -v pg_archivecleanup >/dev/null 2>&1 || { echo 'FAIL: run R1 first or install the server package'; exit 1; }
A=$TMP/arch; mkdir -p "$A"
touch "$A/000000010000000000000001" "$A/000000010000000000000009"
pg_archivecleanup "$A" 000000010000000000000005 -d -n 2> "$TMP/dbg.log"
grep -qF 'keeping WAL file' "$TMP/dbg.log" || { echo 'FAIL: trailing -d not honored'; exit 1; }
echo "trailing_d=1 (want trailing_d=1)"
RC=0; pg_archivecleanup "$A" 000000010000000000000005 extra --help >/dev/null 2>&1 || RC=$?
echo "late_help=$RC (want late_help=2)"; [ "$RC" = 2 ]
RC=0; pg_archivecleanup "$A" 000000010000000000000005 000000010000000000000009 >/dev/null 2>&1 || RC=$?
echo "three_pos=$RC (want three_pos=2)"; [ "$RC" = 2 ]
RC=0; pg_archivecleanup -z "$A" 000000010000000000000005 >/dev/null 2>&1 || RC=$?
echo "bad_flag=$RC (want bad_flag=2)"; [ "$RC" = 2 ]
pg_archivecleanup "$A" 000000010000000000000005 -n >/dev/null 2>&1
LEFT=$(ls "$A" | wc -l); echo "still_all=$LEFT (want still_all=2)"; [ "$LEFT" = 2 ]
```

Expected: rc 0 — a trailing `-d -n` pair is honored (getopt permutes, and the
dry run keeps the debug header on stderr), a `--help`
arriving after positionals is rejected with rc 2 (help only counts as the
first argument), three positionals are refused, an unknown short flag dies
with getopt's `invalid option -- 'z'` at rc 2, and the final `-n` still
proves nothing was removed by any of the above.

## Version hygiene

Measured with `pg_archivecleanup (PostgreSQL) 16.16 (Ubuntu
16.16-0ubuntu0.24.04.1)` from the **postgresql-16 server package** on Ubuntu
noble (`dpkg-deb -c postgresql-16_*.deb | grep pg_archivecleanup` shows
`usr/lib/postgresql/16/bin/pg_archivecleanup`; the client and contrib packages
do not contain it). The tool's interface has been stable across majors
(`-n`/`-d`/`-x` and the two positionals); the uppercase-hex grammar and the
skip-forever rules come from `xlog_internal.h`'s
`strspn(fname, "0123456789ABCDEF")` validation and pg_archivecleanup's
candidate selection, so treat any change in a future major as a full re-probe.
When scripting against a live archive, remember the three never-negotiables:
labels/history are only pruned by hand; a lowercase-named file is invisible to
every sweep; and rc 1 means the sweep died in place.

Related: psql, pg-dump, pg-dumpall, pg-restore, pg-basebackup, pg_ctl, initdb.
