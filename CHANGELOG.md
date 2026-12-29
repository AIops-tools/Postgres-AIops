# Changelog

## v0.13.3 — 2026-12-29

- Declare sensitive configuration/query bodies and values at the MCP and applicable direct CLI audit call sites; new audit parameters use the existing redactor. Raw input still reaches the operation unchanged.
- Add 15 privacy regressions covering 5 MCP field cases and 2 direct CLI cases, including pending write intents and completion outcomes where applicable.
- Preserve authorization, risk levels, budgets, operation results, undo behavior and historical audit/undo data.

## v0.13.2 — 2026-12-29

- Add bounded `secret set --stdin` input, retain hidden prompts and legacy `--value` compatibility, and warn about command-line exposure on stderr. Reject invalid or conflicting stdin before unlocking the credential store.
- Default current setup examples to TLS certificate verification and clarify encrypted-store scope and legacy plaintext cleanup.
- Clarify current audit persistence boundaries and retain historical verification evidence.

- Add layered PR/push CI, weekly full/compatibility runs, and full release checks with verified wheel artifacts.

## v0.13.1 — 2026-12-27

- Fixed execution failures and unknown outcomes being returned with a successful MCP envelope. Governance completes on the original result before one SDK conversion; the operation executes once.
- Explicit legacy list/text failure carriers preserve JSON shapes while recording truthful error/unknown audit summaries and avoiding false undo records. Ordinary business lists, nested item errors and literal text remain successful.
- Added direct and actual stdio regressions for outcome flags, audit results, a single durable intent, one execution, success boundaries and raw value compatibility. Authorization, durable-intent enforcement, budgets and undo policy are unchanged.

## v0.13.0 — 2026-10-30

### Security and observability (BREAKING)
- **BREAKING:** Writes now require a durable audit intent before contacting the upstream platform. If the audit database cannot accept the intent, the write fails closed; a failed final audit update leaves an unresolved `pending` intent.
- Real writes now commit a durable `pending` audit intent before the upstream call. If audit storage is unavailable, the write does not start; a failed final update leaves a visible pending intent and blocks further writes in that process.
- Audit rows retain outcome metadata instead of full business responses. `AIOPS_WORKFLOW_ID` links calls across a workflow; optional `AIOPS_TELEMETRY=1` emits metadata-only JSON events and `AuditEngine.health()` reports audit failures and pending intents.


## v0.12.0 — 2026-10-15

### Fixed
- The MCP server moved from a top-level `mcp_server` package to
  `postgres_aiops.mcp_server`. Every AIops tool used to ship its own top-level
  `mcp_server`, so installing two of them into one environment merged the two
  into one package: `postgres-aiops-mcp` could start another tool's server, and
  `postgres-aiops undo` wrote audit and undo rows into the other tool's home
  directory. Installs through `uvx`, the Claude Code plugin or the OpenClaw
  bundle were isolated and unaffected. The `postgres-aiops-mcp` command is
  unchanged; only code that imported `mcp_server` directly must now import
  `postgres_aiops.mcp_server`.

## v0.11.0 — 2026-10-15

### Added
- MCP tool annotations derived from each tool's governance `risk_level`, so
  clients can gate approval from `tools/list` alone. `low` tools advertise
  `readOnlyHint: true`; every other tool advertises `readOnlyHint: false` and
  `destructiveHint: true`. The `medium` tier includes deletes and hard
  power-offs, so a tool is never advertised as non-destructive on the strength
  of its tier. `idempotentHint` only repeats an explicit declaration. The exact
  level is published in `_meta` under `io.github.AIops-tools/riskLevel`. These
  are hints for the client; audit and undo are unchanged.

### Fixed
- `blocking_lock_chain_rca`: the chain root's state was dropped and a missing
  query became `""`. For a backend that is `idle in transaction`, `rootQuery` is
  the last statement it ran, not a running one, so the recommended
  `cancel_query` had nothing to cancel. Roots now carry `rootState` and
  `rootIdle` (true for any `idle*` state, including plain `idle` with session-level locks), a missing query stays `null`, and the action for an
  idle root points at `terminate_backend` (which rolls the transaction back).

## v0.10.3 — 2026-09-15

### Fixed
- CLI commands that read the engine without calling an MCP tool now write an
  audit row, as every MCP call does: they run through the same `@governed_tool`
  harness, budget and runaway guard included. Before, an operator's CLI reads
  left no trace in `audit.db`, contrary to the documented guarantee that MCP
  and CLI are audited alike. A test fails if any engine command escapes it.

## v0.10.2 — 2026-09-12

