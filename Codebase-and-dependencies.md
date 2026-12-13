# Codebase and dependencies - jarvis

## Codebase inventory

Jarvis IA is not a web application and has no application database: it is a toolkit of 4 skills, 57 specialist agents, 43 shared Python scripts (stdlib only, plus 3 small HTTP servers), installers, a GitHub Actions flow and a test suite, versioned at release 2.3 (`VERSION:1`, `.claude-plugin/plugin.json:4`, `skills/jarvis-dev/SKILL.md:6`). It targets Claude Code first, with Codex and GitHub Copilot as secondary targets (`setups/install.py:553`, `scripts/agent_driver.py:51-53`). 299 files are tracked: 158 `.md`, 91 `.py`, 22 `.json`, 14 `.png`, 5 `.yml`, 3 `.html`, 2 `.ps1`, 1 Dockerfile.

### Top-level folders

| Folder / file | Holds | Size | Evidence |
| --- | --- | --- | --- |
| `skills/` | 4 skills: `jarvis` (router), `jarvis-dev` (spec-driven flow), `jarvis-docs` (system documentation flow), `jarvis-sdlc` (unattended flow) | 62 files | `skills/jarvis/SKILL.md:2`, `skills/jarvis-dev/SKILL.md:2`, `skills/jarvis-docs/SKILL.md:2`, `skills/jarvis-sdlc/SKILL.md:2` |
| `agents/` | 57 agent definitions (Markdown with front matter) in 6 categories + `_templates/` (3 Markdown templates, 6 Python diagram/data generator templates) | 66 files | `agents/tools/verifier.md:2`, `agents/_templates/pro_template.py:14` |
| `scripts/` | 43 shared Python scripts (26,289 lines), 3 HTML pages, `docs_catalog.json`, 16 label JSON files, `tests/` | 96 files | `scripts/stats.py:1`, `scripts/docs_catalog.json:9` |
| `scripts/tests/` | 31 Python test modules and 1 helper, `lang_util.py` (17,862 lines, 900 test methods), 1 fixture | 33 files | `scripts/tests/test_stats.py:19` |
| `scripts/labels/` | 16 JSON files with structural artifact names in English and Portuguese | 16 files | `scripts/artifact_labels.py:2` |
| `setups/` | Installers and setup (`setup.py`, `install.py`, `plugin_install.py`), config template, version/docs generators, GitHub workflows, Slack bridge, dashboard Dockerfile, `jira.ps1` | 10 Python files (4,233 lines) + assets | `setups/setup.py:1017`, `setups/config_template.py:2` |
| `documents/` | User documentation (setup, SDLC, Codex, Jira/Confluence APIs, agent index), `pt-BR/` mirror, 14 generated PNG diagrams, 2 examples | 36 files | `documents/setup.md:1`, `documents/agents.md:1` |
| `.claude-plugin/` | Plugin manifest and local marketplace | 2 files | `.claude-plugin/plugin.json:2`, `.claude-plugin/marketplace.json:2` |
| `.github/workflows/ci.yml` | CI of this repository | 1 file | `.github/workflows/ci.yml:1` |
| Root files | `VERSION`, `README(.pt-BR).md`, `CHANGELOG(.pt-BR).md`, `CONTRIBUTING`, `SECURITY`, `LICENSE`, `.gitignore` | 11 files | `VERSION:1`, `.gitignore:1` |

### Skills

| ID | Skill | Entry file | Purpose | References | Hooks / evidence |
| --- | --- | --- | --- | --- | --- |
| SK-001 | `jarvis` (router, 361 lines) | `skills/jarvis/SKILL.md:2` | Routes a request to a named or automatically chosen specialist agent; triage in three lanes; JEV router decisions; agent catalog and aliases | none (uses `skills/jarvis-dev/references/statistics.md`, cited at `skills/jarvis/SKILL.md:10`) | Frontmatter hooks (RTK and stats) `skills/jarvis/SKILL.md:11-62`; sections `skills/jarvis/SKILL.md:94-200` |
| SK-002 | `jarvis-dev` (359 lines) | `skills/jarvis-dev/SKILL.md:2` | Spec-driven flow Constitution, Specify, Plan, Tasks, Execute (Verifier), Validation, Delivery; deterministic gates; company step; JEV decisions; subagent delegation; code graph; RTK | 41 files in `skills/jarvis-dev/references/` (stage guides `constitution.md`, `specify.md`, `plan.md`, `tasks.md`, `implement.md`, `implement-worker.md`, `validate.md`, `final-validation.md`, `resume.md`, `quick.md`, `multi-system.md`, `jev.md`, `jira.md`, `lessons.md`, `memory.md`, `statistics.md`, `delegation.md`, `code-analysis.md`, `context-limits.md`, `coding-principles.md`, `knowledge-chain.md`, `uat.md`, `discuss.md`, `specialists.md`, `artifacts.md`; document templates `*-template.md` with `.pt-BR.md` twins) | Hooks `skills/jarvis-dev/SKILL.md:11-62`; sections `skills/jarvis-dev/SKILL.md:90-350`; reference example `skills/jarvis-dev/references/quick.md:1` |
| SK-003 | `jarvis-docs` (180 lines) | `skills/jarvis-docs/SKILL.md:2` | Documents a whole system: modes as-is, to-be, sync, publish, status; Tasks per document, Generation in waves, Verification, Approval, Publication (Local or Confluence) | `references/stages.md`, `publishing.md`, `sync.md`, `writing.md` (4 files, e.g. `skills/jarvis-docs/references/writing.md:1`) | Hooks `skills/jarvis-docs/SKILL.md:12-63`; stage table `skills/jarvis-docs/SKILL.md:146-158` |
| SK-004 | `jarvis-sdlc` (51 lines) | `skills/jarvis-sdlc/SKILL.md:2` | Takes one Jira card through the jarvis-dev flow without a terminal, driven by `scripts/sdlc_run.py` | `references/contract.md`, `policy.md`, and 11 stage files in `references/stages/` (`approve`, `constitution`, `delivery`, `execute`, `fix`, `guardrail`, `plan`, `review`, `specify`, `tasks`, `validation`; e.g. `skills/jarvis-sdlc/references/stages/execute.md:1`) | No frontmatter hooks (`skills/jarvis-sdlc/SKILL.md:1-6`); stage prompt assembly `scripts/sdlc_run.py:219` |

The skills are installed or exposed as a plugin named `jarvis` (`.claude-plugin/plugin.json:2`, `.claude-plugin/marketplace.json:13`).

### Agents (57)

Every agent file has `name:` on line 2 and `description:` on line 3 (front matter), a `model:` and `tools:` list. The index is generated by `setups/gen_agents_doc.py:1` into `documents/agents.md` and `documents/agents-index.md` and checked in CI (`.github/workflows/ci.yml:38`).

**Development (20)**

| Agent | Model | File | Purpose |
| --- | --- | --- | --- |
| `adr` | opus | `agents/development/adr.md:2` | Records architectural decisions as numbered ADRs |
| `api-contract` | sonnet | `agents/development/api-contract.md:2` | Generates the OpenAPI 3 contract from existing code |
| `architecture-diagram` | sonnet | `agents/development/architecture-diagram.md:2` | Architecture diagrams as PNG (matplotlib) |
| `code-reviewer` | sonnet | `agents/development/code-reviewer.md:2` | Code review (SOLID, DRY, KISS...) in three modes |
| `codebase-cartographer` | sonnet | `agents/development/codebase-cartographer.md:2` | Maps an existing codebase with `path:line` evidence |
| `cypress-qa-analyst` | sonnet | `agents/development/cypress-qa-analyst.md:2` | Cypress E2E automation |
| `dotnet-backend-architect` | opus | `agents/development/dotnet-backend-architect.md:2` | .NET backend (ASP.NET Core, EF Core, DDD) |
| `e2e-qa` | sonnet | `agents/development/e2e-qa.md:2` | Assisted E2E validation against a real test environment |
| `go-sdet-backend` | sonnet | `agents/development/go-sdet-backend.md:2` | Tests for Go backends |
| `go-senior-engineer` | sonnet | `agents/development/go-senior-engineer.md:2` | Idiomatic Go code |
| `migration-strategist` | opus | `agents/development/migration-strategist.md:2` | Migration roadmap in waves |
| `nodejs-backend-architect` | sonnet | `agents/development/nodejs-backend-architect.md:2` | TypeScript Node.js backends |
| `pre-refinement-dev` | sonnet | `agents/development/pre-refinement-dev.md:2` | Pre-refinement of a Jira task (dev view) |
| `pre-refinement-qa` | sonnet | `agents/development/pre-refinement-qa.md:2` | Pre-refinement of a Jira task (QA view) |
| `python-engineer` | sonnet | `agents/development/python-engineer.md:2` | Typed Python (FastAPI, Django, data, async) |
| `senior-react-developer` | sonnet | `agents/development/senior-react-developer.md:2` | React frontend |
| `sequence-diagram` | sonnet | `agents/development/sequence-diagram.md:2` | Sequence diagrams as PNG |
| `state-machine-diagram` | sonnet | `agents/development/state-machine-diagram.md:2` | State machine diagrams as PNG |
| `system-architect` | opus | `agents/development/system-architect.md:2` | Architecture decisions, reviews, C4 |
| `test-plan` | sonnet | `agents/development/test-plan.md:2` | Test plan under `docs/test-plans/` |

