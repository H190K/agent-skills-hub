---
name: gh
description: "Use when a script or agent drives GitHub from a terminal through the gh CLI — gh api with --jq/--template, --paginate merge semantics (one merged array without --jq, per-page jq with it), the Link-header instant total, typed -F fields, the default list limits (30 and 20), the fail-closed JSON-field discovery, run/PR check status, and the --exit-status × --json neutering trap. Covers gh 2.45.0 (distro build) against upstream 2.106.x. Behaviors measured live."
version: 1.0.0
author: original
license: MIT
platforms: [linux, macos, windows]
---

# gh — the GitHub CLI, measured on 2.45.0 (distro build)

`gh` ([github.com/cli/cli](https://github.com/cli/cli)) is GitHub's official terminal client: a
layer of first-class commands over GitHub's REST/GraphQL APIs, with `gh api` as the escape hatch
that reaches anything the commands do not. This skill's facts were measured live on the
**distro gh 2.45.0** (`gh version 2.45.0 (2025-07-18 Ubuntu 2.45.0-1ubuntu0.3)`); upstream was at
**v2.106.1**. gh moves fast — dozens of minor releases land inside a distro freeze — so treat
every flag claim as version-dated and re-probe on touch (see Version hygiene).

## Install, and the version trap

- Distro packages lag hard: noble's apt ships 2.45.0 while upstream is at 2.106.x. `gh --version`
  prints the distro suffix — read it first; a "why doesn't this flag exist" mystery is usually
  this gap. `--slurp` for `gh api --jq`, for example, does **not** exist on 2.45.0 but does
  upstream, which changes the correct pagination idiom entirely (below).
- To get upstream: download the official `gh_<ver>_linux_amd64.deb` from the releases page and
  verify against the release's `checksums.txt` sidecar (`shasum -a 256 -c`). Upstream also
  publishes a per-asset `sha256:` digest in the release API objects. conda-forge (`gh`) sits
  between the two, around 2.99.
- `gh help` lists the command families; `gh help environment`, `gh help exit-codes` and
  `gh help formatting` are less-known help topics that document, respectively, every env var, the
  exit codes per command, and the JSON/T formatting options. On 2.45.0 there is no
  `attestation` command and no `rules` (only `ruleset`).

## Auth, identity, and the token contract

- `gh auth status` prints the active account, its token scopes and the config path. A working
  setup showed scopes like `'gist', 'read:org', 'repo', 'workflow'` — anything an agent needs
  beyond those must be granted at login time.
- Logins live in `~/.config/gh/hosts.yml`. `GH_CONFIG_DIR` relocates the whole config; with it
  pointed at an empty directory, `gh auth status` fails closed with
  `You are not logged into any GitHub hosts` (exit 1) — this is how you isolate an agent
  session's GitHub identity from the user's login.
- `GH_TOKEN` (and `GH_ENTERPRISE_TOKEN`) **override the stored login instantly**. Measured: with a
  bogus token set, `gh api user` answers `gh: Bad credentials (HTTP 401)`, exit 1 — so a stray
  exported token silently replaces the user's credentials. When auth misbehaves in scripts,
  `env -u GH_TOKEN` before anything else. Never print tokens (`gh auth token` exists; don't
  redirect it into logs).

## The one-request contract of `gh api`

```bash
gh api repos/OWNER/REPO --jq '.default_branch'
```

- Paths may omit the base URL; a leading `/repos/...` is accepted too. **Full URLs to any host
  work**: `gh api https://example-echo.com/post` sends the request with user agent
  `GitHub CLI 2.45.0`. That makes `-f`/`-F`/`--input` fully testable against a public echo
  service — you can prove request shapes without touching GitHub at all (Recipe R3).
- **Exit codes are the only reliable success signal on non-2xx.** A 404 comes back as rc **1**
  with the GitHub error body (`{"message": "Not Found", "status": "404"}`) on **stdout** and
  `gh: Not Found (HTTP 404)` on stderr. A script that treats "stdout has JSON" as success will
  happily parse an error body. 401 prints `gh: Bad credentials (HTTP 401)`.
- `--jq` fail-closed: a syntax error in the program aborts with rc 1 (`unexpected token ...`) on
  stderr. A missing key is different: `--jq '.nonexistent'` prints an empty line and exits **0**
  (jq null renders as empty) — absence looks like silence, so check rc and stdout separately.
- `-t / --template` renders with Go templates and works directly on `gh api` responses with no
  `--json` needed here: `gh api repos/cli/cli -t '{{.default_branch}}'`. Formatting rules live in
  `gh help formatting`.
- Field typing: `-f key=value` is always a string; `-F key=value` coerces. Measured through an
  echo service: `-F b=true` → JSON boolean, `-F n=42` → integer, but `-F f=3.5` stays a **string**
  — no float coercion. Bodies come from `--input <file>` or `--input -` (stdin).
- Repo context: the `-R owner/repo` flag wins, then `GH_REPO=owner/repo`, then git directory.
  Measured on 2.45.0: `GH_REPO` is honored by `gh pr list`, `gh issue list` and the
  `gh api repos/:owner/:repo` placeholders — but **not** by `gh repo view`, which falls all the
  way back to git and fails with `failed to run git: fatal: not a git repository` in plain
  directories. Outside a git repo without `GH_REPO`, `:owner/:repo` placeholders fail closed:
  `unable to expand placeholder in path`.
- `gh api rate_limit --jq '.resources.core | .limit, .remaining'` reports the core REST budget
  (5000/h measured with a user token) and `.resources.search` the separate search bucket
  (30/min) — read it before loops.

## Pagination, precisely

`gh api` pagination has three shapes; each measured on 2.45.0:

- **Array endpoints (commits, milestones, most list APIs).** Without `--jq`, `--paginate`
  concatenates every page into **one big JSON array** — the natural total. With `--jq`, the
  program is applied **per page**, not over the merge: `--paginate --jq 'length'` on a
  per_page=30 stream of 230 commits prints `30 30 30 30 30 30 30 20`, not `230`. Canonical
  totals therefore skip `--jq` entirely:

  ```bash
  gh api 'repos/OWNER/REPO/commits?per_page=50' --paginate | jq 'length'
  ```

  `--slurp` does not exist on this build; upstream has it (`--slurp` + `map(length) | add`
  achieves the same), which is why per-version re-probing matters here.
- **`--paginate` forces per_page=100** unless the URL overrides it. Measured on commits without
  an explicit per_page: pages of 100, 100, 30. With `?per_page=30`, pages respected the 30.
- **Object endpoints (`search/*`) are not paginated by gh** — the pages arrive as N separate JSON
  documents joined in the stream (read them with `jq -s '...'`). Two measured traps: a plain
  `search` call returns the default 30-per-page page even when `total_count` says 448199;
  paginating one fetched **ten pages of 100 items and stopped at 1000 items because GitHub's
  search API caps at 1000 results**. total_count tells you the match population; pagination
  never gets you past the first 1000. Zero-match searches return one object with
  `total_count: 0`, rc 0 — not an error.
- **Instant total**: no pagination needed to count. `gh api -i 'repos/OWNER/REPO/commits?per_page=1'`
  prints the response status line and headers, and the `Link:` header's `rel="last"` page number
  equals the item count (230 commits ⇄ `page=230`). One request, no loops.
- Prefer the purpose-built commands for search: `gh search repos|issues|prs|code` handle the
  search API and its caps natively and accept `--sort`, `--limit` and `--json` (measured).
- Pagination is rate-limit spend: 10k commits at per_page=100 is 100 requests; at per_page=30 it
  is 334. Size the page before looping; a small `sleep` between heavy pulls respects the 5000/h
  budget measured above.

## List commands and the default-limit fence

The first-class list commands all have page-shaped defaults, and none of them announce the cap:

- Measured on one large busy repository: `gh pr list`, `gh issue list`, `gh release list` and
  `gh label list` **stop at 30 items**; `gh run list` stops at **20**. `gh workflow list`
  returned a full repo's 23 workflows in one page — treat the 30-family as its default family.
  Any loop that must see everything needs `--limit N` with N above the fence (and `--json` for
  reliable counting, since plain list lines are multi-column tables).
- `--limit 0` is **not** "list all" on 2.45.0 — it fails with rc 1: `invalid limit: 0`.
- Machine output: `--json` takes a comma-list of fields; `-q / --jq` then runs over the **whole
  array** (`gh pr list -R cli/cli --limit 2 --json number -q 'map(.number)'` →
  `[15192,15111]`). `-t / --template` formats the same array — but a bare value or a missing
  program is a hard fail: `gh pr view 1 --template '{{.title}}'` without `--json` refuses with
  **rc 1**: `cannot use --template without specifying --json`.
- **Free field discovery**: request a deliberately wrong field —
  `gh pr view 1 -R cli/cli --json bogusfield` exits 1 with `Unknown JSON field: "bogusfield"`
  followed by `Available fields:` and the **complete legal field list**. Same for
  `gh repo view ... --json bogus`, `gh run view ... --json zz`. Measured — it is the entire API
  cheat sheet printed from the one binary that actually serves it.
- List output is not sorted by gh beyond whatever the API returned; sort in jq (`-q 'sort_by(.number)'`)
  when a script's later steps assume order.

## Runs, checks, PRs — the exit-code traps

- `gh run view ID --exit-status` exits **1 when the run failed** (with a
  `To see what failed, try: gh run view ID --log-failed` hint, and a View-on-GitHub line). But
  adding `--json` **neuters the flag**: `gh run view ID --exit-status --json conclusion` on the
  same failed run exits **0** (measured, and with `--jq` too: the jq just prints `failure`, rc
  0). Scripts that fetch run state must test `.conclusion` themselves — never trust
  `--exit-status` through `--json` on this build.
- `gh run list` defaults to 20 (measured); useful fields include `databaseId`, `status`,
  `conclusion`, `workflowName`, `createdAt`, `displayTitle`, `event`, `headBranch` — recover the
  full list with the bogus-field trick.
- `gh pr checks N` prints one `name	status	time	URL` line per check and exits 0 when all pass
  (measured on a merged PR — finished check runs remain queryable); failures and pending checks
  flip rc per `gh help exit-codes`.
- Absence is silent, not an error: `gh workflow list` and `gh secret list` on a repo with none /
  no secrets exit **0 with empty output** (both measured on this repository). A "did I get
  anything" check must count lines, not read exit codes.

## Local state worth knowing

- `gh config list` prints `git_protocol`, `editor`, `prompt`, `pager`, `http_unix_socket`,
  `browser` with the user's values; `gh alias list` prints user shortcuts (they are personal —
  never assume one exists; scripts call the long form).
- `gh browse -R OWNER/REPO --no-browser` prints the URL and exits 0 — the headless
  way to turn repo/PR/issue numbers into links.
- `gh status` aggregates notifications across repos; requires nothing beyond the token's scopes.

### Recipe R1 — instant totals from the Link header

```bash
gh api -i 'repos/cli/cli/commits?per_page=1' 2>/dev/null | grep -iE '^link:' |
  grep -oE 'page=[0-9]+>; rel="last"'
```

Expected: one `page=<N>` link where N equals the repository's commit count (a five-digit number
on a busy repo, e.g. `page=2xxxx>; rel="last"`). One request instead of N.

