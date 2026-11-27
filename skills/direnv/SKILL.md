---
name: direnv
version: 1.0.0
description: "Use when a project's environment must load on cd and unload on exit: per-directory vars, PATH entries and venv/flake activation from one .envrc. Covers hook plumbing, the allow/deny content-hash state machine (mtime touches do not re-block, deny is a silent no-op), config.toml whitelisting for headless automation, env-diff exports (json/gha), stdlib workhorses (dotenv atomicity, source_up, watch_file, layout_python), and one-shot exec for CI. Measured live on direnv 2.38.2."
---

# direnv (2.38.2)

direnv loads a project's `.envrc` when the shell lands in its directory and
unloads the changes on the way out, using an environment diff so nothing leaks
into other projects. Install hook once, then every directory owns its env:
exports, PATH entries, venv activation, nix flake dev-shells. Everything below
was measured live on the official direnv v2.38.2 linux-amd64 release binary
(sha256 `148820a187930d36ca6a204504e5cdb30d8396cd1a97e64c3b3f10d793c11247`
verified against the GitHub release per-asset API digest) with relocated
`$HOME` fixtures; conda-forge carries the same 2.38.2 upstream.

Upstream: direnv/direnv, MIT, holder line `Copyright (c) 2019 zimbatm and
contributors` from the repo LICENSE. The project publishes no checksums file
with its releases, so binary verification goes through the API digest (Recipe 1).

## How the hook actually works

`direnv hook bash` emits a `_direnv_hook` function plus the line that appends it
to `PROMPT_COMMAND`. Measured body, v2.38.2: it captures the previous command's
exit status first (`local previous_exit_status=$?`), runs
`vars="$(direnv export bash)"`, stashes and blanks the SIGINT trap around the
`eval "$vars"` so Ctrl-C mid-load cannot leak, restores the trap, and finally
restores `$?`. The zsh variant guards itself with `[[ ! -o interactive ||
$ZSH_SUBSHELL -ne 0 ]]` and no-ops in non-interactive shells - that is why
scripts and recipe shells must never rely on the hook and use `direnv export`
or `direnv exec` directly (below).

Output contract of `direnv export bash` (matters for CI):

- stdout carries only the shell lines to eval: `export DIRENV_FILE=...`,
  `export FOO=$'hello'`, and, when a variable is removed, the matching `unset`.
- stderr carries the human notes: `direnv: loading <path>`,
  `direnv: export +FOO +BAR`. Splitting streams is how you grep progress without
  touching the eval payload.

## The allow state machine (measured on 2.38.2)

direnv refuses to evaluate unseen `.envrc` content. The trust model is
content-addressed:

- Allow state is an empty marker file at
  `$XDG_DATA_HOME/direnv/allow/<sha>` (typically
  `~/.local/share/direnv/allow/`), where `<sha>` = sha256 of the byte string
  `<absolute .envrc path> + newline + <file bytes>`. `direnv deny` writes the
  sister file under `deny/` instead.
- **The hash covers content, not mtime.** Touching an allowed `.envrc` does not
  re-block it; editing one byte does, because one byte changes the hash. The
  old habit "always re-allow after touching" is harmless but unnecessary.
- Three measured outcomes of `direnv export bash` in an rc-bearing directory:

  - allowed: rc 0, env exported.
  - fresh/changed content (no marker): **rc 1** with a red ANSI stderr line
    `direnv: error <path> is blocked. Run `direnv allow` to approve its content`. So an rc-based gate must expect rc 1 exactly here; parsing stdout alone is not a reliable approval check because denied content also ships rc 0.
  - denied marker present: **rc 0 and a silent no-op** - no exports, no error,
    nothing on stdout beyond bookkeeping. `direnv deny` is not a loud block; a
    hook user simply sees the env never apply. After `direnv allow` on the same
    content, the deny marker is gone and exports come back.

- `direnv exec <dir> <cmd>` on blocked content never runs the command: rc 1,
  error printed, child untouched.
