# As-Is Architecture - jarvis

## System overview

Jarvis IA (release 2.3, `VERSION:1`, `.claude-plugin/plugin.json:4`) is a toolkit that adds to LLM coding tools (Claude Code first, then OpenAI Codex and GitHub Copilot) four things: a router to specialist agents, a spec-driven development flow, a flow that documents a whole system, and an unattended flow that takes a Jira card to a pull request (`.claude-plugin/plugin.json:3`, `skills/jarvis-sdlc/SKILL.md:3`, `setups/install.py:3`). It is not a hosted application. Its skills and agents are Markdown prompt programs that the host tool loads and runs. The deterministic work (gates, path resolution, statistics, code graph, publication, orchestration) is done by Python scripts that use only the standard library and run as command-line programs (`skills/jarvis-dev/SKILL.md:94`, `scripts/sdlc_run.py:5-8`). State is kept in JSON, JSONL and Markdown files outside the code repository. There is no database, queue or broker (see Codebase and dependencies, PD-001 to PD-012).

It has three kinds of user:
- Developers call `/jarvis`, `/jarvis-dev`, `/jarvis-docs` or `/jarvis-sdlc` inside their tool (`skills/jarvis/SKILL.md:79-90`, `skills/jarvis-sdlc/SKILL.md:16-28`).
- Team members and named approvers plan and approve a card in a Slack thread (`setups/slack/bridge.py:9-12`).
- An administrator installs and configures the toolkit (`setups/setup.py:3-6`).

The external systems are Jira and Confluence, GitHub, Slack, the JEV decision API, the RTK command proxy, the LLM command-line tools and git.

| ID | Module | Kind | Responsibility | Evidence |
| --- | --- | --- | --- | --- |
| MOD-001 | `jarvis` router skill | Agent Skill (Markdown) | Routes a request to a named or chosen specialist (JEV first). Sorts code changes into three lanes: direct, compact, full. Forwards to the other skills | `skills/jarvis/SKILL.md:69`, `skills/jarvis/SKILL.md:94-107`, `skills/jarvis/SKILL.md:126-141` |
| MOD-002 | `jarvis-dev` skill | Agent Skill (Markdown) | Spec-driven flow: Company, Constitution, Specify, Plan, Tasks, Execute, Validation, Delivery, with chained Python gates | `skills/jarvis-dev/SKILL.md:71-84` |
| MOD-003 | `jarvis-docs` skill | Agent Skill (Markdown) | Documents a whole system: modes as-is, to-be, sync, publish and status. Publishes Local or Confluence | `skills/jarvis-docs/SKILL.md:72-88`, `skills/jarvis-docs/SKILL.md:171-180` |
| MOD-004 | `jarvis-sdlc` skill and orchestrator | Agent Skill + Python state machine | Takes one Jira card through the jarvis-dev flow without a terminal. Calls an LLM tool once per stage and runs the same gates | `skills/jarvis-sdlc/SKILL.md:14`, `scripts/sdlc_run.py:10-29` |
| MOD-005 | Specialist agents (57 in 6 categories) | Markdown with front matter (`model`, `tools`) | Subagents dispatched by the skills, or by name through the router | `agents/tools/verifier.md:2-6`, `skills/jarvis-dev/SKILL.md:92` |
| MOD-006 | Shared scripts (43) | Python 3, standard library | Gates, path and company resolution, code graph, JEV, decisions, lessons, documentation support, publication | `skills/jarvis-dev/SKILL.md:94`, `skills/jarvis-docs/SKILL.md:98` |
| MOD-007 | Statistics and dashboards | Python `http.server` + HTML | Hook-fed statistics, a local dashboard on 127.0.0.1, an optional central dashboard | `scripts/stats.py:3-8`, `scripts/stats_dashboard.py:3`, `scripts/sdlc_dashboard.py:3` |
| MOD-008 | Installers and setup | Python CLIs | Install skills and agents for Claude Code, Copilot or Codex. Write the configuration file | `setups/setup.py:3-6`, `setups/install.py:3-17`, `setups/plugin_install.py:3-4` |
| MOD-009 | Unattended runtime templates | GitHub Actions YAML, Slack bridge, Dockerfile | Run jarvis-sdlc on a runner, bridge Slack threads to it, host the central dashboard | `setups/github/README.md:5`, `setups/slack/bridge.py:3-7`, `setups/dashboard/Dockerfile:1-3` |

## C4 - Context

Jarvis IA runs inside an LLM coding tool. The toolkit talks to that tool through files, hooks and shell commands, or runs the tool headless. It reaches eight external systems: Jira, Confluence, the Atlassian MCP of the tool, GitHub, Slack, JEV, RTK and git. Three human roles use it.

![C4 - Context](assets/c4-context.png)

### Elements