### Changed
- **The ClawHub bundle plugin moved from `@aiops-tools/postgres-aiops` to
  `@zw008/postgres-aiops`**, matching the publisher the skill has always been under.
  ClawHub cannot move a package between scopes — the scope is the publisher
  identity — so this is a republish under the new name; the old name is
  withdrawn. Install with:
  `openclaw plugins install clawhub:@zw008/postgres-aiops`. Nothing about the Python
  package, the CLI, the MCP server or the Claude Code plugin changes.

## v0.10.1 — 2026-09-12

### Added
- **The OpenClaw install path is documented.** The ClawHub bundle channel went
  live but neither the README nor this skill said how to install from it:
  `openclaw plugins install clawhub:@aiops-tools/postgres-aiops`. States the `uvx`
  prerequisite (without it the skill installs but reports `Visible to model:
  no`) and that the MCP server is pinned to this exact release.
- **Where an exported master password lives** is now stated next to the
  instruction to export it: readable by every process the shell starts, and
  kept in shell history.

## v0.10.0 — 2026-09-12

### Added
- **Installable as a Claude Code plugin.** `.claude-plugin/plugin.json` plus a
  root `.mcp.json` make this repo a plugin, so `/plugin install postgres-aiops@aiops-tools`
  delivers the skill and registers the MCP server in one step. The server is
  pinned to the exact package version the manifest declares, so an audit row
  stays traceable to the code that produced it. Nothing about the tool itself
  changed — the CLI and the standalone MCP server work exactly as before.
- **Installable from ClawHub as an OpenClaw bundle plugin** (`@aiops-tools/postgres-aiops`): one install delivers the skill *and* its MCP
  server, pinned to this exact release. `clawhub.ai/plugins`.

### Fixed
- **The skill was invisible to the model in OpenClaw.** Its metadata
  declared `requires.config` (OpenClaw reads that as config *keys*, not file
  paths, so it can never be satisfied), `requires.env` and `requires.bins`
  naming our own CLI — which a plugin user never has on PATH — plus a
  `primaryEnv` that turned a config path into an API-key prompt. Measured on
  OpenClaw 2026.6.35: `Visible to model: no`. It now requires
  `anyBins: [postgres-aiops, uvx]` — either one suffices — with every variable kept
  in `optional.env` (still declared, no longer a load gate), which the same
  command reports as `Visible to model: yes`.
## v0.9.0 — 2026-08-10

### Fixed
- **An undetermined outcome no longer exits as a plain failure.** A write whose response was lost carries *both* `error` and `outcomeUnknown`, and the harness deliberately judges unknown first when writing the audit row — the change may have taken effect, so a blind retry could apply it twice. The CLI guard judged `error` first, so the audit said "may have taken effect" while the exit status told a script it had not happened. The two layers now agree (exit 2, not 1), and a test pins the ordering so it cannot silently flip back.
- **The CLI reported a refused or failed governed write as a success.** 10 write call sites printed the governed twin's payload and exited **0** whatever it said — and `@tool_errors` flattens every refusal, guard rejection and upstream failure into `{"error": ...}` rather than raising, so nothing downstream of a `&&` chain or a CI step could tell a blocked write from a landed one. The dry-run path already exited non-zero, which made the asymmetry worse: the preview was stricter than the write it previews. Results now route through a `checked()` helper — exit 1 on an error payload, exit 2 on an undetermined outcome, unchanged on success. This defect class had been fixed repo-by-repo several times and kept coming back; an audit across the whole line found it live in **18 of the 24 tools at once (87 call sites)**, so each tool now carries an invariant test that fails if any future CLI command prints a governed result without checking it.

## v0.8.0 — 2026-08-03

### Fixed
- **`undo apply` replays against the target the original write ran on.** It dispatched the inverse against whatever target the *caller* named — in practice the config's first entry — while the write's own target sat unused in the undo record. On a multi-target config the inverse therefore ran against the wrong host; it only looks harmless because the resource usually is not there, but two hosts holding the same name and the inverse **succeeds on the wrong one, silently**. An explicitly named target still wins. Line-wide: all 24 copies had the identical defect. Caught live in container-host-aiops, where a stop recorded against a Podman target replayed against a Portainer one.
- **Undoing an `ALTER SYSTEM SET` no longer leaves the parameter pinned.** The inverse wrote the prior *value* back with another `ALTER SYSTEM SET`, so a parameter that had **no** `postgresql.auto.conf` entry beforehand ended up with one. The number was right, but `postgresql.auto.conf` overrides `postgresql.conf`, so the "undo" silently shadowed the operator's config file from then on — a later edit there would have no effect. `update_setting` now records where the value came from (`pg_settings.sourcefile`), and the inverse is `ALTER SYSTEM RESET` unless the parameter was already carried by auto.conf. Live-verified on PostgreSQL 16.14 in both directions, checking `postgresql.auto.conf` itself after each undo.

