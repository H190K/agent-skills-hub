---
name: trace-mcp
description: "Use when an agent repeatedly reads the same repo structure — symbol search, outlines, call/import graphs, test-coverage gaps, change-impact, quality gates or security scans should come out of a precomputed code graph over MCP instead of file reads. Covers install traps, indexing/coverage traps, the preset/deferral surface, the batch call doctrine, and the server + CLI exit-code matrix; measured live on the installed binary."
version: 2.0.1
author: H190K (original; upstream Nikolai Vysotskyi/trace-mcp, MIT; behavior verified live)
license: MIT
platforms: [linux, macos, windows]
---

# Trace — precomputed code intelligence, served over MCP

## Overview

`trace-mcp` indexes a repository into a local SQLite code graph (files, symbols, import/call/test-cover
edges, routes, env keys) and serves that graph over MCP so an agent can *ask* instead of *read*:
symbol search, outlines, call graphs, change-impact, security and quality answers in one tool call.
Its project describes itself (npm + GitHub listing, measured on 3.44.14): *"Framework-aware code
intelligence MCP server — 91 framework integrations, 81 languages, 72.7% fewer input tokens to
review a pull request, comprehension at parity." Not a distributed-tracing or logging server.*

Every behavior below was measured against a real installed build
([nikolai-vysotskyi/trace-mcp](https://github.com/nikolai-vysotskyi/trace-mcp), `npm i -g trace-mcp`,
v3.44.14, Node 22.22; upstream MIT) by driving the server over stdio and running the CLI on a
fixture repo; re-measure version-specific claims with `trace -v` and a one-shot `tools/list` before
relying on them. This skill is original text written from the observed binary, not upstream
documentation.

## Install

```bash
# requires Node >= 22 (package engines: ">=22.0.0"; below that it fails at startup, at a tool call)
npm install -g trace-mcp
trace -v               # `trace` and `trace-mcp` are two bins of the same dist/cli.js
```

- **Never `npm install -g trace`** — that exact name belongs to an unrelated legacy package
  ("Creates super long stack traces", last published years ago). The npm package stays
  `trace-mcp`; only the binary verb shortened.
- Pinned setups: `npx -y trace-mcp@3 serve` in an MCP config keeps the server at a chosen major.
- **One telemetry ping per day by default** (anonymous: version, OS, client, counts; the first
  `trace add` prints the notice). Disable with `TRACE_MCP_TELEMETRY=off` or
  `telemetry.usage_ping: false` in `~/.trace/.config.json`.
- State lives in `~/.trace/` (`.config.json`, `registry.json`, `index/<name>-<12-hex>.db`,
  plus daemon files). Strings or docs naming `~/.trace-mcp/` refer to the legacy home, used only
  as a fallback.

## Register and index

```bash
cd your-repo
trace add . --json       # detect frameworks, create DB, register, index immediately
trace list               # registered projects + DB health + last indexed
trace index -f .         # full reindex (plain `trace index [dir]` = incremental)
trace doctor             # registry/DB integrity + competing-tool check
trace prune              # audit index DBs — dry-run by default; script deletion needs --apply
trace remove . --force   # unregister + delete DB (remove prompts interactively, default No)
```

Measured on a fixture: `add` printed the detected framework from `package.json` (`express`), the
DB path `~/.trace/index/repo-fc3f299fb161.db` (hash of the root path), and per-stage edge logs
(ES-module imports, call edges, heritage edges, `.env` **keys only**). It also wrote the project
into the global config: `~/.trace/.config.json` gains a `projects["<root>"]` section with `include`
globs like `["middleware/**/*.{ts,js}", "routes/**/*.{ts,js}", "src/**/*.{ts,tsx,js,jsx}"]`.

### Coverage traps (all measured)

- **The `include` globs confine the index.** A top-level source folder outside them (`generated/`,
  `lib/`, `packages/`) is *not indexed at all* — it is not even listed as skipped, and the DB's
  `files` table simply lacks it. Extend `include` in `~/.trace/.config.json` (global) or the
  project-local override, copying the defaults alongside your addition — a per-project `include`
  **replaces** the built-in list (the config merge is shallow), it does not extend it.
- **`.traceignore` (project root, gitignore syntax) means "completely skipped"** — files are not
  indexed, unlike `.gitignore` where files are graph-indexed but content is hidden from output.
  Use `.traceignore` for generated code/vendored junk; use `.gitignore` semantics for secrets.
- `.gitignore` itself is **not** honored (its dirs still get indexed unless named in the above).
- Built-in skip dirs (`node_modules`, `.git`, `dist`, `build`, `.next`, `__pycache__`, `.venv`,
  `vendor`, `coverage`, `.turbo`, ...) can only be *added to*, never un-skipped — a dir with real
  source named like a built-in skip needs renaming.
- **`trace index` is silent on stdout** — every progress/skip/completion line is pino JSON on
  *stderr* (a `"skippedDirs":[...]` log line lists top-level skips). `trace add` is the pretty
  one (stdout boxes with the summary). Scripts that parse `index` output are parsing nothing.

## Wire the MCP server

Two transports. Pick **stdio** for one-process-per-repo agent sessions (project auto-detected from
the cwd); pick the **HTTP daemon** to share one warm index across many projects.

```json
{ "command": "trace", "args": ["serve"], "env": { "TRACE_MCP_TELEMETRY": "off" } }
```

- `TRACE_MCP_NO_DAEMON=1` forces a deterministic local-only session. Without it, a stdio session
  *auto-spawns a shared daemon* to back its index — a `node ... cli.js serve-http --port 3741`
  process that **outlives the client session**. `trace daemon stop` kills it; `trace daemon
  start|stop|restart|status|logs|stats` (subcommand hidden from the main help) manages the daemon.
- `serve-http` serves `http://127.0.0.1:3741/mcp?project=/abs/repo` (or header
  `X-Trace-Project`, or `params._meta["traceMcp/projectRoot"]`). Measured trust boundary: **there
  is no authentication anywhere** — `/mcp` answers `initialize` with or without `?project=`, and
  the project selector can name any directory the process can read. A non-loopback `--host` is
  refused outright (*"Refusing to bind --host 0.0.0.0: … unauthenticated … Pass --allow-remote if
  that is what you intend"*) — never place this daemon on a network.
- One-shot probe drive (initialize → tools/list works as a CI/feasibility smoke):

```bash
printf '%s\n%s\n%s\n' \
 '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0.0.1"}}}' \
 '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
 '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
 | timeout 60 trace serve
```

Measured handshake: `serverInfo` `{name:"trace", version:"3.44.14", title:"Trace — Code
Intelligence"}`, capabilities `tools/resources/prompts`, shutdown on `stdin-end`.

### `trace init` deliberately writes agent config — audit first

`trace init` is global setup that writes files, not just an MCP entry. Run `trace init --dry-run
--json` first (it prints the full write plan). Measured plan and then real run: a launcher shim
`~/.trace/bin/trace`, hook scripts in `~/.claude/hooks/` wired into `~/.claude/settings.json`
(a `PreToolUse` guard on `Read|Grep|Glob|Bash|Agent`, a `PostToolUse` reindex on
`Edit|Write|MultiEdit`, `PreCompact`, worktree create/remove, and the four lifecycle hooks), an
MCP entry in the client config under key `trace`, and a routing block in agent instruction files.

- Enforcement tiers: **Base** (instruction block only), **Standard** (adds guard hooks), **Max**
  (adds a third-party `tweakcc` run that patches the Claude Code product's system prompts — an
  external tool shelling out to `npx -y tweakcc@4.4.0 --apply`). `--yes` non-interactive defaults
  to Max; measured: `~/.trace/.config.json` gained `tools.agent_behavior: "off" → "strict"` and
  the tweakcc step degraded gracefully when tweakcc was unavailable (non-fatal, exit 0, with a
  manual-apply hint). `--skip-hooks` avoids the hooks, `--skip-mcp-client/--skip-claude-md/
  --skip-app` narrow the rest, `--mirror` opt-in installs the output-rewriting Read/Bash hook.
- **Downgrading does not undo**: re-running `init` at a lower tier removes nothing. Uninstalling:
  `trace setup-hooks --uninstall --global` (guard hook) and `--uninstall --global --lifecycle`
  (the four lifecycle hooks) — measured leftover after both: the reindex, PreCompact and worktree
  hooks are **not** removed by any CLI flag (edit the settings file by hand).
- `TRACE_MCP_MIRROR_DISABLE=1` (any non-empty value) makes the mirror hook pass output through.

## Tool surface: presets and the deferral gate

Presets via `--preset` on `serve`, env `TRACE_MCP_PRESET`, or config `tools.preset`. Tools/list
measured on 3.44.14, same session family:

| preset | tools/list measured |
|------------|---------------------|
| router | 10 (meta only: load_tools, batch, plan_turn, preset/savings/analytics, session) |
| minimal (default) | 29 |
| state | 20 |
| design | 21 |
| review | 33 |
| perf | 35 |
| security | 36 |
| architecture | 42 |
| dev | 44 |
| standard | 56 |
| full | 178 |

- A preset is a **deferral, not a restriction**: tools outside it are registered but hidden from
  `tools/list`. On the default preset exactly **149 tools** are deferred (measured:
  `load_tools` with no arguments returns `deferred_tools`), including `get_tests_for`,
  `get_untested_symbols`, `get_dead_code`, `scan_security`, `taint_analysis`, `get_request_flow`,
  `get_env_vars` — all reachable without changing the preset (doctrine below).
- A typo'd or newer-than-installed preset name **falls back to `minimal`** with a warning naming
  the available presets (since v3.12 it intentionally fails *toward the cheap surface*).
- `get_preset_info` reports one flat registry snapshot (measured on 3.44.14: `registered_tools`
  19, `deferred_tools` 149 — the `preset` argument is not echoed and `active_preset` stays
  whatever `serve` was launched with) — the counts *disagree* with `tools/list` (29 on the same
  build). Trust the measured `tools/list`.
- Framework-conditional tools (`get_request_flow`, `get_component_tree`, `get_model_context`, ...)
  only serve a project whose framework was detected at index time — `get_project_map.frameworks`
  is the ground truth.
- `tools.exclude` is a hard restriction: `load_tools` reports excluded names under `blocked`
  and never serves them (including through `batch`'s dispatch).
- Client-profile suppression: on recognized hosts (`claude-code`, `codex`, `cursor`) the profile
  hides tools the host already has — measured list includes `search_text` and
  `discover_hermes_sessions`. A suppressed tool stays callable by name and
  `load_tools({"tools":["search_text"]})` restores it; `client_profile: "off"` disables the layer.
- Cost note (upstream-measured): serialized tools/list ≈ 7.8k tokens on `minimal` vs 36.3k on
  `full`; `router` is 1.6k.

### The call doctrine: load_tools, then batch

Deferred tools fail *differently* from unknown tools, and activation is subtle:

1. `tools/call` on a deferred (or loaded-not-yet-bound) tool answers a tool-call **error result**:
   `MCP error -32602: Tool <name> disabled` (measured identically for `get_request_flow` and
   `get_untested_symbols`).
2. `tools/call` of `load_tools` with `{"tools":["..."]}` (or `{"preset":"review"}`) answers
   `{"loaded":[...], "already_loaded":[], "unknown":["bogus_tool_xyz"], "blocked":[],
   "still_deferred":[], "hint":"...", "tools":[<full schemas>]}` (measured key set on 3.44.14) and
   emits `notifications/tools/list_changed`. Unknown names are reported, not fatal;
   each loaded tool arrives with its full JSON schema — free argument discovery.
3. Even after `load_tools` replies **loaded**, a direct `tools/call` of that tool still answers
   `disabled` and `tools/list` still lists the same 29 names (measured twice, including a re-list
   after `list_changed`). Treat in-session direct calls as unreliable for deferred tools.
4. **The reliable path is `batch`** — it dispatches by name against the whole registry, deferred
   tools included, *without loading them first* (measured). Max 10 calls per batch.

```json
{"jsonrpc":"2.0","id":10,"method":"tools/call","params":{
  "name":"batch","arguments":{"calls":[
    {"tool":"get_dead_code","args":{"file_pattern":"src/*.ts"}},
    {"tool":"get_untested_symbols","args":{}}
  ]}}}
```

Measured `batch` response: `{"batch_results":[{"tool":...,"result":{...}},...],"total":2}`.
Validation nuance: argument errors fail *before* the availability gate — a wrong-args call to a
disabled tool returns a zod error (`expected string, received undefined at <param>`), which is not
a success signal; fix the args and mind rule 3.

Retired names fail helpfully (measured, verbatim): `get_dead_exports` → *"Tool get_dead_exports
was removed in trace-mcp v2.0.0. Use get_dead_code { file_pattern, mode: \"exports_only\" } instead
— it accepts the same arguments and returns the same shape."* `pin_symbol`, `pin_file`,
`search_with_mode`, `get_untested_exports`, `get_session_resume`, `get_project_memo` were retired
at the same major.

## Core queries (measured response shapes)

Locate a symbol first via `search`/`get_outline`; ids look like
`src/service.ts::MemoryTaskService#class` (`path::Name#kind`).

- `search` `{"query":"TaskService"}` — FTS over symbol names/signatures: `items[]` with
  `symbol_id`, `kind`, `signature`, `file:line`, `score`, `_freshness`. It is **not semantic**:
  a natural-language query ("order total discount") returns `items:[]` with
  `{"verdict":"not_found","suggestion":"…Do not retry with similar terms. Try fuzzy=true or use
  search_text…"}`. A symbol-name miss now falls back to content automatically (measured
  `search_mode:"symbol_miss_text_fallback"` with per-hit `file/line/column/context`). Loose names
  still reach `apply_discount`-shaped targets via `fuzzy:true`.
- `search_text` `{"query":"MAX_ITEMS"}` — raw content: per-file `hits[]` with `line`, `column`,
  `context` (matched line prefixed `> 3:`), totals, `truncated`/`timed_out` flags.
- `get_symbol`/`get_call_graph` errors are structured: `{"error":{"code":"NOT_FOUND",
  "message":"'…' is not in the index","reason":"unknown_symbol","help":"Symbol IDs have the form
  `path/to/file.ts::Name#kind` …"}}` — the help names the next move (add `#kind`, or search).
- `get_change_impact` `{"file_path":"src/service.ts"}` — measured: `summary` (affected
  files/symbols/max depth), `risk` `{score:0.17, level:"low", untestedRatio, mitigations:[...]}`
  and `affectedTests`. The risk score is the PR-triage answer; check `affectedTests` before
  editing shared code.
- Server resources: `project://map` (project overview JSON) and `project://health` (index status).
- Serving an **unregistered** directory works: the session auto-detects a root, creates an
  ephemeral `~/.trace/index/<name>-<hash>-session-<id>.db`, and tools answer
  `"status":"empty"` with a `next_steps` hint (run `trace add`). No registry entry is created.

## CLI batteries (exit codes measured)

- `trace check` — quality gates on the index. Exit **0 = pass, 1 = fail**. Measured gate set:
  `max_cyclomatic_complexity`, `max_circular_import_chains`, `max_tech_debt_grade` (actual vs
  letter threshold), `max_security_critical_findings`. JSON via `--format json` — but **stdout
  carries a plain-text banner line before the JSON** ("No quality gate rules configured. Using
  defaults." on a default config): naive JSON parsers die. `--fail-on none` did **not** rescue a
  failing security-critical gate (still rc 1) — a critical security finding over the threshold
  fails closed. `--config <path>` points at a custom `quality_gates` section; SARIF exists.
- `trace scan-security` — OWASP-style scan, JSON/SARIF out, `summary` by severity + `findings[]`.
  Default `--fail-on high` (rc 1 at/above high measured; `--fail-on critical` rc 1 with a critical
  finding; `--fail-on none` rc 0). Findings carry `file`/`line`/`severity`. Known limitation
  (measured): a SQL-interpolation call through a locally-synthesized module stub went unreported —
  the scan is heuristic; don't treat "no findings" as audited.
- `trace ci-report --base <ref> --head <ref>` — markdown/json PR change-impact report (blast
  radius with edge types + depths, risk table per changed file, deployment impact). **`--fail-on`
  defaults to empty (no rc-1 gating)** — CI must pass the level explicitly (`critical|high|medium`).
  `--save-baseline` + `--fail-regression` turn it into a no-regression gate. `--index` re-indexes
  first.
- `trace savings` — token-savings ledger; prints "not enough data yet" until ~25 instrumented
  calls. `trace benchmark [path]` — synthetic token-waste estimate. `trace upgrade` — migrations +
  reindex after an npm version bump. `trace index-file <file>` — single-file incremental reindex
  (what the reindex hook calls).

## Gotchas, consolidated

1. `npm i -g trace`, not `trace-mcp`, installs a stranger's package (`trace` ≠ `trace-mcp`).
2. Deferred tools: direct `tools/call` returns `-32602 ... disabled` even after `load_tools` says
   loaded, and `tools/list` does not grow — call deferred tools through `batch` (max 10 calls).
3. `get_preset_info.toolCount` ≠ measured `tools/list` on every preset; presets fall back to
   `minimal` on a typo (cheap-on-fail since v3.12).
4. `include` globs confine the index silently (new top-level dirs need a config edit; per-project
   `include` replaces the defaults, shallow merge); `.traceignore` skips files outright.
5. `trace index` logs to stderr only; `trace add` prints to stdout. Parse the one you run.
6. A stdio session auto-spawns a daemon that outlives the session; `TRACE_MCP_NO_DAEMON=1` or
   `trace daemon stop` for deterministic runs. The HTTP daemon is unauthenticated loopback-only
   by design; non-loopback binds are refused without `--allow-remote`.
7. `trace init` writes agent configs in tiers; Max (the `--yes` default) includes a third-party
   system-prompt patch via tweakcc — audit with `--dry-run --json`, avoid with `--skip-hooks`,
   and know the uninstall flags leave reindex/PreCompact/worktree hooks behind.
8. `trace remove` prompts (default No) — `--force` in scripts; `trace prune` deletes nothing until
   `--apply`; `check`/`scan-security`/`ci-report` are read-only.
9. The CLI's top help banner ("Framework-Aware Code Intelligence for Laravel/Vue/Inertia/Nuxt")
   is stale against the binary's own broader self-description — the banner is cosmetic.

## Verify it yourself

Self-contained checks (each block rc 0 end-to-end; blocks 2–5 self-bootstrap the binary):

```bash
# 1 — install + version (adjust the major pin after an upstream major)
npm install -g trace-mcp >/dev/null 2>&1
trace -v | grep -Eq '^3\.' || { echo "version check"; exit 1; }

# 2 — one-shot stdio handshake: serverInfo shape + capabilities
set -eu
out=$(printf '%s\n%s\n%s\n' \
 '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0.0.1"}}}' \
 '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
 '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
 | timeout 60 trace serve || true)
echo "$out" | grep -q '"name":"trace"' || { echo "serverInfo"; exit 1; }
echo "$out" | grep -q '"version":"3.44.14"' || { echo "version drift: re-measure"; exit 1; }

# 3 — preset ladder (29 default, 56 standard; adjust counts on version bump)
command -v trace >/dev/null 2>&1 || { npm install -g trace-mcp >/dev/null; }
set -eu
for spec in minimal:29 standard:56; do
  p="${spec%%:*}"; n="${spec##*:}"
  printf '%s\n%s\n%s\n' \
   '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}' \
   '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
   '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
   | timeout 90 trace serve --preset "$p" > p.out || true
  python3 - "$p" "$n" <<'PY'
import json, sys
lines = [json.loads(l) for l in open('p.out') if l.strip()]
tl = [r for r in lines if r.get('id') == 2][0]
names = [t['name'] for t in tl['result']['tools']]
preset, want = sys.argv[1], int(sys.argv[2])
assert len(names) == want, f"preset {preset}: {len(names)} tools, wanted {want}"
print(f"preset {preset}: {len(names)} tools ok")
PY
done

# 4 — the batch doctrine: deferred tool reachable by name on the default preset
set -eu
command -v trace >/dev/null 2>&1 || { npm install -g trace-mcp >/dev/null; }
f=$(mktemp -d); cd "$f"
git init -q .   # trace add requires a project-root marker
printf 'export const a = 1;\n' > src.ts
trace add . >/dev/null 2>&1
out=$(printf '%s\n%s\n%s\n' \
 '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}' \
 '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
 '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"batch","arguments":{"calls":[{"tool":"get_dead_code","args":{"file_pattern":"src.ts"}}]}}}' \
 | timeout 90 trace serve || true)
echo "$out" | grep -q 'batch_results' || { echo "batch envelope"; exit 1; }
echo "$out" | grep -q 'get_dead_code' || { echo "batch dispatch"; exit 1; }
echo "$out" | grep -q 'disabled' && { echo "batch unexpectedly gated"; exit 1; }
echo "batch doctrine ok"

# 5 — index is stdout-silent + doctor healthy
set -eu
command -v trace >/dev/null 2>&1 || { npm install -g trace-mcp >/dev/null; }
f=$(mktemp -d); cd "$f"
git init -q .   # trace add requires a project-root marker
printf 'def main():\n    return 1\n' > m.py
trace add . --json >/dev/null 2>&1
sout=$(trace index -f . 2>/dev/null || true)
[ -z "$sout" ] || { echo "index leaked stdout"; exit 1; }
trace doctor >/dev/null 2>&1
echo "cli battery ok"
```

## Cleanup

```bash
trace remove . --force     # per project
trace daemon stop          # kill the daemon + stop auto-spawn
npm rm -g trace-mcp        # remove the binary
```

`~/.trace/` holds the remaining state (registry, config JSONC, DBs); delete it manually for a
full reset (uninstall leaves it). That config is JSONC — it carries `//` comments, so a plain
`json.load` of it fails; strip comments first.

## See also

`skills/mcporter` — drive this (or any) MCP server from the shell with one-shot calls and selector
syntax instead of hand-rolled JSON-RPC.
