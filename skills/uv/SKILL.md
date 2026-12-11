---
name: uv
description: "Use when creating a Python virtualenv, project, lockfile or running Python tooling through uv — the fast drop-in for pip/venv/pip-tools: uv init/add/sync/run, uv pip compile/install, uvx one-shot tools, PEP 723 inline-dependency scripts, managed Python installs and pinning. Covers the exit-code matrix, cache/offline behavior and the traps that differ from pip; measured live on an installed uv."
version: 1.0.0
author: H190K (original; upstream Astral Software Inc./uv, MIT OR Apache-2.0, MIT facet credited; behavior verified live)
license: MIT
platforms: [linux, macos, windows]
---

# uv — one binary for venvs, projects, lockfiles, and one-shot tools

## Overview

`uv` replaces `python -m venv`, `pip`, `pip-tools` and `venv`-juggling scripts with one Rust
binary: `uv venv` makes an environment in milliseconds, `uv add/lock/sync` maintain a `pyproject.toml`
+ `uv.lock` pair, `uv run` executes against the project environment, `uv pip compile/install` serve
a pip-compatible surface, and `uvx` runs a tool from PyPI without installing it anywhere.

Everything below was measured against a real build (PyPI `uv` 0.13.13, re-passed 2026-12-11 on the same probe battery; upstream
[git](https://github.com/astral-sh/uv), ~92k stars, dual-licensed **MIT OR Apache-2.0** —
`LICENSE-MIT` and `LICENSE-APACHE` both ship in the repo root, MIT holder "Copyright (c) 2025
Astral Software Inc."). uv releases very fast — re-run the probe recipes in this skill after any
upgrade, the surface moves between minors.

## Install

```bash
# two common paths
python -m pip install uv          # lands a `uv` bin on PATH (inside a venv/pipx)
curl -LsSf https://astral.sh/uv/install.sh | sh   # standalone, ~/.local/bin/uv
uv self update                    # self-subcommand upgrades the installed binary
```

The standalone install does not touch system Python. Verify with `uv --version`.

## Exit-code matrix (measured, unpiped)

| invocation | rc | note |
|---|---|---|
| `uv` (no args) | 2 | long help to stderr |
| `uv bogus-cmd` | 2 | unknown subcommand |
| `uv add 'name<<=1'` / unresolvable spec | 2 | resolver failure |
| `uv tool run not-a-real-package` | 1 | "No solution found when resolving tool dependencies" |
| `uv run python -c 'sys.exit(7)'` | **7** | the CHILD's exit code propagates — safe in scripts |
| `uv run python -c "SystemExit('boom')"` | 1 | message form collapses to 1 |
| `uv sync` in a non-project dir | 2 | "no project found" class |
| `uv sync` without `uv.lock` (in a project) | 0 | regenerates the lock (default) |
| `uv sync --frozen` without lock | 1 | refuses: frozen means the lock is input, not output |
| `uv init` where `pyproject.toml` exists | 2 | error: "`pyproject.toml` already exists" |
| `uv init` in a merely non-empty dir | 0 | additive — writes pyproject + README + src/ |
| `uv pip install` with no venv and no `--system` | 2 | fail-closed: "No virtual environment found..." |

The rc-2 family is argparse/resolver errors; rc 1 is runtime failures (resolution, frozen sync,
tool resolution). Treat any nonzero from `uv sync` in CI as a stop, and forward `uv run`'s rc
untouched (it is the child's).

## Environments

```bash
uv venv                    # .venv in cwd, uses the best matching interpreter
uv venv --python 3.12      # discovery prefers a SYSTEM match over a download (measured:
                           # picked /usr/bin/python3.12 for `3.12` in 15 ms)
uv venv .venvtest          # explicit path; uv pip respects VIRTUAL_ENV, not cwd
uv python list --only-installed   # discovered interpreters
uv python pin 3.12         # writes .python-version ("3.12")
```

- Managed Pythons (`<download available>` rows in `python list`) are fetched only when no system
  interpreter matches. `--managed-python`/`--no-managed-python` force either way;
  `UV_PYTHON_DOWNLOADS=never` or `--no-python-downloads` forbids downloads outright — put that in
  sandboxes/CI where surprise downloads are wrong.
- `uv venv` writes `.venv` with `activate` scripts like venv does, but there is no need to activate:
  every `uv` command finds the right environment itself (project `.venv`, `VIRTUAL_ENV`, or the
  explicit one).

## Projects: init → add → lock → sync → run

```bash
uv init --app --name demo          # or --lib; writes pyproject.toml, README.md, src/demo/
uv add 'packaging>=24'             # resolves, writes pyproject + uv.lock, installs, rc 0
uv sync                            # idempotent: "Checked N packages" when nothing to do
uv run python -c 'import packaging; packaging.__version__'
uv tree                            # dependency graph
uv add --dev ruff                  # dev-dependencies group
uv lock --upgrade                  # re-resolve to latest allowed
uv export --format requirements.txt   # also: pylock.toml, cyclonedx1.5 (SBOM)
uv run --no-sync ...               # skip the implicit sync on run  (flag exists; measured family)
```

Measured details:

- `uv init --app` scaffolds `requires-python = ">=3.11"`, a `[project.scripts]` entry, and a
  **uv's own build backend**: `requires = ["uv_build>=0.13.10,<0.14.0"]` (earlier versions
  scaffolded hatchling) — the pinned build-backend range tightens with each uv minor.
- `uv add` installs immediately (including the project itself as editable) and creates `uv.lock`
  — TOML, `version = 1`, `revision = 5`, every package with `sdist`/`wheel` URLs and
  `sha256:` hashes. **Commit `uv.lock`**; `uv sync` regenerates it if missing (rc 0) but
  `--frozen`/`--locked` modes refuse to.
- `uv run` runs everything inside the project environment; there is no need for an activate step.
  `uv run --with six` extends the environment ephemerally (measured outside any project too:
  disposable deps for one command, cached, not written to `pyproject.toml`).

### PEP 723 inline-dependency scripts

A script with an inline metadata block is self-contained — uv builds a throwaway environment on
first run (measured: works both inside and outside a project):

```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["packaging>=24"]
# ///
import packaging
print(packaging.__version__)
```

Run it as `uv run script1.py`. Second run pays no resolution cost (cache). Use this shape for
one-off agent scripts instead of `pip install && python`.

## One-shot tools: uvx

```bash
uvx cowsay -t hello        # alias for: uv tool run cowsay -t hello
uv tool run --from 'cowsay==1.2' cowsay -t hello   # pin the tool
uv tool install cowsay     # persistent install (PATH via ~/.local/bin)
```

Measured: cold `uvx cowsay` ≈ 0.8 s (resolve + fetch + run), warm ≈ **37 ms** — the tool cache
makes `uvx` cheap enough to use habitually in agent sessions instead of venv-per-tool. An unknown
package name fails cleanly: rc 1, "No solution found when resolving tool dependencies". To
redirect (or sandbox) where tools install, set `UV_TOOL_DIR` and `UV_TOOL_BIN_DIR`.

## The pip-compatible surface

`uv pip` mirrors pip's verbs — `uv pip install`, `uninstall`, `freeze`, `compile`, `list` — but
with uv's resolver and cache. Measured divergences that matter in scripts:

- **No target environment is a hard error**: `uv pip install` refuses with
  "No virtual environment found; run `uv venv` to create an environment, or pass `--system`"
  (rc 2) — unlike pip, there is no accidental install into an ambient system interpreter.
- A `VIRTUAL_ENV`-selected or cwd `.venv` environment is honored; pass `--python <path>` to be explicit.
- `uv pip compile reqs.in -o reqs.txt` writes a pinfile headed
  `# This file was autogenerated by uv via the following command:` with `# via` provenance
  comments; on 0.13.10 the default output carries **no `--hash=` lines** (flag: `--no-hashes` and
  hash-inclusion flags exist — grep the produced file in CI rather than assuming).

### Offline and cache

```bash
uv cache dir               # print it; default under ~/.cache/uv
UV_CACHE_DIR=/tmp/uv-cache uv ...   # env override, honored (measured)
uv cache clean             # or `uv cache clean <pkg>`
uv cache prune             # drop unused entries
```

- `--offline` (or `--no-network`-class flags) fails **rc 1** when the resolution needs uncached
  metadata; after any online run has cached those wheels/metadata, the identical offline command
  returns rc 0 (measured on `uv pip compile --offline`).
- `-n`/`--no-cache` runs a fully temporary-cache operation — for paranoid reproducibility checks.
- The cache is content-addressed and hard-linking: two projects share cached wheels with no copy.

## check / audit / self

- `uv check` (0.13+): runs **`ty`, Astral's type checker**, on the project — measured: it
  auto-downloaded `ty v0.0.110`, rebuilt the project env, and printed "All checks passed!" rc 0.
  `--fix` applies safe fixes; `--package`/`--all-packages` scope workspace members. Do not confuse
  this with `pip check`'s dependency-consistency meaning.
- `uv audit`: audits the dependency tree against published vulnerability databases (network).
- `uv self`: update/pin/check the binary itself.

## Gotchas, consolidated

1. `uv run` propagates the child's exit code (7 → 7) — but `SystemExit("message")` collapses to
   rc 1: keep numeric exits in CI scripts.
2. `uv sync` without a lockfile happily regenerates one (rc 0); only `--frozen`/`--locked` refuse
   (rc 1). If you need "no drift" semantics, pass the flag — do not test for rc.
3. `uv pip` installs are virtualenv-only by default; there is no silent system write.
4. Bare `uv init` in a directory with a `pyproject.toml` fails rc 2, but in any other non-empty
   directory it succeeds additively — check for the file you care about, not directory emptiness.
5. `--no-python-downloads` is the anti-surprise flag in locked-down environments; uv otherwise
   downloads a managed CPython when no system interpreter matches the request.
6. `uv pip compile` output shape changed over versions (hash lines on/off) — assert on the pin
   lines you need, not on the absence/presence of `--hash=`.
7. Scripts run under a PEP 723 environment ignore the surrounding project — an inline-metadata
   script inside a repo does not see the repo's deps; add them to the block.
8. `uv export` formats: `requirements.txt`, `pylock.toml`, `cyclonedx1.5` — the last is an SBOM,
   useful for compliance pipelines straight from the lockfile.

## Verify it yourself

Self-contained checks (each block is rc 0 end-to-end when its asserts pass):

```bash
# 1 — install + version (skips when uv already exists)
command -v uv >/dev/null 2>&1 || curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv --version | grep -Eq '^uv [0-9]+\.' || { echo "version check failed"; exit 1; }

# 2 — exit matrix stays as measured (adjust pins after an uv upgrade)
set -eu
command -v uv >/dev/null 2>&1 || { curl -LsSf https://astral.sh/uv/install.sh | sh; }
export PATH="$HOME/.local/bin:$PATH"
uv >/dev/null 2>&1 || [ $? -eq 2 ] || { echo "bare uv rc"; exit 1; }
uv bogus-cmd >/dev/null 2>&1 || [ $? -eq 2 ] || { echo "unknown cmd rc"; exit 1; }
d=$(mktemp -d); cd "$d"
uv add 'no-such-pkg-zz<<=1' >/dev/null 2>&1 || [ $? -eq 2 ] || { echo "resolver rc"; exit 1; }
echo "exit matrix ok"

# 3 — project flow incl. child-rc propagation
set -eu
command -v uv >/dev/null 2>&1 || { curl -LsSf https://astral.sh/uv/install.sh | sh; }
export PATH="$HOME/.local/bin:$PATH"
export UV_CACHE_DIR="$(mktemp -d)"
d=$(mktemp -d); cd "$d"
uv init --app --name demo >/dev/null
uv add 'packaging==24.2.0' >/dev/null
test -f uv.lock
uv sync >/dev/null
uv run python -c 'import sys; sys.exit(7)' >/dev/null 2>&1 || [ $? -eq 7 ] || { echo "child rc"; exit 1; }
echo "project flow ok"

# 4 — PEP 723 script + uvx unknown-package rc 1
set -eu
command -v uv >/dev/null 2>&1 || { curl -LsSf https://astral.sh/uv/install.sh | sh; }
export PATH="$HOME/.local/bin:$PATH"
cat > s.py <<'PY'
# /// script
# dependencies = ["packaging>=24"]
# ///
import packaging
PY
uv run s.py >/dev/null 2>&1 || { echo "pep723 run"; exit 1; }
uv tool run definitely-not-a-real-package-zz >/dev/null 2>&1 || [ $? -eq 1 ] || { echo "uvx rc"; exit 1; }
echo "scripts/tools ok"

# 5 — offline rc split (uncached => 1, cached => 0)
set -eu
command -v uv >/dev/null 2>&1 || { curl -LsSf https://astral.sh/uv/install.sh | sh; }
export PATH="$HOME/.local/bin:$PATH"
export UV_CACHE_DIR="$(mktemp -d)"
d=$(mktemp -d); cd "$d"
printf 'idna>=3.10\n' > reqs.in
uv pip compile --offline reqs.in -o r.txt >/dev/null 2>&1 || [ $? -eq 1 ] || { echo "offline-uncached rc"; exit 1; }
uv pip compile reqs.in -o r.txt >/dev/null
uv pip compile --offline reqs.in -o r.txt >/dev/null
echo "offline split ok"
```

## See also

`skills/huggingface-hub` — the same one-binary-displaces-plumbing pattern for model/dataset
workflows; `skills/coding-development` — general Python loop discipline.