### Added
- `update_setting(reset=True)` / `remediate set <name> --reset` — `ALTER SYSTEM RESET` a parameter, dropping its `postgresql.auto.conf` entry so `postgresql.conf` or the built-in default applies again. This is what the corrected undo replays.
- `priorState` on a setting change now carries `source` and `pinnedInAutoConf`, so a caller can see whether a value was explicitly pinned or inherited.

## v0.7.0 — 2026-08-02

### Changed (BREAKING)
- **Requires MCP SDK 2.0** (`mcp[cli]>=2.0,<3.0`). `mcp.server.fastmcp` no longer exists in 2.0; the server is now built with `MCPServer` and reports its package version in the stdio handshake.

### Fixed
- **`undo apply` works from the CLI.** Every write tool is imported lazily inside its own CLI command, so a CLI-driven undo ran in a process where the inverse tool was never registered and failed with "inverse tool is not registered" — for every write tool. Only the MCP entry point, which imports the whole server, worked. Found while live-verifying against a real cluster.
- **An undetermined outcome is audited `unknown`, not `ok`.** The harness only classified a result as undetermined when the payload *also* carried an `error` key, so a write that looked successful but had not been confirmed was recorded as a success.


## v0.6.0 — 2026-07-21

### Changed (BREAKING)
- **Removed the authorization layer** — read-only mode, the approver gate, and rules.yaml deny are gone. The skill no longer decides read vs write; that is the agent's judgement or the connecting account's permissions. `<PREFIX>_READ_ONLY` now has no effect (a startup warning is logged); `<PREFIX>_AUDIT_APPROVED_BY`/`_RATIONALE` are optional audit annotations.
- The retained guarantee is **unbypassable audit over MCP and CLI alike** — no unaudited entry point. Harness = audit + runaway safety guard + undo + sanitize; `risk_level` is a descriptive audit label, not a gate.

See RELEASE_NOTES.md for tool-specific changes.


## v0.5.0 — 2026-07-20

### Fixed
- **`terminate_backend` / `cancel_query` refuse this tool's own backend**, and `update_setting` refuses the postmaster settings that would strand the undo at the next restart (`listen_addresses`, `port`, `max_connections`, `ssl`, `hba_file`, …).
- A connection lost **mid-statement** now raises a dedicated error and is audited as `unknown`, not `error`..
- Harness: a write whose response is lost is audited `status=unknown`, not `error` — it may have taken effect. Undo tokens gain `effectVerified` (undo.db migrated in place).
- Harness: a dry-run no longer records an undo token, and no longer requires a named approver. Guards now run on the preview path.
- Truncated strings end in an ellipsis instead of being cut silently; error messages are capped at 800 chars, not 300.

See RELEASE_NOTES.md for the full detail.

## v0.3.0 — 2026-07-17

### Added
- **Undo executor**: `undo list` / `undo apply <id>` (CLI + MCP) — apply a recorded replayable inverse; the dispatched inverse is re-gated by its own risk tier; single-use, dry-run, double-confirm, both wrapper + inverse audited.

## v0.2.1 — 2026-07-16

### Fixed
- **`secrets.enc` now follows `POSTGRES_AIOPS_HOME`** (secretstore hardcoded the real
  home directory; config/audit/undo already relocated — found in live verification).
- **Audit fidelity**: failures sanitized into `{"error": ...}` results by the MCP error
  layer are now audited as `status=error` (they previously read as `ok`, hiding failed
  attempts from exception reports), and no undo is recorded for a call that failed.
- Undo replay fix: `create_index` accepts a `definition` (captured `pg_get_indexdef` statement, shape-validated), making `drop_index`'s undo descriptor replayable.

### Tests
- `doctor` and the `init` wizard are now fully covered (previously ~10–20%); plus a
  regression test for the sanitized-failure audit status.

## v0.2.0 — 2026-07-13

Security-hardening release from a line-wide code review.

### Changed (behavior)
- **Secure by default**: with no `rules.yaml`, high/critical operations now require a
  named approver (`POSTGRES_AUDIT_APPROVED_BY`). A fresh install no longer allows
  destructive writes unattended; `init` seeds a starter `rules.yaml` you can edit,
  and an operator-authored rules file is honoured as-is.
- `__version__` is now single-sourced from package metadata (the previous release
  self-reported a stale version string).