### Recipe R2 — pagination parity: merged array vs per-page sum

```bash
gh api 'orgs/cli/repos?per_page=10' --paginate | jq 'length' > /tmp/gh_m1
gh api 'orgs/cli/repos?per_page=10' --paginate --jq 'length' | jq -s add > /tmp/gh_m2
diff /tmp/gh_m1 /tmp/gh_m2 && cat /tmp/gh_m1
```

Expected: two identical counts — `--paginate` walked `orgs/cli` as a `10 1` two-page stream
(11 repos on the measurement date) and the merged array totals the same as the per-page sum.

### Recipe R3 — typed fields and the dry-run echo

```bash
gh api https://postman-echo.com/post -f s=hello -F n=42 -F b=true -F f=3.5 |
  jq '.data | {n, b, f}'
```

Expected: `{"n":42,"b":true,"f":"3.5"}` — the boolean and integer coerced, the float still a
string. The GitHub API never saw this request; an echo service proved the body shape.

### Recipe R4 — the default-limit fence and field discovery

```bash
gh run list -R cli/cli | wc -l
gh issue list -R cli/cli | wc -l
gh label list -R cli/cli --limit 0 || echo "limit0 rejects"
gh pr view 1 -R cli/cli --json bogusfield 2>&1 | sed -n '1,3p'
```

