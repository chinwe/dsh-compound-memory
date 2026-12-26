# Changelog

## 0.1.14 - 2026-12-26

Aligns with compound-memory 0.5.18 on PyPI and the GitHub Release (two new TLA+ formal verification suites, `VectorIndex.flush_pending` and `WriteLocker._end_batch` fixes, SessionStart `brief` injection, sparse `memory_search` signals, `avoid:`/`fixes:`/`contradicts:` id prefix-link resolution, and MCP `max_content_chars=4000`). Ships the refreshed bundled `skills/compound-memory/SKILL.md` synced byte-for-byte with upstream `0.5.18`, plus optional first-step read-only `brief` injection landed in #22. The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `index.js`: keeps `RULES` (356 chars) unchanged and appends an optional second instruction message from `compound-memory brief --ns _shared [--project <slug>] --budget-chars 1500 --format markdown` on the first eligible `enter` when the local binary and `<root>/namespaces` exist (with `COMPOUND_MEMORY_BRIEF=0|false|off|no` opt-out, 2500ms timeout, and empty-brief suppression) (#22).
- `skills/compound-memory/SKILL.md` synced byte-for-byte with upstream `0.5.18` (sparse `key`/`lesson_role`/`disputed` signals, `max_content_chars=4000`, prefix-link id neighbor resolution, and bilingual `extract` wording).
- README install lines and package manifest test updated to version 0.1.14.

## 0.1.13 - 2026-12-22

