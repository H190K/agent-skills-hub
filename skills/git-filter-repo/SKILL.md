---
name: git-filter-repo
version: 1.0.0
author: H190K
license: MIT
platforms: [linux, macos, windows]
description: "Rewrite git history with git-filter-repo — strip secrets or leaked files from every commit, scrub commit and tag messages, split a subdirectory into its own repo, or drop blobs by size or id. Covers the fresh-clone refusal with its measured reason lines, --replace-text syntax with the rule-order consumption trap, the .git/filter-repo audit artifacts, message hash-remapping, and origin-removal including after crashed runs. Measured live on git-filter-repo 2.47.0."
---

# git-filter-repo — history rewriting behind a freshness gate, measured

`git-filter-repo` (by Elijah Newren) does whole-history rewrites: delete a file, a
secret, or a directory from every commit, scrub messages, split a subdirectory into its
own repo, or prune empty commits. It is the tool the git project itself now recommends
over `git filter-branch`. Rewrites change commit hashes and prune reflogs and old
objects immediately — run it on a clone, and treat the freshness gate below as the
safety system it is. To find what needs scrubbing, scan with the `gitleaks` skill first;
this skill is the removal half of that workflow.

Facts here are measured on git-filter-repo 2.47.0 (PyPI wheel) with git 2.43.0,
python3.14, on Linux.

## Install and call it by its real name

Prerequisites: git >= 2.36.0, python3 >= 3.6. The PyPI wheel has no dependencies:

```bash
python3 -m pip install git-filter-repo        # system, user, or a venv
```

Measured entry points on the 2.47.0 wheel — the script is `git-filter-repo`, not
`filter-repo`:

- `python3 -m git_filter_repo ...` — always works, no PATH questions.
- `git-filter-repo ...` — the console script pip installs into `<venv>/bin/`.
- `git filter-repo ...` — git passthrough: git searches `PATH` for `git-filter-repo`,
  so a venv install is only reachable with the venv activated (or its `bin/` on PATH).
- A bare `filter-repo` binary does not exist from the wheel (rc 127 if you try).
- `--version` does not print the package version — it prints a 12-hex build id
  (`a40bce548d2c` on this wheel). Get the semver from `pip show git-filter-repo`.

## The freshness gate is the first wall

Any rewriting run refuses unless the repo looks like a fresh clone, rc 1:

```
Aborting: Refusing to destructively overwrite repo history since
this does not look like a fresh clone.
  (expected at most one entry in the reflog for HEAD)
Please operate on a fresh clone instead.  If you want to proceed
anyway, use --force.
```

The parenthesised line names the tripped condition. Measured reasons:

- `(expected at most one entry in the reflog for HEAD)` — you have worked in the repo
  (each commit adds a reflog entry; a fresh clone has exactly one).
- `(you have untracked changes)` / `(you have unstaged changes)` — even on a true fresh
  clone. An untracked rules file or `.mailmap` inside the clone is enough to refuse.
- `(refs/heads/main exists, but refs/remotes/origin/main not found)` — the repo is in a
  half-rewritten state (see crash fallout below).

The refusal also prints a remedy note for local clones: *"when cloning local
repositories, you need to pass `--no-local` to `git clone` to avoid this issue"*. Our
clean local-path clones passed the gate unchanged, but follow that note when it prints.

- The gate applies to `--dry-run` too. Only `--analyze` / `--report-dir` bypass it.
- `--force` (`-f`) switches the gate off. The help is honest that the rewrite then
  "includes immediate pruning of reflogs and old objects" — irreversible by design.
- After a successful full rewrite the reflog is empty, so a *second* run passes the gate
  without `--force`. On 2.47.0 nothing refuses reruns: the `.git/filter-repo/already_ran`
  marker is advisory. Check `commit-map` before any second run instead of trusting
  the gate to stop you.
- Honest ways through the gate: `git clone` the repo and rewrite the clone, or use
  `--source`/`--target` copy-filter mode (below).

## Remove file content across history: --replace-text

Rules file: one expression per line; default replacement is the literal `***REMOVED***`:

```
FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef            bare line: literal text, default replacement
SECRET2=bare-default-value                           literal==>replacement
literal:plain text==>replacement                     explicit literal (the default style)
regex:FAKE-[A-Z]+-[A-Z-]+-[0-9]*==>SCRUB             python regex over blob bytes
glob:*CREDENTIAL*==>SCRUB                            glob over blob bytes
```