**Infrastructure (7)**

| Agent | Model | File | Purpose |
| --- | --- | --- | --- |
| `aws-devops-engineer` | sonnet | `agents/infrastructure/aws-devops-engineer.md:2` | AWS infrastructure as code |
| `azure-cloud-engineer` | sonnet | `agents/infrastructure/azure-cloud-engineer.md:2` | Azure infrastructure as code |
| `deployment-diagram` | sonnet | `agents/infrastructure/deployment-diagram.md:2` | Deployment topology diagrams |
| `infra-cost-estimator` | opus | `agents/infrastructure/infra-cost-estimator.md:2` | Infrastructure cost modelling |
| `integration-architect` | opus | `agents/infrastructure/integration-architect.md:2` | Integrations and event-driven design |
| `runbook-writer` | sonnet | `agents/infrastructure/runbook-writer.md:2` | Operational runbook |
| `security-specialist` | opus | `agents/infrastructure/security-specialist.md:2` | AppSec/DevSecOps release gate |

**Database (7)**

| Agent | Model | File | Purpose |
| --- | --- | --- | --- |
| `cache-search-engineer` | opus | `agents/database/cache-search-engineer.md:2` | Cache and search layers |
| `data-cartographer` | sonnet | `agents/database/data-cartographer.md:2` | Documents the data of an existing system |
| `data-generator` | sonnet | `agents/database/data-generator.md:2` | Synthetic test/seed data generator |
| `db-audit` | opus | `agents/database/db-audit.md:2` | Schema, migration and query audit |
| `er-diagram` | sonnet | `agents/database/er-diagram.md:2` | ER diagrams as PNG |
| `postgres-dba` | opus | `agents/database/postgres-dba.md:2` | PostgreSQL administration |
| `sqlserver-dba` | opus | `agents/database/sqlserver-dba.md:2` | SQL Server administration |

**Business (3)**

| Agent | Model | File | Purpose |
| --- | --- | --- | --- |
| `domain-analyst` | opus | `agents/business/domain-analyst.md:2` | Recovers the business domain from code (DDD) |
| `functional-analyst` | sonnet | `agents/business/functional-analyst.md:2` | Reverse-engineers features and use cases |
| `senior-product-owner` | sonnet | `agents/business/senior-product-owner.md:2` | User stories, acceptance criteria, prioritization |

**Design (4)**

| Agent | Model | File | Purpose |
| --- | --- | --- | --- |
| `design-feasibility` | sonnet | `agents/design/design-feasibility.md:2` | Design feasibility before refinement |
| `senior-product-designer` | sonnet | `agents/design/senior-product-designer.md:2` | UX strategy and product design |
| `ux-designer-mobile` | sonnet | `agents/design/ux-designer-mobile.md:2` | Mobile UX/UI |
| `ux-designer-web` | sonnet | `agents/design/ux-designer-web.md:2` | Web UX/UI |

**Tools (16)** - the internal agents of the flows plus general utilities

| Agent | Model | File | Purpose |
| --- | --- | --- | --- |
| `business-validator` | sonnet | `agents/tools/business-validator.md:2` | Business verifier of the jarvis-dev Validation stage |
| `code-reviewer-precommit` | sonnet | `agents/tools/code-reviewer-precommit.md:2` | Pre-commit review of staged changes of a task |
| `docs-verifier` | sonnet | `agents/tools/docs-verifier.md:2` | Independent verifier of jarvis-docs documents |
| `feature-code-reviewer` | opus | `agents/tools/feature-code-reviewer.md:2` | Whole-feature code review in Validation |
| `git-expert` | sonnet | `agents/tools/git-expert.md:2` | Git operations and recovery |
| `github-pr` | haiku | `agents/tools/github-pr.md:2` | Pull Requests via the `gh` CLI |
| `jira-history` | sonnet | `agents/tools/jira-history.md:2` | Fetches a Jira card for the Constitution stage |
| `jira-story` | haiku | `agents/tools/jira-story.md:2` | Documents and refines Jira user stories |
| `manual-test-writer` | sonnet | `agents/tools/manual-test-writer.md:2` | Writes the QA Tests document of the Delivery stage |
| `memory-query` | haiku | `agents/tools/memory-query.md:2` | Answers from `.claude/memory/*.md` |
| `phase-batch-worker` | inherit | `agents/tools/phase-batch-worker.md:2` | Executes all tasks of consecutive phases in Execute |
| `project-memory-keeper` | sonnet | `agents/tools/project-memory-keeper.md:2` | Maintains the canonical project memory |
| `pull-request-writer` | sonnet | `agents/tools/pull-request-writer.md:2` | Writes the PR text of the Delivery stage |
| `release-notes` | sonnet | `agents/tools/release-notes.md:2` | Structured release notes |
| `technical-writer` | sonnet | `agents/tools/technical-writer.md:2` | End-user documentation |
| `verifier` | opus | `agents/tools/verifier.md:2` | Independent Verifier of the feature after the last task |

Agent templates: Markdown (`agents/_templates/adr-template.md:1`, `agents/_templates/release-notes.md:1`, `agents/_templates/test-plan.md:1`) and Python/matplotlib generators (`agents/_templates/deployment_template.py:1`, `agents/_templates/er_template.py:1`, `agents/_templates/generator_template.py:1`, `agents/_templates/pro_template.py:14`, `agents/_templates/sequence_template.py:1`, `agents/_templates/state_machine_template.py:1`).

### Scripts (`scripts/`)

All scripts are run as `python3 <jarvis-root>/scripts/<name>.py ...`; the "Entry" column is the `main` function line (a `def main` exists in 40 of 43 files; the others are libraries). Skill column: number of files of each skill that cite the script (`jarvis` = router, `dev`, `docs`, `sdlc`); the router skill is a single file, so its figure counts the lines that cite the script.

