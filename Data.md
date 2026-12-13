# Data - jarvis

## Database schema

Jarvis IA has no database: no SQL engine, no DDL, no migrations and no ORM. Every piece of state is a file (JSON, JSONL, Markdown with front matter or a lock file) written with the Python standard library (see Codebase and dependencies, "Persisted data", PD-001 to PD-012; `scripts/stats.py:567-605`, `scripts/jarvis_paths.py:11-45`). The schema is therefore the structure of each file, defined in the code that writes it. There is no migration tool: files carry an explicit `schema`/`versao` number in at least five places (the two others are the Constitution source record, `scripts/validate_constitution.py:322`, and the statistics files, `scripts/stats.py:112`); the three described here are (lessons store, code graph index, sdlc `result.json`) and the rest is tolerant reading with defaults. The "tables" below are the persisted files, grouped by store.

| Store (schema) | Count | Where the structure is defined |
| --- | --- | --- |
| Configuration | 1 file type (`jarvis.config.json`) | `setups/config_template.py:119-168` |
| Feature artifacts (per company/project) | 9 file types under `Plan/`, `Resume/`, `Constitution/`, project root | `scripts/jarvis_paths.py:11-45`, `scripts/jarvis_paths.py:117-125` |
| Statistics store | 13 file types | `scripts/stats.py:9-18`, `scripts/stats.py:802-811` |
| jarvis-sdlc card state | 7 file types | `scripts/sdlc_result.py:5-13`, `scripts/sdlc_result.py:38-42` |
| jarvis-docs | 7 file types | `scripts/jarvis_docs.py:9-24`, `scripts/publish_docs.py:66`, `scripts/publish_docs.py:615-616` |
| Central dashboard | 2 file types | `scripts/sdlc_dashboard.py:22-23`, `scripts/sdlc_dashboard.py:96-97` |
| Slack bridge | 1 file type | `setups/slack/bridge.py:171-197` |
| Code graph | 1 file type | `scripts/code_graph.py:446-461` |

### File inventory ("tables")

| File | Format | Location | Definition (`path:line`) |
| --- | --- | --- | --- |
| `jarvis.config.json` | JSON | first existing of the explicit path, the path in `JARVIS_CONFIG`, `~/.jarvis/config.json` | `scripts/jarvis_company.py:112-128`, `setups/config_template.py:119-168` |
| `<base>/[<Group>/]<Project>/state.md` | Markdown | project root of the artifacts | `scripts/jarvis_paths.py:15` |
| `lessons.json`, `lessons.md` | JSON (canonical) + rendered Markdown | project root of the artifacts | `scripts/lessons.py:78-87`, `scripts/lessons.py:100-103`, `scripts/lessons.py:111-119` |
| `Constitution/{guidelines,business,architecture}.md`, `Constitution/jira/<key>.md` | Markdown | `Constitution/` | `scripts/jarvis_paths.py:18-22` |
| `Constitution/.sources.json` (legacy `.fontes.json`) | JSON manifest | `Constitution/` | `scripts/validate_constitution.py:159-160`, `scripts/validate_constitution.py:320-332` |
| `Plan/<ID_Task>/{spec,clarify,context,plan,tasks,validation,final-validation}[_vN].md` | Markdown | `Plan/<ID_Task>/` | `scripts/jarvis_paths.py:118-125` |
| `Plan/<ID_Task>/executions.json` (legacy `execucoes.json`) | JSON | `Plan/<ID_Task>/` | `scripts/jarvis_paths.py:117`, `scripts/jarvis_paths.py:367-373`, `scripts/jarvis_paths.py:390-417` |
| `Plan/<ID_Task>/questions.jsonl` (legacy `perguntas.jsonl`) | JSONL | `Plan/<ID_Task>/` | `scripts/decisions_log.py:200-226` |
| `Plan/<ID_Task>/gate-log.jsonl` | JSONL | `Plan/<ID_Task>/` | `scripts/run_gate.py:114`, `scripts/run_gate.py:439-448`, `scripts/run_gate.py:653-664`, `scripts/run_gate.py:705-708` |
| `Resume/<ID_Task>/{pull-request,qa-tests,decisions}[_vN].md` | Markdown | `Resume/<ID_Task>/` | `scripts/jarvis_paths.py:122-123` |
| `Resume/<ID_Task>/statistics[_vN].{md,json}` | Markdown + JSON | `Resume/<ID_Task>/` | `scripts/stats.py:20-22`, `scripts/stats.py:3681` |
| `<stats>/sessions/<sid>.events.jsonl` | JSONL | statistics store | `scripts/stats.py:11`, `scripts/stats.py:823-825` |
| `<stats>/sessions/<sid>.json` | JSON | statistics store | `scripts/stats.py:4238-4243` |
| `<stats>/sessions/<sid>[.<Project>.<ID_Task>[.vN]].statistics.json`, `<sid>.orquestracao.<ex>.statistics.json` | JSON | statistics store | `scripts/stats.py:829-843` |
| `<stats>/tasks/<Company>/<Project>/<ID_Task>.json` | JSON index | statistics store | `scripts/stats.py:988-1004` |
| `<stats>/cache/<hash>.json` | JSON | statistics store | `scripts/stats.py:848-849` |
| `<stats>/history.json` | JSON array (max 200) | statistics store | `scripts/stats.py:3316-3331` |
| `<stats>/resumo/<company>.json` | JSON | statistics store | `scripts/stats.py:2334-2339` |
| `<stats>/router/router.jsonl` | JSONL | statistics store | `scripts/stats.py:2482-2501` |
| `<stats>/dashboard.json`, `dashboard.starting`, `dashboard.log`, `errors.log` | JSON / text | statistics store | `scripts/stats.py:810-811`, `scripts/stats.py:5108-5119`, `scripts/stats_dashboard.py:417` |
| `<stats>/rtk-live.json`, `<stats>/llm-prices.json` | JSON | statistics store | `scripts/stats.py:273`, `scripts/stats.py:4754-4755` |
| `<stats>/jev-cache/<digest>.json` | JSON | statistics store | `scripts/jev.py:141-144`, `scripts/jev.py:171-176` |
| `<stats>/locks/<digest>.lock` | lock file | statistics store | `scripts/stats.py:608-624`, `scripts/stats.py:845-846` |
| `<Constitution>/.code-graph.json` or `<tmp>/jarvis-code-graph/<digest>.json` | JSON (compact) | Constitution folder, or temp dir | `scripts/code_graph.py:59`, `scripts/code_graph.py:403-421`, `scripts/code_graph.py:446-457` |
| `Plan/<ID_Task>/sdlc/{result,stage,approval,slack}.json`, `{events,answers}.jsonl`, `run.lock` | JSON / JSONL / lock | card folder | `scripts/sdlc_result.py:38-42`, `scripts/slack_notify.py:45`, `scripts/sdlc_run.py:799-801` |
| `<lock-dir>/<name>.lock` or git refs `refs/jarvis-sdlc/<name>` (credential locks) | lock file / git ref | runner | `scripts/agent_pool.py:100-125`, `scripts/agent_pool.py:150-155` |
| `<docs.dir>/<Group or Company>/<Project>/{as-is,to-be}/runs.json`, `.sources.json`, `publish.json`, `<slug>_vN.md`, `published/`, `assets/` | JSON / Markdown | documentation directory | `scripts/jarvis_docs.py:9-24`, `scripts/jarvis_docs.py:76-78` |
| `Plan/docs-<mode>/{docs.json,tasks.md}`, `.confluence-plan/plan.json` | JSON / Markdown | artifacts / documentation directory | `scripts/jarvis_docs.py:453-457`, `scripts/jarvis_docs.py:510-520`, `scripts/publish_docs.py:615-616` |
| `<data>/<company>/sdlc/<KEY>.json`, `<data>/<company>/stats/<sha1>.json` | JSON | central dashboard data volume | `scripts/sdlc_dashboard.py:96-97`, `setups/dashboard/Dockerfile:9` |
| `bridge-state.json` | JSON object | next to the bridge configuration | `setups/slack/bridge.py:171-197`, `setups/slack/bridge.py:395` |
| `scripts/docs_catalog.json` | JSON (read-only, versioned in the repository) | `scripts/` | `scripts/jarvis_docs.py:75`, `scripts/jarvis_docs.py:94-98` |