Measured semantics:

- **Rules run in file order, and earlier rules consume their matches.** One run put a
  literal token rule on line 1 and a `regex:` rule for the same text on line 3: the
  regex found nothing. Rule order is semantic; put general rules first.
- Replacements splice at the match position inside the remaining text (a regex matching
  a token-minus-suffix left the suffix standing after the replacement).
- Only blob bytes change. Commit messages survive untouched (measured), annotated-tag
  messages survive untouched (measured) — `--replace-message` is the tool for messages.
- A missing expressions file dies with an uncaught Python `FileNotFoundError` traceback,
  rc 1 — not a friendly error.
- Untouched commits keep their original hash (identity rows in `commit-map`).

## Scrub messages: --replace-message and hash remapping

Same expression syntax, applied to commit messages and annotated-tag messages (both
measured). Hash-repair defaults measured on 2.47.0:

- A commit message that references a commit which survives with a **new hash** gets that
  reference rewritten to the new hash, abbreviated to the old reference's length (a
  12-character reference measured 12 out, pointing at the new commit).
- A reference to a commit that was **dropped** is left as-is, and `suboptimal-issues`
  names it: `The reference to the now-nonexistent commit hash (or a substring thereof)
  was left as-is in any commit messages`, followed by the reference (`b'14ebdf8214c4'`
  style). Always read that file after a filtering run.
- Shas quoted inside file **contents** are never remapped: a documentation file kept the
  old 12-character sha after the referenced commit was rewritten.
- `--preserve-commit-hashes` turns message hash-remapping off.

## Choose what history survives: path filters

- `--path a/ --path b` — union of paths to KEEP; multiple flags allowed.
- `--invert-paths` — flip the list into a drop-list. `git filter-repo --path
  secrets.env --invert-paths` is the "remove this file from history" flow.
- `--path-glob`, `--path-regex`, `--use-base-name` — matcher variants.
  `--use-base-name` matches on the file's basename only (basename `config.env` kept
  `data/config.env`); it is documented as incompatible with `--path-rename` and with
  directory matching.
- Renames are NOT followed by the matchers — a file that moved needs both paths listed.
- Glob semantics measured: `src/*.py` kept `src/app.py`, `docs/*` kept `docs/g.md`, but
  `src/**/*.py` matched nothing (needs a component between the slashes).
- `--path-rename OLD:NEW` renames while filtering; do not rely on a rename to select
  what to filter — pair it with a `--path`/matcher.
- `--strip-blobs-bigger-than 5M` — oversized blobs vanish from history (a 5 KB blob
  gone at a `1K` threshold; the file is dropped from the tree, not stubbed).
- `--strip-blobs-with-ids ids.txt` — drop exact blobs (`git rev-parse HEAD:file`
  gives the ids). Measured: the named blob disappeared from the tree.

## Split a subdirectory into its own repo

```bash
git filter-repo --subdirectory-filter src
```

Measured: the tree at HEAD becomes the subdirectory content (`app.py` at the repo
root), and commits that never touched `src/` are pruned — including the old root README
commit. Sharp edges measured on a two-branch, three-tag fixture:

- A branch whose filtered history is empty is **deleted** (a docs-only branch died), and
  its tag died with it (`docs-tag` gone from `refs/tags`).
- Tags on surviving commits stay and are rewritten to the new targets.
- The deleted refs still appear in `ref-map` — read it to see what the split took.

`--to-subdirectory-filter DIR` is the inverse: everything moves under `DIR/` (measured
a previously-flat tree landing under `pkg/`). Combine with `--tag-rename ':pkg-'` to
prefix tag names — measured `v1` became `pkg-v1`; either side of the colon may be empty.

## Empty commits: the prune matrix

Measured on a history [base, change-in-dropped-dir, kept-change, hand-empty, docs] after
dropping that directory:

- `--prune-empty=auto` (the default): 4 commits remain — a commit that *becomes* empty
  is pruned; an originally-empty commit is kept.
- `--prune-empty=never`: 5 commits — nothing pruned.
- `--prune-empty=always`: 3 commits — the originally-empty one also goes.

`--prune-degenerate` (auto default) prunes merge commits that become degenerate;
`--no-ff` shields first-parent merges from that pruning.

## origin is deleted — including after a crash

Every full (non-partial) rewrite ends with the measured notice:

```
NOTICE: Removing 'origin' remote; see 'Why is my origin removed?'
        in the manual if you want to push back there.
        (was /path/to/the/origin/repo)
```

