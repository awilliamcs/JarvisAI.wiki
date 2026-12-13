# Domain - jarvis

## Domain overview

Jarvis IA has no classic business domain of its own: its "business" is the **governed delivery of software by LLM coding tools**. It decides how a change moves from a request (or a Jira card) to reviewed, tested and pushed commits, how a whole system gets documented, and which specialist agent handles a request. It enforces that process with deterministic scripts (gates) instead of prompts alone. Its core rules are that a person's approval is never presumed, that evidence beats claims, and that no stage is skipped silently (`skills/jarvis-dev/SKILL.md:104-116`, `scripts/approval.py:5-18`).

The domains, in plain language:

| Domain | What it is about | Kind | Evidence |
| --- | --- | --- | --- |
| Spec-driven development | A **feature** (identified by its `ID_Task`) goes through Company, Constitution, Specify, Plan (optional), Tasks, Execute (closed by an independent Verifier), Validation (business check plus code review, then push) and Delivery. Every stage has an entry gate and an exit gate. A compact variant (`quick`) covers small changes | Core | `skills/jarvis-dev/SKILL.md:71-84`, `skills/jarvis-dev/SKILL.md:213-222`, `skills/jarvis-dev/references/quick.md:1-12` |
| Unattended delivery of a card | One Jira card goes through the same flow without a terminal. Planning keeps people in the loop. Development starts only after a named approver gives the OK, then runs unattended up to a pull request, with optional agent review rounds | Core | `scripts/sdlc_run.py:10-29`, `skills/jarvis-sdlc/SKILL.md:3` |
| System documentation | A whole system is documented from its code: As-Is with `path:line` evidence, To-Be design, sync after code changes, then approval and publication to Local or Confluence | Core | `skills/jarvis-docs/SKILL.md:70-88`, `scripts/jarvis_docs.py:5-25` |
| Agent routing | Picks the specialist agent(s) for a request and sends a code change into one of three lanes: direct agent, compact flow or full flow | Supporting | `skills/jarvis/SKILL.md:69`, `skills/jarvis/SKILL.md:126-141` |
| Organizational learning | Lessons learned from verification signals (candidate, confirmed, quarantined) and the log of every question and decision of a flow | Supporting | `scripts/lessons.py:3-9`, `scripts/decisions_log.py:3-10` |
| Assisted decisions (JEV) | An external decision model answers routine decisions (scope, agent, route, spec sweeps, lesson dedup) with a calibrated confidence. Its action (`act`/`hint`/`defer`/`shadow`) tells the flow how much to trust it | Supporting | `skills/jarvis-dev/SKILL.md:250-278`, `scripts/jev.py:266-274` |
| Execution statistics | Time, tokens, cost and forecast per stage, per execution and per feature, fed by tool hooks and shown on a live dashboard | Supporting | `scripts/stats.py:3-32` |
| Companies and workspace | Each company has its own Jira, artifacts directory, language, JEV, custom agents, guardrails and unattended-flow policy. Every flow starts by choosing one | Generic (shared kernel) | `setups/config_template.py:87-117`, `scripts/jarvis_company.py:3-7` |
| Code intelligence and context economy | A code graph that locates code without proving facts, and RTK, which summarizes shell output | Generic | `scripts/code_graph.py:885-895`, `skills/jarvis-dev/SKILL.md:317` |
| Installation and release | Installs skills and agents for Claude Code, Codex or Copilot and keeps the version consistent | Generic | `setups/install.py:551`, `setups/bump_version.py:136` |

How they relate: the **company** is the first step of every flow and scopes paths, credentials and language (`skills/jarvis-dev/SKILL.md:174-179`). The **router** feeds the development and documentation flows (`skills/jarvis/SKILL.md:84-86`). The **unattended flow** reuses the development flow's stages and gates unchanged (`scripts/sdlc_run.py:5-8`). **Learning**, **assisted decisions**, **statistics** and the **code graph** serve all the flows. No gate depends on assisted decisions, the code graph or RTK (`skills/jarvis-dev/SKILL.md:252`, `skills/jarvis-dev/SKILL.md:298`, `skills/jarvis-dev/SKILL.md:317`). Documentation is deliberately independent of development (`skills/jarvis-docs/SKILL.md:117`).

## Business capabilities

The system offers 35 capabilities across the ten domains of the overview. Spec-driven development alone has 14 of them (BC-002 to BC-015), one of which is the compact flow (BC-012).