| ID | Name | Kind | Technology | Responsibility | Evidence |
| --- | --- | --- | --- | --- | --- |
| ACT-001 | Developer | person | Claude Code, Codex or Copilot session; browser | Calls the skills and agents, answers the flow's questions, watches the local dashboard | `skills/jarvis/SKILL.md:79-90`, `scripts/stats_dashboard.py:5-6` |
| ACT-002 | Card team member / approver | person | Slack | Opens the planning of a card, answers its questions, gives the OK (only listed approvers) | `setups/slack/bridge.py:9-12`, `setups/slack/bridge.py:18-23` |
| ACT-003 | Administrator | person | Terminal | Runs the setup and installers, maintains the configuration file, installs the workflows and servers | `setups/setup.py:3-17`, `setups/github/install.py:3-10` |
| ACT-004 | Jarvis IA | software system (in scope) | Markdown skills and agents, Python 3 scripts | Routing, spec-driven development, system documentation, unattended card flow | `.claude-plugin/plugin.json:2-4` |
| ACT-005 | LLM coding tool | software system (external) | Claude Code (reference), OpenAI Codex, GitHub Copilot: interactive sessions and headless command-line tools | Hosts the skills and agents and runs their hooks and shell commands. Runs each jarvis-sdlc stage headless | `setups/install.py:11-18`, `scripts/agent_driver.py:60-113` |
| ACT-006 | Jira Cloud | software system (external) | REST API v3 over HTTPS | Cards: read, comments, status transitions | `scripts/jira_client.py:3-11`, `setups/jira/jira.ps1:1` |
| ACT-007 | Confluence | software system (external) | REST API over HTTPS | Receives the published documentation pages and attachments | `scripts/publish_docs.py:9-14` |
| ACT-008 | Atlassian MCP server | software system (external, belongs to the tool) | MCP, signed in with the user's account | The preferred path to Jira and Confluence in interactive sessions. Never configured by Jarvis | `documents/atlassian-access.md:5`, `documents/atlassian-access.md:21` |
| ACT-009 | GitHub | software system (external) | REST API (github.com and Enterprise `/api/v3`), `repository_dispatch`, Actions, git over HTTPS, `gh` command line | Card branches and pull requests, workflow triggers and runners | `scripts/open_pr.py:22`, `setups/slack/bridge.py:132`, `agents/tools/github-pr.md:2` |
| ACT-010 | Slack | software system (external) | Web API `chat.postMessage` over HTTPS, Events API | The card's thread: start and end messages, questions, the approval | `scripts/slack_notify.py:44`, `setups/slack/bridge.py:5-7` |
| ACT-011 | JEV (TypeSafe "System One") | software system (external) | HTTPS JSON API | Classification decisions with probabilities (agent choice, scope, and others). Never a gate | `scripts/jarvis_company.py:100-103`, `scripts/jev.py:3-9`, `scripts/jev.py:20-22` |
| ACT-012 | RTK (Rust Token Killer) | software system (external, local binary) | Command-line proxy | Filters and summarizes command output before it reaches the model | `scripts/rtk_bridge.py:3-7` |
| ACT-013 | Git | software system (external) | git command line; remote repositories (code repository, artifacts repository) | Diffs, commits and pushes. Carries jarvis-sdlc artifacts between runners | `scripts/check_eol.py:51`, `scripts/artifacts_sync.py:3-11` |

### Relationships

- Developer -> LLM coding tool: slash commands and prompts (interactive, sync) (`skills/jarvis/SKILL.md:79-90`)
- Developer -> Jarvis IA: opens the local dashboard (HTTP from a browser on 127.0.0.1, SSE updates) (`scripts/stats_dashboard.py:19-26`)
- LLM coding tool -> Jarvis IA: loads skills and agents (file read); runs hook commands (event JSON on stdin, async); runs scripts (shell, sync) (`skills/jarvis-dev/SKILL.md:11-62`, `skills/jarvis-dev/SKILL.md:94`)
- Jarvis IA -> LLM coding tool: runs one headless session per jarvis-sdlc stage (process, prompt on stdin, JSON or text out, sync) (`scripts/agent_driver.py:60-113`)
- Jarvis IA -> Jira Cloud: reads the card, posts comments, applies transitions (HTTPS REST v3, sync) (`scripts/jira_client.py:3-18`)
- LLM coding tool -> Atlassian MCP server: Jira and Confluence operations when the MCP is signed in to the company's site (MCP, sync) (`documents/atlassian-access.md:5`, `skills/jarvis-docs/SKILL.md:113`)
- Atlassian MCP server -> Jira Cloud / Confluence: operations on behalf of the user (vendor protocol) (`documents/atlassian-access.md:21`)
- Jarvis IA -> Confluence: creates and updates pages and attachments (HTTPS REST, sync) (`scripts/publish_docs.py:9-21`)
- Jarvis IA -> GitHub: card branch and pull request (HTTPS REST, sync); `repository_dispatch` from the Slack bridge (HTTPS, async trigger) (`scripts/open_pr.py:5-12`, `setups/slack/bridge.py:5-7`)
- GitHub -> Jarvis IA: Actions job runs `sdlc_ci.py` on dispatch, manual run, schedule or pull request close (async) (`setups/github/workflows/jarvis-sdlc.yml:8-11`, `setups/github/workflows/jarvis-sdlc.yml:120`)
- Card team member / approver -> Slack: `@jarvis plan|<answer>|ok` in the card's thread (`setups/slack/bridge.py:9-12`)
- Slack -> Jarvis IA: Events API callback (HTTPS POST, signed, async) (`setups/slack/bridge.py:19`)
- Jarvis IA -> Slack: start and end messages, questions, approval prompts in the thread (HTTPS Web API, sync, 3 tries) (`scripts/slack_notify.py:5-21`)
- Jarvis IA -> JEV: decision requests (HTTPS JSON, sync, 10 s default timeout) (`scripts/jarvis_company.py:102-103`)
- Jarvis IA -> RTK: rewrites Bash and PowerShell commands of the session (local process, sync) (`scripts/rtk_bridge.py:23-25`)
- Jarvis IA -> Git: diff, show, commit, push, clone of the artifacts repository (process, sync) (`scripts/artifacts_sync.py:9-11`, `scripts/check_eol.py:51`)
- Administrator -> Jarvis IA: setup and installation (command line) (`setups/setup.py:3-6`)
- Card team member / approver -> Jarvis IA: reads the central dashboard (HTTPS through a reverse proxy, read token) (`scripts/sdlc_dashboard.py:16-20`)

## C4 - Containers

Jarvis IA has 11 executable containers and 6 file-based stores. Everything executable is Markdown read by the host tool, or Python 3 run as a process. Three of the Python processes are HTTP servers built on `http.server`. There is no database server, queue or cache server; the only caches are files (see Codebase and dependencies, PD-007 and PD-012).

![C4 - Containers](assets/c4-containers.png)

### Elements