- Remote-tracking refs `refs/remotes/origin/*` are rewritten into local `refs/heads/*`
  (a cloned `side` branch reappeared as a local branch), and reflogs are emptied.
- **A crashed run still deletes origin.** A failing callback produced rc 1 with the tree
  untouched — and no origin remote left behind. Plan the re-add every time.
- To push the rewritten history: `git remote add origin <url>`, then force-push all
  rewritten refs (`git push --force --all && git push --force --tags`).
- `--partial`, `--refs`, `--source/--target`, and `--sensitive-data-removal` keep origin.
- `--sensitive-data-removal` (alias `--sdr`) is the secrets-cleanup preset: it first
  fetches everything from origin (`git fetch -q --prune --update-head-ok --refmap ""
  origin +refs/*:refs/*` measured in its output) so no remote-tracking ref can keep the
  secret alive, rewrites, and leaves origin configured for the force-push back. It
  writes `.git/filter-repo/sensitive_data_removal` (an empty marker file on this build).
  `--no-fetch` skips the fetch.

## Crash fallout, and the crashed-repo retry refusal

A callback failure mid-stream crashes the run: rc 1, a python traceback in stderr, the
tree untouched, a crash report at `.git/fast_import_crash_<pid>`, and origin already
removed. The next attempt refuses with the heads-without-remotes reason line above,
because partially imported refs make the repo "not fresh". Fix: `--force` (after
eyeballing the history), or re-clone.

## Copy-filter mode: --source / --target

```bash
git filter-repo --source old-repo --target new-repo --path src/
```

Reads `--source` and writes the filtered result into `--target`, touching neither's
checkout semantics: measured it needs **no** `--force` even with a non-fresh source,
left the source byte-identical, and implies `--partial`. The safe default when a repo
is not in a clonable state.

## Partials keep the old world: --partial and --refs

- `--refs main` rewrites only that ref: other branches and tags keep their old history
  (a measured tag stayed on its pre-rewrite commit), and origin stays configured.
  Old and new history then coexist — that mixing is the documented partial risk; audit
  with `commit-map`/`ref-map`.
- `--partial` (also implied by `--source/--target`) makes refname rewrites *additive*:
  measured `--force --partial --tag-rename v:rel-` produced `rel-1` **and** kept `v1`.

## Callbacks: python one-liners over the export stream

Families: `--blob-callback`, `--commit-callback`, `--message-callback`, `--name-callback`,
`--email-callback`, `--refname-callback`, `--filename-callback`, `--reset-callback`,
`--tag-callback` (annotated-tag objects only — lightweight tags have no tag object), and
the combined `--file-info-callback` (documented signature `(filename, mode, blob_id,
value)` for cases that need contents and name together). The BODY compiles into
`def x_callback(x):`; filenames use `filename`, everything else the object itself
(`blob.data`); operate on `b'...'` byte strings:

```bash
git filter-repo --blob-callback 'blob.data = blob.data.replace(b"OLD", b"NEW")'
git filter-repo --filename-callback 'return None if filename.endswith(b".env") else filename'
```

Returning `None` from a filename callback drops the file from the rewrite (measured with
a `.env` matcher). Callback errors fail closed: uncaught python traceback, rc 1.

## Analyze before (and after) you rewrite

```bash
git filter-repo --analyze                 # writes .git/filter-repo/analysis/
git filter-repo --analyze --report-dir out/   # custom location
```

Read-only: bypasses the freshness gate (rc 0 on a dirty, worked-in repo). The report
directory holds `README`, `blob-shas-and-paths.txt`, `directories-all-sizes.txt`,
`directories-deleted-sizes.txt`, `extensions-all-sizes.txt` and `extensions-deleted-sizes.txt`,
`path-all-sizes.txt` / `path-deleted-sizes.txt`, and `renames.txt` (all measured names).
Without `--report-dir` the report lands in `.git/filter-repo/analysis/`, and `--force`
deletes an existing report dir first. Re-run after a rewrite to verify what changed.

## The .git/filter-repo audit trail

After any rewrite: `already_ran` (advisory marker), `changed-refs`,
`first-changed-commits`, `commit-map` (header `old ... new`; identity rows for commits
the filter did not touch), `ref-map` (one line per rewritten ref — includes refs later
deleted for becoming empty), and `suboptimal-issues` (dropped-commit references and
other warnings). `--sdr` adds `sensitive_data_removal`. Read `suboptimal-issues` and
`commit-map` before pushing anything.

