# agent-skills-hub

Drop-in **agent skills** for Claude Code, OpenAI Codex, and OpenCode. One source of truth, one
folder per skill, in the `SKILL.md` format all three agents already read.

- **Pure markdown.** No scripts, no build step, no dependencies. Clone it and read it.
- **91 skills**, each self-contained and framework-neutral
- **MIT licensed**, upstream authors credited per skill
- **Kept current** — reviewed and revised regularly; see [How this stays current](#how-this-stays-current)

## The skills

| Skill | What it does | Version |
| --- | --- | --- |
| [`actionlint`](skills/actionlint/SKILL.md) | Lint GitHub Actions workflows statically — expression/matrix typo checks, runner labels, `with:` validation, shellcheck/pyflakes integration, exit codes; measured live on actionlint 1.7.12. | `1.0.0` |
| [`age`](skills/age/SKILL.md) | Encrypt files with `age` from measured behavior — keygen and the `-pq` ML-KEM hybrid, the recipient/identity zoo (X25519, SSH, `-R` files, stdin identities), armor auto-detect, passphrase mode's hard TTY-only gate with one-decrypt-attempt wrong-pass answers, the hidden `-j batchpass` env-var path, `age-inspect` with its JSON shape, the 1.3.x decrypt-side caps (1024 stanzas, 2 MiB header) absent on 1.1.x, and the rc/stream error taxonomy. Measured live on the v1.3.2 release binary. | `1.0.0` |
| [`architecture-diagram`](skills/architecture-diagram/SKILL.md) | Dark-themed system/cloud architecture diagrams as one self-contained HTML+SVG file with PNG/PDF export. | `1.0.0` |
| [`background-coding-agents`](skills/background-coding-agents/SKILL.md) | Run the coding-agent CLIs (Anthropic's `claude`, OpenAI's `codex`, `opencode`) as unattended one-shot workers — isolated worktrees, per-agent auth homes, prompt files, provenance receipts. | `1.0.0` |
| [`bat`](skills/bat/SKILL.md) | View and review files with syntax highlighting from one static binary — byte-exact `cat` when piped (with the `-n` carve-out vs `--style=numbers`), forced colorization, the line-range grammar incl. negative and context ranges, `--diff` gutters and its silent-empty traps, per-glob syntax mapping, config files and the version-coupled cache. Measured live on bat 0.26.1. | `1.0.0` |
| [`blogwatcher`](skills/blogwatcher/SKILL.md) | Monitor blogs and RSS/Atom feeds via the `blogwatcher-cli` tool. | `2.2.0` |
| [`code-review-reception`](skills/code-review-reception/SKILL.md) | Evaluate review feedback on technical merit instead of agreeing or complying on reflex. | `1.1.0` |
| [`coding-development`](skills/coding-development/SKILL.md) | Build, debug, review and improve software across common languages and APIs. | `1.15.0` |
| [`curl`](skills/curl/SKILL.md) | The shell HTTP client beyond its man page — rc 0 on every HTTP code until `--fail`, retry's transient set with per-retry `-m` and the `/dev/null` rewind trap, `-d`/`--json` separator mechanics, the `-X HEAD` stall, the 301 POST downgrade, header removal via the bare-colon form. Measured live on curl 8.5.0. | `1.0.0` |
| [`dasel`](skills/dasel/SKILL.md) | Query, convert, and modify JSON/YAML/TOML/XML/CSV/INI/HCL/KDL with one selector language — the stdin-only v3 file model (no `-f` flag), dot-prefix parse errors, end-inclusive slices, the yaml-writer unquote trick, camelCase-only functions that help never lists, removed put/delete vs assignment expressions with `--root`, rc 1-vs-80 taxonomy, and the auto-loaded `~/dasel.yaml` config. Measured live on dasel 3.11.2. | `1.0.0` |
| [`delta`](skills/delta/SKILL.md) | Syntax-highlighting pager for git and unified diffs — the stdin-only input model with two-file mode, color that persists in pipes, the auto pager that withholds output only past one screen, theme and light/dark detection, side-by-side wrap rules and the `[=<WHEN>]` width threshold, the new TUI, and config resolution traps (`GIT_CONFIG_GLOBAL` ignored, `--config` replaces the whole resolution). Measured live on delta 0.23.0. | `1.0.1` |
| [`difftastic`](skills/difftastic/SKILL.md) | Structural diff that compares syntax trees — reroute git through it (`diff.external` / `GIT_EXTERNAL_DIFF`), the exit-code contract (0 by default even with differences, `--check-only --exit-code` as a CI gate), the exact fallback headers that flip to text diff (parse-error / byte / graph limits), the `DFT_UNSTABLE=yes`-gated JSON mode with its chunk/alignment shape, directory / conflict-marker / binary / override handling. Measured live on difftastic 0.72.0. | `1.0.0` |
| [`direnv`](skills/direnv/SKILL.md) | Per-directory environment loading for shells and CI - the allow/deny content-hash state machine (mtime touches do not re-block, deny is a silent no-op), upward .envrc discovery with `source_up`, config.toml exact/prefix whitelisting for headless automation (allowlist.toml ignored on 2.38.2), the env-diff engine with json/gha export formats, stdlib workhorses (dotenv atomicity + shell evaluation, watch_file reload, layout_python venv), `strict_env`, and one-shot `exec` with exit-code propagation. Measured live on direnv 2.38.2 (conda-forge parity). | `1.0.0` |
| [`dispatching-parallel-agents`](skills/dispatching-parallel-agents/SKILL.md) | Split independent problems across one focused agent per domain, dispatched in a single batch, then integrate and verify. | `1.0.0` |
| [`duckdb`](skills/duckdb/SKILL.md) | Single-binary embedded SQL over CSV/Parquet/JSON files with no server — the CLI's own agent mode (typed markdown tables, row/byte caps with an order-independent hash footer, JSON errors with exit code 1, estimate lines on big reads), sniff-based reads where one non-conforming row silently flips the whole parse to single-column whole-line output at rc 0 (null_padding keeps the row with NULLs, ignore_errors drops it), COPY round-trips (Parquet write+read-back, NDJSON export), the `-csv` headerless-unless-`-header` trap, `-storage-version v0.10.0` for databases older duckdb binaries can open (the v2 default is not readable by v1.0.0), and `.duckdbrc` startup control. Measured live on the v2.0.1 release binary; pip `duckdb-cli` vs library-only `duckdb` name collision documented. | `1.0.0` |
| [`duf`](skills/duf/SKILL.md) | Readable grouped disk-usage tables and JSON from the df niche — exact-path args, the stdout-vs-stderr error-split (first-missing-prefix `lstat` and `unknown device group` land on stdout while column/theme/threshold errors go to stderr), filter values silent when they match nothing, ascending-only sort (no reverse flag in 0.9.1), filter-immune JSON with renamed keys, the two-value threshold grammar that rejects the word never, piped color-wrapper bytes, and the 0.9.1 auto-shrink vs 0.8.1 edge-clip divergence. Measured live on duf 0.9.1. | `1.0.0` |
| [`dust`](skills/dust/SKILL.md) | Readable disk usage — bar-chart tree sorted biggest-at-bottom, 20-row piped display cap with full-tree totals, filter semantics (-X path prune vs -v/-e regex node paths with the $-anchor asymmetry, display-only -z), size modes (blocks, apparent-size, filecount, filetime), per-extension view, JSON shape with display-rounded sizes, config-file ignore-directory/invert-filter keys, quiet broken-pipe exit and rejected partial min-size matches at 1.2.7; version walls back to 0.8.6 (no -o) and 1.1.2 (bad path rc 0). Measured live on 1.2.7. | `1.1.0` |
| [`executing-plans`](skills/executing-plans/SKILL.md) | Execute a written plan inline, task by task — per-task briefs, a ledger that survives compaction, one fresh whole-branch review. | `1.1.0` |
| [`fd`](skills/fd/SKILL.md) | Fast file and directory finding — regex or glob with gitignore/hidden/smart-case defaults, depth, size and age filters, per-result and batched exec modes; pins the 9/10 breaking walls (.git under `--hidden`, the path-separator pattern rejection) and the `-q`-only presence check. Measured live on fd 10.5.0. | `1.0.0` |
| [`finishing-a-development-branch`](skills/finishing-a-development-branch/SKILL.md) | Merge, publish, keep or discard finished work, and clean up the workspace. | `1.0.0` |
| [`fx`](skills/fx/SKILL.md) | Explore, query and edit JSON in the terminal from one Go binary — the no-TTY viewer panic (rc 2) and the TUI that draws on stderr, streaming JavaScript expressions with curried-vs-bare reducer rules, literal-preserving numbers with the BigInt mixing trap, `undefined` results that land on stderr at rc 0, JSON-lexicographic `sort` vs `sortBy`, six input parsers with extension auto-detection plus a strict switch, `save()` in-place refusals, viewer `dd`/`:w` write-back, the `FX_*` env contract, and the 38/39.1/40 flag wall with a jq migration table. Measured live on fx 40.0.1. | `1.0.0` |
| [`fzf`](skills/fzf/SKILL.md) | Fuzzy-pick items from a list in scripts or terminals — headless `--filter` with the 0/1/2/130 exit taxonomy, smart-case and quoted-term search semantics, the split → with-nth → nth matching pipeline, accept-nth raw-span output quirks, tiebreaks and schemes, pty-measured UI facts (multi input-order output, `--expect` key lines, signals), `FZF_DEFAULT_*` env contract, the built-in walker, and shell integration. Measured live on fzf 0.74.5. | `1.0.0` |
| [`gh`](skills/gh/SKILL.md) | Script GitHub from a terminal — the `gh api` one-request contract (trust rc codes only, body lands on stdout even at 404), `--jq` fail-closed vs silent-null, `-F` typed fields measured through an echo service, `--paginate` merge semantics (one merged array without `--jq`, per-page jq with it, per_page forced to 100), the Link-header instant total, the default-30/20 list-limit fence with `--limit 0` rejected, fail-closed JSON-field discovery, and the `--exit-status` neutered by `--json` trap. Measured live on gh 2.45.0 (distro) against upstream 2.106.x. | `1.0.0` |
| [`git-cliff`](skills/git-cliff/SKILL.md) | Generate CHANGELOG.md from conventional commits — breaking-means-major bump math with `--bumped-version`, the unreleased/range/skip-vs-ignore-tag flag split, machine JSON context as an array of release objects with invisible group prefixes, the silent rc-0 drop of non-conventional and merge commits, fail-open config fallbacks, field-level config merging with the wrong-type panic rc 101, Tera body overrides with the truncate arg-type trap, and measured exit codes. Measured live on git-cliff 2.14.2. | `1.0.0` |
| [`git-filter-repo`](skills/git-filter-repo/SKILL.md) | Rewrite git history destructively but safely — the freshness gate with its measured refusal reasons (reflog depth, untracked/unstaged dirt, heads-without-remotes after a crash), --replace-text rules that run in file order and consume later rules' matches, blobs-only scrubbing with --replace-message owning commit and tag messages, default hash-remapping of message references (dropped commits reported in suboptimal-issues, blob contents immune), path/glob/regex filters with the `src/**/*.py` empty-match trap, subdirectory splits that delete branches and tags which never touched the split, the prune-empty matrix (auto/never/always), origin removal including crashed runs and --proceed, the --sensitive-data-removal mirror-fetch preset, copy-filter --source/--target without --force, and the measured exit matrix. Measured live on git-filter-repo 2.47.0. | `1.0.0` |
| [`gitleaks`](skills/gitleaks/SKILL.md) | Scan code and git history for secrets — the dir (worktree), git (history) and stdin modes with the hidden legacy detect alias, the measured exit-code matrix (0 clean / 1 leaks-or-FTL / 2 bad-regex panic / 126 unknown flag), raw-by-default findings and the --redact percentage knob (bare --redact replaces whole matches with REDACTED, its help's 100% default is the bare-flag value not the run default), the suppression ladder (inline gitleaks:allow with the --ignore-gitleaks-allow audit flag, .gitleaksignore fingerprints with the printed `***` line-number trap and git-mode sha-prefix, baseline reports), -c configs that silently drop all 222 default rules without [extend] useDefault, entropy gates and the aws EXAMPLE allowlist, .gitignore-not-honored plus .git-skipped and decode/archive/big-file limits, and the git-mode windows (history/staged/unstaged). Measured live on gitleaks 8.30.1. | `1.0.0` |
| [`glow`](skills/glow/SKILL.md) | Render and read markdown in the terminal — files, READMEs, piped stdin, fetched repo readmes, the folder-notes TUI, or scripting against the output. Piped notty trap (OSC-8 on pipes unless -s), dead tokyonight style, inert --config, fixed 80-col wrap, frontmatter stripping, TUI keys, and the 3.1.0 image delta (`--image-max-rows`/`--images` with the notty `Image: label → url` link line, `GLOW_IMAGE_PROTOCOL` silently tolerated on pipes, `loadRemoteImages: false` default) — measured on 3.0.0, differential re-measured on 3.1.0. | `1.1.0` |
| [`goreleaser`](skills/goreleaser/SKILL.md) | Drive goreleaser v2 release automation offline-first — scaffold with init, validate with check (exit codes 0/1/2, where 2 = valid-but-deprecated and quiet mode keeps it silently; config-less runs silently validate defaults), snapshot-build and rehearse whole releases with no token and no publish, the dist rerun/dirty/tagless refusal walls, --id and ProjectName naming traps (remote-derived names, a fake github target parsed from local remotes), and the sbom-substring checksum trap. Measured live on goreleaser 2.20.3. | `1.0.0` |
| [`grex`](skills/grex/SKILL.md) | Regexes generated by example from real test cases — the flag-placement trap (a known flag after the first test case silently becomes a test case at rc 0), always-added anchors, opt-in `-r` repetition with its min-repetitions/min-substring-length knobs, the class-flag precedence chain, the engine-portability matrix for the `(?i)`/`(?x)`/`\u{...}` output dialects measured on Python and JavaScript, `-f -` reading the filename from stdin, the rc-101 panic on empty input, and the 1.4.2 exit-code divergence wall. Measured live on grex 1.4.6. | `1.0.0` |
| [`gron`](skills/gron/SKILL.md) | Make JSON greppable — flatten to one statement per leaf, then extract, delete, edit and rebuild with `gron -u`, diff two files path-wise; NDJSON stream, value extraction, full exit codes; measured live on gron 0.7.1. | `1.0.0` |
| [`grounded-citations`](skills/grounded-citations/SKILL.md) | Cite what you fetched — an id ledger kept at retrieval time, a generated Sources block, and a verify step for the draft. | `1.0.0` |
| [`hexyl`](skills/hexyl/SKILL.md) | Color-coded hex dumps with a character panel — the pipe trap (output stays colored by default; `NO_COLOR` vs `--color=force` ordering), `=` -syntax for negative `--skip`, `--display-offset` math and its help-text lie, squeeze semantics with the end-of-data row, kB/KiB/0x/block units, panels/terminal-width mapping, exit-code taxonomy, and the Ubuntu 0.8.0 divergence wall. Measured live on hexyl 0.17.0. | `1.0.0` |
| [`huggingface-hub`](skills/huggingface-hub/SKILL.md) | Drive the Hugging Face Hub CLI (`hf`): downloads with cache/dry-run/local-dir semantics, metadata reads, parquet and SQL dataset queries, resumable uploads, token and cache hygiene, plus the 2.6.0 differential (`hf skills` subfamily + per-command hint, `upload` REPO_ID-first order, traceback-shaped local-path failures). | `1.1.0` |
| [`humanizer`](skills/humanizer/SKILL.md) | Strip AI writing tells from prose without changing what it says. | `1.0.0` |
| [`hyperfine`](skills/hyperfine/SKILL.md) | Benchmark commands from the terminal — mean ± σ, comparisons measured against the first command, parameter sweeps and grids, peak RSS and CPU-time rows, JSON schema v2 with per-run measurements; the 2.x default is shell-less execution, so shell syntax needs `-S`. Measured live on hyperfine 2.0.0. | `1.0.0` |
| [`jaq`](skills/jaq/SKILL.md) | jq clone in Rust — same filter language with exact big-integer math, in-place editing, a REPL and a `--from/--to` format system (YAML, TOML, XML, CSV/TSV, CBOR); the jq-contract divergences that bite: XJON `NaN`/`Infinity` output `--to json` does not sanitize, per-file `-s`, streaming `fromjson` that returns junk-tolerant successes and prints partial stdout before rc 5, Rust-regex dialect (no look-around, `s` means dotall). Measured live on jaq 3.1.2 with a jaq 2.3.0 version wall. | `1.0.0` |
| [`jc`](skills/jc/SKILL.md) | Turn command output and file formats into typed JSON — magic syntax (`jc -p ls`) vs standard pipes, the `2:4`/`-2:` line slices that pre-cut headers, typed vs `-r` raw values, the best-effort coercion pitfall (junk rows become nulls at rc 0 — validate shape, don't trust the exit code), the 0/1/100 exit taxonomy, `-M` per-record `_jc_meta`, `--csv-s` NDJSON streaming vs `-s` slurp, and 256-parser machine-readable metadata via `jc -a`. Measured live on jc 1.26.3. | `1.0.0` |
| [`jq`](skills/jq/SKILL.md) | Query and reshape JSON on the command line — stream model, the `//` alternative, exit codes, argument passing, conversion filters; measured live on jq 1.8.2. | `1.0.0` |
| [`just`](skills/just/SKILL.md) | Save and run project commands from a justfile — recipe syntax, per-line `/bin/sh` semantics, parameters and variables, dotenv (off by default), attributes and modules, `--fmt`/`--list`/`--evaluate`/`--dump` inspection; release 1.59 vs distro 1.21 traps. | `1.0.0` |
| [`lefthook`](skills/lefthook/SKILL.md) | Manage git hooks — install/uninstall/skip mechanics, the run-time hook auto-install (`sync hooks`) that `LEFTHOOK_NO_AUTO_INSTALL=1` suppresses, file-template shapes across versions (2.2.2 brace-wrapped; 2.3.x unbraced, `{all_files}` = tracked files, `{files}` responds only to `--all-files`), the 2.3.2 padded-table summary with bullet-form skip rows, schema-checking `validate` (`› all good`), piped vs parallel exit codes, `stage_fixed` limits, `core.hooksPath` refusal, inert v1 dict-form skips; measured live on the official 2.2.2, 2.3.1 and 2.3.2 release binaries. | `1.1.1` |
| [`mcporter`](skills/mcporter/SKILL.md) | Drive MCP servers from the shell — list tools, one-shot calls, OAuth seeding, the `serve` bridge, typed clients, record/replay. | `1.0.0` |
| [`merge-reconciler`](skills/merge-reconciler/SKILL.md) | Resolve a merge conflict between two agents' branches as a neutral third party — hunk classes, impartiality contract, both-sides-preserved verification, rerere for repeat conflicts. | `1.0.0` |
| [`miller`](skills/miller/SKILL.md) | Stream-edit and convert CSV, TSV, JSON, JSONL, DKVP, NIDX, and XTAB with typed records and RFC4180 quoting — type-inference edges, the inverted `join -f` flag, strict schema fail-closed, `-I` in-place edits, one-flag-per-line MLRRC defaults. Differential re-measured on the 6.23.1 release: TSV BOM fix now ships (through 6.22 the first TSV field keyed `\ufeffid`), 715-line flag list, and numeric-looking strings auto-convert inside comparisons (the shipped mixed-order claim was corrected against both 6.22.0 and 6.23.1). 6.24.0 re-measured 2026-12-12: every example command reproduces, the flag list is 722 lines, and TTY-only C0 caret-escaping is the one new behavior (pipes/files unchanged, `--pass-terminal-escapes` restores). | `1.0.2` |
| [`minecraft-modpack-server`](skills/minecraft-modpack-server/SKILL.md) | Host a modded Minecraft server — Java per game version, NeoForge/Forge installer flags, the EULA gate, server.properties and JVM tuning, Modrinth `.mrpack` server builds, backups, first-boot verification. | `1.0.0` |
| [`nano-pdf`](skills/nano-pdf/SKILL.md) | Edit pages of existing PDFs and insert style-matched slides with natural-language prompts via the nano-pdf CLI (Gemini image generation) — page-number semantics, fail-closed matrix, raster/OCR trade-offs measured live. | `1.0.0` |
| [`node-debugging`](skills/node-debugging/SKILL.md) | Debug Node.js in one-shot probe mode or the interactive REPL — including attaching to an already-running process. | `1.0.0` |
| [`oracle`](skills/oracle/SKILL.md) | Second-model review, debugging and design checks via the Oracle CLI — prompt + selected files sent to GPT/Gemini/Claude in one shot. | `1.3.1` |
| [`pastel`](skills/pastel/SKILL.md) | Command-line color conversion, mixing and palette generation — the piped `hsl()` text trap (`format hex` re-parses a rounded hue and shifts RGB), global `-m`/`-f` before the subcommand, `set lightness` in CIELCh 0-100 vs `hsl-lightness` 0-1, `--` for negatives, TTY color-mode precedence with the stderr warning, `paint`'s single-SGR composition, and the pip/conda name collision. Measured live on pastel 0.12.0. | `1.0.0` |
| [`pg-basebackup`](skills/pg-basebackup/SKILL.md) | Take, verify and restore physical backups of a running PostgreSQL cluster with `pg_basebackup`/`pg_verifybackup`/`pg_receivewal` — plain and tar restore runbooks (`mkdir -m 700`, the `pg_wal.tar` slot), the once-started-backup verification trap (runtime files fail the manifest extra-file rule), the unlogged-tables-return-empty rule, the `-X none` unstartable backup, `-R` standby cloning measured streaming end-to-end, and receivewal's pre-existing-directory contract with arg-taking `-Z` and endless retry loops. Measured live on the 16.15 distro toolchain. | `1.0.0` |
| [`pg-bench`](skills/pg-bench/SKILL.md) | Load-test a PostgreSQL server with `pgbench` — init at any scale with the row-count formula (branches=s, tellers=10s, accounts=100000s) and a re-init that silently drops and rebuilds the tables, the rc 0/1/2 taxonomy with statistics on stdout and the vacuum/progress noise on stderr, the stats-block anatomy (`initial connection time` excluded from tps), built-ins with the default-name refusal and weighted `multiple scripts` runs, custom scripts where `\gset` abutting a `:variable` injects a control byte and undefined variables pass through to the server, progress with rate lag and the skipped-excluded-from-tps accounting. Measured live on the 16.15 distro toolchain. | `1.0.0` |
| [`pg-dump`](skills/pg-dump/SKILL.md) | Dump, restore and run PostgreSQL from the shell with pg_dump/pg_restore/pg_ctl — custom/directory/tar formats with `-Z` and gzip/lz4-compressed plain, fail-closed dump filters (schema-dot `-t` patterns, quoted-case segments), restore contracts (`-d` or `-f` mandatory, `-n`/`-t` filters exclude the SCHEMA entry, `-t` a case-sensitive literal, `-L` surgery fail-open, `-C` continuing into an existing db and doubling unconstrained tables), `-1` rollback vs partial restores, parallel jobs refused on tar, pg_ctl mode/exit taxonomy with stop-mode timing, and per-run `\restrict` tokens defeating byte-diffs. Measured live on the 16.15 distro toolchain. | `1.0.0` |
| [`pg-rewind`](skills/pg-rewind/SKILL.md) | Resynchronize a diverged PostgreSQL cluster with `pg_rewind` — rewind a promoted standby to its old primary: the parent-timeline WAL-recycling trap (`could not find previous WAL record`) with the `wal_keep_size`+slot remedy and copy-back, the checksums-or-`wal_log_hints` gate that lives in `pg_control` (config edits arm only through a real checkpoint; the rewind resets both sides), config files copied over the target every time, `-R` reattach vs the detached no-wiring restart, and the refusal/crash auto-fix battery. Measured live on the 16.15 distro toolchain. | `1.0.0` |
| [`pg_amcheck`](skills/pg_amcheck/SKILL.md) | Check PostgreSQL databases for corruption via the amcheck extension — the measured 0/1/2 exit taxonomy with corruption blocks on stdout and logs on stderr, the psql-style pattern grammar decoded (`*`→`.*`, `?`→`.`, dot qualifiers, lowercase folding with the quoted-literal fix), `--install-missing` auto-heal, dependent toast/index expansion and its switches, heap/btree knobs with the measured `--parent-check` lock cost, and real corruption report shapes. Measured live on 16.16. | `1.0.0` |
| [`pg_checksums`](skills/pg_checksums/SKILL.md) | Verify, enable or disable PostgreSQL data-page checksums offline — the clean-shutdown gate for every mode (an immediate stop still refuses), the manual-documented nonzero exit contract with one stderr line per bad block over a stdout summary, `_fsm`/`_vm` forks verified while new pages are exempt, `-f/--filenode` check-only scoping with the fail-open no-match, enable/disable economics (disable never scans, the fsync pass, `-N`) measured on 217 MB, and the headline trap that `--enable` writes fresh valid checksums over damaged content — always `-c` first. Measured live on 16.16. | `1.0.0` |
| [`pg_controldata`](skills/pg_controldata/SKILL.md) | Read a PostgreSQL cluster's `pg_control` offline — the always-safe first read on a cluster that will not start, with the measured 0/1 exit contract, the CRC-blind `WARNING`-on-stdout / `rc 0` behavior the checksum pair refuses on, the seven state strings (`kill -9` leaves `in production`), WAL filename arithmetic, the `read N of 296` truncation shapes, and the positional-over-`PGDATA` precedence. Measured live on 16.16. | `1.0.0` |
| [`pg_resetwal`](skills/pg_resetwal/SKILL.md) | The last-resort WAL reset — the measured gate taxonomy (`postmaster.pid` lock file, the not-shut-down-cleanly refusal, the guessed-`pg_control` path), the headline trap that a cleanly shut down cluster is reset with no `-f` at all, what a reset preserves versus what a `-f` guessed reset substitutes (random system identifier, checksum bit zeroed), `-n` dry-run always-exits-0 previews, counter options that validate syntax but never semantics, and the `--wal-segsize` + `min_wal_size` boot refuse. Measured live on 16.16. | `1.0.0` |
| [`plan`](skills/plan/SKILL.md) | Write a markdown plan to `.plans/`; no execution. | `2.6.0` |
| [`procs`](skills/procs/SKILL.md) | Filter, sort and monitor processes with `ps`-like output from one static binary — default search hits Pid (exact) plus User and Command only, AND/OR/NAND/NOR logic, regex modes with never-matching anchors, tree/thread views, JSON that goes invalid under `--only`, TOML configs reshaping columns and search domain, less pager ignoring `$PAGER`, watch that clear-screens into pipes. Measured live on procs 0.14.12. | `1.0.0` |
| [`project-planning-documentation`](skills/project-planning-documentation/SKILL.md) | Plan and document software projects — proposals, README, architecture, API docs. | `1.2.0` |
| [`prompt-engineering`](skills/prompt-engineering/SKILL.md) | Write prompts other agents can execute without questions — structure, acceptance tests, safety rules. | `1.0.0` |
| [`psql`](skills/psql/SKILL.md) | Script psql safely — the 0/1/2/3 exit taxonomy with `ON_ERROR_STOP`, `-c` one-request transaction semantics vs `-f` continue-on-error, the `\copy` vs server `COPY` permission and path split, variable interpolation with `\gset`/`\gexec`/`\gdesc`, CSV and stdin `COPY` round-trips, output control (`\o` truncate, `--csv`, `-At`), `.psqlrc`/`-X` behavior, and `.pgpass`/service-file/URL connections. Measured live on psql 16.15. | `1.0.0` |
| [`python-debugging`](skills/python-debugging/SKILL.md) | Debug Python with pdb and debugpy — breakpoints, post-mortem, attaching to a live process. | `1.1.0` |
| [`rclone`](skills/rclone/SKILL.md) | Copy, sync, mirror and verify files with one static binary — zero-config local paths, sync's delete doctrine with `--backup-dir` safety, the fixed include-before-exclude filter order (`--filter` files keep file order), the three symlink behaviors, exit codes 0–11, `hashsum --checkfile` release verification, bisync's cold-start refusal. Measured live on the v1.76.0 release binary. | `1.0.0` |
| [`requesting-code-review`](skills/requesting-code-review/SKILL.md) | Get a fresh-context review of completed work via a subagent — review package, reviewer template, severity re-grading. | `1.1.0` |
| [`research`](skills/research/SKILL.md) | Research tools, services, APIs and pricing with parallel sourcing. | `1.5.0` |
| [`ripgrep`](skills/ripgrep/SKILL.md) | Repo-wide content search with `rg` — the ignore-file filter ladder (`-u`/`-uu`/`-uuu`), the requires-a-git-repo `.gitignore` rule vs `.ignore` everywhere, include globs that bypass ignore filters while type filters only bypass hidden, piped-vs-TTY output defaults, `-c` vs `--count-matches`, `-o -r` capture templates, `--json` with per-submatch replacement fields, `--in` file-list searching, `--max-bytes`, fail-open config files and rc taxonomy. Measured live on ripgrep 16.0.0. | `1.0.1` |
| [`rsync`](skills/rsync/SKILL.md) | Copy, sync, mirror and back up directory trees locally or over ssh — trailing-slash shapes and the `-a` anatomy (`-rlptgoD`, what it omits: hardlinks, ACLs, xattrs), the no-`-t` re-transfer trap with `--checksum`/`--update` escapes, itemize-code decoding, first-match-wins filters with slashless patterns matching basenames at every depth, `--delete` with exclusion protection and the backup files it eats next run, `--link-dest` snapshots (size+mtime matching; relative paths resolve against the destination with a silent rc-0 full-copy fallback), the measured interrupted-transfer/`--partial` behavior, the exit taxonomy, the remote-shell wire truth (`--secluded-args`), and the daemon/auth battery. Measured live on rsync 3.2.8. | `1.0.0` |
| [`sd`](skills/sd/SKILL.md) | Find-and-replace in files and piped streams — the low-drama sed alternative with in-place-by-default edits (no `-i`, no prompt), the 1.1 line-by-line default vs `-A` whole-file mode, capture-group adjacency errors, the version lie on the 1.1.0 release binaries and fail-closed batch semantics. Measured live on sd v1.1.0. | `1.0.0` |
| [`shfmt`](skills/shfmt/SKILL.md) | Format, parse, or syntax-check bash/posix/mksh/bats/zsh scripts - tab-indent default (not 2 spaces), any printer flag silently disables EditorConfig mode, walk-up discovery with the single-file `ignore` bypass and `--apply-ignore`, the six measured `-s` simplifications, dialect auto-detection ladder with shebang-posix inference (`.sh` still pins bash on this release), walk safety (parse-error files left byte-identical by `-l -w`), `--to-json` typed trees, and a stricter-than-`bash -n` parse check. Measured live on the official v3.14.1 release binary (sha256 vs the GitHub per-asset digest - upstream ships no checksums file; conda-forge `go-shfmt` parity). | `1.0.0` |
| [`simplify-code`](skills/simplify-code/SKILL.md) | Three narrow parallel reviewers (reuse, quality, efficiency) over the current diff, then apply only the fixes that survive verification. | `1.0.0` |
| [`sketch`](skills/sketch/SKILL.md) | Throwaway HTML mockups — build 2–3 design variants and compare them. | `1.1.0` |
| [`spike`](skills/spike/SKILL.md) | Throwaway experiments that answer a feasibility question with a verdict before any real build. | `1.0.0` |
| [`sqlfluff`](skills/sqlfluff/SKILL.md) | SQL lint/fix with dialect-aware parsing — the exit-code split (fix rc 0 on parse-error files, rc 1 while unfixable violations remain), later-file-wins config discovery with pyproject.toml replacing `.sqlfluff`, the unknown-rule-code fail-open, inert rule-code config sections, and the placeholder/Jinja templater traps. Measured live on 4.5.0. | `1.0.0` |
| [`sqlite-recovery`](skills/sqlite-recovery/SKILL.md) | Salvage readable data from a corrupted SQLite database and rebuild it with working FTS5 indexes. | `1.0.0` |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Find the root cause before fixing a bug, test failure or crash. | `1.3.0` |
| [`tealdeer`](skills/tealdeer/SKILL.md) | Serve tldr's example-driven man pages as the cache-first client — empty-cache rc 1 split between the stderr error and the stdout tips, the 30-day dir-mtime staleness warning silenced only by warn_cache_age never, multi-word args joined into one hyphenated page, -p override hiding unlisted platforms while common stays searchable, -L limited to downloaded languages, custom .page.md pages overriding cache pages, auto-update firing on render, and the empty-PAGER segfault under --pager. Measured live on tealdeer 1.9.1. | `1.0.0` |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Write the failing test first; RED–GREEN–REFACTOR and the tests that can never fail. | `1.0.0` |
| [`tokei`](skills/tokei/SKILL.md) | Instant per-language code counts — the sort-direction trap (`-s` descending, `-r` ascending), Markdown prose as comments with fenced code as embedded-language rows, `.gitignore` only inside git vs `.ignore`/`.tokeignore` everywhere, the silent-empty `--types` miss, per-build serialization banner, `head`-pipe panics and the broken `-i` in 13.0.0 builds. Measured live on tokei 15.0.0. | `1.0.0` |
| [`trace-mcp`](skills/trace-mcp/SKILL.md) | Precomputed code intelligence over MCP — symbol search, outlines, call/import graphs, change impact, quality gates, security scans; the measured preset ladder (minimal 29 → standard 56 → full 178) and load-tools-then-batch doctrine, indexing/coverage traps, the no-auth loopback daemon boundary, init's config-write plan and uninstall asymmetry, server + CLI exit matrices; measured live on trace-mcp 3.44.14. | `2.0.1` |
| [`typos`](skills/typos/SKILL.md) | Source-code spell checker — scan identifiers, strings, comments and filenames, auto-fix or diff, per-word and pattern-based ignores, exit codes 0/2/64/78; measured live on typos-cli 1.51.1. | `1.0.0` |
| [`using-git-worktrees`](skills/using-git-worktrees/SKILL.md) | Isolate feature work in its own workspace and verify a clean baseline first. | `1.0.0` |
| [`uv`](skills/uv/SKILL.md) | One binary for Python venvs, projects, lockfiles and one-shot tools — `uv venv` with system-first interpreter discovery, init/add/lock/sync with `uv.lock` hashes, PEP 723 inline-dependency scripts, `uvx` cold/warm latencies, the pip-compatible surface that refuses an ambiguous target env, offline/cache rc behavior, managed-Python controls, and the measured exit-code matrix (child-rc propagation, rc-2 resolver family). Measured live on uv 0.13.13 (dual MIT OR Apache-2.0; the measured rows re-passed unchanged from 0.13.13 down). | `1.0.0` |
| [`vacuumdb`](skills/vacuumdb/SKILL.md) | Vacuum/analyze a whole PostgreSQL cluster from the command line — the exact-name table selection with its case-folding and no-glob traps, the flag→`VACUUM (...)` statement machine read via `-e`, the three-stage statistics build (1 / 10 / default targets) after restores and bulk loads, xid-age wraparound filters, `-j`/`-P` concurrency against lock holders, and the rc 0 despite mid-run server death trap. Measured live on vacuumdb 16.16. | `1.0.0` |
| [`verification-before-completion`](skills/verification-before-completion/SKILL.md) | Check what counts as evidence before reporting work as done. | `1.1.0` |
| [`watchexec`](skills/watchexec/SKILL.md) | Rerun commands on file changes — the default-shell join trap that silently rewrites `sh -c`, the self-trigger loop from commands writing into the watch tree, do-nothing/queue/restart/signal busy modes, ignore discovery that works without git, the measured JSON event schema, `--clear` escape bytes on pipes and the signal/exit taxonomy. Measured live on watchexec 2.8.0. | `1.0.0` |
| [`weather`](skills/weather/SKILL.md) | Current weather, forecasts and sunrise/sunset in one no-key curl — formats, JSON field map, resolution gotchas measured live. | `1.0.0` |
| [`websocat`](skills/websocat/SKILL.md) | Netcat/curl for WebSockets from one static binary — the three modes (simple client, `-s` relay, two-address advanced specs), the measured EOF/close matrix (`-1` vs `--oneshot`, `-n` vs `-E`, `--max-messages`), text/binary/null framing with `-B` split vs `-S` drop and lossy-UTF-8 replacement, headers/auth/subprotocols with the `--basic-auth` double-encoding trap, `-s`/`broadcast:` serving with the socket-leak lint and static-file routing, address types, and the all-errors-exit-1 taxonomy. Measured live on v1.14.2 release binaries. | `1.0.0` |
| [`xh`](skills/xh/SKILL.md) | HTTP requests with HTTPie ergonomics from one static binary — the script-safety rules (piped stdin is the body, `-I` required), `http://` default for every host, status classes exit as 3/4/5 with timeout=2 and redirect-exhaustion=6, piped `-m` prints the body, host-string netrc matching, plaintext-credential sessions, curl translation. Measured live on xh 0.26.3. | `1.0.0` |
| [`xurl`](skills/xurl/SKILL.md) | Drive the official X API CLI — posts, search, timelines, engagement, DMs, encrypted chat, raw v2 endpoints — credential-safe in an agent session. | `1.0.0` |
| [`yq`](skills/yq/SKILL.md) | Process YAML/JSON/XML/CSV/TSV/TOML/INI/properties with mikefarah's Go yq — the default-output re-typing trap (`-r=false`), double-quote-only expressions, absent `gsub`/`splits`/`getpath`, global `sub`, RE2 with no lookaround, the merge-anchor spec-flag divergence, `-p`-without-`-o` yaml fallback with a stderr warning, in-place all-docs overwrite of the first file, the apt/conda python-yq name collision, and the system/load/split-exp security gates. Measured live on yq 4.54.3. | `1.0.0` |
| [`zoxide`](skills/zoxide/SKILL.md) | Frecency directory jumps with `z`/`zi` — the z-hook decision flow (literal-cd fast path, self-match refusal, history-gated recording), the exact keyword rule (last keyword inside the final component, ordered non-overlapping matches), score tiers ×4/×2/×0.5/×0.25 and the SUM-of-ranks `_ZO_MAXAGE` prune, 90-day lazy deletion performed by query itself, bincode `db.zo` internals with 0.9.3↔0.10.0 cross-compat, remove's discarded-partial trap, per-source import (z/z.lua/zsh-z/autojump/fasd/atuin), and the fzf-driven `edit` TUI. Measured live on 0.10.0 (official tarball ≡ .deb byte-identical) and noble 0.9.3. | `1.0.0` |

## Install

One folder per skill. Copy the ones you want into the place your agent already scans — no config
edits, no build step.

### Claude Code

```bash
git clone https://github.com/H190K/agent-skills-hub.git ~/.claude/agent-skills-hub
cp -r ~/.claude/agent-skills-hub/skills/* ~/.claude/skills/
```

Reads `~/.claude/skills/<name>/SKILL.md`.

### OpenAI Codex

```bash
git clone https://github.com/H190K/agent-skills-hub.git ~/.codex/agent-skills-hub
cp -r ~/.codex/agent-skills-hub/skills/* ~/.codex/skills/
```

Reads `~/.codex/skills/<name>/SKILL.md`.

### OpenCode

OpenCode reads the same format. It scans `.claude/skills/**/SKILL.md` and
`.agents/skills/**/SKILL.md` in your home directory, plus `{skill,skills}/**/SKILL.md` inside a
project. So either of these works:

```bash
# globally, via the path OpenCode already reads
mkdir -p ~/.agents/skills
cp -r /path/to/agent-skills-hub/skills/* ~/.agents/skills/

# or per project
mkdir -p .opencode/skills
cp -r /path/to/agent-skills-hub/skills/* .opencode/skills/
```

You can also list extra directories in `opencode.json` without copying anything:

```jsonc
{
  "skills": {
    "paths": ["~/agent-skills-hub/skills"]
  }
}
```

## What is a skill?

A folder with a `SKILL.md` inside. The file opens with YAML front matter carrying a `name` and a
`description`; the body is instructions the agent reads when the skill becomes relevant.

```markdown
---
name: my-skill
description: What it does, in one line, starting with when to use it.
---

# My Skill

Instructions go here.
```

Keep the `description` tight. It is the only part of a skill that sits in the agent's context before
the skill is ever used, so it is the entire routing signal — write it as a trigger, not a summary.
Everything else is read only once the agent has decided the skill is relevant, which is what makes a
skill cheap to keep installed.

## How this stays current

A maintainer reviews these skills and revises them as the tools they cover change.

Because everything here is markdown, reviewing a change is reading a diff. Nothing executes, so a
bad change cannot break anything at install time — at worst it is instructions you delete. One
logical change per commit, so `git log` stays readable and anything wrong is one `git revert` away.

## Adding your own

1. Create `skills/<kebab-case-name>/SKILL.md`
2. Add the front matter (`name`, `description`), then the instructions
3. Commit and push, or open a pull request if you would rather have the change reviewed first

Keep one skill to one job. If it needs three paragraphs of setup before the actual procedure, it is
probably two skills.

## What does not belong here

- **Executable code.** This repository is markdown only. If a procedure needs a script, the skill
  should describe what to run and where to get it — not ship the script itself.
- **Anything that must stay private.** No credentials, tokens, personal paths, or internal
  infrastructure details. Every file here is public and gets loaded into other people's agents.
- **Framework-specific instructions.** A skill here must be useful to someone running Claude Code,
  Codex, OpenCode, or their own agent. Something that only works inside one particular product
  belongs in that product's own documentation.

## Credits

Maintained by **Hasan Albehadili ([@H190K](https://github.com/H190K))**. Some skills originate from
other authors — the full mapping is in [`NOTICE.md`](NOTICE.md), and each file records its own
`author:` field. Everything here is MIT; the license text is in [`LICENSE`](LICENSE).