| ID | Container | Kind | Technology | Responsibility | Evidence |
| --- | --- | --- | --- | --- | --- |
| CON-001 | Skills (`jarvis`, `jarvis-dev`, `jarvis-docs`, `jarvis-sdlc`) | container (prompt program) | Agent Skills: `SKILL.md` with YAML front matter, `references/*.md` | Conduct the flows inside the host tool; declare the hooks | `skills/jarvis/SKILL.md:1-6`, `skills/jarvis-dev/SKILL.md:1-11`, `skills/jarvis-docs/SKILL.md:1-6`, `skills/jarvis-sdlc/SKILL.md:1-6` |
| CON-002 | Specialist and internal agents (57) | container (prompt program) | Markdown with front matter (`name`, `description`, `model`, `tools`). Converted to `.agent.md` for Copilot and TOML for Codex | Subagents for one specialty or one internal role (verifier, workers, writers) | `agents/tools/verifier.md:2-6`, `setups/install.py:38-49` |
| CON-003 | Shared script toolkit | container (command-line programs) | Python 3 standard library, `python3 <jarvis-root>/scripts/<name>.py` | Gates, paths, company configuration, code graph, JEV, decisions, lessons, documentation, publication | `skills/jarvis-dev/SKILL.md:94`, `skills/jarvis-docs/SKILL.md:98` |
| CON-004 | Statistics hook handler (`stats.py hook`) | container (hook process) | Python 3; event JSON on stdin; `async: true` | Records each session event, consolidates statistics per execution and feature, starts the local dashboard | `skills/jarvis-dev/SKILL.md:18-62`, `scripts/stats.py:5358`, `scripts/stats.py:5101-5131` |
| CON-005 | RTK bridge hook (`rtk_bridge.py hook`) | container (hook process) | Python 3, `PreToolUse` on `Bash\|PowerShell`, 5 s timeout | Passes the tool call to `rtk hook claude` or `rtk hook codex` so the command can be rewritten | `skills/jarvis-dev/SKILL.md:12-17`, `scripts/rtk_bridge.py:23-25` |
| CON-006 | Local dashboard | container (web server) | Python `ThreadingHTTPServer`, `stats_dashboard.html` (inline JavaScript, `EventSource`), 127.0.0.1, first free port from 8765 | Shows one flow live (time, tokens, stages); serves artifacts; forwards snapshots to the central dashboard when configured; stops after 30 idle minutes | `scripts/stats_dashboard.py:3-30`, `scripts/stats_dashboard.py:47`, `scripts/stats_dashboard.html:2600` |
| CON-007 | jarvis-sdlc orchestrator | container (command-line program, batch) | Python 3: `sdlc_ci.py` -> `sdlc_run.py` and its adapters | State machine of one card's stages; calls the LLM tool per stage, runs the gates, talks to Jira, Slack and GitHub | `scripts/sdlc_ci.py:3-8`, `scripts/sdlc_run.py:5-29` |
| CON-008 | Central dashboard (optional) | container (web server) | Python `ThreadingHTTPServer`, Docker image, port 8780, bearer write token and optional read token | Stores and shows the snapshots that runs send (cards and flows) | `scripts/sdlc_dashboard.py:3-23`, `setups/dashboard/Dockerfile:3-12` |
| CON-009 | Slack bridge (optional) | container (web server) | Python `ThreadingHTTPServer`, default 127.0.0.1 port 8790 | Turns `@jarvis` thread messages into `repository_dispatch` events; checks the Slack signature and the approvers | `setups/slack/bridge.py:3-26`, `setups/slack/bridge.py:404` |
| CON-010 | jarvis-sdlc workflows (4) | container (CI pipeline definitions) | GitHub Actions YAML installed into the code repository | Start `sdlc_ci.py` for one card (`jarvis-sdlc`), retry stopped cards, close cards; a placeholder for tests | `setups/github/README.md:11-16`, `setups/github/install.py:3-10` |
| CON-011 | Installers and setup | container (command-line programs) | Python 3: `setup.py`, `install.py`, `plugin_install.py` | Write the configuration file; install or register skills, agents, scripts and hooks per tool and scope | `setups/setup.py:3-17`, `setups/install.py:5-18`, `setups/plugin_install.py:6-28` |
| CON-012 | Configuration file `jarvis.config.json` | data store | JSON outside the repository (`--config`, `JARVIS_CONFIG`, `~/.jarvis/config.json`) | Root blocks `install`, `artifacts`, `stats`, `language`, `docs`, `rtk`, `jev`, `agents`, `dashboard`, `companies[]` | `setups/config_template.py:119-168`, `scripts/jarvis_company.py:47-51` |
| CON-013 | Artifacts directory | data store | Markdown/JSON/JSONL per company and project (`Constitution/`, `Plan/<ID_Task>/`, `Resume/<ID_Task>/`, `state.md`, `lessons.*`) | The flows' documents, versioned `_vN` per execution; jarvis-sdlc card state under `Plan/<ID_Task>/sdlc/` | `scripts/jarvis_paths.py:13-42`, `scripts/sdlc_result.py:38-42` |
| CON-014 | Statistics store | data store | JSON/JSONL directory (`JARVIS_STATS_DIR`, `stats.dir` or `<artifacts>/.stats`) | Session events, consolidated flows, history, locks, dashboard lock and log, JEV cache | `scripts/stats.py:9-18` |
| CON-015 | Documentation directory | data store | Markdown + PNG assets in `docs.dir`, plus `runs.json`, `docs.json`, `publish.json` | jarvis-docs documents, versioned per run, and the publication record | `setups/config_template.py:137-143`, `scripts/publish_docs.py:7-19` |
| CON-016 | Central dashboard data | data store | JSON files under `--data` (`/data` volume in the image) | `<company>/sdlc/<KEY>.json` cards and `<company>/stats/<digest>.json` flows; flows pruned after `--keep-days` | `scripts/sdlc_dashboard.py:22-23`, `setups/dashboard/Dockerfile:10` |
| CON-017 | Artifacts git repository (optional) | data store (remote) | git repository named in `companies[].sdlc.artifacts_repo` | Carries a company's artifacts between short-lived runners | `scripts/artifacts_sync.py:5-16` |