## Exit codes and error shapes (measured)

| case | rc |
| --- | --- |
| success, including `--analyze` and `--proceed` runs | 0 |
| freshness refusal; callback crash; bare invocation (`No arguments specified.`); missing rules file (traceback) | 1 |
| unknown flag — `git-filter-repo: error: unrecognized arguments: --bogus-flag` (identical text via `git filter-repo` passthrough) | 2 |

`--proceed` skips the no-arguments check: a filter-less `--proceed` run rewrote nothing
(HEAD hash unchanged, measured) but **still removed origin** and repacked — not a no-op.

## Gotchas, condensed

1. The binary is `git-filter-repo` (or the module); bare `filter-repo` does not exist.
2. `--version` prints a build id, not a semver.
3. The freshness gate also eats `--dry-run`; untracked files are dirt; keep rules and
   mailmap files outside the repo being rewritten.
4. `--replace-text` rules consume in order — earlier rules eat later rules' matches.
5. `--replace-text` never touches messages; `--replace-message` never touches blobs.
6. Message hash-remapping fixes message references only; blobs keep old shas; dropped
   commits' references are reported, not fixed.
7. origin dies on every full rewrite — crashed runs included; `--proceed` counts.
8. `src/**/*.py` matches nothing; `src/*.py` is the working glob shape.
9. Lightweight tags are invisible to `--tag-callback`.
10. `--refs`/`--partial`/`--sdr` change the small print: origin kept, tags additive.

## Verify it yourself

Five self-contained recipes. Each builds scratch repos under a `mktemp -d` temp dir and
needs `git`, `python3` with `venv`, and network for the pinned wheel install. `git
filter-repo` is invoked through the installed venv script.

### Recipe 1 — install and entry points

```bash
set -euo pipefail
D="$(mktemp -d)"; trap 'rm -rf "$D"' EXIT
python3 -m venv "$D/p"
"$D/p/bin/pip" -q install git-filter-repo==2.47.0
test -x "$D/p/bin/git-filter-repo"
V="$("$D/p/bin/python3" -m git_filter_repo --version)"
echo "$V" | grep -qE '^[0-9a-f]{12}$'
export PATH="$D/p/bin:$PATH"
git filter-repo --version >/dev/null
test ! -e "$D/p/bin/filter-repo"
echo "recipe1 ok"
```

### Recipe 2 — the gate, a content scrub, message immunity

```bash
set -euo pipefail
D="$(mktemp -d)"; trap 'rm -rf "$D"' EXIT
export GIT_AUTHOR_NAME=Example GIT_AUTHOR_EMAIL=ex@example.com
export GIT_COMMITTER_NAME=Example GIT_COMMITTER_EMAIL=ex@example.com
git init -q -b main "$D/r"
cd "$D/r"
echo base > README.md; git add -A; git commit -qm c1
mkdir data
printf 'TOKEN=FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef\n' >data/config.env
git add -A; git commit -qm 'c2 leaked token FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef'
printf 'FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef==>SCRUBBED-BY-RULE\n' >"$D/rules.txt"
python3 -m venv "$D/p"; "$D/p/bin/pip" -q install git-filter-repo
git clone -q "$D/r" "$D/cl"
cd "$D/cl"
OUT="$("$D/p/bin/git-filter-repo" --replace-text "$D/rules.txt" || true)"
echo "$OUT" | grep -Fq "NOTICE: Removing 'origin' remote"
test -f .git/filter-repo/commit-map
grep -q SCRUBBED-BY-RULE data/config.env
test "$(git log --format=%B | grep -c FAKE-PLATYPUS)" -eq 1
test -z "$(git remote)"
test -d "$D/r/data"
grep -q FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef "$D/r/data/config.env"
echo "recipe2 ok"
```

### Recipe 3 — subdirectory split prunes what never touched src/