Paths of the statistics store: `JARVIS_STATS_DIR`, else `stats.dir` of the configuration, else `<artifacts>/.stats` (`scripts/jarvis_paths.py:587-591`, `scripts/stats.py:795-804`).

## Entity-relationship diagram

The logical model has five groups of entities joined by string keys (no foreign key is enforced): the configuration (company), the feature artifacts (project and ID_Task), the statistics (session, execution, feature index), the jarvis-sdlc card, and the documentation runs. The keys that tie them: company id, project name, `ID_Task` (Jira key or kebab-case slug, `scripts/jarvis_paths.py:60-61`), session id `sid`, execution id `ex` = `<sid>#<k>` and its number `n`, card key, documentation run number.

![Entity-relationship diagram](assets/er-diagram.png)

### Structured description for the diagram

Entities (PK = identifying key, FK = reference by value, not enforced):

- **Company** (`companies[]` of the configuration): `id` PK, `name`, `group`, `language`, `artifacts{dir, projects_root}`, `jira{enabled, base_url, email, token, store_token}`, `jev{...}`, `custom_agents{execute, validation, delivery}`, `guardrails`, `sdlc{...}` (`setups/config_template.py:87-117`).
- **Configuration** (root of `jarvis.config.json`): `install`, `artifacts`, `stats`, `language`, `docs`, `rtk`, `jev`, `agents`, `dashboard`, `companies[]` (`setups/config_template.py:119-168`).
- **Project**: folder `[<Group>/]<Project>` in the artifacts base; `Project` = repository folder name or `--project` (`scripts/jarvis_paths.py:44-46`); owns `state.md`, `lessons.json`.
- **Feature** (`ID_Task`): PK (Project, ID_Task); folders `Plan/<ID_Task>` and `Resume/<ID_Task>`.
- **Execution record** (`executions.json`): PK (ID_Task, `n`); fields `n`, `ex`, `sid`, `inicio`, `inicio_ts` (`scripts/jarvis_paths.py:409-410`).
- **Feature document** (`spec`, `clarify`, `context`, `plan`, `tasks`, `validation`, `final-validation`, `pull-request`, `qa-tests`, `decisions`): file `<name>_vN.md`, `N` = Execution record `n` (`scripts/jarvis_paths.py:113-125`).
- **Decision entry** (`questions.jsonl`): `id` D-NN PK per feature, `ts`, `stage`, `kind`, `by`, `context`, `question`, `options[]`, `recommended`, `decision` (`scripts/decisions_log.py:206-220`).
- **Gate record** (`gate-log.jsonl`): `ts`, `feature` (FK ID_Task), `level`, `command`, `task`, `stage`, `head`, `tree`, `exit`, `tests_*`, `runner`, `duration_s`, `result`, `execucao` (FK n) (`scripts/run_gate.py:653-664`, `scripts/run_gate.py:705-707`).
- **Lesson** (`lessons.json`): `id` L-NNN PK per project, `key`, `text`, `signal`, `scope`, `status`, `features[]` (FK ID_Task), `recurrence`, `harmful`, `evidence[]`, `created`, `last_seen` (`scripts/lessons.py:353-367`).
- **Session state** (`sessions/<sid>.json`): `sid` PK, `tp`, `cwd`, `project`, `project_dir`, `task`, `tk`, `ex`, `n`, `company`, `tool`, `created` (`scripts/stats.py:4242-4243`, `scripts/stats.py:5035-5046`).
- **Event** (`sessions/<sid>.events.jsonl`): `t` type, `ts`, `sid`, `ex`, `tk` (FK feature key `<Project>/<ID_Task>`), plus per-type fields (`scripts/stats.py:5237-5306`).
- **Flow statistics** (`<sid>.<Project>.<ID_Task>.vN.statistics.json`): key `<Project>/<ID_Task>#vN` (`scripts/stats.py:837-839`, `scripts/stats.py:895`).
- **Feature index** (`tasks/<Company>/<Project>/<ID_Task>.json`): `project`, `project_dir`, `task`, `company`, `execucoes{ex: {sid, n, ts}}`, `sessions{sid: ts}` (`scripts/stats.py:998-1003`).
- **History entry** (`history.json`): PK (project, task); `scope`, `profile`, `finished`, `stages{}`, `tasks_total`, `per_task_s`, `active_s`, `tokens`, `cost_usd` (`scripts/stats.py:3321-3328`).
- **Feature aggregate** (`Resume/<ID_Task>/statistics.json`): `aggregate: true` (`scripts/stats.py:22`, `scripts/stats.py:3681`).
- **Card** (`Plan/<ID_Task>/sdlc/result.json`): `key` PK, `company` FK, `tool`, `status`, `command`, `stage`, `started_at`, `updated_at`, `stages[]`, `question`, `error`, `stop`, `limit` (`scripts/sdlc_result.py:64-67`).
- **Card stage** (in `stages[]`): `name`, `status`, `attempts`, `tool`, `seconds`, `reduced`, `gate`, `summary`, `usage` (`scripts/sdlc_result.py:87-90`).
- **Card event** (`events.jsonl`), **Card answer** (`answers.jsonl`), **Approval** (`approval.json`: `key`, `approver`, `reference`, `at`), **Slack thread** (`slack.json`: `channel`, `ts`) (`scripts/sdlc_run.py:722-723`, `scripts/sdlc_run.py:736-742`, `scripts/slack_notify.py:124-128`).
- **Bridge thread map** (`bridge-state.json`): key `<channel>/<ts>` -> card key (`setups/slack/bridge.py:185-197`).
- **Central card** (`<data>/<company>/sdlc/<KEY>.json`): `key`, `company`, `project`, `result`, `events[]` (max 200), `received`. **Central flow** (`.../stats/<sha1(key)>.json`): `key`, `company`, `snapshot`, `received` (`scripts/sdlc_dashboard.py:141-160`).
- **Docs run** (`runs.json`): `runs[]` {`n`, `started`, `finished`, `commit`, `pinned`}, `open` (`scripts/jarvis_docs.py:300-301`, `scripts/jarvis_docs.py:360-371`).
- **Docs source stamp** (`.sources.json`): per package key {`commit`, `stamped_at`, `files{path: hash}`, `norm`, `pinned`} (`scripts/jarvis_docs.py:799-805`).
- **Publish record** (`publish.json`): `local{published_at, dir, documents{}}`, `confluence{"<site>|<space>": {<package key>: {id, title, hash, url}}}` (`scripts/publish_docs.py:489-491`, `scripts/publish_docs.py:681-683`).
- **Confluence plan** (`plan.json`): `mode`, `site`, `space`, `parent_id`, `parent`, `created_at`, `pages[]` (`scripts/publish_docs.py:666-668`).
- **Code graph index**: `versao`, `raiz`, `aux[]`, `arquivos{path: record}` (`scripts/code_graph.py:456-457`).

Relationships (multiplicity):