| ID | Script | Lines | Purpose | Entry / CLI | Cited by |
| --- | --- | --- | --- | --- | --- |
| SC-001 | `scripts/stats.py` | 5946 | Execution statistics (time, tokens, forecast per stage) fed by hooks; writes `statistics.md/json`; starts the dashboard | `main` `scripts/stats.py:5860`; subcommands `hook`, `bind`, `mark`, `scope`, `profile`, `prompt`, `custom-agent`, `guardrail`, `render`, `url`, `start`, `lanes`, `summary` (`scripts/stats.py:5865-5883`); fast paths `hook` and `ask-link` (`scripts/stats.py:5935-5942`) | jarvis 12, dev 9, docs 3 |
| SC-002 | `scripts/stats_dashboard.py` | 475 | Local dashboard HTTP server (127.0.0.1:8765) | `main` `scripts/stats_dashboard.py:386`; `--port` | dev 2 |
| SC-003 | `scripts/sdlc_dashboard.py` | 407 | Central dashboard server for jarvis-sdlc cards and flows | `main` `scripts/sdlc_dashboard.py:370` | none (Docker, `setups/dashboard/Dockerfile:12`) |
| SC-004 | `scripts/dashboard_client.py` | 182 | Sends run snapshots to the central dashboard when configured | `main` `scripts/dashboard_client.py:158`; `check` | none |
| SC-005 | `scripts/code_graph.py` | 1413 | Code graph (symbols, imports, tests, routes) queried by command | `main` `scripts/code_graph.py:1348`; `build`, `outline`, `symbol`, `usages`, `impact`, `tests-for`, `search`, `slice`, `callers`, `features`, `structure`, `check` (`scripts/code_graph.py:1366-1393`); Portuguese aliases `scripts/code_graph.py:61` | jarvis 1, dev 20, docs 1, agents 11 |
| SC-006 | `scripts/run_gate.py` | 729 | Runs the Check/Quick/Full/Build/Sensor gate of a feature and logs the result | `main` `scripts/run_gate.py:576`; `--level` | dev 13, sdlc 1, agents 3 |
| SC-007 | `scripts/check_commit.py` | 201 | Conventional Commits validation (also used as a git hook input) | `main` `scripts/check_commit.py:160` | dev 10, sdlc 2, agents 2 |
| SC-008 | `scripts/check_eol.py` | 302 | LF/CRLF check of changed files before a gate | `main` `scripts/check_eol.py:273` | dev 4 |
| SC-009 | `scripts/diff_blocks.py` | 188 | Splits a diff into blocks that fit a tool output | `main` `scripts/diff_blocks.py:143` | dev 4, sdlc 1, agents 5 |
| SC-010 | `scripts/validate_constitution.py` | 1284 | Plan and gate of the Constitution stage | `main` `scripts/validate_constitution.py:1174` | dev 18, docs 1, sdlc 1, agents 7 |
| SC-011 | `scripts/validate_jira.py` | 413 | Checks the Jira card history file | `main` `scripts/validate_jira.py:385` | dev 5, agents 1 |
| SC-012 | `scripts/validate_spec.py` | 736 | Gate of Specify (spec, clarify, checkpoints) | `main` `scripts/validate_spec.py:668` | dev 11, sdlc 2 |
| SC-013 | `scripts/validate_plan.py` | 374 | Gate of `plan.md` | `main` `scripts/validate_plan.py:326` | dev 7, sdlc 2 |
| SC-014 | `scripts/validate_tasks.py` | 892 | Pre-approval checks of `tasks.md` | `main` `scripts/validate_tasks.py:835` | dev 10, sdlc 2, agents 1 |
| SC-015 | `scripts/validate_state.py` | 680 | Completion gate of a feature (`validation.md`) | `main` `scripts/validate_state.py:635` | dev 16, sdlc 1, agents 1 |
| SC-016 | `scripts/validate_validation.py` | 456 | Gate of the Validation stage (`final-validation.md`) | `main` `scripts/validate_validation.py:418` | dev 12, sdlc 2, agents 1 |
| SC-017 | `scripts/validate_resume.py` | 721 | Gate of Delivery (`pull-request.md`, `qa-tests.md`, `decisions.md`) | `main` `scripts/validate_resume.py:636` | dev 11, sdlc 1, agents 2 |
| SC-018 | `scripts/validate_docs.py` | 430 | Gate of jarvis-docs documents | `main` `scripts/validate_docs.py:409` | docs 4, agents 1 |
| SC-019 | `scripts/push_feature.py` | 187 | Pushes the feature commits at the end of Validation | `main` `scripts/push_feature.py:113` | dev 8, sdlc 1 |
| SC-020 | `scripts/decisions_log.py` | 285 | Log of questions and decisions (`questions.jsonl`) for `decisions.md` | `main` `scripts/decisions_log.py:250`; `add` and others (`scripts/decisions_log.py:254-270`) | dev 9, docs 3, sdlc 2 |
| SC-021 | `scripts/lessons.py` | 553 | Lessons layer (`lessons.json`/`lessons.md`) | `main` `scripts/lessons.py:500`; `init`, `add`, `penalize`, `list`, `prune`, `status`, `selftest` (`scripts/lessons.py:505-540`) | dev 13, agents 1 |
| SC-022 | `scripts/agent_conventions.py` | 152 | Extracts the conventions section of an agent for workers | `main` `scripts/agent_conventions.py:113` | dev 6, agents 1 |
| SC-023 | `scripts/approval.py` | 88 | Rule of who approved spec, plan and tasks | library, no `main` (`scripts/approval.py:1`) | imported only |
| SC-024 | `scripts/artifact_labels.py` | 398 | Structural names of artifacts in English and Portuguese | library (`scripts/artifact_labels.py:1`) | dev 1 |
| SC-025 | `scripts/jarvis_paths.py` | 698 | Resolves artifact, stats and project paths; execution numbering | `main` `scripts/jarvis_paths.py:642`; `add_arguments` `scripts/jarvis_paths.py:624` | dev 14, agents 4 |
| SC-026 | `scripts/jarvis_company.py` | 781 | Reads the configuration file and companies | `main` `scripts/jarvis_company.py:732`; `list`, `resolve`, `language`, `site`, `env`, `custom-agent`, `guardrails` (`scripts/jarvis_company.py:737-767`) | jarvis 3, dev 6, docs 2, sdlc 1, agents 6 |
| SC-027 | `scripts/jarvis_version.py` | 74 | Version from `VERSION` | `main` `scripts/jarvis_version.py:61` | jarvis 1, dev 3 |
| SC-028 | `scripts/jarvis_docs.py` | 1231 | jarvis-docs support: runs, paths, tasks, stamps, traceability | `main` `scripts/jarvis_docs.py:1177`; `config`, `catalog`, `start`, `path`, `tasks`, `status`, `stamp`, `approve`, `sync-plan`, `trace`, `copy-to-repo`, `finish` (`scripts/jarvis_docs.py:1196-1222`) | docs 5 |
| SC-029 | `scripts/publish_docs.py` | 824 | Publishes documents to Local or Confluence | `main` `scripts/publish_docs.py:732`; `local`, `confluence`, `confluence-plan`, `confluence-record`, `attach`, `convert` (`scripts/publish_docs.py:735-770`) | docs 2 |
| SC-030 | `scripts/jev.py` | 446 | JEV (TypeSafe) API client | `main` `scripts/jev.py:419`; `status`, `test`, `ask` | dev 4 |
| SC-031 | `scripts/jev_decide.py` | 1020 | Catalog of JEV-assisted decisions | `main` `scripts/jev_decide.py:960`; `catalog`, `scope`, `spec`, `agent`, `dimensions`, `sensitive`, `skip-plan`, `uat`, `route` (`scripts/jev_decide.py:963-1003`) | jarvis 1, dev 13 |
| SC-032 | `scripts/rtk_bridge.py` | 319 | Bridge to the RTK command proxy (PreToolUse hook) | `main` `scripts/rtk_bridge.py:286`; `status`, `hook`, `quiet`, `gain` | jarvis 3, dev 4, docs 1 |
| SC-033 | `scripts/stdin_text.py` | 26 | Reads stdin as UTF-8 | library (`scripts/stdin_text.py:1`) | imported only |
| SC-034 | `scripts/agent_driver.py` | 354 | Runs one LLM tool headless (claude, codex, copilot) | `main` `scripts/agent_driver.py:311`; `capabilities`, `run` | none |
| SC-035 | `scripts/agent_pool.py` | 380 | Pool of credentials per LLM tool | `main` `scripts/agent_pool.py:354`; `status` | none |
| SC-036 | `scripts/sdlc_run.py` | 1074 | Orchestrator state machine of jarvis-sdlc | `main` `scripts/sdlc_run.py:973`; `plan`, `run`, `resume`, `review`, `close`, `answer`, `approve`, `status`, `pending` (`scripts/sdlc_run.py:979-1005`) | sdlc 1 |
| SC-037 | `scripts/sdlc_result.py` | 255 | Result and stage contract files | `main` `scripts/sdlc_result.py:231`; `show`, `check-stage` | none |
| SC-038 | `scripts/sdlc_ci.py` | 214 | Entry of the CI job: maps environment to config and runs `sdlc_run.py` | `main` `scripts/sdlc_ci.py:197` | sdlc 1 |
| SC-039 | `scripts/card_ready.py` | 143 | Entry gate: a named approver must have approved the card | `main` `scripts/card_ready.py:98` | none |
| SC-040 | `scripts/open_pr.py` | 263 | Card branch and pull request through the GitHub API | `main` `scripts/open_pr.py:220`; `branch`, `open` | none |
| SC-041 | `scripts/artifacts_sync.py` | 174 | Carries artifacts between runners via a git repository | `main` `scripts/artifacts_sync.py:141`; `pull`, `push` | none |
| SC-042 | `scripts/jira_client.py` | 252 | Jira Cloud REST v3 client (Python) | `main` `scripts/jira_client.py:193`; `get`, `comments`, `transitions`, `comment`, `transition` | none |
| SC-043 | `scripts/slack_notify.py` | 269 | Start and end Slack messages of each card execution | `main` `scripts/slack_notify.py:222`; `check`, `send`, `thread` | none |

Other assets in `scripts/`: `scripts/stats_dashboard.html` (2645 lines, page served by SC-002), `scripts/stats_dashboard.mock.html` (2647 lines), `scripts/sdlc_dashboard.html` (page of SC-003), `scripts/docs_catalog.json` (22 documentation packages: D1-D12, T1-T8, S1, S2, `scripts/docs_catalog.json:9-227`), 16 label files `scripts/labels/*.json`.

### Setups and installers (`setups/`)