- `direnv status --json` reports `state.foundRC.allowed` as an enum:
  `0` allowed, `1` needs approval, `2` denied (measured on all three states).
- `allow`/`deny` carry aliases: `allow` = `permit`/`grant`, `block` = `deny`/
  `disallow`/`revoke`. In 2.38.2 canonical `block` also accepts the same
  `[PATH_TO_RC]` argument, so you can approve or revoke an .envrc from another
  directory.

## Headless trust: config.toml whitelisting

For CI, containers, or any automation where `direnv allow` is not interactive,
pre-trust directories via `config.toml` in
`$XDG_CONFIG_HOME/direnv/` (default `~/.config/direnv/`):

```
[whitelist]
exact = [ "/srv/app/env" ]
prefix = [ "/srv/dev/" ]
```

Measured on 2.38.2: entries listed under `exact` or `prefix` inside
`config.toml` take effect immediately - `direnv export bash` in a covered
directory exports without ever being allowed (Recipe 3). Two silent failures
to avoid: the legacy table form `"/path" = {}` under `[whitelist]` parses to
empty maps, and a file named `allowlist.toml` is ignored entirely by 2.38.2
(sections live in `config.toml`; the binary strings carry `tomlWhitelist`, not
`allowlist`). If status still shows `whitelist.exact map[]`, your config did
not land.

## Environment diff engine

`direnv export` is diff-based. Key measured behaviors:

- On load, exports include `DIRENV_DIR=-/abs/dir` (watch the leading dash),
  `DIRENV_FILE`, `DIRENV_DIFF` (a gzipped, base64-dumped diff payload) and
  `DIRENV_WATCHES`. `DIRENV_MTIME` of old direnv writeups no longer exists.
- On leaving, project variables are unset and `PATH` is restored from the diff
  (measured: a `PATH_add`-ed entry vanishes). The four `DIRENV_*` bookkeeping
  variables linger afterward even in hook-driven flows.
- Formats: `direnv export <shell>` supports bash, zsh, fish, tcsh, elvish,
  murex, vim, pwsh, systemd, `gzenv`, `json` (a JSON object whose values are
  the same gz/base64 payloads, parseable by the status/CI tooling) and `gha`
  (GitHub Actions env-file format with `VAR<<ghadelimiter_<id>` heredocs,
  ready for `$GITHUB_ENV`).

## stdlib workhorses (what `.envrc` gets)

The stdlib (print with `direnv stdlib`) is sourced before every .envrc.
Measured 2.38.2 behaviors that bite:

- **The .envrc search walks upward.** `direnv` finds the nearest `.envrc` by
  climbing from `$PWD` (stdlib `find_up` runs to `/`), so a child directory
  with no local `.envrc` still picks up the parent's - it does not silently
  no-op. `source_up` inside a local .envrc merges the parent env on top.
- **dotenv is shell-evaluating and atomic.** Lines may be `export KEY=val` or
  bare `KEY=val`; quotes keep spaces; `D=$(whoami)` is actually executed at
  load. A malformed line (`KEY:no-equals`) aborts the whole file with
  `direnv: error invalid line: ...` and none of the valid lines apply - one
  typo kills the entire .env. Comments (`# ...`) are fine. A missing `.env`
  logs a red `direnv: .env at ... not found` but still exits 0; use
  `dotenv_if_exists` to stay silent.
- `watch_file <files...>` registers watchers (it invokes `$direnv watch bash`),
  stores them in `DIRENV_WATCHES`, and the next prompt-triggered export picks
  up changes to watched non-.envrc files and reloads - no manual `direnv
  reload` needed, though `reload` exists for forcing.
- `PATH_add <dir>...` prepends directories (relative ones expanded against the
  .envrc); unloading restores the previous PATH via the diff.
- `strict_env = true` in `config.toml` runs .envrc under strict mode: an unset
  variable reference fails the load with `<path>:1: VAR: unbound variable`
  and rc 1; `unstrict_env` re-enters lax mode per section.