- Configuration 1 -> N Company (`companies[]`, `setups/config_template.py:167`).
- Company 1 -> N Project (artifacts folder, group) (`scripts/jarvis_paths.py:48-58`).
- Project 1 -> N Feature (`Plan/<ID_Task>`) (`scripts/jarvis_paths.py:23-24`).
- Project 1 -> 0..1 Lessons store; Lesson N -> N Feature (`features[]`) (`scripts/lessons.py:360-361`).
- Feature 1 -> N Execution record (`n`); Execution record 1 -> N Feature document version (`_vN`) (`scripts/jarvis_paths.py:113-116`).
- Feature 1 -> N Decision entry; Feature 1 -> N Gate record (`scripts/decisions_log.py:200-208`, `scripts/run_gate.py:600`).
- Session 1 -> N Event; Session 1 -> N Execution (`ex` = `<sid>#<k>`); Execution N -> 1 Feature through `bind` (`scripts/stats.py:5045-5048`).
- Feature index 1 -> N Execution (key `ex`); Flow statistics = Execution x Feature (1 file each) (`scripts/stats.py:866-875`).
- Feature 1 -> 0..1 Feature aggregate; Feature 0..1 -> 1 History entry (one per project and task, replaced on rewrite) (`scripts/stats.py:3329-3331`).
- Company 1 -> N Card (`<KEY>`), Card 1 -> N Card stage, Card event, Card answer; Card 1 -> 0..1 Approval and 0..1 Slack thread (`scripts/sdlc_result.py:7-13`).
- Card 1 -> 0..1 Central card; Flow statistics 0..1 -> 1 Central flow (`scripts/dashboard_client.py:92-97`).
- Slack thread 1 -> 1 Card via Bridge thread map (`setups/slack/bridge.py:185-197`).
- Project 1 -> N Docs run per mode (`as-is`, `to-be`); Docs run 1 -> N documents (`<slug>_vN.md`); Docs source stamp 1 -> 1 per document; Publish record 1 -> N pages (`scripts/jarvis_docs.py:9-24`).

## Data dictionary

Meaning of the files and of every field whose meaning is not obvious. Allowed values come from the code. Sensitivity classes: **credential** (token, API key), **personal** (e-mail, approver name, free text typed by a person), **internal text** (prompts, decisions, spec content). No values are reproduced here.

### Configuration (`jarvis.config.json`, PD-001)

Purpose: single usage configuration read by every script; written only by `setups/setup.py` (`save_config`), which completes missing properties with `null` and never changes an existing value (`setups/setup.py:208-221`, `setups/config_template.py:188-203`). Convention: `null` = not filled (code default), `""` = deliberately empty, `{}` = free block (`setups/config_template.py:11-15`).

| Field | Meaning and allowed values | Sensitivity | Evidence |
| --- | --- | --- | --- |
| `install.{enabled,target,scope,project_dir,mode,codex_hooks}` | install target `claude\|copilot\|codex\|all`, scope `user\|project`, mode (null = links), codex hooks `all\|stats\|none` | none | `setups/config_template.py:120-127` |
| `artifacts.{enabled,dir,projects_root}` | default artifacts directory and the root used to derive the company group | none | `setups/config_template.py:128-132` |
| `stats.dir` | statistics directory; `""` = `<artifacts>/.stats` | none | `setups/config_template.py:133-135` |
| `language` | artifact language, null = `en` | none | `setups/config_template.py:136` |
| `docs.{dir,repo_copy{enabled,path}}` | jarvis-docs directory and optional copy into the repository | none | `setups/config_template.py:137-143` |
| `rtk.{enabled,exclude,skip_permission_modes}` | command-proxy switch, commands never proxied, permission modes where the hook does not rewrite (null = `["auto"]`) | none | `setups/config_template.py:144-150` |
| `jev` (root and per company): `enabled`, `api_key`, `store_key`, `model`, `shadow`, `base_url`, `timeout_s`, `thresholds{}` | JEV decision service; `api_key` is kept only when `store_key` is true, otherwise it lives in an environment variable; `thresholds` maps a decision to `{act, hint}` | `api_key`: credential | `setups/config_template.py:33-42` |
| `agents.{default,order,wait_s,cooldown_s,tools{claude,codex,copilot}}` | LLM tools of jarvis-sdlc; each tool has `command`, `args`, `credentials[]`, `api_key`, `credential_env`, `api_key_env`, `timeout_s`, `models{}` | `credentials`, `api_key`: credential | `setups/config_template.py:45-55`, `setups/config_template.py:152-162` |
| `dashboard.{url,token}` | central dashboard address and write token | `token`: credential | `setups/config_template.py:163-166` |
| `companies[].id`, `name`, `group`, `language` | company identity, artifacts subfolder, language override | none | `setups/config_template.py:88-91` |
| `companies[].artifacts.{dir,projects_root}` | company artifacts directory and repositories root | none | `setups/config_template.py:92-95` |
| `companies[].jira.{enabled,base_url,email,token,store_token}` | Atlassian access; `token` stored only when `store_token` is true | `email`: personal; `token`: credential | `setups/config_template.py:96-102` |
| `companies[].custom_agents.{execute,validation,delivery}` | path of one extra agent file run after that jarvis-dev stage | none | `setups/config_template.py:107-111` |
| `companies[].guardrails` | path of the guardrails agent; its check returns PASS, WARN or FAIL (FAIL becomes a question, never a gate) | none | `setups/config_template.py:112-115` |
| `companies[].sdlc.{enabled,approvers,attempts,artifacts_repo,branch}` | unattended flow switch, names or ids allowed to approve, attempts per stage (null = 3), artifacts git repository, branch pattern (null = `feature/{key}`) | `approvers`: personal | `setups/config_template.py:57-62` |
| `companies[].sdlc.pr.{enabled,base,draft,token}` | pull-request opening | `token`: credential | `setups/config_template.py:63-68` |
| `companies[].sdlc.slack.{channel,token,webhook}` | start and end messages | `token`, `webhook`: credential | `setups/config_template.py:69-73` |
| `companies[].sdlc.review.{max_rounds,blocking}` | review rounds (null = 3) and levels that send the PR back (null = `["High"]`) | none | `setups/config_template.py:74-77` |
| `companies[].sdlc.jira_status.{approved,in_progress,in_review,blocked,done}` | status names of the company board used for transitions | none | `setups/config_template.py:78-84` |

### Feature artifacts (PD-002)

| File | Business meaning | Key fields | Evidence |
| --- | --- | --- | --- |
| `state.md` | project decisions (AD-NNN) and handoff | free Markdown | `scripts/jarvis_paths.py:15` |
| `Constitution/*.md` | project guidelines, business and architecture context; `jira/<key>.md` holds the Jira card text | free Markdown; stamped with hashes in `.sources.json` (`documentos{name: {fontes_hash, carimbado_em, arquivos{}}}`, `versao`) | `scripts/jarvis_paths.py:18-22`, `scripts/validate_constitution.py:320-332` |
| `spec.md`, `clarify.md`, `context.md`, `plan.md`, `tasks.md` | feature specification, open questions, collected context, technical plan, task list with commit hashes; header carries a **Status** (Draft/Approved, see template) | status values are fixed by `scripts/labels/` | `scripts/jarvis_paths.py:118-121`, `skills/jarvis-dev/references/plan-template.md:9-15` |
| `validation.md`, `final-validation.md` | Verifier report and Validation-stage report | free Markdown | `scripts/jarvis_paths.py:120-121` |
| `pull-request.md`, `qa-tests.md`, `decisions.md` | Delivery documents | `decisions.md` is rendered from `questions.jsonl` | `scripts/jarvis_paths.py:122-123`, `scripts/decisions_log.py:37-39` |
| `executions.json` | one entry per invocation of the skill on the feature; `n` is the `_vN` suffix of the documents | `task`, `execucoes[]{n, ex, sid, inicio, inicio_ts}` | `scripts/jarvis_paths.py:405-410` |
| `questions.jsonl` | question and decision log | `id` D-NN; `kind` `gap` (decision for lack of information) or `flow` (flow question); `by` `user`, `assumption` or `automatic` (Portuguese aliases read); `options` list; `recommended`; `decision` | `scripts/decisions_log.py:14-26`, `scripts/decisions_log.py:206-220` |
| `gate-log.jsonl` | append-only log of each gate run | `level` one of `check`, `quick`, `full`, `build`, `sensor`; `stage` one of `execute`, `verifier`, `validation`; `result` `PASS`, `FAIL` or `n/d`; `tree` = source-tree state (basis of the per-tree cache); `cached`/`cached_from` when a previous PASS was reused; `allow_decrease` reason when the test count was allowed to drop; `timeout` true when interrupted; `execucao` execution number | `scripts/run_gate.py:109-110`, `scripts/run_gate.py:653-664`, `scripts/run_gate.py:672-679`, `scripts/run_gate.py:705-707`, `scripts/run_gate.py:439-448` |
| `lessons.json` | machine-owned lessons store | root: `schema`, `promote_threshold` (2), `window_days` (45), `quarantine_threshold` (2), `next_id`, `lessons[]`. Lesson `signal` one of `ac_gap`, `surviving_mutant`, `spec_precision_gap`, `spec_deviation`, `gate_fail`, `review_finding`, `business_gap`; `status` `candidate`, `confirmed` or `quarantined`; `recurrence` = number of distinct features; `harmful` = times a confirmed lesson failed when applied | `scripts/lessons.py:60-70`, `scripts/lessons.py:72`, `scripts/lessons.py:93-119`, `scripts/lessons.py:353-367`, `scripts/lessons.py:339-340` |
| `statistics.md/.json`, `statistics_vN.*` | readable and JSON statistics of the feature (aggregate) and of one execution; do not edit by hand | see Statistics below | `scripts/stats.py:20-22`, `scripts/stats.py:896-897` |