| ID | File | Purpose | Entry / CLI | Evidence |
| --- | --- | --- | --- | --- |
| ST-001 | `setups/setup.py` | Unified setup driven by `jarvis.config.json`: installs skills/agents, sets artifacts dir, Jira, JEV, RTK; `--show`, `--remove`, `--disable`, `--enable`, `--non-interactive`, many `--company-*`/`--jira-*`/`--jev-*` flags | `main` `setups/setup.py:1017`; flags `setups/setup.py:1019-1052` | `setups/setup.py:1` |
| ST-002 | `setups/install.py` | Installs skills and agents for `--target claude|copilot|codex|all`, `--scope project|user`, `--dry-run`; Codex agents as `.toml` and `hooks.json` | `main` `setups/install.py:551`; flags `setups/install.py:553-558` | `setups/install.py:16-17` |
| ST-003 | `setups/plugin_install.py` | Installs into `install.project_dir` and registers in Claude Code (plugin of a local marketplace), Copilot and Codex; `--mode links|plugin` | `main` `setups/plugin_install.py:638`; flags `setups/plugin_install.py:640-647` | `setups/plugin_install.py:1` |
| ST-004 | `setups/config_template.py` | Single source of the configuration properties; writes `jarvis.config.example.json` | `setups/config_template.py:213-214` (`--write-example`) | `setups/config_template.py:2` |
| ST-005 | `setups/bump_version.py` | Writes the version from `VERSION` to every place that cites it; `--check` | `main` `setups/bump_version.py:136` | `.github/workflows/ci.yml:35` |
| ST-006 | `setups/gen_agents_doc.py` | Regenerates `documents/agents.md` and `agents-index.md` from agent front matter; `--check` | `main` `setups/gen_agents_doc.py:296` | `.github/workflows/ci.yml:38` |
| ST-007 | `setups/gen_docs_toc.py` | Rewrites the index of documentation files; `--check` | `main` `setups/gen_docs_toc.py:136` | `.github/workflows/ci.yml:41` |
| ST-008 | `setups/gen_diagrams.py` | Generates the documentation PNGs (English and Portuguese) with matplotlib | `main` `setups/gen_diagrams.py:413` | `setups/gen_diagrams.py:9` |
| ST-009 | `setups/github/install.py` | Copies the four jarvis-sdlc workflows into a code repository | `main` `setups/github/install.py:74`; `--repo`, `--force`, `--dry-run` | `setups/github/install.py:76-78` |
| ST-010 | `setups/slack/bridge.py` | Slack Events bridge: thread messages become `repository_dispatch` events | `main` `setups/slack/bridge.py:382`; `--config`, `--host`, `--port`, `--state` | `setups/slack/bridge.py:38` |
| ST-011 | `setups/jira/jira.ps1` | Interactive Jira client (PowerShell): `help`, `config`, `myself`, `get`, `comments`, `comment`, `search`, `transitions`, `transition`, `create`, `update` | `setups/jira/jira.ps1:41-43` | `setups/jira/jira.ps1:1` |
| ST-012 | `setups/jarvis/set-artifacts-dir.ps1` | PowerShell helper that sets the artifacts directory | script entry | `setups/jarvis/set-artifacts-dir.ps1:1` |
| ST-013 | `setups/dashboard/Dockerfile` | Container image of the central dashboard (python 3.12-slim, port 8780, health check) | `setups/dashboard/Dockerfile:12` | `setups/dashboard/Dockerfile:3-12` |
| ST-014 | `setups/jarvis.config.example.json` | Config template written from `config_template.py` | data | `setups/jarvis.config.example.json:1` |
| ST-015 | `setups/slack/config.example.json` | Template of the bridge configuration | data | `setups/slack/config.example.json:1` |

### Entry points

| ID | Entry point | Who runs it | Evidence |
| --- | --- | --- | --- |
| EP-001 | `/jarvis` router command and agent aliases | the user | `skills/jarvis/SKILL.md:71-94`, `skills/jarvis/SKILL.md:295` |
| EP-002 | `/jarvis-dev` (and `/jarvis quick`) | the user | `skills/jarvis-dev/SKILL.md:326-350`, `skills/jarvis/SKILL.md:126` |
| EP-003 | `/jarvis-docs` | the user | `skills/jarvis-docs/SKILL.md:171` |
| EP-004 | `/jarvis-sdlc` | the user | `skills/jarvis-sdlc/SKILL.md:16` |
| EP-005 | `stats.py hook` on every Claude Code hook event (`PreToolUse` on `AskUserQuestion`, `PermissionRequest`, `PostToolUse`, `PostToolUseFailure`, `SubagentStart`, `SubagentStop`, `UserPromptSubmit`, `Stop`) | the harness, from the skill front matter | `skills/jarvis-dev/SKILL.md:12-62`, `scripts/stats.py:5358` |
| EP-006 | `rtk_bridge.py hook` as `PreToolUse` on `Bash\|PowerShell` | the harness | `skills/jarvis-dev/SKILL.md:12-16`, `scripts/rtk_bridge.py:292` |
| EP-007 | `sdlc_ci.py` in four GitHub workflows (`repository_dispatch` type `jarvis-sdlc`, `workflow_dispatch`, PR `closed`, cron `17,47 * * * *`) | GitHub Actions | `setups/github/workflows/jarvis-sdlc.yml:9-11,120`, `setups/github/workflows/jarvis-sdlc-close.yml:21-22,83`, `setups/github/workflows/jarvis-sdlc-retry.yml:6-8,88` |
| EP-008 | `jarvis-sdlc-test.yml` (`workflow_call` placeholder that runs nothing) | GitHub Actions | `setups/github/workflows/jarvis-sdlc-test.yml:8-15` |
| EP-009 | CI of this repository (push to `main`, pull requests, Windows and Ubuntu) | GitHub Actions | `.github/workflows/ci.yml:3-17` |
| EP-010 | `setups/setup.py`, `setups/install.py`, `setups/plugin_install.py` | the installing user | see ST-001 to ST-003 |
| EP-011 | Codex hooks as `stats.py hook codex` and `rtk_bridge.py hook` registered in `hooks.json` | Codex | `setups/install.py:50`, `scripts/stats.py:5935-5937` |

### HTTP surfaces

The repository has three HTTP servers (stdlib `http.server`), none of which exposes a business API.

| ID | Server | Method and route | Handler | Auth / binding | Evidence |
| --- | --- | --- | --- | --- | --- |
| HT-001 | Local statistics dashboard | `GET /` page; `GET /api/state`; `GET /events`; `GET /api/geral`; `GET /geral-arquivo`; `GET /artifact` | `do_GET` | listens on 127.0.0.1 only (first free port from 8765, `JARVIS_STATS_PORT`), refuses other Host headers | `scripts/stats_dashboard.py:26`, `scripts/stats_dashboard.py:262`, `scripts/stats_dashboard.py:280-322`, `scripts/stats_dashboard.py:380-389` |
| HT-002 | Central dashboard | `GET /healthz`; `GET /`, `/login`, `/flow`; `GET /api/cards`, `/api/card`, `/api/state`, `/events`; `POST /login`; `POST /api/ingest` | `do_GET`, `do_POST` | bearer token (write) and read token, constant-time comparison; default host 127.0.0.1, port 8780 | `scripts/sdlc_dashboard.py:73`, `scripts/sdlc_dashboard.py:273-322`, `scripts/sdlc_dashboard.py:373-375` |
| HT-003 | Slack bridge | `GET /healthz`; `POST /slack/events` | `do_GET`, `do_POST` | Slack request signature, body size limit, default host 127.0.0.1, port 8790 | `setups/slack/bridge.py:19`, `setups/slack/bridge.py:356-362`, `setups/slack/bridge.py:385-386` |

### Persisted data

No database engine is used (no SQLite, no SQL files). State is JSON, JSONL, Markdown and lock files.

| ID | Data | Format and location | Written by | Evidence |
| --- | --- | --- | --- | --- |
| PD-001 | Configuration file `jarvis.config.json` (root properties `install`, `artifacts`, `stats`, `language`, `docs`, `rtk`, `jev`, `agents`, `dashboard`, `companies[]`) | JSON, outside the repository (first existing of the configured candidates, `~/.jarvis/config.json` fallback) | `setups/setup.py` | `setups/config_template.py:119-169`, `scripts/jarvis_company.py:140-164`, `.gitignore:3-5` |
| PD-002 | Feature artifacts: `Constitution/*.md`, `Constitution/jira/<key>.md`, `Plan/<ID_Task>/{spec,clarify,context,plan,tasks,validation,final-validation}.md`, `executions.json`, `questions.jsonl`, `Resume/<ID_Task>/{pull-request,qa-tests,decisions,statistics}.md`, `state.md`, `lessons.md` | Markdown/JSON/JSONL under the artifacts base, versioned `_vN` per execution | the jarvis-dev flow and the scripts | `scripts/jarvis_paths.py:11-45` |
| PD-003 | Statistics store: `sessions/<sid>.events.jsonl`, `sessions/<sid>.json`, `*.statistics.json`, `tasks/<Company>/<Project>/<ID_Task>.json`, `cache/<hash>.json`, `history.json`, `locks/`, `dashboard.json`, `dashboard.log`, `errors.log`, `jev-cache/` | JSON/JSONL in one directory (`JARVIS_STATS_DIR`, `stats.dir`, or `<artifacts>/.stats`) | `scripts/stats.py` | `scripts/stats.py:8-18`, `scripts/stats.py:795-812` |
| PD-004 | Router events | `router.jsonl` in the stats store | `scripts/stats.py` | `scripts/stats.py:2483` |
| PD-005 | Gate log | `Plan/<ID_Task>/gate-log.jsonl`, one JSON line per gate run | `scripts/run_gate.py` | `scripts/run_gate.py:8,114` |
| PD-006 | Lessons store | `lessons.json` (canonical) and `lessons.md` (rendered) | `scripts/lessons.py` | `scripts/lessons.py:55-56` |
| PD-007 | Code graph index | `.code-graph.json` or a file under the system temp dir `jarvis-code-graph/` | `scripts/code_graph.py` | `scripts/code_graph.py:59`, `scripts/code_graph.py:411` |
| PD-008 | jarvis-sdlc card state in `<artifacts>/Plan/<ID_Task>/sdlc/`: `result.json`, `stage.json`, `events.jsonl`, `answers.jsonl`, `approval.json`, `run.lock`, `slack.json` | JSON/JSONL | `scripts/sdlc_run.py`, `scripts/sdlc_result.py`, `scripts/slack_notify.py` | `scripts/sdlc_result.py:38-42`, `scripts/sdlc_run.py:801`, `scripts/slack_notify.py:45` |
| PD-009 | jarvis-docs runs and pointers: `runs.json`, `docs.json`, `tasks_vN.md`, `publish.json`, `plan.json` | JSON/Markdown in the documentation directory | `scripts/jarvis_docs.py`, `scripts/publish_docs.py` | `scripts/jarvis_docs.py:77,458,510`, `scripts/publish_docs.py:66,616` |
| PD-010 | Central dashboard data: `<data>/<company>/sdlc/<KEY>.json`, `<data>/<company>/stats/<digest>.json` | JSON files under `--data` (volume `/data` in the image) | `scripts/sdlc_dashboard.py` | `scripts/sdlc_dashboard.py:22,96`, `setups/dashboard/Dockerfile:9` |
| PD-011 | Slack bridge thread-to-card state | `bridge-state.json` next to the bridge config | `setups/slack/bridge.py` | `setups/slack/bridge.py:395`, `.gitignore:13-17` |
| PD-012 | JEV answer cache | directory named by `JARVIS_JEV_CACHE`, default inside the stats store | `scripts/jev.py` | `scripts/jev.py:64`, `scripts/stats.py:18` |