| ID | Capability | What it delivers | Modules that implement it (evidence) |
| --- | --- | --- | --- |
| BC-001 | Choose the company and resolve the workspace | The company of the session (suggested or asked), its artifacts directory, language, Jira, JEV, custom agents and guardrails | `scripts/jarvis_company.py:59-64`, `scripts/jarvis_company.py:457-479`, `skills/jarvis-dev/SKILL.md:174-181`, `scripts/jarvis_paths.py:603` |
| BC-002 | Generate and maintain the Constitution | `guidelines.md`, `business.md` and `architecture.md` of the project; a GENERATE/UPDATE/KEEP plan per document; a stamp with source hashes; a digest per phase; amendments | `scripts/validate_constitution.py:153-158`, `scripts/validate_constitution.py:705-728`, `skills/jarvis-dev/SKILL.md:130-132`, `skills/jarvis-dev/SKILL.md:238` |
| BC-003 | Bring a Jira card into the Constitution | `Constitution/jira/<key>.md` written by the `jira-history` agent and checked by `validate_jira.py` | `skills/jarvis-dev/SKILL.md:230`, `agents/tools/jira-history.md:2`, `scripts/validate_jira.py:385` |
| BC-004 | Size a feature | Scope Small/Medium/Large/Complex, which sets the depth of each stage (never whether the stage exists) | `skills/jarvis-dev/SKILL.md:187-196`, `scripts/stats.py:170` |
| BC-005 | Specify requirements | `spec.md` (EARS with SHALL, IDs), `clarify.md`, optional `context.md` and discuss, approved checkpoint | `skills/jarvis-dev/SKILL.md:133-134`, `skills/jarvis-dev/SKILL.md:198`, `scripts/validate_spec.py:668` |
| BC-006 | Plan the technical blueprint (optional) | `plan.md`: blueprint, a destination for every requirement, architectural review | `skills/jarvis-dev/SKILL.md:135`, `skills/jarvis-dev/SKILL.md:197`, `scripts/validate_plan.py:326` |
| BC-007 | Break the feature into tasks | `tasks.md`: granular tasks with `Where`, dependencies, tests, gate level, agent; execution mode inline or batches | `skills/jarvis-dev/references/tasks-template.md:23-30`, `skills/jarvis-dev/references/tasks-template.md:80-104`, `scripts/validate_tasks.py:835` |
| BC-008 | Execute tasks with a gate and an atomic commit | Code changed per task, its gate green, one Conventional Commit per task, the hash recorded; batch workers for large lists | `skills/jarvis-dev/SKILL.md:106-107`, `skills/jarvis-dev/SKILL.md:284`, `scripts/run_gate.py:104-106`, `scripts/check_commit.py:57-66` |
| BC-009 | Verify the feature independently | `validation.md` from a fresh Verifier: coverage anchored in the spec, a mutation (discrimination) sensor, a full build | `skills/jarvis-dev/SKILL.md:108`, `skills/jarvis-dev/SKILL.md:141-143`, `agents/tools/verifier.md:2` |
| BC-010 | Validate the feature and push it | `final-validation.md`: business validation plus whole-feature code review in rounds with automatic fixes; then the push of the commits | `skills/jarvis-dev/SKILL.md:109-113`, `scripts/validate_validation.py:74`, `scripts/push_feature.py:10-22` |
| BC-011 | Produce the delivery documents | The selected subset of `pull-request.md`, `qa-tests.md` and `decisions.md`, all self-contained | `skills/jarvis-dev/SKILL.md:114`, `skills/jarvis-dev/SKILL.md:150`, `scripts/validate_resume.py:636` |
| BC-012 | Run a small change through the compact flow | Inline spec, 1-3 tasks, gate and commit per task, Validation in at most 2 rounds, push; no Verifier and no delivery documents | `skills/jarvis-dev/references/quick.md:3-12`, `skills/jarvis-dev/references/quick.md:18-24`, `skills/jarvis/SKILL.md:84` |
| BC-013 | Develop several repositories in parallel | One lane per repository with its own run and dashboard, plus an overall dashboard | `skills/jarvis-dev/SKILL.md:228`, `scripts/stats.py:5791-5832` |
| BC-014 | Pause and resume work | `state.md` (Handoff and AD-NNN decisions), a frozen Constitution while the work resumes, and the tasks reconciled with the git commits | `skills/jarvis-dev/SKILL.md:234`, `scripts/jarvis_paths.py:15`, `skills/jarvis-dev/SKILL.md:142` |
| BC-015 | Apply the company's custom agents and guardrails | A read-only check after stage exit gates (PASS/WARN/FAIL/MISSING), reported in the stage summary and never a gate | `skills/jarvis-dev/SKILL.md:121-122`, `setups/config_template.py:104-115`, `scripts/stats.py:232-240` |
| BC-016 | Record questions and decisions | `questions.jsonl` entries (kind gap/flow, who decided), rendered as `decisions.md` | `scripts/decisions_log.py:12-40`, `skills/jarvis-dev/SKILL.md:120` |
| BC-017 | Learn lessons from verification signals | Grounded lessons promoted from candidate to confirmed by recurrence across features, pruned or quarantined | `scripts/lessons.py:20-32`, `scripts/lessons.py:58-68` |
| BC-018 | Document the As-Is of a system | Packages D1-D12 with `path:line` evidence, starting with the D2 inventory; D12 explains D4 in plain language | `skills/jarvis-docs/SKILL.md:150-155`, `scripts/docs_catalog.json:9-10`, `scripts/docs_catalog.json:119-121` |
| BC-019 | Design the To-Be and specify services | Packages T1-T8, plus S1 (service specification) and S2 (runbook) per service, citing the As-Is IDs they cover | `scripts/docs_catalog.json:133-134`, `scripts/docs_catalog.json:212-213`, `scripts/docs_catalog.json:227-228`, `skills/jarvis-docs/SKILL.md:109` |
| BC-020 | Keep the documentation in sync with the code | Staleness per package (never stamped, cited file changed or removed, affected code category, a followed package updated) and a sync plan | `scripts/jarvis_docs.py:45`, `scripts/jarvis_docs.py:880-933` |
| BC-021 | Approve and publish the documentation | `status: approved` per package; publication to Local or Confluence (destination always asked), optional repository copy | `scripts/jarvis_docs.py:1123-1131`, `skills/jarvis-docs/SKILL.md:112-113`, `scripts/publish_docs.py:735-770` |
| BC-022 | Trace the As-Is to the To-Be | Migration status and traceability matrix (package T8) built from the stable IDs | `scripts/jarvis_docs.py:46`, `scripts/jarvis_docs.py:1152`, `skills/jarvis-docs/SKILL.md:110` |
| BC-023 | Plan a card with people in the loop | Constitution, spec and optional plan of a card; every doubt becomes a question answered by a person | `scripts/sdlc_run.py:12-14`, `scripts/sdlc_run.py:716-727`, `skills/jarvis-sdlc/references/policy.md:5` |
| BC-024 | Approve a card | An approval record (approver and reference of the OK message) validated against the company's approvers, plus a readiness gate on the card | `scripts/sdlc_run.py:729-737`, `scripts/card_ready.py:5-13` |
| BC-025 | Develop an approved card unattended | Tasks, Execute, Validation, push, Delivery and pull request, each stage retried until its gate is green; credential pool and scheduled retries | `scripts/sdlc_run.py:18-20`, `scripts/sdlc_run.py:143-162`, `scripts/agent_pool.py:1-12`, `scripts/sdlc_ci.py:160-171`, `scripts/open_pr.py:3-11` |
| BC-026 | Review a card's pull request by agents and close the card | Review and fix rounds up to a limit, then a person; the card moved to done after the deploy | `scripts/sdlc_run.py:27-29`, `scripts/sdlc_run.py:655-712` |
| BC-027 | Report card executions to people | Start and end messages in the card's Slack thread, thread answers turned into commands, an optional central dashboard | `skills/jarvis-sdlc/SKILL.md:37`, `setups/slack/bridge.py:38`, `scripts/dashboard_client.py:3-8`, `scripts/sdlc_dashboard.py:22` |
| BC-028 | Route a request to specialist agents | A named agent, or an automatic choice from the 57-agent catalog; triage of code changes into the direct, compact or full lane | `skills/jarvis/SKILL.md:79-90`, `skills/jarvis/SKILL.md:117-141` |
| BC-029 | Publish Jira comments in two steps | Agent drafts (`NEEDS_INFO`) shown in full and published only after an explicit yes | `skills/jarvis/SKILL.md:190` |
| BC-030 | Take assisted decisions with the JEV | Answers with an action per decision (scope, spec, agent, sensitive surface, UAT, route, lesson dedup) and calibration in shadow mode | `scripts/jev_decide.py:963-965`, `scripts/jev.py:266-274`, `skills/jarvis-dev/SKILL.md:264-276` |
| BC-031 | Measure executions and show them live | Statistics per execution and feature (stages, time, tokens, models, agents, artifacts) and a local dashboard | `scripts/stats.py:3-32`, `scripts/stats_dashboard.py:261` |
| BC-032 | Summarize a company's features | Overall summary of one company (tasks, status, time, tokens, cost, runs) with filters | `skills/jarvis/SKILL.md:109-115`, `scripts/stats.py:265-295` |
| BC-033 | Locate code with the code graph | Answers about symbols, usages, impact, tests and routes, each with a validity and a confidence | `scripts/code_graph.py:1366-1368`, `scripts/code_graph.py:885-895` |
| BC-034 | Save tokens on command output | Shell commands rewritten through RTK; the savings recorded per execution | `skills/jarvis-dev/SKILL.md:315-324`, `scripts/stats.py:83-85` |
| BC-035 | Install, configure and version the toolkit | Installation for Claude Code, Codex or Copilot (links or plugin), the configuration file, feature switches, version consistency | `setups/install.py:553-558`, `setups/plugin_install.py:640-647`, `setups/setup.py:1017`, `setups/bump_version.py:136` |

## Bounded contexts

There are twelve contexts. Two of them form a shared kernel that every other context imports: company/workspace (`jarvis_company`, `jarvis_paths`) and the artifact formats. The other ten are flows or services around them. The application has no database, so "stores it owns" lists the files and folders each context writes.