Versioning rule: a document is written as `<name>_vN.md` the first time execution N creates or changes it; earlier versions are never edited; a file without suffix counts as version 0; former Portuguese file names are still read (`scripts/jarvis_paths.py:113-116`, `scripts/jarvis_paths.py:131-133`). Sensitivity: `spec`, `plan`, `decisions`, `questions.jsonl` and `state.md` are internal text and may contain business information; the decision log rule says never to record a secret or personal data (`scripts/decisions_log.py:42-43`).

### Statistics store (PD-003, PD-004, PD-012)

| File | Meaning | Key fields | Sensitivity | Evidence |
| --- | --- | --- | --- | --- |
| `sessions/<sid>.json` | state of one tool session | `sid`, `tp` (transcript path), `cwd`, `project`, `project_dir`, `task`, `tk` (`<Project>/<ID_Task>`), `tk_dir`, `ex`, `n`, `company`, `group`, `tool` (`codex` when set), `inv`, `raias` (lanes), `created`, `last_tool`, `last_consolidate` | local paths | `scripts/stats.py:4242-4243`, `scripts/stats.py:4228-4234`, `scripts/stats.py:4720-4730` |
| `sessions/<sid>.events.jsonl` | every hook or manual event of the session; types seen: `session`, `skill`, `tool`, `ask`, `answer`, `permission`, `prompt`, `stop`, `sub_start`, `sub_stop`, `bind`, `mark`, `scope`, `profile`, `execucao`, `user_prompt`, `prompt_summary`, `custom_agent`, `guardrail`, `raias`, `rtk`, plus derived `commit` and `gate` | `t`, `ts`, `sid`, `ex`, `tk` and type-specific fields. The code states it records numbers, stage names and commands of this skill's scripts, never transcript content nor code; the typed prompt of the user is stored with secrets masked | `user_prompt` text: personal/internal text | `scripts/stats.py:53-56`, `scripts/stats.py:4987-4993`, `scripts/stats.py:5237-5306`, `scripts/stats.py:5045-5046`, `scripts/stats.py:5531-5631` |
| `sessions/*.statistics.json` | consolidated flow: `status` (done / in progress), `live`, `current_stage`, `scope`, `profile` (`full`, `quick`, `docs`), `totals{started, ended, active_s, waiting_s, wall_s, tokens, cost}`, `stages[]`, `execute`, `subagents[]`, `gates[]`, `models[]`, `agents_used`, `artifacts[]`, `forecast`, `progress`, `jev`, `rtk`, `custom_agents`, `guardrails`, `multi` | token counts and cost estimates, no content | `scripts/stats.py:3095-3160`, `scripts/stats.py:3161-3163`, `scripts/stats.py:3166-3167` |
| `tasks/<Company>/<Project>/<ID_Task>.json` | which executions/sessions went through a feature; company `sem-empresa` when none | see ER section | none | `scripts/stats.py:988-1004` |
| `history.json` | finished features, basis of the forecast; keeps the last 200; one entry per project and task | see ER section | none | `scripts/stats.py:3316-3331` |
| `cache/<sha1 of transcript path>.json` | incremental read position of each transcript | internal | none | `scripts/stats.py:848-849` |
| `resumo/<company>.json` | general summary of a company, generated on command | aggregated | none | `scripts/stats.py:2334-2339` |
| `router/router.jsonl` | decisions of the `/jarvis` router (`jev` event of the root block); the dashboard shows the last 30 days and the last 40 decisions | `ts`, `sid` and the event fields | internal | `scripts/stats.py:2482-2501` |
| `dashboard.json` | PID, port, URL and start time of the single local dashboard process | `pid`, `port`, `url`, `started` | none | `scripts/stats_dashboard.py:417`, `scripts/stats.py:5087-5091` |
| `rtk-live.json` | 60-second cache of the live RTK gain reading | `ts` + snapshot | none | `scripts/stats.py:4754-4755`, `scripts/stats.py:4792-4797` |
| `llm-prices.json` | optional user file that overrides or extends the built-in price table | model -> prices | none | `scripts/stats.py:269-273`, `scripts/stats.py:309-312` |
| `jev-cache/<sha256 prefix>.json` | cached JEV answers keyed by the canonical request (`answers` object) | `answers` | the cached request holds the decision state sent to an external API: internal text | `scripts/jev.py:141-144`, `scripts/jev.py:169-180` |
| `errors.log`, `dashboard.log` | text logs; statistics errors never break the skill | text | local paths | `scripts/stats.py:851-857` |

Execution identity: an execution `ex` = `<sid>#<k>` is opened by `stats.py start` or by the hooks; the flow key is `<Project>/<ID_Task>#v<N>`; flows older than executions (no `ex`) keep the session x feature key `<Project>/<ID_Task>#<sid>` (`scripts/stats.py:24-32`, `scripts/stats.py:866-875`).

### jarvis-sdlc card state (PD-008)

| File | Meaning | Key fields and allowed values | Sensitivity | Evidence |
| --- | --- | --- | --- | --- |
| `result.json` | state of a card, written only by the orchestrator | `status` `RUNNING`, `NEEDS_INPUT`, `AWAITING_APPROVAL`, `FAILED`, `DONE`; `schema` 1; `limit` true when no credential is left; exit codes 0 DONE, 10 NEEDS_INPUT, 11 AWAITING_APPROVAL, 12 limit, 1 FAILED | internal text | `scripts/sdlc_result.py:7-13`, `scripts/sdlc_result.py:30`, `scripts/sdlc_result.py:36-50`, `scripts/sdlc_result.py:64-67` |
| `stage.json` | tool-neutral output of one stage written by the LLM tool | `status` `done`, `needs_input`, `failed`; `summary`; `skipped`; `question{text, options[], stop}`; `error` | internal text | `scripts/sdlc_result.py:16-22`, `scripts/sdlc_result.py:46` |
| `events.jsonl` | event log of the card (`approved`, `jira`, `jira_error`, `slack`, `slack_error`, `pr_comment`, `pr_comment_error`) | `event`, `at`, details | internal | `scripts/sdlc_run.py:312-315`, `scripts/sdlc_run.py:355-356`, `scripts/sdlc_run.py:861-863`, `scripts/sdlc_run.py:929-931` |
| `answers.jsonl` | human answers to stage questions | `stage`, `question`, `stop`, `text`, `by`, `at` | `by`, `text`: personal | `scripts/sdlc_run.py:722-723` |
| `approval.json` | the approval that opens the development; checked against `sdlc.approvers` | `key`, `approver`, `reference` (the OK message), `at` | `approver`: personal | `scripts/sdlc_run.py:736-742`, `scripts/card_ready.py:9-12`, `scripts/card_ready.py:120-123` |
| `slack.json` | thread of the card (first message opens it) | `channel`, `ts` | none | `scripts/slack_notify.py:11-13`, `scripts/slack_notify.py:124-128` |
| `run.lock` | one orchestrator per card; holds PID and time; never published | text | none | `scripts/sdlc_run.py:799-812`, `scripts/artifacts_sync.py:15`, `scripts/artifacts_sync.py:34` |