### Background and scheduled work

| ID | Job | Trigger | Evidence |
| --- | --- | --- | --- |
| JB-001 | Stats dashboard started as a detached process by the first hook; one instance per machine | first `stats.py hook` event | `scripts/stats_dashboard.py:3-10` |
| JB-002 | Hooks marked `async: true` (stats events) so they do not block the session | each hook event | `skills/jarvis-dev/SKILL.md:21-22,35-36` |
| JB-003 | jarvis-sdlc retry sweep: workflow on cron `17,47 * * * *` runs `sdlc_ci.py` (command `retry`) | GitHub schedule | `setups/github/workflows/jarvis-sdlc-retry.yml:6-8,88`, `scripts/sdlc_ci.py:14` |
| JB-004 | Slack bridge request processing in background threads | each Slack event | `setups/slack/bridge.py:372-380` |

No other scheduler, queue or message broker exists in the repository.

### jarvis-sdlc pipeline

Stages, in order (name, segment, runs the LLM tool, optional): `constitution`, `specify`, `plan` (optional) in the plan segment; `approve`, `tasks`, `execute`, `validation`, `push` (no LLM), `delivery`, `pr` (no LLM) in the run segment (`scripts/sdlc_run.py:78-89`). The LLM tool is called through `agent_driver.py` with the drivers `claude` (validated), `codex` and `copilot` (flagged `validated: False`) (`scripts/agent_driver.py:61-111`).

### External integrations

| ID | Integration | How | Evidence |
| --- | --- | --- | --- |
| IN-001 | Jira Cloud REST v3 | `scripts/jira_client.py` (unattended), `setups/jira/jira.ps1` (interactive), `jira-history`/`jira-story` agents; MCP first with the REST API as the alternative (per skill docs) | `scripts/jira_client.py:1`, `setups/jira/jira.ps1:1`, `documents/atlassian-access.md:1` |
| IN-002 | Confluence (REST through the company credentials; page plan and record for MCP publishing) | `scripts/publish_docs.py` | `scripts/publish_docs.py:735-770`, `documents/confluence-api.md:1` |
| IN-003 | GitHub API (branch, pull request; GitHub Enterprise via `/api/v3`) and `repository_dispatch` | `scripts/open_pr.py`, `setups/slack/bridge.py`, `gh` CLI in agent `github-pr` | `scripts/open_pr.py:101`, `setups/slack/bridge.py:132`, `agents/tools/github-pr.md:2` |
| IN-004 | Slack (`chat.postMessage`, `chat.getPermalink`, Events API) | `scripts/slack_notify.py`, `setups/slack/bridge.py` | `scripts/slack_notify.py:44`, `setups/slack/bridge.py:229,239` |
| IN-005 | JEV (TypeSafe "System One") API, base URL default `https://api.typesafe.ai` | `scripts/jev.py`, `scripts/jev_decide.py` | `scripts/jarvis_company.py:100-103`, `scripts/jev.py:1` |
| IN-006 | RTK (Rust Token Killer) command proxy | `scripts/rtk_bridge.py` (binary override `JARVIS_RTK_BIN`) | `scripts/rtk_bridge.py:1-8,96` |
| IN-007 | LLM CLIs `claude`, `codex exec`, `copilot` run headless | `scripts/agent_driver.py` | `scripts/agent_driver.py:61-111` |
| IN-008 | Central dashboard (optional) | `scripts/dashboard_client.py` with `dashboard.url` or `JARVIS_DASHBOARD_URL` | `scripts/dashboard_client.py:3-8,32-33` |
| IN-009 | `git` through subprocess (diff, show, push, artifacts repository) | many scripts | `scripts/check_eol.py:51`, `scripts/artifacts_sync.py:46`, `scripts/jarvis_docs.py:274-284` |
| IN-010 | Atlassian MCP, GitHub, Figma and other MCPs consumed by agents (never configured by Jarvis) | agent prompts | `agents/design/design-feasibility.md:3`, `documents/atlassian-access.md:1` |

### Configuration and environment variables

Settings are described, never copied. The configuration file schema is `setups/config_template.py:119-169` (root) and `setups/config_template.py:87-117` (company; `sdlc` block `setups/config_template.py:57-85`; agent tool block `setups/config_template.py:45-55`).

| Variable | Purpose | Evidence |
| --- | --- | --- |
| `JARVIS_CONFIG` | path of the configuration file | `scripts/jarvis_company.py:91` |
| `JARVIS_COMPANY`, `JARVIS_LANGUAGE` | company id and output language | `scripts/jarvis_company.py:92-93` |
| `JARVIS_ARTIFACTS_DIR`, `JARVIS_PROJECT`, `JARVIS_PROJECTS_ROOT`, `JARVIS_GROUP`, `JARVIS_STATS_DIR` | artifact and statistics locations | `scripts/jarvis_paths.py:92-105` |
| `JARVIS_DOCS_DIR` | documentation directory | `scripts/jarvis_docs.py:72` |
| `JIRA_API_TOKEN` (+ `_<ID>`) | company Jira token when not stored in the file | `scripts/jarvis_company.py:96` |
| `TYPESAFE_API_KEY` (+ `_<ID>`), `TYPESAFE_BASE_URL`, `JARVIS_JEV`, `JARVIS_JEV_SHADOW`, `JARVIS_JEV_CACHE` | JEV key, base URL and switches | `scripts/jarvis_company.py:100`, `scripts/jev.py:62-65` |
| `JARVIS_RTK`, `JARVIS_RTK_BIN` | RTK switch and binary | `scripts/rtk_bridge.py:96,118` |
| `JARVIS_STATS`, `JARVIS_STATS_DASHBOARD`, `JARVIS_STATS_PORT` | statistics switches and port | `scripts/stats.py:5095,5148`, `scripts/stats_dashboard.py:389` |
| `JARVIS_GATE_TIMEOUT` | gate timeout | `scripts/run_gate.py:107` |
| `JARVIS_DASHBOARD_URL`, `JARVIS_DASHBOARD_TOKEN`, `JARVIS_DASHBOARD_READ_TOKEN`, `JARVIS_DASHBOARD_HOST`, `JARVIS_DASHBOARD_PORT` | central dashboard | `scripts/dashboard_client.py:32-33`, `scripts/sdlc_dashboard.py:48,373-375` |
| `JARVIS_AGENT_<TOOL>_CREDENTIALS` / `_API_KEY` | credential pool of the LLM tools | `scripts/agent_pool.py:53`, `scripts/sdlc_ci.py:27-33` |
| `JARVIS_GITHUB_TOKEN_<ID>`, `JARVIS_SLACK_TOKEN_<ID>`, `JARVIS_SLACK_WEBHOOK_<ID>` | forge and Slack tokens | `setups/config_template.py:67,71-72`, `scripts/sdlc_ci.py:27-30` |
| `SDLC_COMMAND`, `SDLC_KEY`, `SDLC_COMPANY`, `SDLC_ROOT`, `SDLC_TOOL`, `SDLC_TEXT`, `SDLC_BY`, `SDLC_APPROVER`, `SDLC_REFERENCE`, `SDLC_THREAD_CHANNEL`, `SDLC_THREAD_TS`, `SDLC_CHAIN`, `JARVIS_CONFIG_JSON`, `SDLC_ARTIFACTS_BASE` | inputs of the CI job | `scripts/sdlc_ci.py:8-26` |
| `BRIDGE_HOST`, `BRIDGE_PORT` | Slack bridge binding | `setups/slack/bridge.py:385-386` |
| `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_SESSION_ID`, `CODEX_HOME` | harness locations read for transcripts and Codex install | `scripts/stats.py:4913,5454`, `setups/install.py:327` |

