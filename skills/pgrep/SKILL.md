---
name: pgrep
description: "Use when a task needs to find processes from scripts (and to end them with sibling pkill): the exit ladder (0 matched, 1 none, 2 usage/regex), -f/-x/-i shapes, -l/-a/-o/-n/-w/-P/-s/-u/-G selectors, -c counts, the 15-char comm truncation, empty-pattern pgrep counting everything while an empty-pattern or inverse pkill would signal everything, and source-derived signal laws (default SIGTERM, self-excluded) marked not live-measured here. Measured live on procps-ng 4.0.4, read-only probes only."
version: 1.0.0
author: Hasan Albehadili (h190k; original)
license: MIT
---

# pgrep + pkill — process lookup laws and the signal footguns

`pgrep` finds processes by pattern and attributes; `pkill` (same suite, procps-ng) signals what
pgrep would list — which is exactly why its sharp edges matter more. This skill's listings are
read-only measurements on procps-ng `4.0.4` (Ubuntu noble); the *signal path* was verified from
the shipped source only and is marked **not live-measured** — see the safety note at the end.

## Install and invocation basics

- Ships with procps (Ubuntu: procps package). `pgrep --version` → stdout rc 0
  (`pgrep from procps-ng 4.0.4`); `pkill --version` names pkill identically.
- **No pattern at all → exit 2** with `pgrep: no matching criteria specified` (+ twin for pkill)
  on stderr. One pattern only: two patterns → exit 2
  (`pgrep/pkill: only one pattern can be provided`).
- **Bad regex → exit 2 before anything matches**: `pkill "a[("` →
  `regex error: Unmatched [, [^, [:, [., or [=`.
- Unknown option (-Z) / missing option value (-G) → exit 2 with the usage block on stderr
  (several usage lines; first line names the problem).
- **No match → exit 1**, silent (list/print modes). With **-c** the count prints (`0`) with
  exit 1.

## Exit-code ladder and the no-match family

| rc | meaning | measured |
| --- | --- | --- |
| 0 | matches found (and for pkill: the signal path ran) | `pgrep -c ""` → 443 |
| 1 | nothing matched (or count 0) | `pgrep PGREP92NOTHERE`, `pkill PGREP92NOTHERE` |
| 2 | usage error / bad regex / unknown signal | `pgrep -Z`, `pkill --signal NOSUCHSIG TAG` |

- Unknown signal name (`--signal NOSUCHSIG`) is validated **before** selection → exit 2
  `Unknown signal "NOSUCHSIG"` even when the pattern would have matched nothing.
- `-l` on a no-match → exit 1, no output.

## Matching shapes

- Default pattern = ERE on the **process name (comm)** with a **15-character truncation law**:
  names are compared against the truncated comm, so a 16+ char name never matches by name —
  pgrep warns `pattern that searches for process name longer than 15 characters will result in
  zero matches` and points at `-f`. `-x` anchors the regex but still against comm
  (`-x 'ba.*'` behaves like `-x bash` under anchoring: 5 matches, equal to `-x bash`).
- **-f matches the full command line** — the fix for long names and for matching
  subcommands (`-f 'bash -c'`). It also silences the 15-char warning by construction.
- **-i** ignores case (`pgrep -c -i BASH` == `-x bash` family count); **-w** counts threads
  too (`-l -w -f python` surfaces gmain/worker TIDs, not just TGIDs).
- `-a` lists PID + full command line (kernel workers print as `[kworker/R-slub_flushwq]`).
- `-o` oldest / `-n` newest match (measured on stable fixtures in run 92);
  `-s 0` selects your **own login session** (`pgrep -c -s 0` = 2); `-P PPID` children by
  parent (`pgrep -P 1 -c` → 41), `--ppid` list variant; `-u root` euid, `-G 0` egid.
- Runstate filters: `-r R|-r S` (state letters); an impossible state yields rc 1/count 0.
- **Empty pattern is legal for pgrep and means ALL**: `pgrep -c ""` → 443 (read-only; the
  pkill twin of this is the footgun at the end).
- Zombies match by default on 4.0.4 — no default runstate filter (source-derived,
  pgrep.c has none; not separately live-measured).
- `-L` without `-F` is a usage error: `pgrep: -L without -F makes no sense`, exit 2.

## Output and count modes

- Default prints one PID per line (rc 0). `-l` = PID + name; `-a` = PID + full argv;
  `-d STR` sets the delimiter (single matches never show the custom delimiter — 15/16-char law
  pairs, measured in run 92's fixture bank).
- `-c` prints a count (works with every selector; with `-c` and no match the count `0` prints
  and rc is 1).
- `-p PIDs,...` restricts to an explicit pid list; `-F pidfile` reads the list from a file
  (missing pidfile → usage-family error; `-L` is pkill's list-name companion to `-F`).

## pkill — what the signal path does (source-derived; not live-measured)

- procps `pkill` = pgrep selection plus `kill()`: **default SIGTERM(15)**; the signal may be
  given as `pkill -TERM …` / `pkill -9 …` (first-argument form) or `--signal` (long form);
  `-q` queues a sigval with real-time signals (usage); `-e` (`--echo`) prints the PIDs it
  signals (the dry-run-adjacent aid for review before running live).
- **pgrep/pkill never signal themselves** — the selection excludes the caller (kill_ourself
  guard in pgrep.c) ; ancestors are matched unless `--ignore-ancestors`.
- No match → exit 1 and no signal reaches anything (measured: `pkill PGREP92NOTHERE` = rc 1,
  silent) — the only pkill invocations that are side-effect-free are the no-match and the
  usage-error families.

## The footguns agents actually hit

- **An empty or over-broad pattern signals every matching process on the box**: `pkill ''` /
  `pkill -v somename` / `pkill sleep` have destroyed desktop sessions (measured the pgrep side:
  `pgrep -c ""` = 443 — every one of those is what the pkill twin would TERM, including
  gnome-shell, Xorg and your agent's own parents). Rules that keep scripts alive:
  1. Never signal by pattern on a live system without a uniquely-tagged target you just spawned.
  2. Prefer `pgrep -l <pattern>` first, review the list, then `kill` the exact PIDs you decided on.
  3. Empty patterns and inverse matching (`-v`) are off-limits for pkill outside disposable
     isolation (PID namespaces/containers).
  4. `-e` first: `pkill -e <unique-tag>` shows the would-be targets.
- On machines where you test, isolated namespaces (`unshare --pid --fork --mount-proc`) or
  containers with their own PID namespace contain exactly the two classes above when the host
  has that capability (absent on this measured host → the signal path here is documented from
  source, not executed).