### jarvis-docs files (PD-009)

| File | Meaning | Key fields | Evidence |
| --- | --- | --- | --- |
| `runs.json` | runs of a mode | `runs[]{n, started, finished, commit, pinned}`, `open` (number of the open run or null); `pinned` = the run reads the code at a fixed commit | `scripts/jarvis_docs.py:300-301`, `scripts/jarvis_docs.py:360-371` |
| `.sources.json` | staleness basis: commit and hash per cited file, per package (and service) | `commit`, `stamped_at`, `files{}`, `norm`, `pinned` | `scripts/jarvis_docs.py:78`, `scripts/jarvis_docs.py:799-805` |
| `<slug>_vN.md` | one document per package; front matter `package`, `mode`, `language`, `status` (`draft` or `approved`), `generated_at`, `updated_at`, `source_commit`, `approved_by`, `approved_at` | | `scripts/jarvis_docs.py:80`, `scripts/jarvis_docs.py:798`, `scripts/jarvis_docs.py:1129` |
| `publish.json` | where each package was published | `local{published_at, dir, documents{}}`; `confluence{"<site>\|<space>": {<key>: {id, title, hash, url}}}` | `scripts/publish_docs.py:489-491`, `scripts/publish_docs.py:681-683` |
| `.confluence-plan/plan.json` | pages the Atlassian MCP has to publish | `mode`, `site`, `space`, `parent_id`, `parent`, `created_at`, `pages[]{key, title, parent, action (create/update/unchanged), page_id, markdown_file, storage_file, attachments}` | `scripts/publish_docs.py:615`, `scripts/publish_docs.py:658-668` |
| `Plan/docs-<mode>/docs.json` | pointer used by the statistics to find the documents | `mode`, `dir`, `project_dir`, `language` | `scripts/jarvis_docs.py:510-520` |
| `Plan/docs-<mode>/tasks_vN.md` | the Tasks stage of a run: one task per package with two boxes (opened, stamped) | Markdown | `scripts/jarvis_docs.py:453-459` |
| `scripts/docs_catalog.json` | catalog of 22 packages D1-D12, T1-T8, S1, S2 (read-only, in the repository) | `packages[]{id, mode, slug, title, sections[]}` | `scripts/docs_catalog.json:9-227`, `scripts/jarvis_docs.py:94-98` |

Sensitivity: `publish.json` and `plan.json` hold the Atlassian site, space and page ids, not credentials; Confluence credentials are read from the company's Jira block at publish time (`scripts/publish_docs.py:503-514`).

### Central dashboard, bridge, code graph

| File | Meaning | Key fields | Sensitivity | Evidence |
| --- | --- | --- | --- | --- |
| `<data>/<company>/sdlc/<KEY>.json` | last snapshot of a card sent by a run | `key`, `company`, `project`, `result` (the card `result.json`), `events` (last 200), `received` | internal | `scripts/sdlc_dashboard.py:141-148` |
| `<data>/<company>/stats/<sha1>.json` | last snapshot of a flow; removed after `--keep-days` (cards are kept) | `key`, `company`, `snapshot`, `received` | internal | `scripts/sdlc_dashboard.py:149-157`, `scripts/sdlc_dashboard.py:162-169` |
| `bridge-state.json` | maps Slack thread `<channel>/<ts>` to a card key; limit 2000 entries, oldest dropped | object | none | `setups/slack/bridge.py:174-197` |
| `.code-graph.json` | index of the repository's symbols, imports, tests and routes | `versao` (1), `raiz`, `aux[]`, `arquivos{path: record}` (each record holds the file size `s` and mtime `m`); reindexes only files whose size or mtime changed | source structure of the analysed repository | `scripts/code_graph.py:62`, `scripts/code_graph.py:446-457`, `scripts/code_graph.py:496-510` |

## Database dependencies

There are no foreign keys, indexes, constraints, triggers, views, stored procedures, synonyms, linked servers or replication: N/A because no database exists (`scripts/stats.py:567-605` and the other writers use only file I/O). The dependencies that play that role are file-level, listed below.

### Referential integrity by convention (instead of foreign keys)

| Link | How it is kept | Evidence |
| --- | --- | --- |
| `_vN` of a document = `n` of an execution | `execution_number` records a new execution with N above every recorded `n` and above the highest `_vN` already on disk, so a version number is never reused | `scripts/jarvis_paths.py:390-417`, `scripts/jarvis_paths.py:376-387` |
| Feature index -> executions | `index_add` writes the execution on `bind` | `scripts/stats.py:5056-5057`, `scripts/stats.py:994-1004` |
| Event -> feature | each event carries `tk`; events before the first `bind` belong to the first feature bound in that execution | `scripts/stats.py:24-32`, `scripts/stats.py:976-983` |
| Gate record -> execution | `execucao` is added only when the execution is already recorded (`create=False`) | `scripts/run_gate.py:439-448` |
| History entry uniqueness | an existing entry of the same project and task is dropped before the new one is appended | `scripts/stats.py:3329-3331` |
| Decision uniqueness | the same question in the same stage updates the existing entry | `scripts/decisions_log.py:213-217` |
| Lesson uniqueness | a key derived from signal and text; recurrence counts distinct features | `scripts/lessons.py:327-329`, `scripts/lessons.py:353-355` |
| Central dashboard keys | company must match an id pattern; card key must match `<LETTERS>-<digits>`; flow file name is the sha1 of the key | `scripts/sdlc_dashboard.py:46-47`, `scripts/sdlc_dashboard.py:137-153` |
| Approvals | approval is valid only if the approver is in `sdlc.approvers`; an empty list approves nobody | `scripts/card_ready.py:9-12`, `scripts/sdlc_run.py:739-742` |
| Cache invalidation | gate result reused only for the same source tree; code graph by size and mtime; JEV cache by request digest | `scripts/run_gate.py:472-481`, `scripts/code_graph.py:496-510`, `scripts/jev.py:169-176` |

### Concurrency control and write safety (locks)