| ID | Context | Responsibility | Modules / folders | Stores it owns | Candidate service |
| --- | --- | --- | --- | --- | --- |
| CTX-001 | Company and workspace | Configuration file, companies, artifact paths, project and group detection, language resolution, execution numbering per feature | `scripts/jarvis_company.py:3-7`, `scripts/jarvis_paths.py:3-58`, `setups/config_template.py:2`, `scripts/artifact_labels.py:1` | `jarvis.config.json` (`setups/config_template.py:119-168`); `Plan/<ID_Task>/executions.json` (`scripts/jarvis_paths.py:117`) | Configuration service (tenant = company) |
| CTX-002 | Spec-driven development | Feature lifecycle in the full and compact flows: Constitution, Specify, Plan, Tasks, Execute, Verifier, Validation, Delivery, resumption, multi-system | `skills/jarvis-dev/SKILL.md:65-84`, `skills/jarvis-dev/references/quick.md:1`, `agents/tools/verifier.md:2`, `agents/tools/phase-batch-worker.md:2` | `Constitution/*.md`, `Plan/<ID_Task>/{spec,clarify,context,plan,tasks,validation,final-validation}_vN.md`, `Resume/<ID_Task>/*_vN.md`, `state.md` (`scripts/jarvis_paths.py:13-40`) | Feature workflow service |
| CTX-003 | Deterministic gates | Verdicts on artifacts and code: Constitution, Jira card, spec, plan, tasks, per-task gate, commit message, line endings, completion, validation, delivery, push | `scripts/run_gate.py:104-114`, `scripts/validate_constitution.py:1174`, `scripts/validate_tasks.py:835`, `scripts/validate_state.py:635`, `scripts/validate_validation.py:418`, `scripts/validate_resume.py:636`, `scripts/check_commit.py:160`, `scripts/push_feature.py:113`, `scripts/approval.py:3` | `Plan/<ID_Task>/gate-log.jsonl` (`scripts/run_gate.py:114`) | Gate/verification service |
| CTX-004 | Learning and decisions | Lessons from verification signals; log of the flow's questions and decisions | `scripts/lessons.py:3-9`, `scripts/decisions_log.py:3-10`, `agents/tools/project-memory-keeper.md:2` | `lessons.json` and `lessons.md` (`scripts/lessons.py:55-56`); `Plan/<ID_Task>/questions.jsonl` (`scripts/decisions_log.py:61`) | Knowledge service |
| CTX-005 | System documentation | Packages, modes, runs, documentation tasks, stamps and staleness, approval, publication, traceability | `skills/jarvis-docs/SKILL.md:66-70`, `scripts/jarvis_docs.py:3`, `scripts/validate_docs.py:409`, `scripts/publish_docs.py:732`, `scripts/docs_catalog.json:9`, `agents/tools/docs-verifier.md:2` | `<docs.dir>/<group>/<Project>/<mode>/`: `runs.json`, `.sources.json`, `publish.json`, `<slug>_vN.md`, `assets/`, `published/` (`scripts/jarvis_docs.py:10-22`); `Plan/docs-<mode>/tasks_vN.md` (`scripts/jarvis_docs.py:36-39`) | Documentation service |
| CTX-006 | Unattended SDLC | Card state machine (plan and run segments), approvals, answers, attempts, guardrail checks, branch and pull request, review rounds, close, credential pool, artifacts carried between runners, Slack, central dashboard | `scripts/sdlc_run.py:3-29`, `scripts/sdlc_result.py:3-21`, `scripts/card_ready.py:3-13`, `scripts/open_pr.py:3-11`, `scripts/agent_pool.py:1-12`, `scripts/agent_driver.py:61`, `scripts/artifacts_sync.py:3-12`, `scripts/sdlc_ci.py:3-20`, `scripts/slack_notify.py:222`, `scripts/sdlc_dashboard.py:73`, `setups/slack/bridge.py:38` | `Plan/<ID_Task>/sdlc/`: `result.json`, `stage.json`, `events.jsonl`, `answers.jsonl`, `approval.json`, `run.lock` (`scripts/sdlc_result.py:38-42`, `scripts/sdlc_run.py:801`); central dashboard data (`scripts/sdlc_dashboard.py:22`); bridge state (`setups/slack/bridge.py:395`) | Card orchestration service (plus notification and dashboard services) |
| CTX-007 | Agent routing | Agent catalog, aliases, categories, triage lanes, dispatch rules, two-step Jira comments | `skills/jarvis/SKILL.md:65-200`, `agents/development/adr.md:2`, `setups/gen_agents_doc.py:296` | `router.jsonl` decisions (`scripts/stats.py:2483`); agent definitions under `agents/` | Router service |
| CTX-008 | Assisted decisions (JEV) | Decision catalog, call to the external model, thresholds, action per decision, cache, calibration and overrides | `scripts/jev.py:266-274`, `scripts/jev_decide.py:963-965`, `skills/jarvis-dev/SKILL.md:250-278` | JEV answer cache (`scripts/jev.py:64`) | Decision adapter (anticorruption layer over the external API) |
| CTX-009 | Execution statistics | Hook events, sessions, executions, flows per feature, stages, time, tokens, cost, forecast, lanes, local dashboard, overall summary | `scripts/stats.py:3-32`, `scripts/stats_dashboard.py:261`, `scripts/dashboard_client.py:3-8` | Statistics store `sessions/`, `tasks/`, `cache/`, `history.json`, `dashboard.json` (`scripts/stats.py:9-18`); `Resume/<ID_Task>/statistics_vN.md/.json` (`scripts/stats.py:20-29`) | Telemetry service |
| CTX-010 | Code graph | Index of symbols, imports, tests and routes; queries that locate code | `scripts/code_graph.py:1348`, `scripts/code_graph.py:1366-1368`, `scripts/code_graph.py:885-895` | `.code-graph.json` or a temp index (`scripts/code_graph.py:59`, `scripts/code_graph.py:411`) | Code index service |
| CTX-011 | Token savings (RTK) | Rewrites shell commands through the external RTK proxy and reads the savings | `scripts/rtk_bridge.py:1-8`, `scripts/rtk_bridge.py:286` | none of its own (readings go to the statistics, `scripts/stats.py:83-85`) | Adapter inside the agent runtime |
| CTX-012 | Installation and release | Setup, install for each tool and scope, plugin registration, version propagation, generated catalogs and indexes | `setups/setup.py:1017`, `setups/install.py:551`, `setups/plugin_install.py:638`, `setups/bump_version.py:136`, `setups/gen_agents_doc.py:296`, `scripts/jarvis_version.py:61` | installed copies of skills and agents; the configuration file is written here but owned by CTX-001 | Installer (not a runtime service) |

Inferred from `scripts/jarvis_company.py:89`, `scripts/jarvis_paths.py:529`, `scripts/validate_tasks.py:94` and `scripts/stats.py:2135`: the boundaries are folder-free (every script lives in `scripts/`), so these contexts are drawn from the skills that cite each script, the stores each one writes and the vocabulary each one uses, not from namespaces.

## Domain model

Each context below lists its aggregates, entities, value objects and enumerations, and then the invariants the code enforces. "Aggregate" means what changes together under one writer or lock.

### CTX-001 - Company and workspace

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Configuration | Aggregate root | Root blocks `install`, `artifacts`, `stats`, `language`, `docs`, `rtk`, `jev` (router), `agents` (unattended tools), `dashboard`, `companies[]` | `setups/config_template.py:119-168` |
| Company | Entity (id) | `id`, `name`, `group`, `language`, `artifacts{dir, projects_root}`, `jira`, `jev`, `custom_agents{execute, validation, delivery}`, `guardrails`, `sdlc` | `setups/config_template.py:87-117` |
| Project | Value object | Name from `--project`, then `JARVIS_PROJECT`, then the git root folder, then the `--root` folder | `scripts/jarvis_paths.py:44-46` |
| Workspace paths | Value object | `<base>/[<group>/]<Project>/` with `Constitution/`, `Plan/<ID_Task>/`, `Resume/<ID_Task>/`, `state.md`, `lessons.*` | `scripts/jarvis_paths.py:13-40` |
| Language | Value object | Company `language`, else root `language`, else `en`; a code starting with `pt` selects the Portuguese structure | `scripts/jarvis_company.py:55-57`, `skills/jarvis-dev/SKILL.md:118` |
| Execution record | Entity (inside `executions.json`) | `n`, `ex`, `sid`, start time - the N of every `_vN` document of the feature | `scripts/jarvis_paths.py:390-417` |

Invariants:

- The configuration file is the first of `--config`, `JARVIS_CONFIG` and `~/.jarvis/config.json` that exists (`scripts/jarvis_company.py:47-51`).
- Base directory precedence: `--base`, then the company's `artifacts.dir`, then `JARVIS_ARTIFACTS_DIR`, then the root `artifacts.dir` (`scripts/jarvis_paths.py:50-58`).
- The suggested company comes from `JARVIS_COMPANY`, else the only company, else the company whose `projects_root` contains the repository, else the group position (`scripts/jarvis_company.py:457-479`). Without a suggestion the flow never chooses between two or more companies and never invents one (`skills/jarvis-dev/SKILL.md:177`).
- A feature in progress stays in the company it started in (`skills/jarvis-dev/SKILL.md:181`).
- Secrets are never printed: `list` and `resolve` show only the origin of the token (`scripts/jarvis_company.py:66-68`), and every `_*` key is stripped from printable copies (`scripts/jarvis_company.py:482-489`).
- Defaults that encode policy: Jira is on unless set to `false` (`setups/config_template.py:97`), the JEV is off until turned on explicitly (`setups/config_template.py:34`), the unattended flow is off until turned on explicitly (`setups/config_template.py:58`).
- File names are lowercase. The Jira key stays uppercase inside the content (`scripts/jarvis_paths.py:63-65`).
- A new execution gets an N above every recorded execution and above the highest `_vN` already on disk, so a version number is never reused (`scripts/jarvis_paths.py:390-406`).