### Relationships

- LLM coding tool -> Skills: loads `SKILL.md` and references (file read, sync) (`skills/jarvis-dev/SKILL.md:92`)
- Skills -> Agents: dispatch subagents by native name or by agent file (tool subagent call, sync) (`skills/jarvis-dev/SKILL.md:92`, `skills/jarvis-docs/SKILL.md:96`)
- Skills -> Shared script toolkit: `python3 <jarvis-root>/scripts/<name>.py` (shell, sync, exit code is the gate) (`skills/jarvis-dev/SKILL.md:94`)
- Agents -> Shared script toolkit: code graph, gates, conventions (shell, sync) (see Codebase and dependencies, "Which skill uses which scripts and agents")
- LLM coding tool -> Statistics hook handler: hook events `PreToolUse`, `PostToolUse`, `SubagentStart`, `SubagentStop`, `UserPromptSubmit`, `Stop` and others (JSON on stdin, async) (`skills/jarvis-dev/SKILL.md:18-62`)
- LLM coding tool -> RTK bridge hook: `PreToolUse` on Bash and PowerShell (JSON on stdin, sync, 5 s) (`skills/jarvis-dev/SKILL.md:12-17`)
- RTK bridge hook -> RTK: `rtk hook claude|codex` (process, sync) (`scripts/rtk_bridge.py:23-25`)
- Statistics hook handler -> Statistics store: appends events and writes consolidated JSON (file, sync) (`scripts/stats.py:9-18`)
- Statistics hook handler -> Artifacts directory: `Resume/<ID_Task>/statistics.md/.json` (file) (`scripts/stats.py:20-22`)
- Statistics hook handler -> Local dashboard: starts it as a detached process (process spawn, async) (`scripts/stats.py:5101-5131`)
- Local dashboard -> Statistics store: polls session files about every 1.5 s (file read) (`scripts/stats_dashboard.py:10-11`)
- Developer browser -> Local dashboard: `GET /`, `/api/state`, `/events` (SSE), `/artifact` (HTTP, 127.0.0.1 only) (`scripts/stats_dashboard.py:19-26`)
- Local dashboard -> Central dashboard: `POST /api/ingest` kind `stats` (HTTP(S), bearer token, async thread, 4 s timeout) (`scripts/stats_dashboard.py:27-29`, `scripts/dashboard_client.py:11-17`, `scripts/dashboard_client.py:34`)
- Shared script toolkit -> Configuration file: reads companies, languages, credentials and switches (file read) (`scripts/jarvis_company.py:47-51`)
- Shared script toolkit -> Artifacts directory: reads and writes flow documents, gate log, decisions, lessons (file) (`scripts/jarvis_paths.py:13-42`)
- Shared script toolkit -> Documentation directory: runs, paths, stamps, publication (file) (`skills/jarvis-docs/SKILL.md:106-107`)
- Shared script toolkit -> Confluence: page and attachment publication (HTTPS REST, sync) (`scripts/publish_docs.py:9-21`)
- Shared script toolkit -> JEV: decisions from `jev.py` and `jev_decide.py` (HTTPS JSON, sync) (`scripts/jev.py:3-10`)
- Slack -> Slack bridge: `POST /slack/events` (HTTPS through a reverse proxy, signed, async) (`setups/slack/bridge.py:19`, `setups/slack/README.md:50`)
- Slack bridge -> GitHub: `repository_dispatch` of type `jarvis-sdlc` (HTTPS REST, sync) (`setups/slack/bridge.py:5-7`, `setups/slack/bridge.py:130-132`)
- GitHub -> jarvis-sdlc workflows: dispatch, manual run, cron `17,47 * * * *`, pull request closed (Actions trigger, async) (`setups/github/workflows/jarvis-sdlc.yml:8-11`, `setups/github/workflows/jarvis-sdlc-retry.yml:5-8`, `setups/github/workflows/jarvis-sdlc-close.yml:9-22`)
- jarvis-sdlc workflows -> jarvis-sdlc orchestrator: `python jarvis/scripts/sdlc_ci.py` with every input in the environment (process, sync) (`setups/github/workflows/jarvis-sdlc.yml:108-120`)
- jarvis-sdlc orchestrator -> LLM coding tool: headless `claude -p`, `codex exec`, `copilot -s` (process, stdin prompt, sync, 3600 s default limit) (`scripts/agent_driver.py:39-40`, `scripts/agent_driver.py:60-113`)
- jarvis-sdlc orchestrator -> Shared script toolkit: the jarvis-dev gates after each stage (subprocess, sync) (`scripts/sdlc_run.py:149-173`)
- jarvis-sdlc orchestrator -> Jira Cloud / Slack / GitHub: card, thread messages, branch and pull request (HTTPS REST, sync) (`scripts/sdlc_run.py:61-68`, `scripts/jira_client.py:3-7`)
- jarvis-sdlc orchestrator -> Artifacts git repository: pull before and push after a command (git over HTTPS, sync) (`scripts/artifacts_sync.py:9-11`)
- jarvis-sdlc orchestrator -> Central dashboard: `POST /api/ingest` kind `sdlc` at each stage and stop (HTTP(S), bearer, best effort) (`scripts/dashboard_client.py:11-13`)
- Central dashboard -> Central dashboard data: stores snapshots as JSON files (file) (`scripts/sdlc_dashboard.py:22-23`)
- Installers and setup -> Configuration file / LLM coding tool folders: write the file; copy or link skills, agents, scripts; register the plugin; merge Codex hooks (file, `claude plugin` command) (`setups/setup.py:8-17`, `setups/plugin_install.py:17-28`)