| Mechanism | What it protects | Evidence |
| --- | --- | --- |
| `FileLock` (exclusive file create, stale after 15 s, timeout 2 s) under `<stats>/locks/<sha1 prefix>.lock`, keyed by name (`history`, `index:<path>`, `router`, per-target) | `history.json`, feature index, `router.jsonl`, event files | `scripts/stats.py:608-624`, `scripts/stats.py:845-846`, `scripts/stats.py:3317`, `scripts/stats.py:997`, `scripts/stats.py:2500`, `scripts/stats.py:5054` |
| Atomic replace: write to `<path>.<pid>.tmp`, then `os.replace` (retry on `PermissionError`) | JSON files of the statistics, docs, dashboard, bridge, code graph | `scripts/stats.py:540-572`, `scripts/jarvis_docs.py:263-270`, `scripts/sdlc_dashboard.py:116-122`, `setups/slack/bridge.py:194-197`, `scripts/code_graph.py:451-461` |
| `_DirLock` (`executions.json.lock`, 60 tries, stale 15 s, continues without lock when exhausted) | `executions.json` numbering | `scripts/jarvis_paths.py:337-364`, `scripts/jarvis_paths.py:399` |
| `CardLock` (`run.lock`) | one orchestrator per card | `scripts/sdlc_run.py:799-812` |
| `DirLocks` / `GitRefLocks` (`limit-<id>`, `lock-<id>` names) | credentials of the LLM tools across runners | `scripts/agent_pool.py:100-125`, `scripts/agent_pool.py:150-155`, `scripts/agent_pool.py:227`, `scripts/agent_pool.py:306-307` |
| Hooks are asynchronous and always exit 0 | statistics must not block the skill | `scripts/stats.py:53-56` |
| `dashboard.starting` marker (10 s) | prevents two dashboard processes starting at once | `scripts/stats.py:5108-5114` |
| `session` state merge: a newer execution in the file wins over a stale in-memory copy | `sessions/<sid>.json` written by hooks and manual commands | `scripts/stats.py:4720-4730` |
| Append mode (`"a"`) for JSONL logs | `events.jsonl`, `gate-log.jsonl`, `questions.jsonl` writers (the latter rewrites the whole file) | `scripts/stats.py:599-605`, `scripts/run_gate.py:445-447`, `scripts/decisions_log.py:225-226` |

### File-level shared dependencies

- Files shared between scripts are listed in the Data access map; the rule used for ownership there is "who writes".
- Backward-compatible names: the Portuguese file names (`execucoes.json`, `perguntas.jsonl`, `validacao-final.md`, `testes-qa.md`, `decisoes.md`, `.fontes.json`) are read when present and keep being used until the feature ends (`scripts/jarvis_paths.py:67-70`, `scripts/jarvis_paths.py:134-140`, `scripts/validate_constitution.py:160`).
- Stored keys with Portuguese names are part of the format (`execucoes`, `inicio`, `versao`, `raiz`, `arquivos`, `documentos`, `orquestracao`, `raias`) (`scripts/jarvis_paths.py:371`, `scripts/code_graph.py:456`, `scripts/validate_constitution.py:316`, `scripts/stats.py:843`).
- Artifacts synchronization: with `sdlc.artifacts_repo` the artifacts directory is a git clone shared by runners; `.stats/`, `run.lock` and `.sdlc-locks/` are excluded (`scripts/artifacts_sync.py:7-15`, `scripts/artifacts_sync.py:34-35`).
- Cross-database queries and linked servers: N/A because there is no database; the only cross-store reads are the dashboard reading the statistics store and the artifacts of a feature (`scripts/stats_dashboard.py:10-24`).

## Data access map

Matrix of module x persisted file. R = reads, W = writes, A = appends. All access is through plain file I/O (`open`, `json.load/dump`, `os.replace`) in the standard library; there is no ORM, raw SQL or procedure. "Owner" is the module that writes the file (an inference from the writers below); more than one writer is marked **shared write**.

| File / store | Readers | Writers | Mechanism | Owner (inference) | Evidence |
| --- | --- | --- | --- | --- | --- |
| `jarvis.config.json` | `jarvis_company.py` (all skills and scripts through it), `jarvis_paths.py`, `dashboard_client.py`, `setups/setup.py`, `setups/install.py` | `setups/setup.py` only | `json.load` / `json.dump` | setup | `scripts/jarvis_company.py:112-128`, `scripts/jarvis_paths.py:529-593`, `scripts/dashboard_client.py:47-56`, `setups/setup.py:208-221` |
| `executions.json` | `jarvis_paths.py`, `stats.py` (`bind`), `run_gate.py`, `stats.py` consolidation | `jarvis_paths.execution_number` (called by `stats.py` bind and by `jarvis_docs` runs through `stats.py`) | JSON + dir lock | `jarvis_paths.py` | `scripts/jarvis_paths.py:367-417`, `scripts/stats.py:5038-5041`, `scripts/run_gate.py:441-444` |
| Feature documents `*_vN.md` (Plan/Resume/Constitution) | `validate_*.py`, `stats.py` (artifact list, scope), `jarvis_paths.py` (versions), `check_commit.py`, agents | the LLM agents of the flow (by instruction), `jarvis_paths.py` (`--doc --write` copies the latest version), `validate_constitution.py` (stamp edits the header), `validate_*` header fixes | Markdown text edit | the jarvis-dev flow (agents + `jarvis_paths.py`) | `scripts/jarvis_paths.py:72-76`, `scripts/validate_constitution.py:855-866`, `scripts/stats.py:3141` |
| `Constitution/.sources.json` | `validate_constitution.py` | `validate_constitution.py` | JSON | `validate_constitution.py` | `scripts/validate_constitution.py:320-332` |
| `questions.jsonl` | `decisions_log.py` | `decisions_log.py` | whole-file rewrite on add | `decisions_log.py` | `scripts/decisions_log.py:90-95`, `scripts/decisions_log.py:225-226` |
| `gate-log.jsonl` | `run_gate.py` (cache, test-count baseline), `stats.py` (gate time summary) | `run_gate.py` | append | `run_gate.py` | `scripts/run_gate.py:421-448`, `scripts/stats.py:1987-1992` |
| `lessons.json`, `lessons.md` | `lessons.py` (`list`, `status`) | `lessons.py` | JSON + render | `lessons.py` | `scripts/lessons.py:97-119`, `scripts/lessons.py:240` |
| `sessions/<sid>.json` | `stats.py` (hooks, commands), `stats_dashboard.py`, `jarvis_paths.py` (`current_execution`, `codex_session_for`) | `stats.py` hooks and manual commands (`start`, `bind`, `mark`, `scope`, `profile`, `lanes`) - written by concurrent async hooks | JSON, merge on save | `stats.py` (**concurrent writers**, same module) | `scripts/stats.py:4720-4730`, `scripts/jarvis_paths.py:282-334` |
| `sessions/<sid>.events.jsonl` | `stats.py` consolidation, `stats_dashboard.py` | `stats.py` (hook and manual commands) | append under lock | `stats.py` | `scripts/stats.py:599-605`, `scripts/stats.py:5054-5055`, `scripts/stats_dashboard.py:118-127` |
| `sessions/*.statistics.json`, `Resume/<ID_Task>/statistics*.{md,json}`, `tasks/...json`, `history.json`, `resumo/<company>.json`, `cache/*.json` | `stats.py`, `stats_dashboard.py`, `dashboard_client.py` (snapshot read to forward) | `stats.py` | JSON atomic replace | `stats.py` | `scripts/stats.py:3181-3190`, `scripts/stats.py:3681`, `scripts/stats.py:2339`, `scripts/stats_dashboard.py:238-241`, `scripts/stats_dashboard.py:310` |
| `router/router.jsonl` | `stats.py` (router dashboard) | `stats.py` (`record_router`), called with the `jev` event of the router | append under lock | `stats.py` | `scripts/stats.py:2492-2504` |
| `dashboard.json` | `stats.py` (`dashboard_url`) | `stats_dashboard.py` | JSON | `stats_dashboard.py` | `scripts/stats.py:5087-5091`, `scripts/stats_dashboard.py:417` |
| `rtk-live.json`, `llm-prices.json` | `stats.py` | `stats.py` (`rtk-live`); `llm-prices.json` is edited by a person | JSON | `stats.py` | `scripts/stats.py:4792-4797`, `scripts/stats.py:309-312` |
| `jev-cache/*.json` | `jev.py` | `jev.py` | JSON file per request | `jev.py` | `scripts/jev.py:171-180`, `scripts/jev.py:219-222` |
| `Plan/docs-<mode>/docs.json` | `stats.py` (docs profile) | `jarvis_docs.py` | JSON | `jarvis_docs.py` | `scripts/stats.py:2110`, `scripts/jarvis_docs.py:510-520` |
| `.code-graph.json` | `code_graph.py` (all subcommands), `run_gate.py` (via `code_graph.affected_tests`) | `code_graph.py` | compact JSON, atomic replace | `code_graph.py` | `scripts/code_graph.py:437-461`, `scripts/run_gate.py:637-642` |
| sdlc `result.json`, `events.jsonl` | `sdlc_run.py`, `sdlc_result.py show`, `slack_notify.py`, `dashboard_client` (through `sdlc_run`), `setups/slack/bridge.py` (indirectly through the card state) | `sdlc_run.py`, `sdlc_result.py` helpers | JSON / append | `sdlc_run.py` | `scripts/sdlc_result.py:74-99`, `scripts/sdlc_run.py:355-356`, `scripts/sdlc_run.py:887-888` |
| sdlc `stage.json` | `sdlc_result.py` (`check-stage`), `sdlc_run.py` | the LLM tool run by `agent_driver.py` | JSON | the LLM tool | `scripts/sdlc_result.py:16-22`, `scripts/sdlc_result.py:201-203`, `scripts/sdlc_run.py:515` |
| sdlc `approval.json` | `card_ready.py`, `sdlc_run.py` | `sdlc_run.py approve` | JSON | `sdlc_run.py` | `scripts/card_ready.py:120-123`, `scripts/sdlc_run.py:742` |
| sdlc `answers.jsonl` | `sdlc_run.py` | `sdlc_run.py answer` | append | `sdlc_run.py` | `scripts/sdlc_run.py:226`, `scripts/sdlc_run.py:722-723` |
| sdlc `slack.json` | `slack_notify.py` | `slack_notify.py` (`thread` command and first message) | JSON | `slack_notify.py` | `scripts/slack_notify.py:111-128` |
| sdlc `run.lock` | `sdlc_run.py` | `sdlc_run.py` | O_EXCL create | `sdlc_run.py` | `scripts/sdlc_run.py:799-812` |
| Artifacts repository (git clone of the artifacts dir) | `artifacts_sync.py pull`, every card command | `artifacts_sync.py push` (commits the artifacts) | git | `artifacts_sync.py` | `scripts/artifacts_sync.py:6-18` |
| Credential locks | `agent_pool.py` | `agent_pool.py` | file or git ref | `agent_pool.py` | `scripts/agent_pool.py:100-125` |
| `runs.json`, `.sources.json` (docs), `<slug>_vN.md` (docs) | `jarvis_docs.py`, `validate_docs.py`, `publish_docs.py` | `jarvis_docs.py` (runs, stamps, front matter, approval), the documenting agents (document bodies) | JSON / Markdown | `jarvis_docs.py` for control files; **shared write on the document files**: agents write the body, `jarvis_docs.py` edits the front matter | `scripts/jarvis_docs.py:360-395`, `scripts/jarvis_docs.py:798-805`, `scripts/jarvis_docs.py:1129` |
| `publish.json` | `publish_docs.py` | `publish_docs.py` (`local`, `confluence-record`) | JSON | `publish_docs.py` | `scripts/publish_docs.py:489-491`, `scripts/publish_docs.py:499-500` |
| `published/` | users | `publish_docs.py local` (folder rebuilt on every run) | file copy | `publish_docs.py` | `scripts/publish_docs.py:480-488` |
| Central dashboard files | `sdlc_dashboard.py` (loaded at start, served) | `sdlc_dashboard.py` (on `POST /api/ingest`) | JSON | `sdlc_dashboard.py` | `scripts/sdlc_dashboard.py:100-114`, `scripts/sdlc_dashboard.py:132-160` |
| `bridge-state.json` | `setups/slack/bridge.py` | `setups/slack/bridge.py` | JSON atomic replace | bridge | `setups/slack/bridge.py:171-197` |