### Tests and CI

| Item | Finding | Evidence |
| --- | --- | --- |
| Framework | `unittest` (standard library); no pytest | `scripts/tests/test_stats.py:19`, `.github/workflows/ci.yml:46` |
| Volume | 31 test modules and 1 helper, 17,862 lines, 900 test methods; largest: `test_validators.py` 104, `test_stats.py` 71, `test_sdlc.py` 53, `test_sdlc_central.py` 52, `test_sdlc_pipeline.py` 46, `test_rtk.py` 43, `test_docs.py` 38 | `scripts/tests/test_validators.py:1`, `scripts/tests/test_stats.py:1` |
| Kind | Unit and file-level integration tests that create real git repositories in temporary folders; language/compat tests (`test_lang_*`, `test_names_compat*`, `test_stats_compat.py`); one JSON fixture | `.github/workflows/ci.yml:26-29`, `scripts/tests/test_names_compat.py:1`, `scripts/tests/fixtures/single_flow_before_multi_system.json:1` |
| Not exercised against the real tool | Codex and Copilot formats come from their documentation | `scripts/tests/test_codex.py:7` |
| Run | `cd scripts && python -m unittest discover -s tests -p "test_*.py"` | `.github/workflows/ci.yml:50-53` |
| CI steps | version consistency, agent catalog up to date, docs indexes up to date, jarvis-sdlc tests (required on both OS), whole suite (required on Windows, `continue-on-error` on Linux) | `.github/workflows/ci.yml:34-53` |
| Coverage report | none committed | N/A (no coverage file in `git ls-files`) |

### Observability and resilience

| Mechanism | Where | Evidence |
| --- | --- | --- |
| No `logging` module in any script; output is `print` to stdout/stderr | all scripts | N/A (no `import logging` in `scripts/` or `setups/`) |
| Statistics errors never break the skill: appended to `errors.log` | `Store.log_error` | `scripts/stats.py:811`, `scripts/stats.py:851` |
| Dashboard log file | `dashboard.log` in the stats store | `scripts/stats.py:18` |
| Health checks | `GET /healthz` on the central dashboard and the bridge; Docker `HEALTHCHECK` | `scripts/sdlc_dashboard.py:276`, `setups/slack/bridge.py:357`, `setups/dashboard/Dockerfile:12` |
| Timeouts | HTTP timeouts on Jira and Slack calls, LLM run limit (default 3600 s), gate timeout per level | `scripts/jira_client.py:100`, `scripts/slack_notify.py:137`, `scripts/agent_driver.py:40`, `scripts/run_gate.py:107` |
| Credential switching on limit reached | pool with cooldown and wait | `scripts/agent_pool.py:1-10`, `scripts/agent_driver.py:56-57` |
| Single-writer locks | file locks per session and per card (`run.lock`) | `scripts/stats.py:608`, `scripts/sdlc_run.py:801` |
| Attempts per stage until the gate is green | `sdlc.attempts` | `setups/config_template.py:60` |
| Idempotency | gate result cached per source tree; JEV cache | `scripts/run_gate.py:578-590`, `scripts/jev.py:64` |
| Dashboard DNS-rebinding protection | Host header allow list | `scripts/stats_dashboard.py:262` |

## Dependency map

The runtime has no third-party package: every script imports only the Python standard library and sibling scripts. There is no `requirements*`, `pyproject.toml` or `package.json` in the repository (`git ls-files` shows none). The only third-party imports are `matplotlib` (diagram generators and templates) and `faker` (data generator template).

### Script-to-script imports

Module-level or late (inside a function) imports found with `grep` over `scripts/` and `setups/`. Late imports are marked "late".

| From | Imports | Evidence |
| --- | --- | --- |
| `jarvis_company` | `jarvis_paths` | `scripts/jarvis_company.py:89` |
| `jarvis_paths` | `jarvis_company` (late) | `scripts/jarvis_paths.py:529,557,569,581,593` |
| `agent_driver` | `jarvis_company` | `scripts/agent_driver.py:1` |
| `agent_pool` | `agent_driver`, `jarvis_company` | `scripts/agent_pool.py:1` |
| `sdlc_run` | `agent_driver`, `agent_pool`, `artifacts_sync`, `card_ready`, `dashboard_client`, `jarvis_company`, `jarvis_paths`, `jira_client`, `open_pr`, `sdlc_result`, `slack_notify` | `scripts/sdlc_run.py:973-1074` |
| `sdlc_ci` | `jarvis_paths`, `sdlc_run` | `scripts/sdlc_ci.py:197` |
| `card_ready` | `jarvis_company`, `jarvis_paths`, `jira_client`, `sdlc_result` | `scripts/card_ready.py:98` |
| `open_pr` | `card_ready`, `jarvis_company`, `jarvis_paths`, `push_feature` | `scripts/open_pr.py:220-223` |
| `artifacts_sync` | `card_ready`, `jarvis_company`, `jarvis_paths` | `scripts/artifacts_sync.py:141-143` |
| `slack_notify` | `card_ready`, `jarvis_company` | `scripts/slack_notify.py:222` |
| `jira_client`, `dashboard_client` | `jarvis_company` | `scripts/jira_client.py:193`, `scripts/dashboard_client.py:158` |
| `stats` | `artifact_labels`, `dashboard_client`, `jarvis_company` (late), `jarvis_docs`, `jarvis_paths`, `jarvis_version`, `jev_decide` (late), `rtk_bridge`, `stdin_text` | `scripts/stats.py:104,2087,2231,5721` |
| `stats_dashboard` | `dashboard_client`, `jarvis_company`, `jarvis_paths`, `stats` | `scripts/stats_dashboard.py:47` |
| `jev` | `jarvis_company`, `jarvis_paths`, `stats` (late) | `scripts/jev.py:58-59,301` |
| `jev_decide` | `jarvis_paths`, `jev`, `artifact_labels`, `validate_tasks` (late) | `scripts/jev_decide.py:66-67,420` |
| `lessons` | `jarvis_paths`, `jev`, `jev_decide` (late) | `scripts/lessons.py:46,375-376` |
| `decisions_log` | `jarvis_paths`, `artifact_labels`, `stats` (late) | `scripts/decisions_log.py:55,169` |
| `rtk_bridge` | `jarvis_company`, `stdin_text` | `scripts/rtk_bridge.py:1` |
| `code_graph` | `jarvis_paths`, `validate_tasks` (late) | `scripts/code_graph.py:57,1087` |
| `run_gate` | `jarvis_paths`, `validate_tasks` (`resolve_tasks`, `section_slice`), `check_eol`, `code_graph` (late) | `scripts/run_gate.py:96-97,271,636` |
| `check_commit` | `check_eol`, `stdin_text` | `scripts/check_commit.py:1` |
| `push_feature` | `jarvis_paths`, `validate_validation` | `scripts/push_feature.py:1` |
| `validate_constitution` | `artifact_labels`, `code_graph`, `jarvis_paths`, `jev`, `jev_decide`, `validate_jira` | `scripts/validate_constitution.py:1` |
| `validate_spec` | `approval`, `artifact_labels`, `jarvis_paths`, `jev` and `jev_decide` (late) | `scripts/validate_spec.py:81,359-360` |
| `validate_plan` | `approval`, `artifact_labels`, `jarvis_paths`, `validate_spec` | `scripts/validate_plan.py:56,60` |
| `validate_tasks` | `approval`, `artifact_labels`, `jarvis_paths`, `jev`, `jev_decide`, `validate_spec`, `validate_plan`, `code_graph` (all late except `jarvis_paths`) | `scripts/validate_tasks.py:95,471-472,633,745,807,826` |
| `validate_state` | `artifact_labels`, `check_commit`, `jarvis_paths`, `validate_tasks` | `scripts/validate_state.py:1` |
| `validate_validation` | `artifact_labels`, `jarvis_paths`, `validate_state` | `scripts/validate_validation.py:1` |
| `validate_resume` | `artifact_labels`, `check_commit`, `decisions_log`, `jarvis_paths`, `validate_spec`, `validate_validation` | `scripts/validate_resume.py:1` |
| `validate_docs`, `publish_docs` | `jarvis_docs`, `jarvis_paths` (`publish_docs` also `jarvis_company`) | `scripts/validate_docs.py:1`, `scripts/publish_docs.py:1` |
| `jarvis_docs` | `jarvis_company`, `jarvis_paths` | `scripts/jarvis_docs.py:1` |
| `setups/setup.py` | `config_template`, `install`, `jarvis_company`, `jev`, `plugin_install`, `rtk_bridge` | `setups/setup.py:1` |
| `setups/plugin_install.py` | `install` | `setups/plugin_install.py:1` |