## C4 - Components

Components are described for the two core code containers: the shared script toolkit (CON-003) and the jarvis-sdlc orchestrator (CON-007). The orchestrator does not reimplement the gates; it calls the toolkit's gate scripts. The skills container (CON-001) is inventoried per skill in Codebase and dependencies (SK-001 to SK-004).

![C4 - Components](assets/c4-components.png)

### Shared script toolkit (CON-003)

| ID | Component | Scripts | Technology | Responsibility | Evidence |
| --- | --- | --- | --- | --- | --- |
| CMP-001 | Kernel | `jarvis_paths.py`, `jarvis_company.py`, `jarvis_version.py`, `artifact_labels.py`, `stdin_text.py` | Python modules imported by sibling scripts (`sys.path.insert`) | Resolves configuration, company, language, artifact and statistics paths, execution numbering and English/Portuguese artifact names | `scripts/jarvis_paths.py:3-42`, `scripts/jarvis_company.py:3-7`, `scripts/jarvis_company.py:86-89` |
| CMP-002 | jarvis-dev gates | `validate_constitution.py`, `validate_jira.py`, `validate_spec.py`, `validate_plan.py`, `validate_tasks.py`, `validate_state.py`, `validate_validation.py`, `validate_resume.py`, `run_gate.py`, `check_commit.py`, `check_eol.py`, `approval.py` | Command-line programs; exit code = verdict | Check each stage's artifacts and the code; run Check/Quick/Full/Build/Sensor levels; validate commits | `scripts/run_gate.py:576`, `scripts/validate_constitution.py:1174`, `scripts/check_commit.py:160` |
| CMP-003 | Flow support | `decisions_log.py`, `lessons.py`, `push_feature.py`, `diff_blocks.py`, `agent_conventions.py` | Command-line programs | Log of questions and decisions, lessons layer, push after Validation, diff splitting, agent conventions | `scripts/decisions_log.py:250`, `scripts/lessons.py:500`, `scripts/push_feature.py:113` |
| CMP-004 | Code graph | `code_graph.py` | Command-line program; JSON index file | Symbols, imports, tests and routes, queried by `outline`, `symbol`, `usages`, `impact`, `search` and other commands | `scripts/code_graph.py:1366-1393`, `scripts/code_graph.py:59` |
| CMP-005 | JEV client and decision catalog | `jev.py`, `jev_decide.py` | HTTPS client (urllib) | Named decisions (`route`, `scope`, `spec`, `agent` and others); not a gate | `scripts/jev.py:3-10`, `scripts/jev_decide.py:963-1003` |
| CMP-006 | Statistics | `stats.py`, `stats_dashboard.py`, `dashboard_client.py` | Hook handler, consolidator, HTTP server, HTTP client | Events, consolidation, rendering, local dashboard, forwarding to the central dashboard | `scripts/stats.py:5860-5883`, `scripts/stats_dashboard.py:386`, `scripts/dashboard_client.py:3-17` |
| CMP-007 | Documentation | `jarvis_docs.py`, `validate_docs.py`, `publish_docs.py`, `docs_catalog.json` | Command-line programs, JSON catalog of 22 packages | jarvis-docs runs, tasks, stamps, traceability, gate, publication Local or Confluence | `scripts/jarvis_docs.py:1196-1222`, `scripts/validate_docs.py:409`, `scripts/publish_docs.py:735-770`, `scripts/docs_catalog.json:9` |
| CMP-008 | RTK bridge | `rtk_bridge.py` | Hook and command-line program | `status`, `hook`, `quiet`, `gain` for the RTK proxy | `scripts/rtk_bridge.py:18-25`, `scripts/rtk_bridge.py:286` |

### jarvis-sdlc orchestrator (CON-007)

| ID | Component | Script | Technology | Responsibility | Evidence |
| --- | --- | --- | --- | --- | --- |
| CMP-009 | CI entry | `sdlc_ci.py` | Python; environment-only input; `$GITHUB_OUTPUT` | Validates inputs, maps fixed secret names to the company's variable names, runs the command; card stops end the job green | `scripts/sdlc_ci.py:3-35`, `scripts/sdlc_ci.py:51-58` |
| CMP-010 | Stage state machine | `sdlc_run.py` | Python; `STAGES` table; exit codes 0/10/11/12/1/2 | Plan segment (constitution, specify, plan), approval, run segment (tasks, execute, validation, push, delivery, pr), review and fix rounds, guardrails | `scripts/sdlc_run.py:10-46`, `scripts/sdlc_run.py:78-89` |
| CMP-011 | Result and stage contract | `sdlc_result.py` | JSON files `result.json`, `stage.json`, `events.jsonl` | Reads and checks the stage result files the tool writes | `scripts/sdlc_result.py:38-42`, `scripts/sdlc_result.py:231` |
| CMP-012 | Tool driver | `agent_driver.py` | `DRIVERS` and `CAPABILITIES` tables; subprocess | Same call and result record for `claude` (validated), `codex` and `copilot` (not validated) | `scripts/agent_driver.py:5-16`, `scripts/agent_driver.py:50-54`, `scripts/agent_driver.py:60-113` |
| CMP-013 | Credential pool | `agent_pool.py` | Per-tool credential list with cooldown | Picks a free credential and switches when a usage limit is reached | `scripts/agent_pool.py:1-10`, `scripts/agent_driver.py:56-58` |
| CMP-014 | Entry gate | `card_ready.py` | Python | Development starts only with sdlc enabled, an approval record, a listed approver, acceptance criteria and the approved Jira status | `scripts/card_ready.py:3-13` |
| CMP-015 | Jira adapter | `jira_client.py` | HTTPS REST v3 (urllib) | Get card, comments, transitions, with the company's credentials only | `scripts/jira_client.py:3-20` |
| CMP-016 | Slack adapter | `slack_notify.py` | HTTPS `chat.postMessage` or webhook | Start and end messages per execution in the card's thread | `scripts/slack_notify.py:3-21`, `scripts/slack_notify.py:44` |
| CMP-017 | Forge adapter | `open_pr.py` | GitHub REST API | Card branch before development; opens or updates the pull request; never merges | `scripts/open_pr.py:3-22` |
| CMP-018 | Artifacts sync | `artifacts_sync.py` | git subprocess | Pulls and pushes the company's artifacts repository | `scripts/artifacts_sync.py:3-22` |

