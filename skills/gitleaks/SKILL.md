---
name: gitleaks
version: 1.0.0
author: H190K
license: MIT
platforms: [linux, macos, windows]
description: "Scan code and git history for leaked secrets with gitleaks — the dir (worktree), git (history) and stdin modes, the exit-code matrix (0 clean / 1 leaks-or-FTL / 2 bad-regex panic / 126 unknown flag), the --redact percentage knob on findings that are otherwise raw, the suppression layers (inline gitleaks:allow, .gitleaksignore fingerprints, baseline reports), and rule configs that do not silently drop the 222 default rules. Measured live on gitleaks v8.30.1."
---

# gitleaks — secret scanning you can wire into CI, measured

[gitleaks](https://github.com/gitleaks/gitleaks) (MIT, ~31k stars) scans **code, past or
present**, for secrets: it ships a few hundred built-in rules covering cloud providers,
package registries, token shapes, plus a keyword+entropy generic catcher. It is fast,
single-binary, and works with **no network and no login**, which makes it the one secret
scanner you can run directly in a CI step, a pre-commit hook, or before pushing. Everything
below was measured live on the official **v8.30.1** release tarball
(`gitleaks_8.30.1_linux_x64.tar.gz`, sha256 verified against the release's
`gitleaks_8.30.1_checksums.txt`), published 2026-03-21. Exit codes were read unpiped; every
trap listed was produced in a scratch directory, not quoted from docs.

## Install and verify

- Release assets are per-platform tarballs plus one `gitleaks_<version>_checksums.txt`. The
  tarball contains just the `gitleaks` binary, a `LICENSE` (MIT, copyright holder Zachary
  Rice) and an upstream README.
- `sha256sum -c` works with the upstream asset name; each asset appears exactly once in the
  file, so there is no sidecar-substring trap here:

```bash
cd /tmp && curl -sSLO \
  https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz \
  && curl -sSLO \
  https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_checksums.txt \
  && grep 'gitleaks_8.30.1_linux_x64.tar.gz$' gitleaks_8.30.1_checksums.txt \
  | sha256sum -c - && tar -xzf gitleaks_8.30.1_linux_x64.tar.gz && ./gitleaks version
```

- **Package reality (8.30 era):** conda-forge has **no gitleaks package at all** — do not
  write an install recipe for it. Ubuntu noble (24.04) ships an apt build, but it is a
  stale **8.16**, older than the `dir`/`git`/`stdin` subcommand split measured below. For
  current behavior use the release binary; with a distro build, re-verify every behavior
  before scripting — flags and subcommands have moved.
- `gitleaks version` prints the bare version line (`8.30.1`); `gitleaks --version` prints
  `gitleaks version 8.30.1`. Both exit 0.

## The mode split — dir, git, stdin (and the hidden legacy alias)

Top-level commands on 8.30: `dir` (aliases `file`, `directory`), `git`, `stdin`,
`completions`, `help`, `version`. There is **no `detect` in the command list**, but
`gitleaks detect` still exists as an undocumented legacy alias and runs (with `--no-git`
behaving like `dir`, without it like `git`). New scripts should use the three modern
subcommands; a CI line in the wild saying `gitleaks detect --no-git -c cfg.toml` translates
to `gitleaks dir . -c cfg.toml`.

- `gitleaks dir <path>` — scan a file or directory **as-is on disk** (the worktree view).
  Usage: `gitleaks dir [flags] [path]` — one positional path, file or directory.
- `gitleaks git <repo>` — scan **history** by replaying `git log` commits (needs a git
  repository; scans commits, not the checkout state).
- `gitleaks stdin` — read text from stdin; no path argument at all.

These are **orthogonal, not redundant**: history is not the worktree. A scrubbed repository
(clean tree) still fails `git` mode and passes `dir` mode; a leaked file never committed
fails `dir` mode and passes `git` mode until it is committed.

```bash
# seeded repo: leaked.env committed with one secret, scrubbed in commit 2
gitleaks git  repo/ --no-banner   # rc 1  "leaks found: 1"   <- history still holds it
gitleaks dir  repo/ --no-banner   # rc 0  "no leaks found"   <- the tree is clean
```

- **Zero-commit repos are fine in `git` mode**: a freshly `git init`-ed repo reports
  `0 commits scanned`, `no leaks found`, **exit 0**.
- `git` mode scans reachable history as `git log` sees it, not the whole object database —
  dangling/unreachable objects are not replayed.

## Exit-code matrix (all read unpiped)

- **0** — no leaks (summary line `INF no leaks found`).
- **1** — leaks found (`WRN leaks found: N`); **and also** most hard setup errors: a
  missing/unloadable config (`FTL unable to load gitleaks config`), a nonexistent target
  path (`FTL stat ...: no such file or directory`), an unknown `--enable-rule` id
  (`FTL Requested rule <id> not found in rules`), malformed TOML. Do **not** treat exit 1
  as "leaks found" in automation — grep the stderr tail for `FTL` too, or a config bug
  reads as a leak alarm.
- **2** — a malformed **regex** inside a custom config. Not a clean error: the rule
  compiler panics (Go wasilibs/go-re2 `MustCompile` panic, goroutine dump). Fail-closed,
  but ugly; pre-compile configs you accept from elsewhere.
- **126** — unknown flag (cobra prints `Error: unknown flag: ...` plus usage). Wrappers
  checking only nonzero survive; code mapping `1 = leaks` must special-case 126.
- `--exit-code N` (default 1) replaces the leaks-found exit **only** — a clean scan still
  exits 0.
- Bare `gitleaks` (no subcommand) prints help and exits **0**; never use the bare binary as
  a check.

## Output: quiet default, findings behind -v, secrets printed raw

- A default run prints log lines only: banner (suppress with `--no-banner`), then
  `INF scanned ~N bytes ... in Mms`, then `INF no leaks found` / `WRN leaks found: N`.
  **The findings themselves are not printed.** Add **`-v`** (`--no-color` keeps it
  greppable) for findings on stdout, or write a report file (`-r path`, `-r -` for stdout)
  with `-f json|csv|sarif|junit|template`.
- **Without redaction, findings carry the full captured secret — everywhere.** Measured
  in-process on 8.30.1: default `-v` output and default JSON/CSV reports contain the raw
  secret value (tokens, PEM bodies, hex blobs alike). A report file is therefore as
  sensitive as the source tree: treat `gitleaks-report.json` like a leak, protect it in
  CI, and delete it after triage.
- **`--redact P` (a 0..100 percentage) is the only redaction knob measured, and its
  effective default is off.** The flag's help prints `(default 100%)`, but that figure
  describes the value you get when you pass the **bare flag**; omitting the flag entirely
  means redaction is off (measured: full secrets in findings, identical to
  `--redact=0`). Measured shapes: `--redact=50` keeps a preview of the secret at both ends
  and elides the middle — enough that long tokens and PEM bodies lose their raw middle,
  while a 20-character value can come out **effectively intact** (10 kept + 10 kept covers
  it); bare `--redact` (=100) replaces the entire match text with the literal
  `REDACTED`, including the `-----BEGIN/END-----` header lines of a private-key match
  (measured: no header text survives in the output).
- JSON finding fields: `RuleID`, `Description`, `StartLine`, `EndLine`, `StartColumn`,
  `EndColumn`, `Match`, `Secret`, `File`, `SymlinkFile`, `Commit`, `Entropy`, `Author`,
  `Email`, `Date`, `Message`, `Tags`, `Fingerprint`. Measured: the git-context fields
  (`Commit`, `Author`, `Email`, `Date`, `Message`) are filled in `git` mode and stay
  empty strings in `dir` mode.
- Template reports need **both** flags — `--report-template <file>` alone fails with
  `FTL Unknown report format:`; pass `--report-format template` as well. One template line
  per finding, e.g.
  `{{ range . }}{{ .RuleID }}|{{ .StartLine }}|{{ .Fingerprint }}{{ "\n" }}{{ end }}`.
- `junit` wraps each finding as a `<failure>` element; verify the format you parse before
  scripting against raw values.
- Log level: `-l/--log-level` (`trace,debug,info,warn,error,fatal`, default `info`).

## Three suppression layers — and the fingerprints each consumes

Order the options by blast radius: inline comment < ignore file < baseline report.

1. **Inline `gitleaks:allow`** — append `# gitleaks:allow` on the **same line** as the
   match. The finding disappears for everyone unless you pass
   **`--ignore-gitleaks-allow`**, the audit flag that defeats inline allow-comments.
   Measured boundary: it defeats the **inline comments only** — `.gitleaksignore`
   entries still suppress under the audit flag (a scan with two ignore-file fingerprints
   and one inline-allowed leak reported `leaks found: 1` under the flag, not 3).
2. **`.gitleaksignore`** — one fingerprint per line, resolved from the directory scanned
   (or relocated with `-i/--gitleaks-ignore-path`; the flag's help documents a file or a
   folder containing one — verify with a fixture if you depend on the relocation).
   Fingerprint format is `<path>:<ruleID>:<startLine>` — exactly the `Fingerprint` string a
   verbose/JSON report prints (absolute when the scan path was absolute), e.g.
   `<path>/app.py:aws-access-token:2`. **`generic-api-key` prints its line part as a
   literal `***`** (measured in both `dir` and `git` mode); a `***` entry in
   `.gitleaksignore` does **not** match anything — copy the line number from the report's
   `Line`/`StartLine` field instead. **In `git` mode the fingerprint gains a commit-SHA
   prefix** (`<sha>:<path>:<ruleID>:<line>` measured) — entries copied from a git-mode
   report must carry that sha.
3. **Baseline** — `-b/--baseline-path <report.json>`: every fingerprint inside the previous
   JSON report is treated as pre-existing. Unchanged tree → exit **0**; one new leak →
   **only the new finding** reported, exit 1. The CI pattern: publish an approved baseline
   once, pass it every run, fail only on regressions.

```bash
# capture a baseline once, then fail only on new leaks
gitleaks dir . --no-banner -f json -r baseline.json   # rc 1, four findings
gitleaks dir . --no-banner -b baseline.json           # rc 0 now
echo "NEW_SECRET" >> app.py                           # then re-scan
gitleaks dir . --no-banner -b baseline.json           # rc 1, reports exactly the new line
```

Deleting the source line does not remove the leak from history — baseline a `dir` scan
says nothing about `git` mode. For a scrubbed repo, generate the baseline from the `git`
scan, and keep separate baselines per mode you gate on.

## Rules and configs — `-c` silently drops all built-in rules

The config file is TOML. Precedence (from `--help`, each step confirmed live):

1. `--config/-c <path>` — explicit file.
2. `GITLEAKS_CONFIG` env var holding a **path**.
3. `GITLEAKS_CONFIG_TOML` env var holding the **file content itself** (inline the whole
   TOML — handy in CI from a template variable).
4. `(target path)/.gitleaks.toml` — a config **inside the scanned directory** is picked up
   automatically (measured: its custom rule fires with its own `RuleID`).
5. None of the above — the embedded default rules.

**The big trap:** `-c custom.toml` **replaces** the defaults wholesale. A one-rule config
scanned a file holding a fake AWS key and reported **only that rule's finding** — every
default rule had vanished, exit code unchanged in meaning. To keep the defaults:

```toml
[extend]
useDefault = true
```

Extend plus your `[[rules]]` yields both the default findings and yours (measured: AWS-key
shape and the custom probe rule both reported).

Rule shape (all measured):

```toml
[[rules]]
id = "probe-rule"                # shows up verbatim as RuleID
description = "Probe rule for testing"
regex = """PROBE_FAKE_[A-Z0-9]{8}"""
keywords = ["probe_fake"]        # cheap prefilter; one must appear in the line
```

- `entropy` (Shannon threshold; 3 or 3.5 in the defaults) gates a rule — a pattern that
  parses but carries no information does not match. All-ones dummy values (e.g. `ghp_`
  plus 36 ones) **do not fire**; random high-entropy strings do. Fabricated fixtures need
  random bytes.
- Two default rules worth memorizing:
  - `aws-access-token` is `[A-Z2-7]{16}` after an AKIA/ASIA/… prefix, with a **rule-level
    allowlist that ignores every value ending in `EXAMPLE`** — the canonical AWS
    documentation placeholder does not fire, and neither will a real-shaped key someone
    ends with `EXAMPLE`. Never verify gitleaks with the docs placeholder.
  - `private-key` requires **≥ 64 characters of body** after the
    `-----BEGIN ... PRIVATE KEY-----` header; a truncated PEM sample does not fire.
  - `generic-api-key` needs a keyword (key/token/secret/password/api/credential/…) near the
    value plus **entropy ≥ 3.5** — the strictest common rule, so `api_key = "0123456789"`
    passes untouched.
- `[[rules.allowlists]]` under a rule can permit by `paths` (regex against the scanned
  path) or `regexes` (measured: a paths entry suppressing the rule on the scanned filename
  produced exit 0).
- `--enable-rule <id>[,<id>…]` reduces the run to those rule ids (its info line reads
  `INF Overriding enabled rules: <ids>`). **Fail-closed**: an unknown id aborts with
  `FTL Requested rule <id> not found in rules`, exit 1.
- Config walls: missing file → `FTL`, exit 1; malformed TOML → `FTL`, exit 1; TOML that
  parses but a regex that does not compile → **panic, exit 2** (keep regexes syntactically
  loadable to reach the compiler: a multiline-literal regex containing trailing
  quote-runs dies at the TOML layer first).

## What dir mode really reads (and skips) — coverage traps

- **`.gitignore` is not honored.** A `dist.txt` listed in `.gitignore` and holding a leak
  **was reported**. `dir` mode walks the filesystem with its own heuristics, not git's
  view. For git's view use `git` mode or explicit subpaths.
- **The `.git` directory is skipped.** A secret inside `.git/config` was not reported.
  Good side: old git objects do not slow a `dir` scan; bad side: they only surface in
  `git` mode (reachable history).
- **Binary-ish files still get scanned by text match.** A file with binary junk around an
  AWS-key-shaped string **was reported**. Never rely on file extensions to hide secrets.
- **Symlinks are not followed by default.** A symlink to a leaked file produced no
  finding; `--follow-symlinks` added one.
- **Archives are not entered by default.** A fake secret inside an unencrypted `.zip` was
  missed at the default `--max-archive-depth 0` (the zip contributed `~0 bytes` scanned)
  and found at `--max-archive-depth 1`. Encoded content: base64 payloads are decoded and
  rescanned up to `--max-decode-depth` (default **5**; at `0` the base64'd secret is
  missed — measured).
- **`--max-target-megabytes N` skips files over N MB with a warning line and no failure.**
  A 1.5 MB file was reported at the default and skipped with
  `... max_size=1MB, size=1MB path=<file>` plus `no leaks found`, **exit 0**. Big files
  are unscanned, not clean — fail-open, so make sure your pipeline cannot rely on it.

## git mode: the three scan windows

`gitleaks git <repo>` walks reachable history by default. Two flags narrow it, with
measured semantics:

- default — full reachable `git log` range: a leak in commit 1 was found although it was
  scrubbed from later commits.
- `--staged` — the **staged** diff only: a secret staged but not committed was reported,
  nothing else. This is the pre-commit-hook window.
- `--pre-commit` — the **unstaged worktree diff**: a dirty un-committed edit was reported.
  It found nothing for staged-only content (that is `--staged`'s window). Both print
  `0 commits scanned`; they sample diff windows, not history.
- `--log-opts "<git log args>"` — passes raw `git log` arguments (ranges, `--all`,
  `--since`). Wire and measure on your own fixture; it is the only way to bound the
  history range.
- `--platform github|gitlab` exists; on 8.30.1 the measured JSON findings carried **no
  `Link` field**, with or without it — verify on newer versions before building anything
  on report links.

A scrubbed secret still fails `git` mode forever. Remediation is rotate-the-credential
**and** rewrite history, then re-run `git` mode; a passing `dir` scan is not proof a
repository is clean.

## Wiring a pre-commit hook

```bash
# .git/hooks/pre-commit
#!/bin/sh
set -e
# staged window only: --staged sees what is about to be committed
gitleaks git . --staged --no-banner
# --pre-commit scans the unstaged diff instead; do not use both blindly
```

- Keep gitleaks on `PATH` for hooks, or hardcode the extracted binary path; no token, no
  config file and no network is needed for the defaults.
- Exit 1 on leaks is what git hooks expect; keep the default `--exit-code`.

## Recipes

Run these from any scratch directory. Each recipe is self-contained; it assumes gitleaks
is installed and reachable as `gitleaks` (or exported as `GL`), plus `python3`, `git` and
standard shell tools. Every fake secret is **generated at runtime from random bytes** —
low-entropy placeholders do not fire (entropy gates above) and no real credential appears
in this file. Two shell hazards you can see handled below: **summary lines carry ANSI codes
even when piped** (greppable only after `--no-color` for the finding blocks), and **piping
gitleaks straight into `grep -q` under `set -o pipefail` is a race** — grep exits at the
first match, gitleaks takes a SIGPIPE mid-report, the pipeline returns 141 and `set -e`
kills your script on a passing check; every assertion therefore captures the output in a
command substitution with `|| true` first and greps the captured variable. Assertions
`grep` the measured strings; a mismatch exits nonzero.

### Recipe 1 — mode split, exit-code matrix, baseline round-trip

```bash
set -euo pipefail
GL="${GL:-$(command -v gitleaks)}"
W="$(mktemp -d)"
mkdir -p "$W/clean" "$W/work"
test "$("$GL" dir "$W/clean" --no-banner >/dev/null 2>&1; echo $?)" = 0
out="$("$GL" dir "$W/clean" --no-banner 2>&1 || true)"
echo "$out" | grep -q 'no leaks found'

AK="AKIA$(python3 -c 'import secrets;print("".join(secrets.choice("ABCDEFGHJKLMNPQRSTUVWXYZ234567") for _ in range(16)))')"
GH="ghp_$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(36)))')"
{
  printf '%s\n' "$GH"        # bare token line: github-pat only
  printf '%s\n' "$AK"        # bare key line: aws-access-token only
} > "$W/work/app.py"
out="$("$GL" dir "$W/work" --no-banner 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 2'

cat > "$W/work/key.pem" <<EOF
-----BEGIN RSA PRIVATE KEY-----
$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(72)))')
-----END RSA PRIVATE KEY-----
EOF
out="$("$GL" dir "$W/work" --no-banner 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 3'
out="$("$GL" dir "$W/work" --no-banner -v --no-color 2>&1 || true)"
echo "$out" | grep -qF "$GH"                       # findings are raw by default
echo "$out" | grep -qE 'RuleID:[[:space:]]+aws-access-token'

out="$("$GL" dir "$W/work" --no-banner -v --no-color --redact 2>&1 || true)"
echo "$out" | grep -qF 'REDACTED'                  # bare --redact replaces match text
echo "$out" | grep -qF "$GH" && exit 1 || true     # ...with nothing raw left

test "$("$GL" dir "$W/work" --no-banner --exit-code 42 >/dev/null 2>&1; echo $?)" = 42
rc=0; "$GL" dir "$W/work/nope" --no-banner >/dev/null 2>&1 || rc=$?
test "$rc" = 1

# baseline round trip
"$GL" dir "$W/work" --no-banner -f json -r "$W/base.json" >/dev/null 2>&1 || true
test "$("$GL" dir "$W/work" --no-banner -b "$W/base.json" >/dev/null 2>&1; echo $?)" = 0
HK="$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(30)))')"
printf 'api_key="%s"\n' "$HK" >> "$W/work/app.py"
out="$("$GL" dir "$W/work" --no-banner -b "$W/base.json" 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 1'

echo "$GH" | "$GL" stdin --no-banner >/dev/null 2>&1 && rc=0 || rc=$?
test "$rc" = 1
rc=0; echo clean | "$GL" stdin --no-banner >/dev/null 2>&1 || rc=$?
test "$rc" = 0
rm -rf "$W"
echo "OK recipe1: modes, exit codes, redaction, baseline round-trip"
```

### Recipe 2 — suppression ladder: inline allow, .gitleaksignore, audit flag

```bash
set -euo pipefail
GL="${GL:-$(command -v gitleaks)}"
W="$(mktemp -d)"
AK="AKIA$(python3 -c 'import secrets;print("".join(secrets.choice("ABCDEFGHJKLMNPQRSTUVWXYZ234567") for _ in range(16)))')"
GH="ghp_$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(36)))')"
HK="$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(30)))')"
{
  printf '%s\n' "$AK"                                  # line 1, aws-access-token
  printf '%s\n' "$GH"                                  # line 2, github-pat
  printf 'probe_secret = "%s" # gitleaks:allow\n' "$HK" # line 3, generic, inline-allowed
} > "$W/app.py"

out="$("$GL" dir "$W" --no-banner 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 2'        # inline allow hides line 3
out="$("$GL" dir "$W" --no-banner --ignore-gitleaks-allow 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 3'

# .gitleaksignore consumes report fingerprints (path:rule:startLine)
printf '%s\n' "$W/app.py:aws-access-token:1" >  "$W/.gitleaksignore"
printf '%s\n' "$W/app.py:github-pat:2"       >> "$W/.gitleaksignore"
out="$("$GL" dir "$W" --no-banner 2>&1 || true)"
echo "$out" | grep -q 'no leaks found'
# audit flag beats the inline allow, not the ignore file
out="$("$GL" dir "$W" --no-banner --ignore-gitleaks-allow 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 1'             # file fps still suppress; inline was beaten
rm -rf "$W"
echo "OK recipe2: inline allow, ignore-file fingerprints, audit flag"
```

### Recipe 3 — custom configs: defaults dropped, extend restored, walls hold

```bash
set -euo pipefail
GL="${GL:-$(command -v gitleaks)}"
C="$(mktemp -d)" ; S="$(mktemp -d)"
AK="AKIA$(python3 -c 'import secrets;print("".join(secrets.choice("ABCDEFGHJKLMNPQRSTUVWXYZ234567") for _ in range(16)))')"
{
  printf 'probe_fake = PROBE_FAKE_AB12CD34\n'
  printf '%s\n' "$AK"
} > "$S/data.txt"

cat > "$C/only.toml" <<'EOF'
[[rules]]
id = "probe-rule"
description = "Probe rule for testing"
regex = '''PROBE_FAKE_[A-Z0-9]{8}'''
keywords = ["probe_fake"]
EOF
out="$("$GL" dir "$S/data.txt" -c "$C/only.toml" --no-banner -v --no-color 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 1'
echo "$out" | grep -qE 'RuleID:[[:space:]]+probe-rule'      # custom rule fires
echo "$out" | grep -qF 'aws-access-token' && exit 1 || true # ...and defaults are gone

cat > "$C/ext.toml" <<'EOF'
[extend]
useDefault = true

[[rules]]
id = "probe-rule"
description = "Probe rule for testing"
regex = '''PROBE_FAKE_[A-Z0-9]{8}'''
keywords = ["probe_fake"]
EOF
out="$("$GL" dir "$S/data.txt" -c "$C/ext.toml" --no-banner 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 2'

printf '[[rules]\n' > "$C/broken.toml"
test "$("$GL" dir "$S/data.txt" -c "$C/broken.toml" --no-banner >/dev/null 2>&1; echo $?)" = 1
cat > "$C/badregex.toml" <<'EOF'
[[rules]]
id = "bad"
description = "bad regex probe"
regex = '''PROBE_FAKE((x'''
keywords = ["probe"]
EOF
test "$("$GL" dir "$S/data.txt" -c "$C/badregex.toml" --no-banner >/dev/null 2>&1; echo $?)" = 2

mkdir -p "$S/target"
cat > "$S/target/.gitleaks.toml" <<'EOF'
[[rules]]
id = "target-rule"
description = "target dir rule"
regex = '''PROBE_FAKE_[A-Z0-9]{8}'''
keywords = ["probe_fake"]
EOF
printf 'probe_fake = PROBE_FAKE_ZZ99YY88\n' > "$S/target/data.txt"
out3="$("$GL" dir "$S/target" --no-banner -v --no-color 2>&1 || true)"
echo "$out3" | grep -qE 'RuleID:[[:space:]]+target-rule'    # target-dir auto-pickup

test "$("$GL" dir "$S/target" --no-banner --enable-rule target-rule >/dev/null 2>&1; echo $?)" = 1
rc=0; "$GL" dir "$S/target" --no-banner --enable-rule target-rule,bogus-id >/dev/null 2>&1 \
|| rc=$?; test "$rc" = 1
out="$("$GL" dir "$S/target" --no-banner --enable-rule target-rule,bogus-id 2>&1 || true)"
echo "$out" | grep -q 'not found in rules'
rm -rf "$C" "$S"
echo "OK recipe3: -c replaces, extend restores, walls measured"
```

### Recipe 4 — git windows: history, scrubbed tree, staged and unstaged

```bash
set -euo pipefail
GL="${GL:-$(command -v gitleaks)}"
R="$(mktemp -d)"
AK="AKIA$(python3 -c 'import secrets;print("".join(secrets.choice("ABCDEFGHJKLMNPQRSTUVWXYZ234567") for _ in range(16)))')"
GH="ghp_$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(36)))')"
git -C "$R" init -q -b main .
printf '%s\n' "$GH" > "$R/leaked.env"          # bare token: github-pat fires even unattributed
git -C "$R" add leaked.env
git -C "$R" -c user.email=probe@example.invalid -c user.name=probe commit -qm initial
printf '<removed>\n' > "$R/leaked.env"
git -C "$R" -c user.email=probe@example.invalid -c user.name=probe commit -qam scrub

# history holds the scrubbed leak; the worktree now passes dir mode
test "$("$GL" git "$R" --no-banner >/dev/null 2>&1; echo $?)" = 1
out="$("$GL" git "$R" --no-banner 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 1'
test "$("$GL" dir "$R" --no-banner >/dev/null 2>&1; echo $?)" = 0

# staged window sees the index, not history
printf '%s\n' "$AK" > "$R/leaked.env"
git -C "$R" add leaked.env
out="$("$GL" git "$R" --no-banner --staged 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 1'
# unstaged window sees the worktree diff, not staged content
git -C "$R" reset -q leaked.env
out="$("$GL" git "$R" --no-banner --staged 2>&1 || true)"
echo "$out" | grep -q 'no leaks found'
out="$("$GL" git "$R" --no-banner --pre-commit 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 1'

# zero-commit repo: clean rc 0
Z="$(mktemp -d)"
git -C "$Z" init -q -b main .
test "$("$GL" git "$Z" --no-banner >/dev/null 2>&1; echo $?)" = 0
rm -rf "$R" "$Z"
echo "OK recipe4: history vs staged vs unstaged windows, zero-commit repo"
```

### Recipe 5 — coverage traps: gitignore, .git, archives, decode depth, big-file skip

```bash
set -euo pipefail
GL="${GL:-$(command -v gitleaks)}"
S="$(mktemp -d)"
AK="AKIA$(python3 -c 'import secrets;print("".join(secrets.choice("ABCDEFGHJKLMNPQRSTUVWXYZ234567") for _ in range(16)))')"
GH="ghp_$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(36)))')"
HK="$(python3 -c 'import secrets,string;print("".join(secrets.choice(string.ascii_letters+string.digits) for _ in range(30)))')"
printf 'dist/\nignored.txt\n' > "$S/.gitignore"
printf '%s\n' "$GH" > "$S/ignored.txt"                       # ignored by git, still reported
mkdir -p "$S/dist"        && printf '%s\n' "$AK" > "$S/dist/inner.txt"
mkdir -p "$S/.git"        && printf 'token=%s\n' "$HK" > "$S/.git/config"
out="$("$GL" dir "$S" --no-banner -v --no-color 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 2'                       # gitignore not honored
echo "$out" | grep -qF '/.git/config' && exit 1 || true      # .git skipped
echo "$out" | grep -qF 'ignored.txt'

# archives: skipped by default, entered at --max-archive-depth 1
mkdir -p "$S/zipped"
python3 - "$S/zipped/bundle.zip" <<'EOF'
import sys, zipfile, secrets, string
target = sys.argv[1]
body = "".join(secrets.choice(string.ascii_letters + string.digits) for _ in range(30))
with zipfile.ZipFile(target, "w") as z:
    z.writestr("inner.txt", f"api_secret = {body}\n")
EOF
test "$("$GL" dir "$S/zipped" --no-banner >/dev/null 2>&1; echo $?)" = 0
out="$("$GL" dir "$S/zipped" --no-banner --max-archive-depth 1 2>&1 || true)"
echo "$out" | grep -q 'leaks found: 1'

# decode: base64'd secret found at the default depth, missed at depth 0
mkdir -p "$S/decoded"
python3 - "$S/decoded/encoded.txt" <<'EOF'
import sys, base64, secrets, string
target = sys.argv[1]
shape = "AKIA" + "".join(secrets.choice("ABCDEFGHJKLMNPQRSTUVWXYZ234567") for _ in range(16))
open(target, "w").write("data = %s\n" % base64.b64encode(("token = %s" % shape).encode()).decode())
EOF
test "$("$GL" dir "$S/decoded" --no-banner >/dev/null 2>&1; echo $?)" = 1
test "$("$GL" dir "$S/decoded" --no-banner --max-decode-depth 0 >/dev/null 2>&1; echo $?)" = 0

# big-file skip is fail-open: cap 1M silently skips a 1.5MB leaking file
mkdir -p "$S/big"
python3 - "$S/big/big.log" "$HK" <<'EOF'
import sys
target, secret = sys.argv[1], sys.argv[2]
open(target, "w").write("x" * 1500000 + "\nkey = %s\n" % secret)
EOF
out="$("$GL" dir "$S/big" --no-banner --max-target-megabytes 1 2>&1 || true)"
echo "$out" | grep -q 'max_size=1MB'
test "$("$GL" dir "$S/big" --no-banner --max-target-megabytes 1 >/dev/null 2>&1; echo $?)" = 0
rm -rf "$S"
echo "OK recipe5: coverage traps, archive+decode depths, big-file fail-open"
```

If a recipe line misbehaves, suspect first an older gitleaks (the apt distro build is
8.16), an entropy gate rejecting a low-information fake, or config files with
`[extend]`/allowlist settings overriding the defaults. Exit codes are asserted unpiped;
piping a gitleaks run through `grep` or `head` and reading `$?` reports the pipe filter's
status, not gitleaks'.

## Cross-checks and provenance

- Everything was measured on the 8.30.1 release binary; the default rule set and mask
  shapes are part of that binary — after upgrading, rerun the suppression and config
  recipes before trusting the fingerprints and counts.
- The default config (about 222 rules) was read from upstream `config/gitleaks.toml` at
  tag `v8.30.1` to confirm the `aws-access-token` EXAMPLE allowlist, the `private-key`
  64-character body requirement and the `generic-api-key` keywords/entropy printed here.
- Conda-forge lacks gitleaks entirely; the Ubuntu noble apt build is 8.16 and predates the
  `dir`/`git`/`stdin` split. Prefer the release tarball.
- Not covered here: SARIF consumers, history-rewriting tools, or hosted secret-scanner
  products — out of scope for a one-binary scanner.