### CTX-002 - Spec-driven development

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Feature | Aggregate root | Identified by `ID_Task`: the Jira key when it came from a card, otherwise a kebab-case slug. Owns its Plan and Resume folders | `scripts/jarvis_paths.py:60-61` |
| Constitution | Aggregate (per project) | `guidelines.md`, `business.md`, `architecture.md`, with front matter `updated_at` and `sources_hash` and a per-file hash manifest | `scripts/validate_constitution.py:158-159`, `skills/jarvis-dev/SKILL.md:131` |
| Constitution plan action | Enumeration | `GENERATE`, `UPDATE`, `KEEP` per document | `scripts/validate_constitution.py:705-728` |
| Jira card file | Entity | `Constitution/jira/<key>.md`, versioned per execution | `scripts/jarvis_paths.py:22`, `scripts/jarvis_paths.py:124` |
| Versioned document | Entity | Logical names `spec`, `clarify`, `context`, `plan`, `tasks`, `validation`, `final-validation`, `pull-request`, `qa-tests`, `decisions`, `jira`, stored as `<name>_vN.md` | `scripts/jarvis_paths.py:113-125` |
| Spec | Entity | EARS requirements with SHALL, assumptions, IDs; closed `clarify.md`; approved checkpoint | `skills/jarvis-dev/SKILL.md:133-134` |
| Task list (`tasks.md`) | Aggregate | Header: `Approved by`, `Advance mode`, `Company`, `Profile`, `Security`, `Execution` | `skills/jarvis-dev/references/tasks-template.md:23-30` |
| Task `T[N]` | Entity (inside the task list) | `What`, `Where`, `Depends on`, `Reuses`, `Requirement`, `Tools`, `Done when`, `Tests`, `Gate`; `Hash` (and an optional spec deviation) added after the commit | `skills/jarvis-dev/references/tasks-template.md:80-104` |
| Phase and batch | Value objects | Consecutive tasks; more than about 8 tasks leads to batches of about 7 tasks, each handled by a worker | `skills/jarvis-dev/SKILL.md:284` |
| Verifier report (`validation.md`) | Entity | Verdict, SIGNALS, gaps, sensor result, `file:line` evidence | `skills/jarvis-dev/SKILL.md:143`, `skills/jarvis-dev/SKILL.md:285` |
| Final validation (`final-validation.md`) | Entity | Business table, rounds, findings, resolutions, fixes with their hashes | `skills/jarvis-dev/SKILL.md:144-145` |
| Delivery documents | Entities | `pull-request.md`, `qa-tests.md`, `decisions.md`, selected by the user | `skills/jarvis-dev/SKILL.md:114` |
| Project state (`state.md`) | Entity | Decisions `AD-NNN` and the Handoff (company, advance mode, language) | `scripts/jarvis_paths.py:15`, `skills/jarvis-dev/SKILL.md:211` |
| Scope | Enumeration | `Small`, `Medium`, `Large`, `Complex` | `scripts/stats.py:170`, `skills/jarvis-dev/SKILL.md:189-194` |
| Profile | Enumeration | `full`, `quick` (and `docs` for the documentation flow) | `scripts/stats.py:157`, `skills/jarvis-dev/references/tasks-template.md:28` |
| Advance mode | Value object | `confirmed`, or `automatic ("<literal excerpt of the prompt>")` | `scripts/approval.py:9-11`, `skills/jarvis-dev/references/tasks-template.md:25` |
| Stage | Enumeration | Company, Constitution, Specify, Plan, Tasks, Execute, Validation, Entrega (Delivery), each with an entry and an exit gate | `skills/jarvis-dev/SKILL.md:213-222` |

Invariants:

- Every new feature starts with the Constitution, even when the trigger points to another phase (`skills/jarvis-dev/SKILL.md:88`).
- Constitution, Specify, Tasks, Execute, Validation and Delivery are mandatory in every scope. Only Plan and Discuss can be skipped, with a stated reason and the user's confirmation (`skills/jarvis-dev/SKILL.md:116`, `skills/jarvis-dev/SKILL.md:196-197`).
- The Constitution is immutable during a feature. It changes only through the Constitution stage, with the user's approval (amendment) (`skills/jarvis-dev/SKILL.md:104`, `skills/jarvis-dev/SKILL.md:232`).
- When the Constitution is regenerated: a missing document is generated. One older than 45 days is updated. Changed sources trigger an update only after a 4-day grace period (`scripts/validate_constitution.py:153-154`, `scripts/validate_constitution.py:705-728`).
- `tasks.md` always exists, even for a Small feature (1-3 tasks). Execute does not start before the tasks checkpoint (`skills/jarvis-dev/SKILL.md:117`).
- Tests derive from the spec's acceptance criteria and are never weakened, skipped or deleted (`skills/jarvis-dev/SKILL.md:105`).
- One atomic commit per task. The message cites no task, spec ID or artifact, and carries `Refs: <KEY>` when the feature came from a card. The commit comes first, then the `Hash` is recorded (`skills/jarvis-dev/SKILL.md:107`, `scripts/check_commit.py:63-68`).
- After the last task a fresh Verifier always runs (author is not the verifier), for at most 3 iterations before escalating (`skills/jarvis-dev/SKILL.md:108`, `skills/jarvis-dev/SKILL.md:285`).
- Validation runs after the Verifier PASS, for at most 5 rounds. The last round has no High or Medium finding. A High finding is discarded only with the user's approval (`skills/jarvis-dev/SKILL.md:113`, `skills/jarvis-dev/SKILL.md:145`, `scripts/validate_validation.py:74`).
- The only push without asking is the one that closes Validation, through `push_feature.py`: never `--force`, never on a protected branch without asking (`skills/jarvis-dev/SKILL.md:115`, `scripts/push_feature.py:15-22`, `scripts/push_feature.py:53`).
- Delivery always asks which documents to generate (`All`, `Select` or `None`). The documents are self-contained and never mention flow artifacts or IDs (`skills/jarvis-dev/SKILL.md:114`).
- Feature documents are versioned per execution. An earlier version is never edited (`skills/jarvis-dev/SKILL.md:119`).
- A person's approval is never presumed. Automatic mode exists only with a quoted literal request from the user; justifications such as "non-interactive session" fail the checkpoint (`scripts/approval.py:16-18`, `scripts/approval.py:41-54`, `skills/jarvis-dev/SKILL.md:209`).
- Even in automatic mode, the flow stops and asks when: a gate is still red after 3 attempts, the work conflicts with the Constitution, an action has blast radius, a push is protected or rejected, a test looks wrong, a High finding should be discarded, or a guardrail or custom agent fails (`skills/jarvis-dev/SKILL.md:207`).
- The compact flow applies only when all of these hold: the change touches code, at most 3 files, 1-3 tasks, nothing new, no sensitive surface, no epic (`skills/jarvis-dev/references/quick.md:18-24`). The Constitution is a precondition and is never generated by this flow (`skills/jarvis-dev/references/quick.md:32`). A run that grows is escalated, never stretched (`skills/jarvis-dev/references/quick.md:55`).
- Several repositories run in sequence by default, with one `ID_Task` each. They run in parallel only through lanes (`skills/jarvis-dev/SKILL.md:228`), and lanes need at least two repositories (`scripts/stats.py:5810-5812`).
- Custom agents exist only for Execute, Validation and Delivery. The guardrails agent applies to every stage. Neither one is a gate: FAIL becomes a question, and a missing file is a warning (`setups/config_template.py:104-115`, `skills/jarvis-dev/SKILL.md:121-122`).

### CTX-003 - Deterministic gates

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Gate run | Entity (line of `gate-log.jsonl`) | Level, task, stage, result, served from cache or not, timeout | `scripts/run_gate.py:104-114`, `scripts/run_gate.py:579-581` |
| Gate level | Enumeration | `check`, `quick`, `full`, `build`, `sensor`, with default timeouts of 900, 900, 1800, 2700 and 900 seconds | `scripts/run_gate.py:104-106` |
| Gate stage | Enumeration | `execute`, `verifier`, `validation` | `scripts/run_gate.py:105` |
| Checkpoint | Value object | `Approved` + approver + date in `clarify.md`, `plan.md` and `tasks.md` | `skills/jarvis-dev/SKILL.md:134-137`, `scripts/approval.py:5-7` |
| Approval value | Value object | A name, an automatic-mode quote, or `sdlc (OK by <approver>, <reference>)` | `scripts/approval.py:9-14`, `scripts/approval.py:62-88` |
| Commit message | Value object | Conventional Commit type from a closed list, optional scope, description | `scripts/check_commit.py:57-58` |
| Push result | Enumeration | `PUSHED`, `UP_TO_DATE`, `NO_REMOTE`, `DRY_RUN`, `PROTECTED`, `REJECTED`, `BLOCKED` | `scripts/push_feature.py:35` |