Hubs: `jarvis_paths` is imported by 26 scripts and `jarvis_company` by 17 (import statements, late imports included; `jarvis_company` is named in 28 files when plain mentions are counted); both are the shared kernel of the toolkit.

### Cycles

All cycles are broken with late (function-level) imports; none is a module-level cycle.

| Cycle | Evidence |
| --- | --- |
| `jarvis_company` <-> `jarvis_paths` | `scripts/jarvis_company.py:89`, `scripts/jarvis_paths.py:529` ("late import: jarvis_company imports this module") |
| `validate_tasks` <-> `validate_spec` / `validate_plan` (`validate_plan` imports `validate_spec`, `validate_tasks` imports both) | `scripts/validate_tasks.py:807,826`, `scripts/validate_plan.py:60` |
| `validate_tasks` <-> `code_graph` | `scripts/validate_tasks.py:745`, `scripts/code_graph.py:1087` |
| `jev_decide` <-> `validate_tasks` (via `validate_spec` -> `jev_decide` -> late `validate_tasks`) | `scripts/jev_decide.py:420`, `scripts/validate_tasks.py:471-472` |
| `jev` -> `stats` (late) -> `jev_decide` (late) -> `jev` | `scripts/jev.py:301`, `scripts/stats.py:2231`, `scripts/jev_decide.py:67` |

### Which skill uses which scripts and agents

Counts are the number of files per skill (and in `agents/`) that cite `<script>.py`.

| Skill | Scripts cited | Agents dispatched |
| --- | --- | --- |
| `jarvis` | `stats`, `rtk_bridge`, `jarvis_company`, `jev_decide`, `jarvis_version`, `code_graph` | the specialist agents of the catalog (`skills/jarvis/SKILL.md:200-295`) |
| `jarvis-dev` | `stats`, `run_gate`, `check_commit`, `check_eol`, `diff_blocks`, `code_graph`, `jev`, `jev_decide`, `lessons`, `decisions_log`, `push_feature`, `agent_conventions`, `artifact_labels`, `jarvis_paths`, `jarvis_company`, `jarvis_version`, `rtk_bridge`, `stats_dashboard`, `validate_constitution`, `validate_jira`, `validate_spec`, `validate_plan`, `validate_tasks`, `validate_state`, `validate_validation`, `validate_resume` | `verifier`, `phase-batch-worker`, `jira-history`, `business-validator`, `feature-code-reviewer`, `pull-request-writer`, `manual-test-writer`, `project-memory-keeper`, `memory-query`, `code-reviewer-precommit` plus the specialists (`skills/jarvis-dev/references/specialists.md:1`, `agents/tools/verifier.md:2`) |
| `jarvis-docs` | `jarvis_docs`, `publish_docs`, `validate_docs`, `stats`, `decisions_log`, `jarvis_company`, `code_graph`, `rtk_bridge`, `validate_constitution` | `codebase-cartographer`, `system-architect`, `domain-analyst`, `functional-analyst`, `data-cartographer`, `docs-verifier` and the packages' agents listed in `scripts/docs_catalog.json:9-20` |
| `jarvis-sdlc` | `sdlc_run`, `sdlc_ci`, `check_commit`, `run_gate`, `decisions_log`, `diff_blocks`, `push_feature`, `jarvis_company`, `validate_*` | the stage files under `skills/jarvis-sdlc/references/stages/` reuse the jarvis-dev agents (`skills/jarvis-sdlc/SKILL.md:8-14`) |

`sdlc_run.py` is not cited by `jarvis-dev`; the scripts `agent_driver`, `agent_pool`, `artifacts_sync`, `card_ready`, `dashboard_client`, `jira_client`, `open_pr`, `sdlc_dashboard`, `sdlc_result`, `slack_notify` are reached only through `sdlc_run.py`, `sdlc_ci.py` or their own CLI.

### External packages and tools

| Dependency | Version declared | Used by | Evidence |
| --- | --- | --- | --- |
| Python 3 (standard library only) | `python-version: "3.x"` in CI (unpinned); Docker image `python:3.12-slim` | all scripts | `.github/workflows/ci.yml:25`, `setups/dashboard/Dockerfile:3` |
| `matplotlib` | none (`pip install matplotlib` in a comment) | diagram generator and agent templates | `setups/gen_diagrams.py:9`, `agents/_templates/pro_template.py:14` |
| `faker` | none | data generator template | `agents/_templates/generator_template.py:1` |
| Git | none | gates, diff, artifacts sync, installers | `scripts/check_eol.py:51` |
| GitHub Actions: `actions/checkout@v4`, `actions/setup-python@v5` | pinned by tag | CI | `.github/workflows/ci.yml:21,23` |
| Docker base `python:3.12-slim` | 3.12 | central dashboard image | `setups/dashboard/Dockerfile:3` |
| `claude`, `codex`, `copilot` CLIs | none | sdlc orchestrator | `scripts/agent_driver.py:61-111` |
| `rtk` binary | none | optional token saving | `scripts/rtk_bridge.py:1-8` |
| `gh` CLI | none | `github-pr` agent | `agents/tools/github-pr.md:2` |
| PowerShell 5.1 / 7+ | none | `jira.ps1` | `setups/jira/jira.ps1:21` |
| `pandoc` | optional | release notes agent (PDF) | `agents/tools/release-notes.md:2` |

No package in the repository is declared with an end-of-life version number; the only versioned runtime references are the unpinned CI Python and the Docker Python 3.12 image.

## Technical debt