### Files written by more than one module (shared write = migration risk)

| File | Writers | Note | Evidence |
| --- | --- | --- | --- |
| Feature documents (`spec.md`, `plan.md`, `tasks.md`, ...) | LLM agents (content), `jarvis_paths.py` (version copies), `validate_*.py` (header/stamp edits) | content ownership is by instruction in the skill, not enforced in code | `scripts/jarvis_paths.py:72-76`, `scripts/validate_constitution.py:855-866` |
| `Plan/<ID_Task>/` folder as a whole | `jarvis_paths.py` (`executions.json`), `decisions_log.py`, `run_gate.py`, `jarvis_docs.py` (`docs-<mode>`), `sdlc_run.py` (`sdlc/`) | different files, same folder; no file has two writers except documents | `scripts/jarvis_paths.py:32-33`, `scripts/sdlc_result.py:5` |
| `sessions/<sid>.json` | async hooks and manual `stats.py` commands (same module, different processes) | resolved by merge rule and lock | `scripts/stats.py:4720-4730` |
| Document files of jarvis-docs | agents and `jarvis_docs.py` | body vs front matter | `scripts/jarvis_docs.py:798` |
| `jarvis.config.json` | `setups/setup.py` (single script) and the user by hand | the setup preserves existing values | `setups/config_template.py:188-203` |
| `.stats/` inside the artifacts directory | `stats.py`, `stats_dashboard.py`, `jev.py` | different files; excluded from the git sync | `scripts/jev.py:141-144`, `scripts/artifacts_sync.py:34` |

### Files read across contexts

- The statistics module reads the artifacts of the feature (existence and names), the gate log, the docs pointer and, for the general summary, every company's artifacts tree (`scripts/stats.py:1987-1992`, `scripts/stats.py:2342-2357`, `scripts/stats.py:2110`).
- The central dashboard and the local dashboard only read snapshots; the central one receives them, never reading the machines (`scripts/sdlc_dashboard.py:3-8`).
- The configuration file is read by every other module (`scripts/jarvis_company.py:112-128`).

## Data flow

Data originates from three producers: the user's session hooks (statistics events), the commands of the flows (gates, decision log, lessons, executions, documents) and the jarvis-sdlc orchestrator (card state). It is consolidated by `stats.py` into per-execution and per-feature statistics, read by the local dashboard, and optionally forwarded to the central dashboard. Documentation runs are written by agents and scripts and published to a local folder or Confluence.

![Data flow](assets/data-flow.png)

### Structured description for the diagram

Nodes (grouped):

- Inputs: User and Claude Code / Codex session (hook events) ; Jira card (`jira_client.py`, MCP) ; Slack events ; GitHub (`repository_dispatch`, pull request API) ; JEV API ; RTK proxy ; Code repository (source files, git).
- Producers: Hooks `stats.py hook` ; Manual commands `stats.py start/bind/mark/scope/profile/lanes` ; `run_gate.py` ; `decisions_log.py` ; `lessons.py` ; `jarvis_paths.py` (executions) ; `code_graph.py` ; `jev.py` / `jev_decide.py` ; jarvis-dev agents (feature documents) ; `jarvis_docs.py` / `validate_docs.py` / `publish_docs.py` ; `sdlc_run.py` ; `slack_notify.py` ; `setups/slack/bridge.py` ; `setups/setup.py`.
- Stores: Configuration file ; Feature artifacts (Constitution, Plan, Resume) ; Statistics store (sessions, tasks index, cache, history, router, summary) ; gate-log ; lessons store ; code graph index ; JEV cache ; card state (`Plan/<ID_Task>/sdlc/`) ; artifacts git repository ; documentation directory (as-is / to-be, `published/`, `publish.json`) ; central dashboard data ; bridge-state.
- Outputs: Local dashboard (`stats_dashboard.py`, 127.0.0.1) ; Central dashboard (`sdlc_dashboard.py`) ; `statistics.md/json` ; Jira comments and transitions ; Slack messages ; pull request ; Confluence pages ; `published/` folder.