Invariants:

- A gate exiting with a non-zero code stops the flow, and a gate is never piped (`skills/jarvis-dev/SKILL.md:126`).
- A lower test count fails the gate, except at the `check` and `sensor` levels (`skills/jarvis-dev/SKILL.md:106`, `scripts/run_gate.py:110`).
- A PASS already recorded for the same tree is not repeated (`skills/jarvis-dev/SKILL.md:161`).
- Gates chain backwards. The tasks checkpoint re-checks the spec checkpoint, and the plan checkpoint when a Plan exists (`skills/jarvis-dev/SKILL.md:137`). Validation re-checks completion (`skills/jarvis-dev/SKILL.md:145`). Delivery re-checks Validation (`skills/jarvis-dev/SKILL.md:150`). The push re-checks Validation (`scripts/push_feature.py:12`).
- Completion requires a PASS consistent with real evidence, no surviving mutant, a green gate log, one commit per task and a clean tree (`skills/jarvis-dev/SKILL.md:143`).

### CTX-004 - Learning and decisions

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Lesson store | Aggregate root | `schema`, thresholds, `next_id`, `lessons[]`, one per project | `scripts/lessons.py:90-108` |
| Lesson | Entity | `L-NNN`, key, text, signal, scope, status, features, recurrence, harmful, evidence, created, last seen | `scripts/lessons.py:350-366` |
| Signal | Enumeration | `ac_gap`, `surviving_mutant`, `spec_precision_gap`, `spec_deviation`, `gate_fail`, `review_finding`, `business_gap` | `scripts/lessons.py:58-66` |
| Lesson status | Enumeration | `candidate`, `confirmed`, `quarantined` | `scripts/lessons.py:251` |
| Lesson policy | Value object | promotion threshold 2, window 45 days, quarantine threshold 2 | `scripts/lessons.py:68` |
| Decision entry | Entity (line of `questions.jsonl`) | `D-NN`, stage, kind, context, question, options, recommended, decision, by | `scripts/decisions_log.py:24-34` |
| Decision kind | Enumeration | `gap` (missing in the story or card) and `flow` (how the flow is run) | `scripts/decisions_log.py:12-18`, `scripts/decisions_log.py:62` |
| Decided by | Enumeration | `user`, `assumption`, `automatic` | `scripts/decisions_log.py:20-21`, `scripts/decisions_log.py:63` |

Invariants:

- A lesson must be grounded: a known signal, the feature it came from, a source (`file:line`, criterion, mutant) and a text of at least 12 characters. Otherwise it is refused (`scripts/lessons.py:302-315`).
- Recurrence is the number of distinct features. A candidate becomes confirmed when it reaches the threshold (`scripts/lessons.py:326-341`).
- A candidate not corroborated within 45 days is pruned (`scripts/lessons.py:168-183`).
- A confirmed lesson penalized twice is quarantined (`scripts/lessons.py:400-415`).
- Only confirmed lessons are loaded as guidance (`skills/jarvis-dev/SKILL.md:242`).
- A semantic merge by the JEV happens only when its action is `act` (`scripts/lessons.py:391-394`).
- The same question in the same stage is updated, not duplicated (`scripts/decisions_log.py:33-34`). The log is not versioned and spans sessions (`scripts/decisions_log.py:7-10`). It never holds secrets or personal data (`scripts/decisions_log.py:42`).
- A question that was not recorded does not appear in `decisions.md` (`skills/jarvis-dev/SKILL.md:120`).

### CTX-005 - System documentation

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Documentation set | Aggregate root (per project and mode) | `<docs.dir>/<group>/<Project>/<mode>/` with runs, sources, publication record, documents, assets | `scripts/jarvis_docs.py:10-22` |
| Package | Entity (catalog) | `id` (D1-D12, T1-T8, S1, S2), mode, slug, titles (pt, en), writer agents, sections; `plain` and `follows` for D12; `service` for S1 and S2 | `scripts/docs_catalog.json:9-10`, `scripts/docs_catalog.json:119-121`, `scripts/docs_catalog.json:212` |
| Mode | Enumeration | `as-is`, `to-be` (stored), plus the flow modes `sync`, `publish`, `status` | `scripts/jarvis_docs.py:73`, `skills/jarvis-docs/SKILL.md:152` |
| Documentation run | Entity (in `runs.json`) | `n`, started, finished, commit, `pinned` | `scripts/jarvis_docs.py:303-329` |
| Document | Entity | `<slug>_vN.md` with front matter `status` (`draft`, `approved`), `approved_by`, `approved_at`, `updated_at`, `source_commit` | `scripts/jarvis_docs.py:81`, `scripts/jarvis_docs.py:1129`, `skills/jarvis-docs/SKILL.md:128` |
| Service | Entity (To-Be) | Folder `services/<service>/` with S1 and S2; status `planned`, `in-progress`, `delivered` | `scripts/jarvis_docs.py:22`, `scripts/jarvis_docs.py:82` |
| Source record | Value object | Per package: commit and hash of every cited file | `scripts/jarvis_docs.py:14` |
| Documentation task | Entity | One task per document of the run, in waves, checked by `path --write` and `stamp` | `scripts/jarvis_docs.py:36-39` |
| Stable ID | Value object | `PREFIX-NNN` in the first column of a table | `scripts/jarvis_docs.py:89` |
| Evidence | Value object | `` `path:line` `` or `` `path:start-end` `` | `scripts/jarvis_docs.py:84-85` |

Invariants:

- Documents live outside the repository. The only exception is the optional repository copy, which is never committed (`skills/jarvis-docs/SKILL.md:106`).
- Each mode has at most one open run. A run pinned to a commit cannot be pinned to another before it is finished (`scripts/jarvis_docs.py:312-321`).
- Every As-Is fact cites code. D12 is the only exception: it traces to D4 by `BR-NNN` (`skills/jarvis-docs/SKILL.md:109`).
- Once published, an ID is never renumbered nor reused. A removed item keeps its row (`skills/jarvis-docs/SKILL.md:110`).
- Only approved documents are published, and the destination is always asked, even in automatic mode (`skills/jarvis-docs/SKILL.md:112`). Confluence goes through an MCP that reaches the company's site, or the company's own credentials, never another company's (`skills/jarvis-docs/SKILL.md:113`).
- A package is stale when it was never stamped, when a cited file changed or was removed, when a code category it covers changed, or when the package it follows was affected or stamped after it (`scripts/jarvis_docs.py:880-933`).
- Approval needs an existing document (`scripts/jarvis_docs.py:1126-1128`). Verification takes at most 3 rounds and ends without a High finding (`skills/jarvis-docs/SKILL.md:156`).
- Documentation needs no development artifact, and the reverse is also true (`skills/jarvis-docs/SKILL.md:117`).