### Relationships

- CMP-009 CI entry -> CMP-010 Stage state machine: runs the command (import, sync) (`scripts/sdlc_ci.py:5-8`; see Codebase and dependencies, "Script-to-script imports")
- CMP-010 Stage state machine -> CMP-012 Tool driver: `agent_driver.run(tool, prompt)` per stage (import, sync) (`scripts/sdlc_run.py:181`)
- CMP-012 Tool driver -> CMP-013 Credential pool: credential for the run (import) (`scripts/agent_driver.py:68-69`)
- CMP-010 Stage state machine -> CMP-002 jarvis-dev gates: one gate per stage, e.g. `validate_spec.py`, `validate_state.py`, `push_feature.py` (subprocess, sync) (`scripts/sdlc_run.py:149-173`)
- CMP-010 Stage state machine -> CMP-011 Result and stage contract: reads and writes card state (import) (`scripts/sdlc_run.py:68`)
- CMP-010 Stage state machine -> CMP-014 Entry gate: before the run segment (import) (`scripts/sdlc_run.py:18-19`, `scripts/sdlc_run.py:64`)
- CMP-010 Stage state machine -> CMP-015, CMP-016, CMP-017, CMP-018: Jira, Slack, pull request, artifacts sync (import, sync) (`scripts/sdlc_run.py:61-68`, `scripts/sdlc_run.py:307`)
- CMP-010 Stage state machine -> CMP-006 Statistics: snapshots through `dashboard_client` (import, best effort) (`scripts/sdlc_run.py:65`)
- CMP-014, CMP-015, CMP-016, CMP-017, CMP-018 -> CMP-001 Kernel: company and paths (import) (`scripts/card_ready.py:98`, `scripts/jira_client.py:193`, `scripts/open_pr.py:220-223`, `scripts/artifacts_sync.py:141-143`)
- CMP-002 jarvis-dev gates -> CMP-001 Kernel: paths, labels (import) (`scripts/validate_plan.py:56`, `scripts/run_gate.py:96-97`)
- CMP-002 jarvis-dev gates -> CMP-004 Code graph: structure and impact checks (late import) (`scripts/validate_tasks.py:745`, `scripts/run_gate.py:636`)
- CMP-002 jarvis-dev gates -> CMP-005 JEV: implicit decisions in Constitution, Specify, Tasks (import, optional) (`scripts/validate_tasks.py:471-472`, `scripts/validate_spec.py:359-360`)
- CMP-003 Flow support -> CMP-002 jarvis-dev gates: `push_feature` uses `validate_validation` (import) (`scripts/push_feature.py:1`)
- CMP-005 JEV -> CMP-006 Statistics: one `jev` event per call (late import, best effort) (`scripts/jev.py:27-28`, `scripts/jev.py:301`)
- CMP-006 Statistics -> CMP-001 Kernel, CMP-007 Documentation, CMP-008 RTK bridge: paths, docs runs, RTK reading (import) (`scripts/stats.py:104`)
- CMP-007 Documentation -> CMP-001 Kernel: company credentials and paths (import) (`scripts/jarvis_docs.py:1`, `scripts/publish_docs.py:1`)
- CMP-008 RTK bridge -> CMP-001 Kernel: `rtk` block of the configuration (import) (`scripts/rtk_bridge.py:1`)

## Technology stack

The runtime is Python 3 using only the standard library, plus Markdown prompt programs for the host tools. Third-party pieces are build-time or optional: matplotlib and faker in templates, the GitHub Actions actions, the Docker base image, Node.js to install the LLM command-line tools, and the external binaries. No package manifest or lock file exists (see Codebase and dependencies, TD-003).