| ID | Problem | Evidence | Impact on a migration | Severity |
| --- | --- | --- | --- | --- |
| TD-001 | `scripts/stats.py` is a god file: 5,946 lines and 217 top-level definitions mixing hook handling, transcript parsing, consolidation, rendering of Markdown, CLI and dashboard start; `consolidate` alone is 615 lines | `scripts/stats.py:5860`, `scripts/stats.py:2576`, `scripts/stats.py:3959`, `scripts/stats.py:3473` | Hard to port or split; every change to statistics touches one file with 2,100 lines of tests | High |
| TD-002 | Late-import cycles between kernel and gate modules (`jarvis_company` <-> `jarvis_paths`, `validate_tasks` <-> `validate_spec`/`validate_plan`/`code_graph`, `jev`/`stats`/`jev_decide`) | `scripts/jarvis_paths.py:529`, `scripts/validate_tasks.py:633,745,807,826`, `scripts/jev.py:301`, `scripts/stats.py:2231` | Modules cannot be packaged or tested in isolation; moving one file breaks late imports silently at run time | Medium |
| TD-003 | Scripts are loaded by `sys.path.insert` of their own folder and run as loose files; no package, manifest or lock file; Python version unpinned (`3.x`) | `scripts/jarvis_company.py:86-87`, `.github/workflows/ci.yml:25` | No reproducible environment; the target runtime version is undefined | Medium |
| TD-004 | Linux runs of the whole test suite do not fail the job (`continue-on-error` until a first green run); only `test_sdlc*.py` is required there | `.github/workflows/ci.yml:49-52` | Linux runners (where jarvis-sdlc runs) are not fully guarded by the suite | Medium |
| TD-005 | Codex and Copilot drivers and Codex plugin mode are built from documentation and flagged not exercised against the real tools | `scripts/agent_driver.py:75,94,96,111`, `setups/plugin_install.py:586`, `scripts/tests/test_codex.py:7` | Multi-tool promise is unverified; behaviour can differ at first real use | Medium |
| TD-006 | Bilingual vocabulary in code: Portuguese function names and aliases kept next to English ones (`cmd_inicio`, `cmd_raias`, `cmd_resumo`, `cmd_simbolo`, `COMMAND_ALIASES`, `LEGACY_SCOPES`) and compatibility tests for old file names | `scripts/stats.py:5719,5752,5791`, `scripts/code_graph.py:61,986,1012`, `scripts/stats.py:171`, `scripts/tests/test_names_compat.py:1` | Two names for each concept to preserve or retire; data written under old names must still be read | Low |
| TD-007 | Duplicate dashboard page: `stats_dashboard.mock.html` is a near copy of `stats_dashboard.html` (10 differing lines in files of about 2,650 lines) | `scripts/stats_dashboard.html:1`, `scripts/stats_dashboard.mock.html:1`, `scripts/tests/test_dashboard_i18n.py:33` | Two large pages to keep in sync or drop | Low |
| TD-008 | Identical hook block (about 50 lines) copied into the front matter of three `SKILL.md` files, with a shell loop over candidate roots and a `__JARVIS_BASE__` placeholder replaced at install | `skills/jarvis/SKILL.md:11-62`, `skills/jarvis-dev/SKILL.md:11-62`, `skills/jarvis-docs/SKILL.md:12-63` | A hook change must be repeated three times; hooks depend on `python3` being on the PATH | Medium |
| TD-009 | Documentation and templates duplicated in Portuguese: `documents/pt-BR/*`, `README.pt-BR.md`, `CHANGELOG.pt-BR.md`, `*-template.pt-BR.md`, `scripts/labels/*.json` (CI checks indexes only, not content parity) | `documents/pt-BR/setup.md:1`, `skills/jarvis-dev/references/plan-template.pt-BR.md:1`, `.github/workflows/ci.yml:41` | Drift between languages is not detected | Low |
| TD-010 | Scripts with no test module naming them: `gen_agents_doc.py`, `gen_diagrams.py`, `gen_docs_toc.py`; scripts referenced by a single test module only: `agent_conventions`, `agent_pool`, `artifacts_sync`, `card_ready`, `check_eol`, `dashboard_client`, `diff_blocks`, `jira_client`, `publish_docs`, `sdlc_ci`, `sdlc_dashboard`, `validate_docs` | `setups/gen_agents_doc.py:296`, `setups/gen_diagrams.py:413`, `scripts/publish_docs.py:732`, `scripts/jira_client.py:193` | Integrations with Jira and Confluence and publication have the thinnest coverage | Medium |
| TD-011 | Secrets can be stored in the plain-text configuration file (the documented example sets `store_token` and `store_key` to true; credential lists and API keys per LLM tool are also properties of the file) and in `bridge.json` | `scripts/jarvis_company.py:23-29`, `setups/config_template.py:33-36,46-52,100-101`, `.gitignore:3-5,13-17` | The file must be protected or replaced by a secret store in the target | Medium |
| TD-012 | Central dashboard and bridge are plain HTTP servers using `http.server` with comments that TLS and proxying are expected from outside; the central dashboard may bind `0.0.0.0` in the container | `scripts/sdlc_dashboard.py:373-374`, `setups/dashboard/Dockerfile:8`, `setups/slack/bridge.py:385` | Needs a hardened server and TLS terminator in the target | Medium |
| TD-013 | No structured logging or metrics: output via `print`; the only error log is the statistics `errors.log`; no tracing | `scripts/stats.py:851`, `scripts/stats.py:811` | Operating jarvis-sdlc unattended has no central log or metric to migrate | Medium |
| TD-014 | Persisted state is plain files with ad-hoc locks (`FileLock`, `_DirLock`, `run.lock`) and no schema version file; formats evolve with compatibility code | `scripts/stats.py:608`, `scripts/jarvis_paths.py:337`, `scripts/sdlc_run.py:801`, `scripts/tests/test_stats_compat.py:1` | Moving to another store or concurrency model needs a format inventory and conversion | Medium |
| TD-015 | Other large single-purpose files: `code_graph.py` 1,413 lines, `validate_constitution.py` 1,284, `jarvis_docs.py` 1,231, `setups/setup.py` 1,155, `sdlc_run.py` 1,074, `jev_decide.py` 1,020 | `scripts/code_graph.py:1`, `scripts/validate_constitution.py:1`, `scripts/jarvis_docs.py:1`, `setups/setup.py:1`, `scripts/sdlc_run.py:1`, `scripts/jev_decide.py:1` | Candidates to split when porting | Low |
| TD-016 | Credential switching depends on text patterns of the LLM tools' output to detect a reached limit (`usage limit`, `429`, `quota`) | `scripts/agent_driver.py:56-57` | Credential switching may fail when tool messages change | Low |
| TD-017 | The unattended LLM run inherits the whole environment of the runner: the credential pool copies every environment variable to the tool's process (its docstring says only the chosen credential), and the driver does the same without a pool. The agent has a shell and reads untrusted card text, so it can read the Jira, GitHub, Slack, dashboard and LLM credentials of the job | `scripts/agent_pool.py:236-238`, `scripts/agent_driver.py:282`, `scripts/sdlc_ci.py:95-102`, `setups/github/workflows/jarvis-sdlc.yml:110-119` | A target design must isolate the tool's process from the orchestrator's secrets | High |
| TD-018 | An approval is a free-text name: whoever can call `workflow_dispatch` or `repository_dispatch` can record an approval as any listed approver; the caller's GitHub identity is not checked | `setups/github/workflows/jarvis-sdlc.yml:25-28`, `scripts/card_ready.py:56-57`, `setups/github/README.md:50` | Approval authenticity depends on repository permissions outside the code | Medium |
| TD-019 | A guardrail FAIL can be accepted by any person: an answer starting with "proceed" or "accept" is taken with no approver check | `scripts/sdlc_run.py:436-440`, `setups/slack/bridge.py:299-300` | Company rules can be waived by people with no approval role | Medium |
| TD-020 | The central dashboard has one write token and one read token for every company: any reader sees every company's cards and flows, any writer can store records under any company id | `scripts/sdlc_dashboard.py:214-215`, `scripts/sdlc_dashboard.py:136-138` | No tenant isolation to carry over; a shared instance exposes all companies | Medium |
| TD-021 | The central dashboard cookie is a static, unsalted digest of the token, valid for 30 days and revocable only by rotating the token; login attempts are slowed only by a 0.5 s delay | `scripts/sdlc_dashboard.py:68-69`, `scripts/sdlc_dashboard.py:308-310` | Sessions cannot be revoked individually | Low |
| TD-022 | The dashboard client accepts an `http://` URL and sends the bearer token over it in clear text (client side of TD-012) | `scripts/dashboard_client.py:45`, `scripts/dashboard_client.py:89` | Token exposure when the URL is not HTTPS | Low |
| TD-023 | The transcript cache keeps the first characters of recent shell commands without masking, and the final prompt summary is not passed through the secret masking used for the initial prompt | `scripts/stats.py:1611-1616`, `scripts/stats.py:5628` | A secret typed in a command or summary can be persisted in the statistics store | Low |
| TD-024 | `jarvis_company.py env` prints the token and the key to standard output; run without `eval`, they enter the session transcript | `scripts/jarvis_company.py:665-681` | Secret leakage through tool transcripts | Low |
| TD-025 | The environment-variable option for secrets is also plain text on disk (shell profile, PowerShell profile, Windows user registry), and configuration backups copy the stored tokens | `setups/setup.py:258-261`, `setups/setup.py:317`, `setups/setup.py:198-205` | Secrets multiply in backups and profiles | Low |
| TD-026 | Workflow supply chain: the toolkit is checked out from an unpinned ref (`main` by default), actions are pinned by tag, the tool-install variable runs any shell command and the git identity variables are interpolated into a shell | `setups/github/workflows/jarvis-sdlc.yml:71`, `setups/github/workflows/jarvis-sdlc.yml:86-88`, `setups/github/workflows/jarvis-sdlc.yml:102-103` | Unattended runs are not reproducible and trust mutable references | Low |
| TD-027 | Exceptions to the per-company credential isolation: the LLM credential pool and the dashboard token are root properties shared by all companies, and the pull request client falls back to the generic GitHub token variables | `setups/config_template.py:152-166`, `scripts/open_pr.py:119` | Company isolation is incomplete for these credentials | Low |
| TD-028 | The local dashboard has no authentication: any local user or process on a shared machine can read prompts, artifacts and company summaries | `scripts/stats_dashboard.py:280-339` | Not suitable for shared or multi-user machines as is | Low |

No `TODO`/`FIXME` markers exist in `scripts/` or `setups/` Python files (searched with `grep`), so none are listed as debt. No dead code was identified with certainty.

## Open questions

| ID | Question | Where it came from |
| --- | --- | --- |
| OQ-001 | The exact set of agents each jarvis-dev stage dispatches was not enumerated stage by stage; the agent list in the dependency table is limited to agents named by their own descriptions and `scripts/docs_catalog.json:9-20` | `agents/tools/verifier.md:2`, `skills/jarvis-dev/references/specialists.md:1` |
| OQ-002 | Whether the Linux run of the whole suite has ever been green (the CI comment says it will be required after its first green run) | `.github/workflows/ci.yml:48-52` |
| OQ-003 | The runtime behaviour of the Codex and Copilot drivers against the real tools is unknown (documented as not exercised) | `scripts/agent_driver.py:75,96` |
| OQ-004 | Where the central dashboard is hosted in production, and whether `jarvis-sdlc` is in use today; only templates and examples exist in the repository | `setups/dashboard/README.md:1`, `setups/github/README.md:1` |
| OQ-005 | Answered: `jarvis-sdlc-test.yml` is a `workflow_call` placeholder for the future jarvis-test step; it runs nothing and always ends green. What remains open is when the real step replaces it | `setups/github/workflows/jarvis-sdlc-test.yml:1-9` |
| OQ-006 | Whether `stats_dashboard.mock.html` is used outside tests (it is referenced from two test modules only) | `scripts/tests/test_stats.py:920`, `scripts/tests/test_dashboard_i18n.py:33` |