### CTX-006 - Unattended SDLC

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Card run | Aggregate root (per Jira key, under `run.lock`) | `key`, `company`, `tool`, `status`, `command`, `stage`, `stages[]`, `question`, `error`, `stop`, `limit`, `pr_url`, `review` | `scripts/sdlc_result.py:69-72`, `scripts/sdlc_run.py:799-801` |
| Card status | Enumeration | `RUNNING`, `NEEDS_INPUT`, `AWAITING_APPROVAL`, `FAILED`, `DONE` (exit codes 1, 10, 11, 1, 0; `LIMIT` = 12) | `scripts/sdlc_result.py:44-47` |
| Stage definition | Value object | Name, segment (`plan` or `run`), runs the LLM tool, optional | `scripts/sdlc_run.py:77-89` |
| Stage outcome | Value object (`stage.json`) | `done`, `needs_input`, `failed`; summary, skipped, question, error | `scripts/sdlc_result.py:16-21` |
| Approval record | Entity (`approval.json`) | key, approver, reference of the OK message, time | `scripts/sdlc_run.py:735` |
| Answer | Entity (line of `answers.jsonl`) | stage, question, stop marker, text, who answered | `scripts/sdlc_run.py:723-724` |
| Stop marker | Enumeration | `gate-red`, `scope-change`, `secret-or-credential`, `clarify-question`, `guardrail-fail`, `review-rounds`, `card-not-ready` and others | `skills/jarvis-sdlc/references/policy.md:9-29`, `scripts/sdlc_run.py:621`, `scripts/sdlc_run.py:686` |
| Review round | Entity | round, findings, blocking count, closed | `scripts/sdlc_run.py:673-674` |
| Finding level | Enumeration | `High`, `Medium`, `Low` | `scripts/sdlc_result.py:151` |
| SDLC policy | Value object (per company) | `enabled`, `approvers`, `attempts`, `artifacts_repo`, `branch`, `pr`, `slack`, `review`, `jira_status` | `setups/config_template.py:57-85` |
| Credential pool | Entity | Credentials per tool used in order, API key last, cooldown and wait | `scripts/agent_pool.py:1-12` |

Invariants:

- Development starts only when the card is ready. That means: the flow is on for the company, an approval record names the approver and the OK message, the approver is in the company's list (an empty list approves nobody), the card has acceptance criteria, and the card is in the configured approved status (`scripts/card_ready.py:5-13`, `scripts/card_ready.py:60-95`).
- A card is approved, or run, only after its plan segment is done (`scripts/sdlc_run.py:729-734`, `scripts/sdlc_run.py:598-603`).
- An approval is never recorded and a question is never answered on a person's behalf (`skills/jarvis-sdlc/SKILL.md:35-36`).
- Each stage runs the same gates as the interactive flow (`scripts/sdlc_run.py:143-162`). A red gate sends the stage back with the gate output, up to `attempts` times (default 3) (`scripts/sdlc_run.py:7-8`, `scripts/sdlc_run.py:122-125`).
- In the plan segment every doubt is a question. In the run segment no transition is asked, and what would need a person stops the stage (`skills/jarvis-sdlc/references/policy.md:5-7`).
- A guardrail FAIL is never a gate: the card stops with `guardrail-fail`, and an answer starting with "proceed" accepts the result (`scripts/sdlc_run.py:22-25`, `scripts/sdlc_run.py:98-100`).
- Agent review runs up to `max_rounds` (default 3) with blocking level `High` by default. Each answer to "rounds over" buys one more round, and the flow never merges (`scripts/sdlc_run.py:93-94`, `scripts/sdlc_run.py:662-689`, `scripts/open_pr.py:11`).
- `plan`, `run`, `resume`, `review`, `close` and an `answer` that resumes the card refuse to start without Slack, except with `--offline` (`scripts/sdlc_run.py:1034-1039`). Jira is reached only through the REST API with the company's token (`skills/jarvis-sdlc/SKILL.md:30`).
- The scheduled retry resumes the cards that stopped for lack of a credential and stops when the limit persists (`scripts/sdlc_ci.py:160-171`, `scripts/sdlc_run.py:935-937`).

### CTX-007 - Agent routing

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Agent | Entity | Markdown file with `name`, `description`, `model`, `tools`; the category is its folder | `agents/development/adr.md:2-4` |
| Lane | Enumeration | `Direct` (agents), `Compact` (`quick`), `Full` (`jarvis-dev`) | `skills/jarvis/SKILL.md:130-134` |
| Router decision | Entity (line of `router.jsonl`) | The JEV route answer compared with the dispatched agent | `scripts/stats.py:2483`, `skills/jarvis/SKILL.md:105` |

Invariants:

- The agent named by the user wins. Agents are never invented. The minimum number of agents is used, and more than 4 needs a confirmation (`skills/jarvis/SKILL.md:119-121`).
- Internal agents are not routable. Documenting a whole system goes to the documentation flow, and a feature goes to the development flow (`skills/jarvis/SKILL.md:122`).
- Triage order: does the request change code? Then size it with the code graph. In doubt, take the full lane (`skills/jarvis/SKILL.md:138-141`).
- A Jira comment is published only after the user says yes to the full draft (`skills/jarvis/SKILL.md:190`).
- Generated content follows the company's language, else the root language, else `en` (`skills/jarvis/SKILL.md:182`).

### CTX-008 - Assisted decisions (JEV)

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Decision | Entity | Name from the catalog, answer, confidence, action | `scripts/jev_decide.py:963-965`, `scripts/jev.py:266-274` |
| Action | Enumeration | `act`, `hint`, `defer`, `shadow`, plus `unavailable` (exit 3) | `skills/jarvis-dev/SKILL.md:256-262` |
| Thresholds | Value object | Per decision `{act, hint}`; defaults such as scope 0.60/0.35, agent 0.70/0.40, route 0.70/0.45, lesson dedup 0.80/0.50, overridable per company | `scripts/jev_decide.py:74-89`, `setups/config_template.py:41` |
| Decision catalog | Value object | scope, spec, agent, dimensions, sensitive, skip-plan, uat, route, lesson-dedup, lesson-relevance, filter-items and others, each with its moment in the flow | `scripts/jev_decide.py:90-101` |

Invariants:

- The JEV exists in a session only when the company has `jev.enabled: true` and a key. The router uses the root block (`skills/jarvis-dev/SKILL.md:252`, `skills/jarvis/SKILL.md:96`).
- No gate depends on it (`skills/jarvis-dev/SKILL.md:252`).
- Shadow mode always yields `shadow`. A decision without thresholds yields `defer` (`scripts/jev.py:268-274`).
- Only artifact text and the request are sent, never code, diffs, secrets or tokens. The JEV never writes anything (`skills/jarvis-dev/SKILL.md:278`).
- An override of an `act` or `hint` answer is recorded with the final answer and a reason (`skills/jarvis-dev/SKILL.md:276`).

### CTX-009 - Execution statistics

| Element | Kind | Meaning and attributes | Evidence |
| --- | --- | --- | --- |
| Session | Entity | One tool session, one event file | `scripts/stats.py:24-26` |
| Execution | Entity | `ex = <sid>#<k>`, one per skill invocation | `scripts/stats.py:25-28` |
| Flow | Aggregate | Execution × feature: timeline, tokens, forecast | `scripts/stats.py:26-31` |
| Stage | Enumeration | constitution, specify, plan, tasks, execute, verifier, validation, resume; documentation stages mapped onto the same slots | `scripts/stats.py:117-146` |
| Stage status | Enumeration | pending, running, done, inline, skipped, na | `scripts/stats.py:178-179` |
| Feature status | Enumeration | completed, in progress, idle | `scripts/stats.py:175` |
| Profile rules | Value object | Stages not applicable per profile and the final stage per profile | `scripts/stats.py:162-169` |
| Lane | Entity | One repository of a multi-system execution, with its own N | `scripts/stats.py:5791-5798` |
| Model price | Value object | US$ per million tokens: input, output, cache writes, cache read | `scripts/stats.py:265-295` |
| Agent check result | Enumeration | PASS, WARN, FAIL, MISSING | `scripts/stats.py:233` |

Invariants:

- Statistics never get in the way of a flow. The hook always exits 0 and never records transcript content or code (`scripts/stats.py:53-56`).
- The Verifier is shown inside Execute (`scripts/stats.py:74-79`).
- The compact profile marks Constitution, Plan, Verifier and Resume as not applicable and ends with Validation (`scripts/stats.py:80-82`).
- Silence over 20 minutes stops the active time; a wait over 30 minutes is a pause (`scripts/stats.py:243-245`).
- The overall summary is always for one company, never all (`skills/jarvis/SKILL.md:113`).

### CTX-010 - Code graph, CTX-011 - Token savings, CTX-012 - Installation