```bash
set -euo pipefail
D="$(mktemp -d)"; trap 'rm -rf "$D"' EXIT
export GIT_AUTHOR_NAME=Example GIT_AUTHOR_EMAIL=ex@example.com
export GIT_COMMITTER_NAME=Example GIT_COMMITTER_EMAIL=ex@example.com
python3 -m venv "$D/p"; "$D/p/bin/pip" -q install git-filter-repo
git init -q -b main "$D/r"; cd "$D/r"
echo base > README.md; git add -A; git commit -qm 'c1 readme'
mkdir src; echo code > src/app.py; git add -A; git commit -qm 'c2 app'
git tag v1
git checkout -qb side HEAD~1
echo docs > docs.md; git add -A; git commit -qm 'c3 docs-only'
git tag docs-tag
git checkout -q main
git clone -q "$D/r" "$D/cl"; cd "$D/cl"
"$D/p/bin/git-filter-repo" --subdirectory-filter src
test "$(git ls-tree --name-only HEAD)" = "app.py"
git show-ref -q --verify refs/tags/v1
git show-ref -q --verify refs/tags/docs-tag && exit 1 || true
test "$(git for-each-ref --format='%(refname:short)' refs/heads)" = "main"
git show-ref -q --verify refs/heads/side && exit 1 || true
echo "recipe3 ok"
```

### Recipe 4 — message scrub, tag-message scrub, hash remap, blob immunity

```bash
set -euo pipefail
D="$(mktemp -d)"; trap 'rm -rf "$D"' EXIT
export GIT_AUTHOR_NAME=Example GIT_AUTHOR_EMAIL=ex@example.com
export GIT_COMMITTER_NAME=Example GIT_COMMITTER_EMAIL=ex@example.com
python3 -m venv "$D/p"; "$D/p/bin/pip" -q install git-filter-repo
git init -q -b main "$D/r"; cd "$D/r"
echo one > a.txt; git add -A; git commit -qm c1
echo two > a.txt; git add -A
git commit -qm 'c2 body FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef'
OLD_C2="$(git rev-parse HEAD)"
echo code > app.py; git add -A
git commit -qm "c3 refs ${OLD_C2:0:12}"
echo "docs quote ${OLD_C2:0:12}" > ref.md; git add -A; git commit -qm c4
git tag -a rel -m 'tag msg FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef'
printf 'FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef==>MSG-SCRUBBED\n' >"$D/rules.txt"
git clone -q "$D/r" "$D/cl"; cd "$D/cl"
"$D/p/bin/git-filter-repo" --replace-message "$D/rules.txt"
test "$(git cat-file tag rel | grep -c MSG-SCRUBBED)" -eq 1
test "$(git log --format=%B | grep -c FAKE-PLATYPUS)" -eq 0
LOG="$(git log --format='%H %s' | grep -F 'c2 body' || true)"
NEW_C2="${LOG%% *}"
C3_BODY="$(git log --format=%B main~1 || true)"
echo "$C3_BODY" | grep -qF "${NEW_C2:0:12}"
echo "$C3_BODY" | grep -qF "${OLD_C2:0:12}" && exit 1 || true
grep -qF "${OLD_C2:0:12}" ref.md
echo "recipe4 ok"
```

### Recipe 5 — crash fallout and the crashed-repo retry refusal

```bash
set -euo pipefail
D="$(mktemp -d)"; trap 'rm -rf "$D"' EXIT
export GIT_AUTHOR_NAME=Example GIT_AUTHOR_EMAIL=ex@example.com
export GIT_COMMITTER_NAME=Example GIT_COMMITTER_EMAIL=ex@example.com
python3 -m venv "$D/p"; "$D/p/bin/pip" -q install git-filter-repo
git init -q -b main "$D/r"; cd "$D/r"
echo base > README.md; git add -A; git commit -qm c1
mkdir data; printf 'TOKEN=FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef\n' >data/config.env
git add -A; git commit -qm c2
printf 'FAKE-PLATYPUS-CREDENTIAL-9876543210abcdef==>SCRUBBED\n' >"$D/rules.txt"
git clone -q "$D/r" "$D/cl"; cd "$D/cl"
RC=0; "$D/p/bin/git-filter-repo" --blob-callback 'raise RuntimeError("boom")' || RC=$?
test "$RC" -eq 1
CRASH="$(ls .git/fast_import_crash_* 2>/dev/null || true)"
test -n "$CRASH"
test -z "$(git remote)"
test -f README.md
test -d data
REFUSED="$("$D/p/bin/git-filter-repo" --replace-text "$D/rules.txt" 2>&1 || true)"
echo "$REFUSED" | grep -Fq "does not look like a fresh clone"
echo "$REFUSED" | grep -Fq 'refs/remotes/origin/main not found'
echo "recipe5 ok"
```

---

Related: the `gitleaks` skill (scan history for what `--replace-text` and `--sdr` then
scrub), and `git-cliff` for regenerating changelogs once history is rewritten.