| ID | Technology | Version | Where it is declared | Evidence |
| --- | --- | --- | --- | --- |
| TEC-001 | Jarvis IA release | 2.3 (plugin manifest 2.3.0) | `VERSION`, plugin manifest, skill metadata | `VERSION:1`, `.claude-plugin/plugin.json:4`, `skills/jarvis-dev/SKILL.md:6` |
| TEC-002 | Python 3 (standard library only) | `3.x` unpinned in this repository's CI | CI workflow | `.github/workflows/ci.yml:23-25` |
| TEC-003 | Python on jarvis-sdlc runners | 3.12 | jarvis-sdlc workflow | `setups/github/workflows/jarvis-sdlc.yml:75-77` |
| TEC-004 | Python container base | `python:3.12-slim` | Central dashboard Dockerfile | `setups/dashboard/Dockerfile:3` |
| TEC-005 | `http.server` (`ThreadingHTTPServer`) | standard library | Local dashboard, central dashboard, Slack bridge | `scripts/stats_dashboard.py:47`, `scripts/sdlc_dashboard.py:40`, `setups/slack/bridge.py:55` |
| TEC-006 | `urllib.request` HTTP clients | standard library | Slack, central dashboard and Jira clients | `scripts/slack_notify.py:37-38`, `scripts/dashboard_client.py:28-30`, `scripts/jira_client.py:29-30` |
| TEC-007 | HTML + inline JavaScript, Server-Sent Events | none (no external script) | Dashboard page | `scripts/stats_dashboard.html:1110`, `scripts/stats_dashboard.html:2600` |
| TEC-008 | Agent Skills format (`SKILL.md`, YAML front matter, hooks) | none | Skill files | `skills/jarvis-dev/SKILL.md:1-11` |
| TEC-009 | Agent definitions (Markdown front matter; Copilot `.agent.md`; Codex TOML) | none | Agent files and installer conversion | `agents/tools/verifier.md:2-6`, `setups/install.py:38-49` |
| TEC-010 | POSIX shell in hook commands (`for d in ...; python3 ...`) | none | Skill front matter | `skills/jarvis-dev/SKILL.md:16` |
| TEC-011 | Claude Code, Codex, Copilot command-line tools | unpinned (`npm install -g @anthropic-ai/claude-code`, `@openai/codex`, `@github/copilot`) | jarvis-sdlc workflow | `setups/github/workflows/jarvis-sdlc.yml:83-96` |
| TEC-012 | Node.js | 22 | jarvis-sdlc workflow | `setups/github/workflows/jarvis-sdlc.yml:79-81` |
| TEC-013 | GitHub Actions `actions/checkout`, `actions/setup-python`, `actions/setup-node` | v4, v5, v4 | Workflows | `.github/workflows/ci.yml:21-23`, `setups/github/workflows/jarvis-sdlc.yml:61`, `setups/github/workflows/jarvis-sdlc.yml:75-79` |
| TEC-014 | Docker | image with non-root user `jarvis` (uid 10001), `HEALTHCHECK` | Dockerfile | `setups/dashboard/Dockerfile:4-12` |
| TEC-015 | `unittest` | standard library | Test suite and CI | `scripts/tests/test_stats.py:19`, `.github/workflows/ci.yml:44-53` |
| TEC-016 | matplotlib | none declared | Diagram generators and agent templates | `setups/gen_diagrams.py:9`, `agents/_templates/pro_template.py:14` |
| TEC-017 | faker | none declared | Data generator template | `agents/_templates/generator_template.py:1` |
| TEC-018 | PowerShell | 5.1 / 7+ | Interactive Jira client | `setups/jira/jira.ps1:21` |
| TEC-019 | git | none | Gates, artifacts sync, installers | `scripts/check_eol.py:51`, `scripts/artifacts_sync.py:9-11` |
| TEC-020 | RTK binary | none (optional) | RTK bridge | `scripts/rtk_bridge.py:3-16` |
| TEC-021 | `gh` command line | none | `github-pr` agent | `agents/tools/github-pr.md:2` |
| TEC-022 | Data formats | Markdown, JSON, JSONL | Artifacts and statistics stores | `scripts/jarvis_paths.py:13-42`, `scripts/stats.py:9-18` |

## Deployment

Jarvis IA is deployed in five places:
- on each developer workstation, inside the LLM tool;
- on GitHub Actions runners, for the unattended card flow;
- on an optional host for the central dashboard, as a container;
- on an optional host for the Slack bridge;
- on GitHub Actions for this repository's own CI.

Distribution is by copy, by links (junctions) or as a plugin of a local marketplace. No infrastructure-as-code, compose file or Kubernetes manifest exists; the only image definition is the central dashboard Dockerfile (see Codebase and dependencies, ST-013).

![Deployment](assets/deployment.png)

### Nodes and environments

| ID | Node | Technology | What runs there | Network zone | Evidence |
| --- | --- | --- | --- | --- | --- |
| DEP-001 | Developer workstation (Windows is the main development platform; Linux too) | LLM coding tool + Python 3 on the PATH | Skills, agents and scripts installed into `install.project_dir` and registered as plugin `jarvis@jarvis-local` (links mode is the default), or copied into `.claude`, `.github`, `.agents`/`.codex` per tool and scope. Hooks, the configuration file, the artifacts, statistics and documentation directories | Local; local dashboard on 127.0.0.1, port 8765 or the next free one; outbound HTTPS to Jira, Confluence, JEV, Slack, GitHub as configured | `setups/plugin_install.py:6-28`, `setups/install.py:11-18`, `setups/config_template.py:120-127`, `scripts/stats_dashboard.py:26`, `.github/workflows/ci.yml:48-49` |
| DEP-002 | jarvis-sdlc runner | GitHub Actions job, `vars.JARVIS_RUNNER` or `ubuntu-latest`, 350 min timeout, Python 3.12, Node 22 | Checks out the code repository and the Jarvis IA repository (`JARVIS_REPO`, `JARVIS_REF` or `main`). Installs the LLM tool, sets the git identity, runs `sdlc_ci.py`. Artifacts in `runner.temp` and synced to the artifacts repository | GitHub-hosted or self-hosted; outbound HTTPS to Jira, Slack, GitHub, the LLM provider and the central dashboard | `setups/github/workflows/jarvis-sdlc.yml:41-120`, `setups/github/README.md:52-66` |
| DEP-003 | Central dashboard host (optional) | Docker container `jarvis-dashboard` from `python:3.12-slim`, port 8780, volume `/data`, health check on `/healthz` | `sdlc_dashboard.py --data /data` | Behind a reverse proxy with TLS; the documented `docker run` publishes on 127.0.0.1, port 8780 | `setups/dashboard/Dockerfile:3-12`, `setups/dashboard/README.md:36-47` |
| DEP-004 | Slack bridge host (optional) | Python 3 process, `--host 127.0.0.1 --port 8790`, one process per company | `setups/slack/bridge.py --config bridge.json` | Behind a reverse proxy with TLS, reachable by Slack at `https://<host>/slack/events` | `setups/slack/bridge.py:25-38`, `setups/slack/README.md:50`, `setups/slack/README.md:66-69` |
| DEP-005 | Jarvis IA repository CI | GitHub Actions, matrix `windows-latest` and `ubuntu-latest`, 30 min | Version, agent-catalog and docs-index checks, jarvis-sdlc tests, whole suite | GitHub-hosted | `.github/workflows/ci.yml:3-53` |

### Pipelines