| Element | Context | Kind | Meaning | Evidence |
| --- | --- | --- | --- | --- |
| Index | CTX-010 | Aggregate | Symbols with signatures and lines, imports, tests, routes | `scripts/code_graph.py:59`, `skills/jarvis-dev/SKILL.md:298` |
| Answer footer | CTX-010 | Value object | Validity (`current`, `stale`) and confidence (`exact`, `by name`) | `scripts/code_graph.py:885-895` |
| RTK state | CTX-011 | Enumeration | active, disabled, enabled but not installed | `skills/jarvis-dev/SKILL.md:317` |
| Exclusions | CTX-011 | Value object | Default `git diff` and `git show`; permission modes where the hook does not rewrite (`auto`) | `setups/config_template.py:31`, `setups/config_template.py:147-149` |
| Installation | CTX-012 | Value object | target (claude, copilot, codex, all), scope (user, project), mode (links, plugin) | `setups/config_template.py:120-127` |
| Version | CTX-012 | Value object | Single version propagated to every place that cites it | `scripts/jarvis_version.py:61`, `setups/bump_version.py:136` |

Invariants:

- The graph locates and never proves. An empty or stale answer must be confirmed in the real code (`skills/jarvis-dev/SKILL.md:311`, `scripts/code_graph.py:889-894`).
- Skill scripts and excluded commands never go through RTK, and `rtk init -g` is never used (`skills/jarvis-dev/SKILL.md:322-324`).
- The version is checked for consistency in CI (`.github/workflows/ci.yml:35`). The agent catalog is generated from the agents' front matter and never edited by hand (`skills/jarvis/SKILL.md:202`).

## Context map

The map is mostly customer/supplier around a shared kernel (company/workspace and artifact formats). The unattended flow conforms to the development flow's stages and gates. Thin adapters (anticorruption layers) wrap every external system. The strongest coupling is the shared `Plan/<ID_Task>/` folder: five contexts write files into it (`scripts/jarvis_paths.py:23-33`, `scripts/run_gate.py:114`, `scripts/decisions_log.py:61`, `scripts/sdlc_result.py:6`, `scripts/jarvis_docs.py:36-39`).

![Context map](assets/context-map.png)

**Contexts (nodes)**

- CTX-001 Company and workspace (shared kernel)
- CTX-002 Spec-driven development (core)
- CTX-003 Deterministic gates (core)
- CTX-004 Learning and decisions (supporting)
- CTX-005 System documentation (core)
- CTX-006 Unattended SDLC (core)
- CTX-007 Agent routing (supporting)
- CTX-008 Assisted decisions - JEV (supporting)
- CTX-009 Execution statistics (supporting)
- CTX-010 Code graph (generic)
- CTX-011 Token savings - RTK (generic)
- CTX-012 Installation and release (generic)
- External: Jira, Confluence, GitHub, Slack, JEV API, RTK binary, LLM CLIs (claude, codex, copilot), Git

**Relationships ("A -> B: relation")**

| From -> To | Relation | Coupling point | Evidence |
| --- | --- | --- | --- |
| CTX-002, CTX-003, CTX-004, CTX-005, CTX-006, CTX-008, CTX-009, CTX-010 -> CTX-001 | Shared kernel | `jarvis_paths` and `jarvis_company` imported by almost every script, with a late-import cycle between them | `scripts/jarvis_company.py:89`, `scripts/jarvis_paths.py:529` |
| CTX-002 <-> CTX-003 | Shared kernel (artifact formats and bilingual labels) | Gates parse `spec.md`, `plan.md`, `tasks.md`, `validation.md` and the label pairs | `scripts/validate_tasks.py:94`, `scripts/validate_constitution.py:144`, `skills/jarvis-dev/SKILL.md:118` |
| CTX-002 -> CTX-003 | Customer/supplier | Each stage's entry and exit gate | `skills/jarvis-dev/SKILL.md:213-222` |
| CTX-006 -> CTX-002 | Conformist | Reuses the jarvis-dev stage references and artifacts. The approval value has an `sdlc` form | `scripts/sdlc_run.py:3-8`, `scripts/approval.py:13-14` |
| CTX-006 -> CTX-003 | Conformist | Runs the same gate scripts per stage | `scripts/sdlc_run.py:143-162` |
| CTX-006 -> Jira, GitHub, Slack, LLM CLIs, Git | Anticorruption layer | `jira_client`, `open_pr`, `slack_notify`, `agent_driver` and `agent_pool`, `artifacts_sync` | `scripts/jira_client.py:193`, `scripts/open_pr.py:220`, `scripts/slack_notify.py:222`, `scripts/agent_driver.py:61`, `scripts/artifacts_sync.py:141` |
| Slack -> CTX-006 | Open host (inbound events) | Thread messages become `repository_dispatch` events for the CI entry | `setups/slack/bridge.py:132`, `scripts/sdlc_ci.py:8-20` |
| CTX-002 -> CTX-004 | Customer/supplier | `decisions_log.py add` at every answer. `lessons.py add` after the Verifier | `skills/jarvis-dev/SKILL.md:120`, `skills/jarvis-dev/SKILL.md:108` |
| CTX-005 -> CTX-004 | Customer/supplier | Decisions logged under `docs-<mode>` | `skills/jarvis-docs/SKILL.md:115` |
| CTX-006 -> CTX-004 | Customer/supplier | Every person's answer and transition goes to the decisions log | `skills/jarvis-sdlc/references/policy.md:34` |
| CTX-002, CTX-004, CTX-007 -> CTX-008 | Customer/supplier, optional (flow unchanged when unavailable) | `jev_decide.py <decision>`; lesson dedup; route | `skills/jarvis-dev/SKILL.md:254`, `scripts/lessons.py:373-397`, `skills/jarvis/SKILL.md:96-107` |
| CTX-008 -> JEV API | Anticorruption layer | `jev.py` client, cache and action mapping | `scripts/jev.py:266-274` |
| CTX-008 -> CTX-003 | Conformist (late import) | Agent decision reads `tasks.md` through `validate_tasks` | `scripts/jev_decide.py:420` |
| CTX-007 -> CTX-002 | Customer/supplier | Forwards `dev` and runs the compact flow from its reference | `skills/jarvis/SKILL.md:84-85` |
| CTX-007 -> CTX-005 | Customer/supplier | Forwards `docs` | `skills/jarvis/SKILL.md:86` |
| CTX-002, CTX-005, CTX-007 -> CTX-009 | Published language (hook events) | `stats.py hook` on every tool event; `stats.py mark`, `scope`, `bind` | `skills/jarvis-dev/SKILL.md:12-62`, `scripts/stats.py:5358` |
| CTX-009 -> CTX-005, CTX-008, CTX-011 | Conformist (reads their formats) | Imports `jarvis_docs`, `jev_decide`, `rtk_bridge` | `scripts/stats.py:2135`, `scripts/stats.py:2231`, `scripts/stats.py:4771` |
| CTX-009 -> CTX-006 central dashboard | Customer/supplier, optional | `dashboard_client` sends run snapshots when a URL is configured | `scripts/stats.py:5674`, `scripts/dashboard_client.py:3-8` |
| CTX-003, CTX-002, CTX-005, CTX-007 -> CTX-010 | Open host service (CLI queries); no gate depends on it | `validate_tasks`, `validate_constitution` and `run_gate` import `code_graph` late | `scripts/validate_tasks.py:745`, `scripts/validate_constitution.py:1127`, `scripts/run_gate.py:271` |
| CTX-002, CTX-005, CTX-007 -> CTX-011 | Customer/supplier through hooks | `rtk_bridge.py hook` as PreToolUse | `skills/jarvis-dev/SKILL.md:12-16`, `scripts/rtk_bridge.py:286` |
| CTX-011 -> RTK binary | Anticorruption layer | `rtk_bridge.py` | `scripts/rtk_bridge.py:1-8` |
| CTX-005 -> Confluence, Git | Anticorruption layer | `publish_docs.py` (MCP plan and record, or REST); `git show` for pinned runs | `scripts/publish_docs.py:735-770`, `scripts/jarvis_docs.py:303-308` |
| CTX-005 -/- CTX-002 | Separate ways (independent by rule; may read the Constitution digest as one more source) | none required | `skills/jarvis-docs/SKILL.md:117` |
| CTX-012 -> CTX-001, CTX-008, CTX-011 | Customer/supplier | `setup.py` writes the configuration and checks JEV and RTK | `setups/setup.py:1017`, `setups/config_template.py:171-173` |

Inferred from the late-import cycles (`scripts/jarvis_paths.py:529`, `scripts/validate_tasks.py:745`, `scripts/jev_decide.py:420`, `scripts/stats.py:2231`): around the gates, JEV and statistics the boundaries are porous ("big ball of mud" locally). A module cannot be lifted out without its late imports.