Expected: `20` for runs, `30` for issues — the silent caps; `invalid limit: 0` plus a usage line
for `--limit 0`; and three lines starting `Unknown JSON field: "bogusfield"` / `Available
fields:` opening the full field list.

### Recipe R5 — fail-signal shapes: 404, jq abort, and the --exit-status trap

```bash
gh api repos/cli/cli/no-skillo-xyz > /tmp/gh_404.json 2>/tmp/gh_404.err; echo "404 rc=$?"
jq -r '.message, .status' /tmp/gh_404.json
cat /tmp/gh_404.err
gh api repos/cli/cli --jq '][' || echo "jq-abort rc=$?"
FAILID=$(gh run list -R cli/cli --limit 100 --json databaseId,conclusion |
  jq -r '[.[]|select(.conclusion=="failure")][0].databaseId // empty')
if [ -n "$FAILID" ]; then
  gh run view "$FAILID" -R cli/cli --exit-status --json conclusion >/dev/null; echo "json=$?"
  gh run view "$FAILID" -R cli/cli --exit-status >/dev/null 2>&1; echo "plain=$?"
fi
```

Expected: `404 rc=1` with `Not Found` / `404` read out of the **stdout** body and
`gh: Not Found (HTTP 404)` from stderr; a jq-syntax abort at rc 1; and — for whatever failed run
the last 100 contain — `json=0` next to `plain=1`: the same failing run, exit code flipped by
the presence of `--json`.

### Recipe R6 — rate-limit guard

```bash
gh api rate_limit --jq '"core " + (.resources.core | (.limit|tostring) + " " + (.remaining|tostring))'
gh api rate_limit --jq '"search " + (.resources.search | (.limit|tostring) + " " + (.remaining|tostring))'
```

Expected: two lines like `core 5000 4998` and `search 30 19` — read `.remaining` before any
pull-heavy script and refuse to start a large loop below a sane threshold.

## Version hygiene

All behavior facts above were measured on gh 2.45.0 (Ubuntu distro build) in one session; the
upstream release line was 2.106.1 at measure time. Re-probe before trusting on other builds —
especially: whether `--paginate` merges array pages without `--jq` (upstream `--slurp` changes
the natural idiom), whether `--limit 0` means "all" (newer gh has a documented all-values
mode), whether `-F` coerces floats, whether `--json` still neuters `--exit-status` on
`gh run view`, and every `Unknown JSON field` / `invalid limit` error string. The command
surface also drifts (`attestation`, `rules` and newer commands do not exist on 2.45.0): rely on
`gh help` of the installed build, not on this page, for what exists.