| ID | Pipeline | Trigger | Steps | Evidence |
| --- | --- | --- | --- | --- |
| PIP-001 | `CI` (this repository) | push to `main`, pull request | `bump_version.py --check`, `gen_agents_doc.py --check`, `gen_docs_toc.py --check`, `test_sdlc*.py` (required on both systems), whole suite (required on Windows, `continue-on-error` on Linux) | `.github/workflows/ci.yml:3-6`, `.github/workflows/ci.yml:34-53` |
| PIP-002 | `jarvis-sdlc` | `repository_dispatch` type `jarvis-sdlc`, `workflow_dispatch` | One command (`plan`, `answer`, `approve`, `run`, `resume`, `review`, `close`) for one card; concurrency group per card, no cancel | `setups/github/workflows/jarvis-sdlc.yml:8-17`, `setups/github/workflows/jarvis-sdlc.yml:36-39` |
| PIP-003 | `jarvis-sdlc-retry` | cron `17,47 * * * *`, `workflow_dispatch` | `SDLC_COMMAND=retry`: resumes cards stopped for lack of a credential | `setups/github/workflows/jarvis-sdlc-retry.yml:5-8`, `setups/github/workflows/jarvis-sdlc-retry.yml:24` |
| PIP-004 | `jarvis-sdlc-close` | `workflow_call` from a deploy pipeline, `workflow_dispatch`, pull request `closed` (when `JARVIS_CLOSE_ON_MERGE` is true) | Card to its final status and message in the thread; no LLM tool | `setups/github/workflows/jarvis-sdlc-close.yml:1-22` |
| PIP-005 | `jarvis-sdlc-test` | called by another workflow (`workflow_call`) | Placeholder for automated tests of a card; runs nothing | `setups/github/workflows/jarvis-sdlc-test.yml:8-15`, `setups/github/README.md:16` |
| PIP-006 | Workflow installation | administrator runs `setups/github/install.py --repo <path>` | Copies the four workflows into `<repository>/.github/workflows/` | `setups/github/install.py:3-10` |

### Deployment relationships

- Developer workstation (DEP-001) -> GitHub (Jarvis IA repository): clone, then `setup.py` / `plugin_install.py` installs and registers (git, `claude plugin` command) (`setups/plugin_install.py:17-20`)
- Developer workstation (DEP-001) -> Jira, Confluence, JEV, Slack, GitHub: HTTPS from the scripts and the tool's MCP (`scripts/jira_client.py:3-11`, `scripts/publish_docs.py:9-14`)
- Slack -> Slack bridge host (DEP-004): Events API over HTTPS through a reverse proxy (`setups/slack/README.md:50`, `setups/slack/README.md:69`)
- Slack bridge host (DEP-004) -> GitHub API: `repository_dispatch` with a dispatch token (HTTPS) (`setups/slack/bridge.py:33-35`)
- GitHub -> jarvis-sdlc runner (DEP-002): starts the job (Actions) (`setups/github/workflows/jarvis-sdlc.yml:41-44`)
- jarvis-sdlc runner (DEP-002) -> GitHub: checkout of the code and Jarvis IA repositories, push, pull request (HTTPS, repository tokens) (`setups/github/workflows/jarvis-sdlc.yml:60-73`)
- jarvis-sdlc runner (DEP-002) -> npm registry: installs the LLM tool (HTTPS) (`setups/github/workflows/jarvis-sdlc.yml:90-93`)
- jarvis-sdlc runner (DEP-002) -> Jira, Slack, LLM provider: HTTPS with secrets mapped by `sdlc_ci.py` (`scripts/sdlc_ci.py:24-31`)
- jarvis-sdlc runner (DEP-002) -> Artifacts git repository: pull and push (git over HTTPS) (`setups/github/workflows/jarvis-sdlc.yml:98-106`, `scripts/artifacts_sync.py:9-11`)
- jarvis-sdlc runner (DEP-002) and Developer workstation (DEP-001) -> Central dashboard host (DEP-003): `POST /api/ingest` (HTTPS through the reverse proxy, bearer token) (`setups/dashboard/README.md:51-72`)
- Approvers' browsers -> Central dashboard host (DEP-003): `GET /`, `/flow` (HTTPS through the reverse proxy, read token) (`setups/dashboard/README.md:42-47`)

## Open questions

| # | Question | Where it came from |
| --- | --- | --- |
| 1 | Where the central dashboard and the Slack bridge are hosted in production, and which reverse proxy and TLS terminator front them. The repository holds only templates and instructions | `setups/dashboard/README.md:45-47`, `setups/slack/README.md:69` |
| 2 | Whether jarvis-sdlc runs on real cards today, on which code repositories, and on GitHub-hosted or self-hosted runners (`JARVIS_RUNNER`) | `setups/github/workflows/jarvis-sdlc.yml:43`, `setups/github/README.md:5` |
| 3 | How the Codex and Copilot drivers and the Codex plugin installation behave at run time. They are marked as not exercised against the real tools | `scripts/agent_driver.py:14-16`, `setups/plugin_install.py:26-28` |
| 4 | Which LLM provider endpoints and egress rules the runners need. The LLM tools reach their providers themselves, so the repository does not declare these endpoints | `scripts/agent_driver.py:64-69`, `setups/github/workflows/jarvis-sdlc.yml:83-96` |
| 5 | Which minimum Python 3 version the interactive scripts support on workstations. The repository's CI uses unpinned `3.x`, while runners and the image use 3.12 | `.github/workflows/ci.yml:25`, `setups/github/workflows/jarvis-sdlc.yml:77` |
| 6 | Where the artifacts git repository (`companies[].sdlc.artifacts_repo`) is hosted. The workflow rewrites only `https://github.com/` URLs with the token | `setups/github/workflows/jarvis-sdlc.yml:104-106`, `scripts/artifacts_sync.py:5-7` |