## Domain glossary

These are the terms of the domain. The table also shows the homonyms, where the same word means different things in different contexts.

| Term | Meaning in this system | Names in the code |
| --- | --- | --- |
| Company | Tenant of the configuration: Jira, artifacts directory, language, JEV, custom agents, guardrails, unattended policy | `companies[]`, `--company`, `JARVIS_COMPANY`, `jarvis_company.py` |
| Project | The documented or developed repository, named after its git root folder | `--project`, `JARVIS_PROJECT` |
| Group | Subfolder that separates companies or clients in the artifacts and documentation trees | `group`, `JARVIS_GROUP`, `projects_root` |
| Artifacts | Feature documents kept outside the repository | `<artefatos>`, `artifacts.dir`, `JARVIS_ARTIFACTS_DIR` |
| Feature / ID_Task | One unit of development: a Jira key or a kebab-case slug | `ID_Task`, `tk`, `Plan/<ID_Task>/` |
| Card | A Jira issue; the input of a feature and the unit of the unattended flow | `KEY`, `jira/<key>.md`, `SDLC_KEY` |
| Execution (run, development flow) | One invocation of a skill, numbered N per feature | `executions.json` (former `execucoes.json`), `ex`, `n` |
| Run (documentation) | One numbered documentation pass of a mode, optionally pinned to a commit | `runs.json`, `start --mode`, `pinned` |
| Run (unattended) | **Homonym**: the `run` command and segment that develops an approved card | `sdlc_run.py run`, segment `run` |
| Version `_vN` | The copy of a document written by execution or run N; earlier versions are never edited | `<name>_vN.md`, `_VERSION_RE` |
| Constitution | Project guidelines, business rules (`BR-NNN`) and architecture that every phase obeys | `guidelines.md`, `business.md`, `architecture.md` |
| Digest | Extract of the Constitution for one phase | `validate_constitution.py --digest` |
| Amendment | A change of the Constitution approved by the user | Constitution stage |
| Grace period | Days after a stamp during which changed sources do not force an update (4) | `MIN_AGE_DAYS` |
| Spec | Requirements in EARS form with SHALL | `spec.md` |
| Clarify / Discuss / Context | Questions and answers of the Specify; product gray areas; extra context | `clarify.md`, `context.md`, `discuss` |
| Plan / blueprint | Optional technical design with an architectural review | `plan.md` |
| Task | One atomic unit of work with its own gate and commit | `T[N]`, `tasks.md` |
| Tasks (documentation) | **Homonym**: one task per document of a documentation run | `tasks_vN.md` in `Plan/docs-<mode>/` |
| Phase / batch | Group of consecutive tasks; a worker runs one batch | `phase-batch-worker`, `**Execution**: batches` |
| Gate | A deterministic script whose exit code decides whether the flow advances | `run_gate.py`, `validate_*.py`, `check_commit.py` |
| Gate level | `check`, `quick`, `full`, `build`, `sensor` | `LEVELS` |
| Checkpoint | Approval recorded in an artifact (approver and date) | `Approved by`, `Verified by`, `Reviewed by` |
| Advance mode | Confirmed (one question per transition) or automatic (only with a literal request) | `**Advance mode**`, `approval.py` |
| Verifier | Independent agent that closes Execute with coverage evidence and a mutation sensor | `verifier`, `validation.md` |
| Discrimination sensor | Mutations that the tests must catch; a surviving mutant fails | `--level sensor`, `surviving_mutant` |
| Validation | **Homonym**: the stage after the Verifier (business check plus code review, `final-validation.md`), whereas `validation.md` is the Verifier's report | `final-validation.md`, `validate_validation.py` |
| Round / finding / fix | One review pass; an item of it with a level (High, Medium, Low); the commit that resolves it | `MAX_ROUNDS`, `FINDING_LEVELS` |
| Delivery / Entrega / Resume | Final stage producing the selected documents; `Resume/` is its folder | `resume`, `delivery`, `entrega`, `Resume/<ID_Task>/` |
| Resume (work) | **Homonym**: continuing a paused feature from `state.md` and git | `resume work`, `retomar`, `validate_constitution.py --resuming` |
| Scope (sizing) | Small, Medium, Large, Complex | `SCOPES`, `stats.py scope` |
| Scope (documentation) | **Homonym**: the stage where packages are selected | `stats.py mark scope` |
| Profile | full, quick (compact), docs | `PROFILES`, `**Profile**` |
| Compact flow | Four-stage flow for small changes | `quick`, `compact`, `compacto` |
| Lane (triage) | Direct, Compact or Full path for a code-changing request | router Triage |
| Lane (multi-system) | **Homonym**: one repository of a parallel execution, with its own dashboard | `stats.py lanes` (`raias`) |
| Custom agent | A company's extra agent run after the exit gate of Execute, Validation or Delivery | `custom_agents` |
| Guardrails | A company's rules agent applied in every stage, checked after each stage | `guardrails`, `[guardrail]` |
| Lesson / signal | Grounded learning from a verification signal; candidate, confirmed or quarantined | `L-NNN`, `lessons.json`, `SIGNALS` |
| Decision entry | A recorded question and its decision, kind gap or flow | `D-NN`, `questions.jsonl` (former `perguntas.jsonl`) |
| Project decision | Architecture/design decision of the project | `AD-NNN` in `state.md` |
| Package | One documentation deliverable (D1-D12, T1-T8, S1, S2) | `docs_catalog.json` |
| Mode (documentation) | as-is, to-be (plus sync, publish, status as flow actions) | `MODES`, `--mode` |
| Staleness | A documentation package whose sources changed since its stamp | `sync-plan`, `.sources.json` |
| Approval (documentation) | **Homonym**: `status: approved` of a package | `jarvis_docs.py approve` |
| Approval (unattended) | **Homonym**: a named approver's OK on a card, with the reference of the message | `approval.json`, `card_ready.py` |
| Stop marker | Reason a card stopped for a person | `stop`, `<!-- stop:... -->` |
| JEV | External decision model (TypeSafe "System One") used for routine decisions | `jev.py`, `jev_decide.py`, `TYPESAFE_API_KEY` |
| Action | What to do with a JEV answer: act, hint, defer, shadow, unavailable | `action_for` |
| Shadow mode | JEV answers are only recorded, for calibration | `jev.shadow`, `JARVIS_JEV_SHADOW` |
| Session / flow (statistics) | Tool session; execution × feature as shown on the dashboard | `sessions/<sid>.*`, `statistics.json` |
| Code graph | Index that locates code; never evidence | `code_graph.py`, `.code-graph.json` |
| RTK | External proxy that summarizes shell output to save tokens | `rtk_bridge.py`, `rtk.enabled` |

## Open questions

| Question | Where it came from |
| --- | --- |
| What does "reduced mode" of an unattended feature mean exactly for the result? The code merges a `reduced` list of features per stage, and the wanted capabilities are listed per stage, but the user-visible consequence was not traced | `scripts/sdlc_run.py:91-95`, `scripts/sdlc_run.py:502`, `skills/jarvis-sdlc/SKILL.md:44` |
| Which store is authoritative for project-level decisions: `AD-NNN` in `state.md` or the per-feature decisions log? Both record decisions, and no code reconciles them | `scripts/jarvis_paths.py:15`, `scripts/decisions_log.py:7-10` |
| Cost is computed only for Claude models (the price table has no other vendor). Is the cost of Codex or Copilot executions meant to stay unknown? | `scripts/stats.py:275-295`, `scripts/agent_driver.py:61` |
| Quarantined lessons are kept "for review by the maintainer", but no command reviews or removes them. Who curates them, and when? | `scripts/lessons.py:232`, `scripts/lessons.py:400-415` |
| Who sets the To-Be service status (`planned`, `in-progress`, `delivered`) as services are delivered, and does it feed the migration status in T8 automatically? | `scripts/jarvis_docs.py:82`, `scripts/jarvis_docs.py:46` |
| The compact flow runs the "same verifiers as the flow" for at most 2 rounds. Is that limit enforced by a gate, or only by the reference? | `skills/jarvis-dev/references/quick.md:9-10`, `scripts/validate_validation.py:74` |