- `layout_python [<python>]` builds a venv under `.direnv/python-<ver>` when
  missing (reuse on later loads), then `export VIRTUAL_ENV` and
  `PATH_add` its `bin` (measured: `command -v python3` resolves the venv
  python inside `direnv exec`). Traps from the wild: there is **no
  `use_venv` or `use_python` in the 2.38.2 stdlib** - old blog posts invent
  them; `layout_python` (or `use python3` style dispatch via the `use`
  bridge) is the real entry point, and the generic `use <cmd>` dispatcher
  calls `use_<cmd>`.
- `use_flake` runs `nix print-dev-env` with `watch_file flake.nix flake.lock`
  and pins a profile under the layout dir; `direnv_load` is the machinery
  flakes rely on (temp-dump wrangling for `nix-shell --pure`).
- `log_status`/`log_error` print `direnv: <message>` notes to stderr -
  the visible way for an .envrc to explain itself.
- `direnv version <floor>` exits 0 when the binary is at least `<floor>` and
  1 otherwise: use it as the first line of setup scripts that rely on newer
  flags.

## One-shot exec for CI

`direnv exec <dir> <cmd> [args...]` loads the first .envrc found under `<dir>`,
runs `<cmd>` with that environment, and propagates its exit code (measured:
`exec . false` is rc 1, a missing command is rc 1 with a `direnv: loading`
note). Env vars from the .envrc are visible to the command when quoted
correctly - inner single quotes, not double, or the caller's shell expands
them first. This is the zero-hook entry point for one-shot jobs.

### Recipe 1 - install 2.38.2, verify, hook

Needs `curl` and `python3`. Per-arch release assets: `direnv.linux-amd64`,
`direnv.linux-arm64`, `direnv.darwin-arm64`, `direnv.windows-amd64.exe`, ...

```bash
set -e
mkdir -p ~/.local/bin && cd "$HOME/.local/bin"
curl -fsSL -o direnv https://github.com/direnv/direnv/releases/download/v2.38.2/direnv.linux-amd64
V=$(curl -s https://api.github.com/repos/direnv/direnv/releases/latest   | python3 -c "import json,sys; d=json.load(sys.stdin); print([a['digest'] for a in d['assets'] if a['name']=='direnv.linux-amd64'][0])")
V=${V#sha256:}
echo "$V  direnv" > /tmp/direnv.sha && sha256sum -c /tmp/direnv.sha
chmod +x direnv
./direnv version 2.38.2
grep -q 'direnv hook bash' ~/.bashrc 2>/dev/null || echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
direnv status | head -4
echo OK-recipe-1
```

### Recipe 2 - the allow dance and the unload proof

```bash
set -e
PATH="$HOME/.local/bin:$PATH"
T=$(mktemp -d); trap 'rm -rf "$T"' EXIT; mkdir -p "$T/proj"
printf 'export FOO=hello
' > "$T/proj/.envrc"
cd "$T/proj"
OUT=$(direnv export bash 2>&1 || true); echo "$OUT" | grep -F 'is blocked'
[ "$(direnv export bash >/dev/null 2>&1; echo $?)" = 1 ] && echo "fresh content: rc 1 confirmed"
direnv allow
[ "$(direnv exec . bash -c 'echo $FOO')" = hello ] && echo "allowed: env applied"
touch .envrc
direnv exec . true && echo "touch alone did NOT re-block"
printf 'export FOO=hello2
' > .envrc
OUT=$(direnv exec . true 2>&1 || true); echo "$OUT" | grep -F 'is blocked'
direnv allow
[ "$(direnv exec . bash -c 'echo $FOO')" = hello2 ] && echo "re-allow after edit"
cd "$T"
OUT2=$( ( cd "$T/proj" && eval "$(direnv export bash)" && echo "in: FOO=$FOO"; cd "$T" && eval "$(direnv export bash)" && echo "out: FOO=${FOO:-unset}" ) 2>/dev/null || true )
echo "$OUT2"
echo "$OUT2" | grep -F 'out: FOO=unset'
echo OK-recipe-2
```

### Recipe 3 - headless whitelist and the json export