Aligns with compound-memory 0.5.17 on PyPI and the GitHub Release (hardened sqlite-vec/embedding degradation paths, write-lock correspondence check wired into verify, unified `agent-dsh` host identity across docs and canonical `SKILL.md`, and read-only `ScanSnapshot` optimization across `dream`/`maintain`/`stats`). Ships the refreshed bundled `skills/compound-memory/SKILL.md` (verified byte-for-byte identical to upstream tag `v0.5.17`, `6561ae6`), plus GitHub Actions CI (`ci.yml`) and pre-publish `npm test` gating (`publish.yml`) landed in #20. The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `skills/compound-memory/SKILL.md` synced byte-for-byte with upstream `v0.5.17` (`6561ae6`), unifying the DeepSeek Harness `source` id to `agent-dsh` (matching `index.js` and `cordis.patch.yml`) and documenting CLI `report` and `brief` (#20).
- Added `.github/workflows/ci.yml` (Node 22 and 24 `npm test`) and a pre-publish `npm test` step in `.github/workflows/publish.yml` (#20).
- `index.js` and `cordis.patch.yml` are unchanged.
- README install lines and package manifest test updated to version 0.1.13.

## 0.1.12 - 2026-12-15

Expands `engines.dsh` compatibility range to `>=0.2.0-rc.1 <0.4.0-0` so DeepSeek Harness `0.3.0-rc.2` and `0.3.x` releases can install this bundle without hitting the compatibility gate (#17, #18). Verified against upstream `dsh-v0.3.0-rc.2` that `agent/pre-step`, `PreStepDecision`, `Session.events`, `@deepseek-ai/dsh-mcp-client`, and `@deepseek-ai/dsh-skill-filesystem` remain compatible. Continues aligning with `compound-memory` `0.5.16` on PyPI.

- `engines.dsh` updated to `>=0.2.0-rc.1 <0.4.0-0` (admits `0.2.x` and `0.3.x` releases and prereleases while excluding `0.4.0` prereleases under `includePrerelease: true`).
- `index.js`, `cordis.patch.yml`, `skills/compound-memory/SKILL.md`, and `publish.yml` are unchanged.
- README install lines and package manifest test updated to version 0.1.12.

## 0.1.11 - 2026-12-13

Aligns with compound-memory 0.5.16 on PyPI and the GitHub Release (storage entry gating consolidation in `storage/gate.py`, single-scan `scan_distill` for `dream_proposals` and `dream_apply`, and read-only deterministic session-start CLI `brief`). This package is a host bundle bump. The bundled `skills/compound-memory/SKILL.md` is verified byte-for-byte identical to upstream tag `v0.5.16` (`da54c31`). The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `skills/compound-memory/SKILL.md` verified identical to upstream `v0.5.16` (`da54c31`).
- `index.js`, `cordis.patch.yml`, and `publish.yml` are unchanged. The MCP row is still stdio `uvx` with `--from` `compound-memory`, not pinned to `==0.5.16`.
- README install lines now say package version 0.1.11.
- The package manifest test expects version 0.1.11.

## 0.1.10 - 2026-12-13

Aligns with compound-memory 0.5.15 on PyPI and the GitHub Release (deterministic bilingual retrieval benchmark and verify gate, conservative single-channel lexical noise floor, host SessionStart project slug detection and SKILL spec sync, write-time 7-class secret guard, and read-only CLI `report` in json/markdown/html). Syncs bundled `skills/compound-memory/SKILL.md` byte-for-byte with upstream tag `v0.5.15` (`f7ff9e8`). The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `skills/compound-memory/SKILL.md` synced byte-for-byte with upstream `v0.5.15` (`f7ff9e8`), adding `types`/`lesson_role` search filter guidance, `extract --since`, `extract-apply`, `skill-export-status`, and `claude-project`/`claude-user` export targets.
- `index.js`, `cordis.patch.yml`, and `publish.yml` are unchanged. The MCP row is still stdio `uvx` with `--from` `compound-memory`, not pinned to `==0.5.15`.
- README install lines now say package version 0.1.10.
- The package manifest test expects version 0.1.10.

## 0.1.9 - 2026-12-12

Aligns with compound-memory 0.5.14 on PyPI and the GitHub Release (structured `types` and `lesson_role` search filters with lexical cache v4, incremental `extract --since` and gated `extract-apply`, bilingual `PatternRule` extraction, `skill-export` multi-host registry and drift check, modular `cli/` package, 100% strict mypy, and canonical `verify.py` / `release.py` automation landed upstream in 0.5.13 and 0.5.14). This package is a host bundle bump. The bundled `skills/compound-memory/SKILL.md` is verified identical to upstream tag `v0.5.14` (`2fd66bb`). The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `index.js`, `cordis.patch.yml`, `skills/compound-memory/SKILL.md`, and `publish.yml` are unchanged. The MCP row is still stdio `uvx` with `--from` `compound-memory`, not pinned to `==0.5.14`.
- README install lines now say package version 0.1.9.
- The package manifest test expects version 0.1.9.

## 0.1.8 - 2026-10-30

Aligns with compound-memory 0.5.12 on PyPI and the GitHub Release (skill promote, skill-export, docs, and the TLA+ write-lock proof landed upstream). This package is a host bundle bump. The bundled skill is refreshed from upstream tag `v0.5.12` (`e79c9058`, `skills/compound-memory/SKILL.md`): `skill` keys, CLI `skill-export` / `skill-export-apply` (ADR-0014), and the confidence ceiling citation now point at ADR 0012. The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `index.js` and `cordis.patch.yml` are unchanged. The MCP row is still stdio `uvx` with `--from` `compound-memory`, not pinned to `==0.5.12`. `publish.yml` is unchanged.
- README install lines now say package version 0.1.8.
- The package manifest test expects version 0.1.8.

## 0.1.7 - 2026-10-25

CI only. npm Trusted Publishing via GitHub Actions OIDC when a GitHub Release is published (`.github/workflows/publish.yml`, `release: types: [published]`). No `NPM_TOKEN`. No functional plugin change. `publish.yml` is unchanged. `index.js`, `cordis.patch.yml`, and the bundled skill are unchanged. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- README install lines now say package version 0.1.7.
- The package manifest test expects version 0.1.7.

## 0.1.6 - 2026-10-25

Aligns with compound-memory 0.5.11 on PyPI (write-lock, confidence, and full uuid id fixes on the Python side). Main has no functional commits since 0.1.5, so this is a version alignment bump for marketplace refresh. The bundled skill is unchanged. The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `index.js` and `cordis.patch.yml` are unchanged. The MCP row is still stdio `uvx` with `--from` `compound-memory`, not pinned to `==0.5.11`.
- README install lines now say package version 0.1.6.

## 0.1.5 - 2026-10-22

Aligns with compound-memory 0.5.10 on PyPI (CLI `maintain`: dream → optional decay → health-snapshot). The bundled skill is refreshed from upstream tag `v0.5.10` (`skills/compound-memory/SKILL.md`). The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `index.js` and `cordis.patch.yml` are unchanged. The MCP row is still stdio `uvx` with `--from` `compound-memory`, not pinned to `==0.5.10`.
- README install lines now say package version 0.1.5.

## 0.1.4 - 2026-10-19

Mount the bundled skill so `/compound-memory` is discovered after install or upgrade and a restart. No manual copy or symlink. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001). The once-per-session reminder is unchanged.

- `cordis.patch.yml` still inserts `mcp-compound-memory` and `compound-memory-rules`. It also inserts `compound-memory-skill` (`@deepseek-ai/dsh-skill-filesystem`, `providerName: compound-memory`, `includeDefaultRoots: false`). `bundledSkillDir` joins `skills` onto the directory of `createRequire(baseUrl).resolve('dsh-compound-memory/package.json')`.
- `exports` now includes `./package.json`. An `exports` map that only names `"."` makes that resolve throw `ERR_PACKAGE_PATH_NOT_EXPORTED`. `exports["."]` is still `./index.js`. `skills/` stays in `files`.
- A symlink left on a project or user skill root can stay. The registry keeps one `compound-memory` name; those roots outrank the bundled root.

## 0.1.3 - 2026-10-18

Aligns with compound-memory 0.5.9 on PyPI (`dream --propose`, same-host success cap, health-snapshot/trend). The bundle still launches unpinned `compound-memory` via `uvx --from compound-memory compound-memory-server`. No new MCP tool, no install, lifecycle, or `postinstall` scripts, and no server LLM (ADR-0001).

- `index.js` and `cordis.patch.yml` are unchanged. The MCP row is still stdio `uvx` with `--from` `compound-memory`, not pinned to `==0.5.9`.
- README install lines now say package version 0.1.3.

## 0.1.2 - 2026-10-18

Host-side usage reminder, same job as the Claude Code SessionStart hook in chinwe/compound-memory#92. Still no server LLM (ADR-0001), no sixth MCP tool, and no install, lifecycle, or `postinstall` scripts.

- `index.js` is a Cordis plugin (`compound-memory-rules`). On `agent/pre-step` it appends one short English reminder on the first eligible `enter` of a live agent, then not again. A session log that already has the reminder is left alone.
- The message source kind is `plugin:dsh-compound-memory`. Session format v4 rejects the retired `kind: 'plugin'` wrapper and fails the turn.
- `cordis.patch.yml` still inserts `mcp-compound-memory` (`@deepseek-ai/dsh-mcp-client`, stdio, `uvx --from compound-memory compound-memory-server`). It also inserts `compound-memory-rules` (`dsh-compound-memory`).
- Disable only the reminder with a later patch row `- id: compound-memory-rules` / `disabled: true`. Copying the skill onto a skill root is still optional.
- No `@deepseek-ai/*` dependency. The plugin uses the `ctx` Cordis passes in and does not import the MCP client.

## 0.1.1 - 2026-10-18

README sync only.

## 0.1.0 - 2026-10-18

Config-only DeepSeek Harness bundle published to npm as `dsh-compound-memory@0.1.0`. No install, lifecycle, or `postinstall` scripts. No extra MCP tool.

- `cordis.patch.yml` inserts one in-box `@deepseek-ai/dsh-mcp-client` row and starts `uvx --from compound-memory compound-memory-server` over stdio.
- `engines.dsh` is `>=0.2.0-rc.1 <0.3.0-0`.
- When unset or blank, `COMPOUND_MEMORY_AGENT_ID` defaults to `agent-dsh` and `COMPOUND_MEMORY_ROOT` defaults to `$HOME/.agents/memory`.
- Usage notes ship in `skills/compound-memory/SKILL.md`. Copy or symlink that directory onto a skill root such as `~/.dsh/skills/compound-memory`. DSH does not load the file from inside the package.
- MIT license.