Arrows ("A -> B: label"):

1. Setup (`setups/setup.py`) -> Configuration file: writes and completes properties (`setups/setup.py:208-221`).
2. Configuration file -> every script: company, paths, tokens, language (`scripts/jarvis_company.py:112-128`).
3. Claude Code / Codex session -> Hooks `stats.py hook`: hook payload on stdin, asynchronous (`scripts/stats.py:5219-5227`, `skills/jarvis-dev/SKILL.md:11-62`).
4. Hooks `stats.py hook` -> Statistics store `sessions/<sid>.events.jsonl` and `sessions/<sid>.json`: events and session state (`scripts/stats.py:5237-5306`, `scripts/stats.py:5332`).
5. Manual commands `stats.py` -> Statistics store: `start`, `bind`, `mark`, `scope`, `profile`, `lanes` events (`scripts/stats.py:5045-5057`, `scripts/stats.py:5531-5556`).
6. `stats.py bind` -> `executions.json` (via `jarvis_paths.py`) and `tasks/<Company>/<Project>/<ID_Task>.json`: execution number and feature index (`scripts/stats.py:5038-5057`).
7. Claude Code transcripts -> `stats.py`: token usage read incrementally into `cache/` (`scripts/stats.py:42-43`, `scripts/stats.py:848-849`).
8. `stats.py` consolidation -> `sessions/*.statistics.json`, `Resume/<ID_Task>/statistics*.{md,json}`, `history.json`: per-flow and aggregate statistics, history on finish (`scripts/stats.py:3161-3190`, `scripts/stats.py:3316-3331`, `scripts/stats.py:3681`).
9. `run_gate.py` -> `gate-log.jsonl`: one record per gate run (`scripts/run_gate.py:705-708`).
10. `gate-log.jsonl` -> `run_gate.py` (cache by tree, test-count baseline) and -> `stats.py` (gate time summary) (`scripts/run_gate.py:472-481`, `scripts/stats.py:1987-1992`).
11. `code_graph.py` -> code graph index; code graph index -> `run_gate.py` (affected tests) (`scripts/code_graph.py:446-461`, `scripts/run_gate.py:637-642`).
12. `decisions_log.py` -> `questions.jsonl` -> `decisions.md` of the Delivery (`scripts/decisions_log.py:3-4`, `scripts/decisions_log.py:225-226`).
13. `lessons.py` -> `lessons.json` and `lessons.md`; lessons -> Specify and Plan stages as loaded context (`scripts/lessons.py:53-54`, `scripts/lessons.py:30-33`).
14. jarvis-dev agents -> Feature artifacts (documents `_vN`) -> `validate_*.py` gates -> exit codes back to the flow (`scripts/jarvis_paths.py:113-125`).
15. `jev.py` -> JEV API (external) and -> `jev-cache/`; `stats.py` records router decisions to `router/router.jsonl` (`scripts/jev.py:169-180`, `scripts/stats.py:2492-2501`).
16. Statistics store -> Local dashboard `stats_dashboard.py` (reads every ~1.5 s) -> browser (`/api/state`, `/events`) (`scripts/stats_dashboard.py:10-24`, `scripts/stats_dashboard.py:280-322`).
17. Local dashboard -> `dashboard.json`: PID, port, URL for the next hook to find it (`scripts/stats_dashboard.py:417`, `scripts/stats.py:5087-5091`).
18. `stats.py` -> Central dashboard `POST /api/ingest` (kind `stats`) when `dashboard.url` and token are set: snapshot of the flow, at most one per flow every 5 s (`scripts/stats.py:5674-5676`, `scripts/dashboard_client.py:25-27`, `scripts/dashboard_client.py:89-97`).
19. `sdlc_run.py` -> card state files (`result.json`, `events.jsonl`, `answers.jsonl`, `approval.json`, `stage.json` read back) (`scripts/sdlc_result.py:74-99`, `scripts/sdlc_run.py:736-742`).
20. `sdlc_run.py` -> Central dashboard `POST /api/ingest` (kind `sdlc`): result and last events (`scripts/sdlc_run.py:872-899`, `scripts/dashboard_client.py:100-101`).
21. Central dashboard -> `<data>/<company>/sdlc|stats/*.json` -> `GET /api/cards`, `/api/state`, `/events` (`scripts/sdlc_dashboard.py:100-114`, `scripts/sdlc_dashboard.py:132-160`).
22. Slack events -> `setups/slack/bridge.py` -> GitHub `repository_dispatch` -> CI job (`sdlc_ci.py`) -> `sdlc_run.py`; bridge keeps the thread-to-card map in `bridge-state.json` (`setups/slack/bridge.py:132`, `setups/slack/bridge.py:185-197`, `scripts/sdlc_ci.py:8-26`).
23. `sdlc_run.py` -> Jira comments and transitions, Slack messages (`slack_notify.py`, thread in `slack.json`), pull request (`open_pr.py`) (`scripts/sdlc_run.py:312-315`, `scripts/slack_notify.py:111-128`, `scripts/open_pr.py:220-223`).
24. `artifacts_sync.py pull` -> artifacts directory (git clone) before a card command; `push` -> artifacts git repository after it (`scripts/artifacts_sync.py:6-18`).
25. Code repository -> `jarvis_docs.py` / agents -> `<slug>_vN.md`; `jarvis_docs.py stamp` -> `.sources.json` (hashes of cited files); `sync-plan` compares the stamps with the code changes to name stale documents (`scripts/jarvis_docs.py:798-805`, `scripts/jarvis_docs.py:867-880`).
26. `validate_docs.py` reads the documents and checks each cited `path:line` at the pinned commit (`scripts/jarvis_docs.py:84-86`, `scripts/jarvis_docs.py:372-382`).
27. `publish_docs.py local` -> `published/` + `index.md` + `publish.json`; `confluence` or `confluence-plan` + `confluence-record` -> Confluence pages and `publish.json` page ids (`scripts/publish_docs.py:480-491`, `scripts/publish_docs.py:658-668`, `scripts/publish_docs.py:672-683`).
28. `jarvis_docs.py` -> `Plan/docs-<mode>/docs.json` and `tasks_vN.md` -> `stats.py` (documentation profile) -> dashboard (`scripts/jarvis_docs.py:510-520`, `scripts/stats.py:2110`).

## Open questions

- The shape of the top-level keys of `statistics.json` was documented from the dictionary built in `scripts/stats.py:3095-3160`; the per-stage rows (`stages[]`, `execute`, `gates[]`, `forecast`, `progress`) were not expanded field by field. Is a field-level description needed for downstream consumers of the dashboard snapshot?
- The record of each file in the code graph index (`arquivos{path: record}`) was not expanded; only the size and mtime fields used to detect changes are documented (`scripts/code_graph.py:496-510`).
- The feature documents are written by LLM agents following the skill instructions, so the code does not define their schema beyond the gates; the field list of `spec.md`, `plan.md` and `tasks.md` headers is in the templates (`skills/jarvis-dev/references/plan-template.md:9-15`) and the validators. Which of these headers must be treated as a stable data contract?
- `.stats/` can sit inside the artifacts directory that `artifacts_sync.py` publishes to a git repository; the exclusion rules cover `.stats` and locks (`scripts/artifacts_sync.py:34`). Confirm that no other machine-local file (for example `dashboard.starting`) lands outside those rules when `stats.dir` is set elsewhere.
- Retention: `history.json` keeps 200 entries and the central dashboard prunes flows after `--keep-days`, but no retention rule was found for `events.jsonl`, `gate-log.jsonl`, `questions.jsonl` or `sessions/*.json` (they grow without a limit in the code read).
- Volume indicators for a migration (number of files, size) cannot be derived from the code: they depend on how many features and sessions a user has.