- Sanitize docs no longer overstate scope: it strips control/format characters and
  truncates; semantic prompt-injection resistance must come from the consuming agent.

### Fixed
- CLI `query reset` now executes through the governed MCP twin — the last CLI write that bypassed audit/undo recording.

### Tests
- Governance persistence is now tested against REAL `audit.db`/`undo.db` files
  (write → audit row + inverse undo row with captured prior state).
- The CLI confirmed-write path (dry-run / double-confirm / governed execution) is
  covered end-to-end.
- `pytest-cov` added to the dev dependencies.

## v0.1.1

- Fix: `POSTGRES_AIOPS_HOME` now also relocates `config.yaml` (was hardcoded to `~/.postgres-aiops`).
- Fix: **CLI writes are now audited + undo-recorded** via the governance path — previously only the MCP tools recorded audit/undo; CLI `manage`/`remediate`/etc. writes now go through the same `@governed_tool` layer (they keep their dry-run + double-confirm). CLI write output is now the governed JSON result. No API/tool changes.


All notable changes to postgres-aiops are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); this project uses semantic
versioning (currently 0.x preview — the API may change).

## [0.1.0] — 2026-07-13

Initial preview release: governed AI-ops for **PostgreSQL DBA operations** —
connecting via **psycopg 3** and reading the system catalogs and `pg_stat_*`
views — with a bundled governance harness. **Mock-validated only — not run
against a live cluster.** Community-maintained; not affiliated with the
PostgreSQL project.

### Added

- **psycopg 3 connection layer** (`postgres_aiops.connection`) — parameterised
  reads with a `dict_row` factory, autocommit for maintenance statements
  (VACUUM / CONCURRENTLY / REINDEX), an injectable connection for tests, and
  teaching error translation (`PgError`, with connect/permission/missing-view
  hints).
- **33 governed MCP tools**, every one wrapped with `@governed_tool`:
  - **Overview** — `overview` (one-shot cluster health snapshot).
  - **Server** — `server_version`, `show_settings`, `list_extensions`,
    `list_databases`, `list_roles`.
  - **Activity** — `list_activity`, `long_running_queries`, `list_locks`.
  - **Queries** — `top_queries` (pg_stat_statements), `explain_query`.
  - **Indexes** — `unused_indexes`, `missing_index_hints`, `index_bloat`,
    `invalid_indexes`.
  - **Tables** — `table_sizes`, `table_bloat`, `autovacuum_status`.
  - **Replication** — `replication_status`, `replication_slots`, `wal_status`.
  - **Analysis (flagship)** — `slow_query_rca`, `bloat_and_vacuum_analysis`,
    `blocking_lock_chain_rca`.
  - **Writes** — `terminate_backend` (high), `cancel_query` (high),
    `drop_index` (high), `run_vacuum` (medium), `run_analyze` (medium),
    `create_index` (medium), `reindex` (medium), `update_setting` (medium),
    `reset_query_stats` (medium).
- **Guarded writes** — every write supports a `dry_run` preview and (at the CLI)
  double confirmation. Reversible writes fetch the **real before-state** and
  record a faithful inverse: `create_index`↔`drop_index` (drop captures
  `pg_get_indexdef` so undo recreates it exactly); `update_setting` captures the
  prior value. Irreversible ops record prior stats for audit but no undo.
- **SQL-injection defenses** — all values are bound query parameters; the few
  identifiers that cannot be parameterised (table/index/GUC names, ORDER BY
  columns, index methods) are validated against strict allow-lists and quoted
  before interpolation.
- **Bundled governance harness** (`postgres_aiops.governance`) — audit log, policy
  engine, token/runaway budget guard, undo-token recording, graduated risk tiers,
  prompt-injection `sanitize`. State under `~/.postgres-aiops/` (relocatable via
  `POSTGRES_AIOPS_HOME`).
- **Encrypted secret store** — role passwords in `~/.postgres-aiops/secrets.enc`
  (Fernet + scrypt); legacy `PG_<TARGET>_PASSWORD` env fallback + `secret migrate`.
- **CLI** — `init` wizard, `overview`, `server`, `activity`, `query`, `index`,
  `table`, `repl`, `analyze`, `remediate`, `secret`, `doctor`, `mcp`.

### Known limitations

- Preview / mock-only: catalog and `pg_stat_*` queries need live verification.
- `top_queries` / `slow_query_rca` require the `pg_stat_statements` extension.
- Coverage is a curated subset of PostgreSQL's surface; open an issue/PR for gaps.

[0.1.0]: https://github.com/AIops-tools/Postgres-AIops/releases/tag/v0.1.0