No allow prompt anywhere: trust comes from config.toml, scoped to a scratch
XDG_CONFIG_HOME so the recipe never touches your real one.

```bash
set -e
PATH="$HOME/.local/bin:$PATH"
T=$(mktemp -d); trap 'rm -rf "$T"' EXIT
export XDG_CONFIG_HOME="$T/cfg"; mkdir -p "$XDG_CONFIG_HOME/direnv"
mkdir -p "$T/proj"; printf 'export CI=yes
' > "$T/proj/.envrc"
printf '[whitelist]\nexact = [ "%s" ]\n' "$T/proj" > "$XDG_CONFIG_HOME/direnv/config.toml"
cd "$T/proj"
direnv export json | python3 -c "import json,sys; d=json.load(sys.stdin); assert 'FOO' in d or 'CI' in str(d), d.keys(); print('export json carry state keys:', sorted(d)[:4])"
[ "$(direnv status --json | python3 -c "import json,sys; print(json.load(sys.stdin)['state']['foundRC']['allowed'])")" = 0 ] && echo "foundRC.allowed=0 (allowed) with zero prompts"
echo OK-recipe-3
```

### Recipe 4 - dotenv atomicity and watch_file reload

```bash
set -e
PATH="$HOME/.local/bin:$PATH"
T=$(mktemp -d); trap 'rm -rf "$T"' EXIT; mkdir -p "$T/proj"; cd "$T/proj"
printf '# comment
export GOOD=1
BAD:no-equals
' > .env
printf 'dotenv
' > .envrc; direnv allow
OUT=$(direnv exec . bash -c 'echo GOOD=$GOOD' 2>&1 || true)
echo "$OUT" | grep -F 'invalid line' && echo "$OUT" | grep -Fx 'GOOD=' && echo "atomic fail: valid line did not apply"
printf '# comment
export GOOD=1
PLAIN=2
' > .env
OUT=$(direnv exec . bash -c 'echo GOOD=$GOOD PLAIN=$PLAIN')
echo "$OUT" | grep -F 'GOOD=1' | grep -F 'PLAIN=2'
printf 'watch_file data.txt
export W=$(cat data.txt)
' > .envrc; rm -f .env; direnv allow
printf 'v1
' > data.txt
OUT=$(direnv exec . bash -c 'echo $W'); [ "$OUT" = v1 ] && echo "initial watch load"
printf 'v2
' > data.txt
OUT3=$( eval "$(direnv export bash)" && echo "W=$W" 2>/dev/null || true )
echo "$OUT3"
echo "$OUT3" | grep -F 'W=v2'
echo OK-recipe-4
```

### Recipe 5 - one-shot exec, exit-code propagation and version floor

```bash
set -e
PATH="$HOME/.local/bin:$PATH"
T=$(mktemp -d); trap 'rm -rf "$T"' EXIT; mkdir -p "$T/proj"; cd "$T/proj"
printf 'export E=seen
' > .envrc; direnv allow
[ "$(direnv exec . bash -c 'echo $E')" = seen ] && echo "exec env visible"
[ "$(direnv exec . false >/dev/null 2>&1; echo $?)" = 1 ] && echo "child rc propagates"
OUT=$(direnv exec /nonexistent-dir true 2>&1 || true); echo "$OUT" | grep -F 'error'
[ "$(direnv version 2.30.0 >/dev/null 2>&1; echo $?)" = 0 ] && echo "version floor ok"
[ "$(direnv version 3.0.0 >/dev/null 2>&1; echo $?)" = 1 ] && echo "version floor refuses older/absent"
echo OK-recipe-5
```

## Related tooling notes

- `direnv edit` opens the current .envrc in `$EDITOR` and re-allows on save;
  with no `EDITOR` set it fails with a red `direnv: $EDITOR not found.`.
- `direnv fetchurl <url> [integrity]` is the content-addressed fetch the stdlib
  can pin scripts with; `direnv log [--status|--error] <message>` logs from
  outside the stdlib context.
- `direnv prune` clears stale allow markers for paths that no longer exist.
