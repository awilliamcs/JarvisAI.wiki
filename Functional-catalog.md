# Functional catalog - jarvis

## Feature catalog

Jarvis IA is a toolkit used inside LLM coding tools, so its features are the commands its users can give: 4 skills (`/jarvis`, `/jarvis-dev`, `/jarvis-docs`, `/jarvis-sdlc`), a catalog of 57 specialist agents, dashboards, query and configuration scripts, and a Slack bridge. The table lists 37 features. Contexts (CTX) and capabilities (BC) are those of Domain (D3). Actors: developer (runs a skill in the tool), card team member (answers in Slack), approver (named in a company's `sdlc.approvers`), administrator (installs and configures), LLM tool/harness (fires hooks), CI (GitHub Actions). Every feature is active unless the Status column says otherwise.

| ID | Feature | Actor | Entry point | Context | Capability | Status and evidence |
| --- | --- | --- | --- | --- | --- | --- |
| FT-001 | Route a request to an automatically chosen agent (`/jarvis <request>`) | developer | `skills/jarvis/SKILL.md:81`, steps `skills/jarvis/SKILL.md:166-174` | CTX-007 | BC-028 | Active |
| FT-002 | Use a named agent, alias, category or list of agents (`/jarvis <agent> ...`, `a+b`) | developer | `skills/jarvis/SKILL.md:82-83`, `skills/jarvis/SKILL.md:155-164`, aliases `skills/jarvis/SKILL.md:295-321` | CTX-007 | BC-028 | Active |
| FT-003 | Router decision by the JEV (agent or lane) | developer, LLM tool | `python3 scripts/jev_decide.py route` at `skills/jarvis/SKILL.md:94-107`, `scripts/jev_decide.py:960-1003` | CTX-008, CTX-007 | BC-030, BC-028 | Behind a flag: only with the root `jev` block enabled and a key (`skills/jarvis/SKILL.md:96`, `skills/jarvis/SKILL.md:105`) |
| FT-004 | Triage of a code change into the direct, compact or full lane | developer | `skills/jarvis/SKILL.md:126-141` | CTX-007 | BC-028 | Active |
| FT-005 | Browse the agent catalog (`/jarvis agents [<name>]`) and show the version (`/jarvis version`) | developer | `skills/jarvis/SKILL.md:88-89` | CTX-007 | BC-028 | Active |
| FT-006 | Two-step Jira comment (draft, then publication after an explicit yes) | developer | `skills/jarvis/SKILL.md:190` | CTX-007 | BC-029 | Active |
| FT-007 | Compact flow (`/jarvis quick`) | developer | `skills/jarvis/SKILL.md:84`, `skills/jarvis-dev/references/quick.md:1-12` | CTX-002 | BC-012 | Active |
| FT-008 | Company summary (`/jarvis general-summary [<company>]`) | developer | `skills/jarvis/SKILL.md:87`, `skills/jarvis/SKILL.md:109-115`, `scripts/stats.py:5719` | CTX-009 | BC-032 | Active |
| FT-009 | Specialist agent catalog (57 agents in 6 categories, 10 of them internal to the flows) | developer | `skills/jarvis/SKILL.md:200-293`, `agents/tools/verifier.md:2` | CTX-007 | BC-028 | Active; internal agents are not routable (`skills/jarvis/SKILL.md:122`) |
| FT-010 | Choose the company and resolve the workspace (first step of every flow) | developer, administrator | `scripts/jarvis_company.py:732-767`, `skills/jarvis-dev/SKILL.md:170-183` | CTX-001 | BC-001 | Active |
| FT-011 | Constitution stage (guidelines, business, architecture; Jira card) | developer | `skills/jarvis-dev/SKILL.md:332-333`, gate `scripts/validate_constitution.py:1174` | CTX-002 | BC-002, BC-003 | Active |
| FT-012 | Auto-sizing of a feature (Small, Medium, Large, Complex) | developer | `skills/jarvis-dev/SKILL.md:185-199`, `scripts/stats.py:5865-5883` (`scope`) | CTX-002 | BC-004 | Active |
| FT-013 | Specify stage (spec, clarify, discuss) | developer | `skills/jarvis-dev/SKILL.md:334-335`, gate `scripts/validate_spec.py:668` | CTX-002 | BC-005 | Active |
| FT-014 | Plan stage (optional blueprint) | developer | `skills/jarvis-dev/SKILL.md:336`, gate `scripts/validate_plan.py:326` | CTX-002 | BC-006 | Active; skippable with a stated reason (`skills/jarvis-dev/SKILL.md:197`) |
| FT-015 | Tasks stage (`tasks.md`) | developer | `skills/jarvis-dev/SKILL.md:337`, gate `scripts/validate_tasks.py:835` | CTX-002 | BC-007 | Active |
| FT-016 | Execute stage with per-task gate and atomic commit, inline or in batches | developer | `skills/jarvis-dev/SKILL.md:338`, `scripts/run_gate.py:576-588`, `scripts/check_commit.py:160` | CTX-002, CTX-003 | BC-008 | Active |
| FT-017 | Verifier (independent verification closing Execute) | developer | `skills/jarvis-dev/SKILL.md:108`, `skills/jarvis-dev/SKILL.md:285`, gate `scripts/validate_state.py:635` | CTX-002, CTX-003 | BC-009 | Active, never optional |
| FT-018 | Validation stage and push of the commits | developer | `skills/jarvis-dev/SKILL.md:113`, `skills/jarvis-dev/SKILL.md:340`, `scripts/push_feature.py:113` | CTX-002, CTX-003 | BC-010 | Active |
| FT-019 | Delivery stage (`pull-request.md`, `qa-tests.md`, `decisions.md` by selection) | developer | `skills/jarvis-dev/SKILL.md:114`, `skills/jarvis-dev/SKILL.md:341`, gate `scripts/validate_resume.py:636` | CTX-002 | BC-011 | Active |
| FT-020 | Pause and resume work, project decisions (`state.md`) | developer | `skills/jarvis-dev/SKILL.md:234`, `skills/jarvis-dev/SKILL.md:343` | CTX-002 | BC-014 | Active |
| FT-021 | Several repositories: in sequence or in parallel lanes | developer | `skills/jarvis-dev/SKILL.md:228`, `scripts/stats.py:5791` | CTX-002, CTX-009 | BC-013 | Active; lanes need at least 2 repositories (`scripts/stats.py:5810-5812`) |
| FT-022 | Company custom agents and guardrails (stage checks, never gates) | developer, administrator | `skills/jarvis-dev/SKILL.md:121-122`, `scripts/jarvis_company.py:761-767`, `scripts/stats.py:5561` | CTX-002 | BC-015 | Behind configuration: only with `custom_agents` / `guardrails` set (`setups/config_template.py:104-115`) |
| FT-023 | Question and decision log, lessons learned | developer | `scripts/decisions_log.py:250-270`, `scripts/lessons.py:505-540` | CTX-004 | BC-016, BC-017 | Active |
| FT-024 | JEV-assisted decisions in jarvis-dev | developer | `skills/jarvis-dev/SKILL.md:250-278`, `scripts/jev_decide.py:960-1003`, `scripts/jev.py:419` | CTX-008 | BC-030 | Behind a flag: company `jev.enabled` and a key (`skills/jarvis-dev/SKILL.md:252`); shadow mode optional (`setups/setup.py:1052`) |
| FT-025 | jarvis-docs As-Is and To-Be documentation (`as-is`, `to-be`) | developer | `skills/jarvis-docs/SKILL.md:175-176`, stages `skills/jarvis-docs/SKILL.md:150-158` | CTX-005 | BC-018, BC-019 | Active |
| FT-026 | jarvis-docs sync, status and traceability | developer | `skills/jarvis-docs/SKILL.md:177`, `skills/jarvis-docs/SKILL.md:179`, `scripts/jarvis_docs.py:1177-1222` | CTX-005 | BC-020, BC-022 | Active |
| FT-027 | jarvis-docs approve and publish (Local or Confluence) | developer | `skills/jarvis-docs/SKILL.md:178`, `scripts/publish_docs.py:735-770`, `scripts/jarvis_docs.py:1123-1131` | CTX-005 | BC-021 | Active; destination always asked (`skills/jarvis-docs/SKILL.md:112`) |
| FT-028 | jarvis-sdlc plan, answer, approve | developer, card team member, approver | `skills/jarvis-sdlc/SKILL.md:20-22`, `scripts/sdlc_run.py:979-1002` | CTX-006 | BC-023, BC-024 | Behind a flag: company `sdlc.enabled` (`scripts/card_ready.py:93-94`) |
| FT-029 | jarvis-sdlc run, resume, retry, status | developer, CI | `skills/jarvis-sdlc/SKILL.md:23-28`, `scripts/sdlc_ci.py:160-171` | CTX-006 | BC-025 | Behind the same flag |
| FT-030 | jarvis-sdlc agent review of the pull request and close | developer, CI | `skills/jarvis-sdlc/SKILL.md:24-25`, `scripts/sdlc_run.py:648`, `scripts/sdlc_run.py:700` | CTX-006 | BC-026 | Behind the same flag |
| FT-031 | Slack bridge and thread notifications | card team member, approver | `setups/slack/bridge.py:10-13`, `scripts/slack_notify.py:227-234` | CTX-006 | BC-027 | Optional service; `plan`, `run`, `resume`, `review`, `close` and an `answer` that resumes the card refuse to start without Slack, except with `--offline` (`scripts/sdlc_run.py:1034-1039`) |
| FT-032 | Dashboards: local live dashboard, company summary page, central dashboard | developer, administrator | `scripts/stats_dashboard.py:280-322`, `scripts/stats.py:5752-5835`, `scripts/sdlc_dashboard.py:273-322` | CTX-009, CTX-006 | BC-031, BC-027 | Local dashboard active (can be turned off with `JARVIS_STATS_DASHBOARD=0`, `skills/jarvis/SKILL.md:115`); central dashboard optional (`scripts/dashboard_client.py:3-8`) |
| FT-033 | Code graph queries | developer, LLM tool | `scripts/code_graph.py:1366-1393`, `skills/jarvis-dev/SKILL.md:296-313` | CTX-010 | BC-033 | Active; no gate depends on it (`skills/jarvis-dev/SKILL.md:298`) |
| FT-034 | RTK token savings | LLM tool, developer | `scripts/rtk_bridge.py:286-306`, `skills/jarvis-dev/SKILL.md:315-324` | CTX-011 | BC-034 | Behind a flag: `rtk.enabled` and the `rtk` binary on the PATH (`skills/jarvis-dev/SKILL.md:317`) |
| FT-035 | Installers, setup, configuration and versioning | administrator | `setups/setup.py:1017-1052`, `setups/install.py:551-558`, `setups/plugin_install.py:638-647`, `setups/bump_version.py:136` | CTX-012, CTX-001 | BC-035, BC-001 | Active |
| FT-036 | CI workflows for jarvis-sdlc in a code repository | administrator, CI | `setups/github/install.py:74-78`, `setups/github/workflows/jarvis-sdlc.yml:9-11` | CTX-006 | BC-025 | Active; `jarvis-sdlc-test.yml` is a placeholder that runs nothing (`setups/github/workflows/jarvis-sdlc-test.yml:8-15`) |
| FT-037 | Execution statistics collected by hooks | LLM tool | `scripts/stats.py:5358` (`hook`), `skills/jarvis-dev/SKILL.md:12-62` | CTX-009 | BC-031 | Active; always exits 0 (`scripts/stats.py:53-56`) |

## Use cases

The 36 use cases below cover every feature. Rules (BR) are not repeated here: Domain, Business rules and the gate scripts hold them. Where the code encodes a rule that Domain lists as an invariant, the use case cites the code line instead.

| ID | Use case | Actor | Feature | Trigger |
| --- | --- | --- | --- | --- |
| UC-001 | Get a request handled by an automatically chosen agent | developer | FT-001, FT-003 | `/jarvis <request>` |
| UC-002 | Get a request handled by a named or aliased agent | developer | FT-002 | `/jarvis <agent> <request>` |
| UC-003 | Send a code change to the right lane | developer | FT-004 | a request that changes code |
| UC-004 | Publish a Jira comment drafted by an agent | developer | FT-006 | `pre-refinement-*` or `design-feasibility` dispatch |
| UC-005 | List agents and show the version | developer | FT-005, FT-009 | `/jarvis agents`, `/jarvis version` |
| UC-006 | Choose the company of a session | developer | FT-010 | first step of a flow |
| UC-007 | Generate or update the Constitution | developer | FT-011 | start of a new feature |
| UC-008 | Size a feature | developer | FT-012 | after the Constitution gate |
| UC-009 | Specify the requirements of a feature | developer | FT-013 | Specify stage |
| UC-010 | Plan the technical blueprint | developer | FT-014 | Plan stage |
| UC-011 | Break a feature into tasks and approve them | developer | FT-015 | Tasks stage |
| UC-012 | Execute the tasks with a gate and a commit per task | developer | FT-016 | Execute stage |
| UC-013 | Verify the feature independently | developer | FT-017 | after the last task |
| UC-014 | Validate the feature and push the commits | developer | FT-018 | after the Verifier PASS |
| UC-015 | Produce the delivery documents | developer | FT-019 | after the push |
| UC-016 | Run a small change through the compact flow | developer | FT-007 | `/jarvis quick <request>` |
| UC-017 | Pause and resume a feature | developer | FT-020 | `pause work`, `resume work` |
| UC-018 | Develop several repositories in parallel | developer | FT-021 | request naming several systems |
| UC-019 | Apply the company's custom agent and guardrails at a stage end | developer | FT-022 | end of a stage |
| UC-020 | Record a decision and a lesson | developer | FT-023 | each answered question; Verifier verdict |
| UC-021 | Document the As-Is of a system | developer | FT-025 | `/jarvis-docs as-is` |
| UC-022 | Design the To-Be and specify services | developer | FT-025 | `/jarvis-docs to-be` |
| UC-023 | Update the documentation after code changes | developer | FT-026 | `/jarvis-docs sync` |
| UC-024 | Check the status and traceability of the documentation | developer | FT-026 | `/jarvis-docs status` |
| UC-025 | Approve and publish documents | developer | FT-027 | `/jarvis-docs publish` or the last stage |
| UC-026 | Plan a card with people in the loop | developer, card team member | FT-028 | `sdlc_run.py plan`, Slack `plan` |
| UC-027 | Answer a pending question of a card | card team member | FT-028, FT-031 | `sdlc_run.py answer`, Slack message in the thread |
| UC-028 | Approve a card | approver | FT-028, FT-031 | `sdlc_run.py approve`, Slack `ok` |
| UC-029 | Run the unattended development of an approved card | developer, CI | FT-029 | `sdlc_run.py run`, workflow |
| UC-030 | Continue or retry a card that stopped | developer, CI | FT-029 | `resume`, `pending`, cron |
| UC-031 | Review a card's pull request by agents and close the card | developer, CI | FT-030 | `review`, `close` |
| UC-032 | Follow the executions on a dashboard | developer | FT-032, FT-037 | the dashboard link |
| UC-033 | Locate code with the code graph | developer, LLM tool | FT-033 | `code_graph.py <query>` |
| UC-034 | Decide with the JEV and calibrate it | developer, administrator | FT-003, FT-024 | `jev_decide.py <decision>` |
| UC-035 | Save tokens with RTK and read the savings | LLM tool, developer | FT-034 | PreToolUse hook; `rtk_bridge.py gain` |
| UC-036 | Install and configure Jarvis | administrator | FT-035, FT-036 | `setup.py`, `install.py`, `plugin_install.py`, `github/install.py` |

### UC-001 - Get a request handled by an automatically chosen agent

- Preconditions: the request names no agent; the `jev` root block is optional (`skills/jarvis/SKILL.md:96`).
- Main flow:
  1. The router runs `jev_decide.py route` first, before reading files (`skills/jarvis/SKILL.md:96-99`).
  2. `act`: announces the agent in one line and dispatches; `hint`: uses it as tie-breaker (`skills/jarvis/SKILL.md:105`).
  3. Otherwise it extracts signals, consults the repository for an ambiguous stack and chooses by artifact and stack (`skills/jarvis/SKILL.md:168-173`).
  4. It announces `Agents: ...`, dispatches with the verbatim request and a `Language: <code>` line (`skills/jarvis/SKILL.md:178-182`).
  5. It consolidates: one agent result delivered as is; several, a verdict first and a section per agent (`skills/jarvis/SKILL.md:196`).
- Alternative flows: `defer`, `shadow` or exit 3 fall back to steps 1-6 of Step 2 (`skills/jarvis/SKILL.md:105`); genuine doubt that changes the result is asked in one sentence (`skills/jarvis/SKILL.md:174`); more than 4 agents needs a confirmation (`skills/jarvis/SKILL.md:121`).
- Postconditions: the router decision is recorded and compared with the dispatched agent (`skills/jarvis/SKILL.md:107`, `scripts/stats.py:2483`).

### UC-002 - Get a request handled by a named or aliased agent

- Preconditions: the first word is an agent name, `@name`, alias, category or a list (`skills/jarvis/SKILL.md:157-162`).
- Main flow: the named agent wins and is dispatched without the JEV (`skills/jarvis/SKILL.md:96`, `skills/jarvis/SKILL.md:119`); a missing specialist is added with a one-line reason.
- Alternative flows: a name that matches no agent or alias gets the closest suggestion (`skills/jarvis/SKILL.md:164`); a category goes through the JEV with `--category` (`skills/jarvis/SKILL.md:104`, `skills/jarvis/SKILL.md:161`); an internal agent is not routable (`skills/jarvis/SKILL.md:122`).
- Postconditions: no run, no gate, no commit.

### UC-003 - Send a code change to the right lane

- Preconditions: the request changes code (the verb decides, `skills/jarvis/SKILL.md:138`).
- Main flow:
  1. No code change: direct lane, an agent (`skills/jarvis/SKILL.md:132`).
  2. Otherwise start from the JEV `jarvis-quick` or `jarvis-dev` answer and confirm with `code_graph.py search` and `impact` (`skills/jarvis/SKILL.md:139`).
  3. Up to 3 files and every compact criterion true: compact lane (`skills/jarvis/SKILL.md:133`); else full lane (`skills/jarvis/SKILL.md:134`).
  4. Announce the lane in one line (`skills/jarvis/SKILL.md:141`).
- Alternative flows: in doubt, full (`skills/jarvis/SKILL.md:140`); a stale or empty graph answer counts as doubt (`skills/jarvis/SKILL.md:139`); documenting a whole system goes to jarvis-docs (`skills/jarvis/SKILL.md:136`).

### UC-004 - Publish a Jira comment drafted by an agent

- Preconditions: a company chosen for Jira (`skills/jarvis/SKILL.md:188`).
- Main flow: the agent returns a draft with `STATUS: NEEDS_INFO`; the router shows the complete comment and asks; only an explicit yes redispatches the agent in `publicar` mode (`skills/jarvis/SKILL.md:190`).
- Alternative flows: a refusal finishes without publishing; a frontend task without design feasibility runs `design-feasibility` first (`skills/jarvis/SKILL.md:190`); the channel is the tool's Atlassian MCP when it reaches the company's site, else the REST API (`skills/jarvis/SKILL.md:188`).
- Postconditions: a comment exists in Jira only after the yes.

### UC-005 - List agents and show the version

- Main flow: `/jarvis agents` lists the catalog by category without executing anything; with a name it shows that agent's section of `documents/agents.md`; `/jarvis version` answers one line with the version (`skills/jarvis/SKILL.md:88-89`). `jarvis_version.py` checks the installed copy (`scripts/jarvis_version.py:61`).
- Postconditions: nothing changes.

### UC-006 - Choose the company of a session

- Main flow:
  1. `jarvis_company.py list --root <repo>` prints companies and `Suggested` (`skills/jarvis-dev/SKILL.md:176`, `scripts/jarvis_company.py:737`).
  2. One company: announce and proceed; several: ask with the suggested first (`skills/jarvis-dev/SKILL.md:177`).
  3. `resolve <answer>` confirms; the announcement carries Jira, artifacts directory, language, JEV, RTK (`skills/jarvis-dev/SKILL.md:178`).
  4. The id goes on every script as `--company` (`skills/jarvis-dev/SKILL.md:179`).
- Alternative flows: exit 2 from `resolve` shows the options again (`skills/jarvis-dev/SKILL.md:178`); no company configured: proceed without it (`skills/jarvis-dev/SKILL.md:181`); incomplete Jira does not block (`skills/jarvis-dev/SKILL.md:178`).
- Postconditions: the id is recorded in the `tasks.md` header and in `state.md` Handoff (`skills/jarvis-dev/SKILL.md:179`).

### UC-007 - Generate or update the Constitution

- Preconditions: company chosen; a new feature always starts here (`skills/jarvis-dev/SKILL.md:88`).
- Main flow:
  1. `validate_constitution.py --plan [--jira KEY]` gives GENERATE, UPDATE or KEEP per document (`skills/jarvis-dev/SKILL.md:130`).
  2. With a card, `jira-history` writes `Constitution/jira/<key>.md` and the gate runs with `--jira` (`skills/jarvis-dev/SKILL.md:230`).
  3. Each document is written, then `--stamp` (`skills/jarvis-dev/SKILL.md:131`).
  4. The gate checks headers, sections, fidelity to the repository (`skills/jarvis-dev/SKILL.md:132`).
  5. The user confirms the content together with the sizing (`skills/jarvis-dev/SKILL.md:187`).
- Alternative flows: an amendment stops the phase, explains the conflict, needs approval, then reruns the gate (`skills/jarvis-dev/SKILL.md:232`); resumption uses `--resuming` (`skills/jarvis-dev/SKILL.md:234`).
- Postconditions: `guidelines.md`, `business.md`, `architecture.md` stamped.

### UC-008 - Size a feature

- Main flow: after the Constitution gate the flow announces scope and path, records `stats.py scope <Small|Medium|Large|Complex>` and confirms (`skills/jarvis-dev/SKILL.md:187`). With the JEV, `jev_decide.py scope` gives the estimate (`skills/jarvis-dev/SKILL.md:266`).
- Alternative flows: a Small scope that fits the compact flow gets the option to close the run and hand over to `quick` (`skills/jarvis-dev/SKILL.md:196`).
- Postconditions: scope recorded; the scope sets depth, never the existence of a stage (`skills/jarvis-dev/SKILL.md:196`).

### UC-009 - Specify the requirements of a feature

- Main flow: write `spec.md` (EARS with SHALL, IDs) and `clarify.md`; run `validate_spec.py`; close with one JEV `spec` call when enabled; ask one question; fill the checkpoint; `validate_spec.py --checkpoint` (`skills/jarvis-dev/SKILL.md:133-134`, `skills/jarvis-dev/SKILL.md:267`).
- Alternative flows: discuss runs for product gray areas (`skills/jarvis-dev/SKILL.md:198`); `--strict-ears` on Large and Complex (`skills/jarvis-dev/SKILL.md:134`).
- Postconditions: `spec_vN.md` and `clarify_vN.md` with `Approved` (`skills/jarvis-dev/SKILL.md:119`).

### UC-010 - Plan the technical blueprint

- Main flow: `plan.md` with blueprint and architectural review, then `validate_plan.py --checkpoint` (`skills/jarvis-dev/SKILL.md:135`).
- Alternative flows: skipped for straightforward changes, proposed in the Specify closing question with a reason (`skills/jarvis-dev/SKILL.md:197`).

### UC-011 - Break a feature into tasks and approve them

- Main flow: write `tasks.md`; `validate_tasks.py`; the approval question also carries the execution mode (inline or batches above about 8 tasks); `validate_tasks.py --checkpoint` chains the spec and plan checkpoints (`skills/jarvis-dev/SKILL.md:136-137`, `skills/jarvis-dev/SKILL.md:205`, `skills/jarvis-dev/SKILL.md:284`).
- Alternative flows: with the JEV, one `agent --tasks-file` call fills the agents (`skills/jarvis-dev/SKILL.md:270`); a red gate means fix and rerun (`skills/jarvis-dev/SKILL.md:126`).
- Postconditions: `tasks.md` exists in every scope (`skills/jarvis-dev/SKILL.md:117`).

### UC-012 - Execute the tasks with a gate and a commit per task

- Preconditions: `validate_tasks.py --checkpoint` = 0 (`skills/jarvis-dev/SKILL.md:117`).
- Main flow:
  1. Implement the task; tests derive from the acceptance criteria (`skills/jarvis-dev/SKILL.md:105`).
  2. `run_gate.py <feature> --level quick|full|check --task T[N]` (`skills/jarvis-dev/SKILL.md:138`, `scripts/run_gate.py:579-580`).
  3. `check_commit.py` validates the message; one commit per task (`skills/jarvis-dev/SKILL.md:140`).
  4. Record the `Hash` and tick the task (`skills/jarvis-dev/SKILL.md:107`).
  5. End of each phase: `--level check` (`skills/jarvis-dev/SKILL.md:139`).
- Alternative flows: a red gate after 3 attempts stops even in automatic mode (`skills/jarvis-dev/SKILL.md:207`); batches run in workers (`skills/jarvis-dev/SKILL.md:284`); a PASS already recorded for the same tree is served from cache (`skills/jarvis-dev/SKILL.md:161`).
- Postconditions: commits per task; lines in `gate-log.jsonl` (`scripts/run_gate.py:114`).

### UC-013 - Verify the feature independently

- Main flow: a new Verifier receives the verifier digest and the commit range; runs `build` once and the mutation sensor; writes `validation.md`; the orchestrator distills SIGNALS into lessons; `validate_state.py` closes Execute (`skills/jarvis-dev/SKILL.md:108`, `skills/jarvis-dev/SKILL.md:141-143`, `skills/jarvis-dev/SKILL.md:285`).
- Alternative flows: FAIL leads to fix tasks and a redispatch, up to 3 iterations, then escalation (`skills/jarvis-dev/SKILL.md:285`); no subagents: inline, degraded mode (`skills/jarvis-dev/SKILL.md:292`).
- Postconditions: `validation_vN.md` PASS, clean tree (`skills/jarvis-dev/SKILL.md:143`).

### UC-014 - Validate the feature and push the commits

- Preconditions: `validate_state.py` = 0 (`skills/jarvis-dev/SKILL.md:109`).
- Main flow:
  1. Two new read-only reviewers run in parallel: `business-validator` and `feature-code-reviewer` (`skills/jarvis-dev/SKILL.md:109-111`).
  2. The orchestrator fixes every finding, runs one gate per round and one commit per fix (`skills/jarvis-dev/SKILL.md:113`).
  3. Rounds repeat up to 5; the last has no High or Medium finding (`skills/jarvis-dev/SKILL.md:113`).
  4. `validate_validation.py` = 0 (`skills/jarvis-dev/SKILL.md:145`).
  5. `push_feature.py <feature>` pushes without asking (`skills/jarvis-dev/SKILL.md:146`, `scripts/push_feature.py:113-120`).
- Alternative flows: `PROTECTED` (3) or `REJECTED` (4) stops and asks (`skills/jarvis-dev/SKILL.md:146`); discarding a High finding needs the user's approval (`skills/jarvis-dev/SKILL.md:113`); a fix reruns the Verifier once, incrementally (`skills/jarvis-dev/SKILL.md:113`).
- Postconditions: `final-validation_vN.md` approved; commits published; no `--force` (`skills/jarvis-dev/SKILL.md:115`).

### UC-015 - Produce the delivery documents

- Main flow: ask `All`, `Select` or `None`; generate only the selected documents in `Resume/<ID_Task>/`; `decisions.md` comes from `decisions_log.py list --md`; `validate_resume.py <feature> --docs <selection>` (`skills/jarvis-dev/SKILL.md:114`, `skills/jarvis-dev/SKILL.md:287`, `skills/jarvis-dev/SKILL.md:150`).
- Alternative flows: `None` ends the flow without a document and gates with `--docs none` (`skills/jarvis-dev/SKILL.md:114`); automatic mode generates all (`skills/jarvis-dev/SKILL.md:207`); a document that references flow artifacts fails the gate (`skills/jarvis-dev/SKILL.md:114`).
- Postconditions: the selected documents are self-contained.

### UC-016 - Run a small change through the compact flow

- Preconditions: Constitution exists (`skills/jarvis-dev/references/quick.md:32`); all compact criteria hold (`skills/jarvis-dev/references/quick.md:18-24`).
- Main flow:
  1. `stats.py start --profile quick`, then the company (`skills/jarvis-dev/references/quick.md:30`).
  2. Inline spec with `AC-1..AC-3` (`skills/jarvis-dev/references/quick.md:44-49`).
  3. `tasks.md` with 1-3 tasks and `**Profile**: quick` (`skills/jarvis-dev/references/quick.md:59-69`).
  4. One question: approve, go through the full flow, or adjust (`skills/jarvis-dev/references/quick.md:71`).
  5. `validate_tasks.py --checkpoint`, then Execute per task without a Verifier, Validation (2 rounds) and push (`skills/jarvis-dev/references/quick.md:73-77`, `skills/jarvis-dev/references/quick.md:9-10`).
- Alternative flows: Constitution missing: offer the full flow or cancel (`skills/jarvis-dev/references/quick.md:32`); criteria break while locating: escalation offer (`skills/jarvis-dev/references/quick.md:55`).
- Postconditions: commits pushed; no delivery documents.

### UC-017 - Pause and resume a feature

- Main flow: on resume, `validate_constitution.py --resuming`; read `state.md`; reconcile with git through `validate_tasks.py --commits`; propose the next step and wait (`skills/jarvis-dev/SKILL.md:234`, `skills/jarvis-dev/SKILL.md:142`).
- Alternative flows: the Handoff company differs from the chosen one: the flow checks and warns (`skills/jarvis-dev/SKILL.md:234`).
- Postconditions: `state.md` Handoff and `AD-NNN` decisions (`skills/jarvis-dev/SKILL.md:343`).

### UC-018 - Develop several repositories in parallel

- Main flow: `stats.py lanes --task <ID> --roots "<a>,<b>"`, then one subagent per system per stage described `[<Project>] <Stage>` and one question per stage (`skills/jarvis-dev/SKILL.md:228`, `skills/jarvis-dev/SKILL.md:290`, `scripts/stats.py:5791`).
- Alternative flows: without the request for parallelism, flows run in sequence and `stats.py bind` moves the dashboard (`skills/jarvis-dev/SKILL.md:228`); fewer than 2 repositories is refused (`scripts/stats.py:5810-5812`).
- Postconditions: one dashboard per system plus an overall one.

### UC-019 - Apply the company's custom agent and guardrails

- Preconditions: `guardrails` or `custom_agents` configured for the company (`setups/config_template.py:104-115`).
- Main flow: after a stage's exit gate, `jarvis_company.py guardrails <id>`, `stats.py guardrail --phase start`, a read-only generic subagent, `--phase end --result PASS|WARN|FAIL`; at the end of Execute, Validation and Delivery the custom agent runs after it (`skills/jarvis-dev/SKILL.md:121-122`, `skills/jarvis-dev/SKILL.md:148-149`).
- Alternative flows: FAIL joins the advance question (fix, proceed, adjust); automatic mode stops (`skills/jarvis-dev/SKILL.md:121`); a missing file gives `MISSING` and a warning (`skills/jarvis-dev/SKILL.md:121`); exit 1 means none configured (`skills/jarvis-dev/SKILL.md:122`).
- Postconditions: result in the stage summary and in the statistics.

### UC-020 - Record a decision and a lesson

- Main flow: each answered question or assumption goes to `decisions_log.py add` with stage, kind, options and decision (`skills/jarvis-dev/SKILL.md:120`, `scripts/decisions_log.py:250-270`); Verifier SIGNALS go to `lessons.py add`, with `--dedup` under the JEV (`skills/jarvis-dev/SKILL.md:108`, `skills/jarvis-dev/SKILL.md:273`).
- Alternative flows: an ungrounded lesson is refused (`scripts/lessons.py:302-315`); only confirmed lessons are loaded (`skills/jarvis-dev/SKILL.md:242`).
- Postconditions: `questions.jsonl` (source of `decisions.md`); `lessons.json` and `lessons.md` (`scripts/lessons.py:55-56`).

### UC-021 - Document the As-Is of a system

- Preconditions: a documented repository and, optionally, a company (`skills/jarvis-docs/SKILL.md:137-142`).
- Main flow:
  1. `stats.py start --profile docs`; company; configuration (`skills/jarvis-docs/SKILL.md:102`, `skills/jarvis-docs/SKILL.md:141`).
  2. `jarvis_docs.py status`, then `start --mode as-is` (`skills/jarvis-docs/SKILL.md:124-125`).
  3. `jarvis_docs.py tasks` writes `tasks_vN.md`, one task per document (`skills/jarvis-docs/SKILL.md:126`, `skills/jarvis-docs/SKILL.md:154`).
  4. Generation in waves: D2 first, then one writer per package; `path --write` before and `stamp` after (`skills/jarvis-docs/SKILL.md:127-128`, `skills/jarvis-docs/SKILL.md:155`).
  5. Verification: `validate_docs.py as-is --coverage` until green, then `docs-verifier`, at most 3 rounds (`skills/jarvis-docs/SKILL.md:129`, `skills/jarvis-docs/SKILL.md:156`).
- Alternative flows: the checkout does not contain the documented commit: pin, update or cancel (`skills/jarvis-docs/SKILL.md:124`).
- Postconditions: `<slug>_vN.md` outside the repository (`skills/jarvis-docs/SKILL.md:106`).

### UC-022 - Design the To-Be and specify services

- Main flow: as UC-021 with mode `to-be`; the packages are T1-T8 and, per service, S1 and S2; T8 comes from `jarvis_docs.py trace` (`skills/jarvis-docs/SKILL.md:152-155`, `skills/jarvis-docs/SKILL.md:176`).
- Alternative flows: no As-Is exists: warn and offer to run it first (`skills/jarvis-docs/SKILL.md:152`).

### UC-023 - Update the documentation after code changes

- Main flow: `jarvis_docs.py sync-plan [--range A..B]` lists the affected packages by staleness; only those are regenerated, then the usual stamp, verification, approval (`skills/jarvis-docs/SKILL.md:152`, `skills/jarvis-docs/SKILL.md:177`, `scripts/jarvis_docs.py:880-933`).

### UC-024 - Check the status and traceability of the documentation

- Main flow: `jarvis_docs.py status --mode <m>` and `trace`, without opening a run (`skills/jarvis-docs/SKILL.md:152`, `skills/jarvis-docs/SKILL.md:179`, `scripts/jarvis_docs.py:1196-1222`).

### UC-025 - Approve and publish documents

- Preconditions: the documents exist and the gate is green (`scripts/jarvis_docs.py:1126-1128`).
- Main flow: the user approves; `jarvis_docs.py approve <package|all> --by` sets `status: approved`; `validate_docs.py <m> --approved`; the destination is asked; Local: `publish_docs.py local <m>`; Confluence by MCP: `confluence-plan` then the tool's MCP then `confluence-record`; Confluence by API: `publish_docs.py confluence <m> --parent`; then `jarvis_docs.py finish` (`skills/jarvis-docs/SKILL.md:130-133`, `scripts/publish_docs.py:735-770`).
- Alternative flows: only approved documents are published unless `--allow-draft` (`scripts/publish_docs.py:738`); neither MCP nor credentials: offer Local (`skills/jarvis-docs/SKILL.md:113`); automatic mode still asks the destination (`skills/jarvis-docs/SKILL.md:114`).
- Postconditions: `publish.json`; optional repository copy, never committed (`skills/jarvis-docs/SKILL.md:106`).

### UC-026 - Plan a card with people in the loop

- Preconditions: company with `sdlc` enabled and Slack configured, unless `--offline` (`scripts/sdlc_run.py:1034-1039`).
- Main flow:
  1. `sdlc_run.py plan <KEY> --company <id> --root <repo>` (`skills/jarvis-sdlc/SKILL.md:20`, `scripts/sdlc_run.py:987-989`).
  2. The orchestrator takes the card lock and pulls the artifacts when an artifacts repository is set (`scripts/sdlc_run.py:1019-1023`, `scripts/sdlc_run.py:1044`).
  3. It runs `constitution`, `specify` and optional `plan` (`scripts/sdlc_run.py:79-81`, `scripts/sdlc_run.py:585`).
  4. Every doubt becomes a question to a person (`skills/jarvis-sdlc/references/policy.md:5`).
  5. It ends `AWAITING_APPROVAL` (exit 11) (`scripts/sdlc_run.py:579-580`, `scripts/sdlc_result.py:44-47`).
- Alternative flows: a question ends `NEEDS_INPUT` (exit 10); failure `FAILED` (1) (`scripts/sdlc_result.py:44-47`); artifacts publication failure: `stop=artifacts-sync` (`scripts/sdlc_run.py:1025`, `scripts/sdlc_run.py:1058`).
- Postconditions: `result.json`, `stage.json`, `events.jsonl` under `Plan/<ID_Task>/sdlc/` (`scripts/sdlc_result.py:38-42`); start and end messages in the Slack thread.

### UC-027 - Answer a pending question of a card

- Preconditions: the card is `NEEDS_INPUT` (`scripts/sdlc_run.py:716-721`).
- Main flow: `sdlc_run.py answer <KEY> --text --by` appends to `answers.jsonl`, sets the card back to `RUNNING` and resumes (`scripts/sdlc_run.py:722-727`, `scripts/sdlc_run.py:966-970`); in Slack, any message to the bot in the card's thread becomes the answer, dispatched by the bridge (`setups/slack/bridge.py:164-168`, `setups/slack/bridge.py:298-300`).
- Alternative flows: an empty answer or a card not waiting is refused (`scripts/sdlc_run.py:717-721`); `--no-resume` only records (`scripts/sdlc_run.py:967-969`); an answer starting with "proceed" accepts a guardrail FAIL (`scripts/sdlc_run.py:98-100`); the assistant never answers on a person's behalf (`skills/jarvis-sdlc/SKILL.md:36`).

### UC-028 - Approve a card

- Preconditions: the plan segment is done (`scripts/sdlc_run.py:729-734`).
- Main flow: the approver gives the OK; `sdlc_run.py approve <KEY> --approver --reference` writes the approval record after `card_ready.check_approval` (`scripts/sdlc_run.py:735-737`, `scripts/card_ready.py:60-74`); in Slack, `@bot ok [KEY]` is accepted only from a user id in `approvers`, with the permalink of the message as the reference (`setups/slack/bridge.py:289-297`).
- Alternative flows: no approver configured, a name outside the list, or a missing reference: `result=REFUSED` (`scripts/card_ready.py:66-72`, `scripts/sdlc_run.py:738-743`, `skills/jarvis-sdlc/SKILL.md:35`); a non-approver in Slack gets a message naming who can approve (`setups/slack/bridge.py:294-296`).
- Postconditions: `approval.json` (`scripts/sdlc_result.py:38-42`); in CI an approval chains `run` then `review` (`scripts/sdlc_ci.py:150-153`).

### UC-029 - Run the unattended development of an approved card

- Preconditions: plan segment done; card ready (`scripts/sdlc_run.py:598-603`).
- Main flow:
  1. `sdlc_run.py run <KEY>`; the card is read from Jira, or `--card-file` (`scripts/sdlc_run.py:991-992`, `scripts/sdlc_run.py:605-610`).
  2. `card_ready.check`: flow on, approval valid, criteria present, card in the approved status (`scripts/card_ready.py:77-94`).
  3. The branch is created, Jira moves to in progress (`scripts/sdlc_run.py:588-596`).
  4. Stages `approve`, `tasks`, `execute`, `validation`, `push`, `delivery`, `pr` run, each retried until its gate is green (`scripts/sdlc_run.py:82-88`, `scripts/sdlc_run.py:7-8`).
  5. Jira goes to in review with the pull request link; the card ends `DONE` (`scripts/sdlc_run.py:583-584`).
- Alternative flows: not ready: `AWAITING_APPROVAL` with `stop=card-not-ready` (`scripts/sdlc_run.py:617-621`); a stage stops: Jira goes to blocked (`scripts/sdlc_run.py:576-577`); no credential: exit 12 (`scripts/sdlc_result.py:47`).
- Postconditions: commits pushed, pull request opened, never merged (`skills/jarvis-sdlc/SKILL.md:44`).

### UC-030 - Continue or retry a card that stopped

- Main flow: `resume` continues the segment according to the last command (`scripts/sdlc_run.py:624-638`); `pending` prints cards stopped for lack of a credential (`scripts/sdlc_run.py:935`, `scripts/sdlc_run.py:1010-1016`); the retry workflow resumes each of them (`scripts/sdlc_ci.py:160-171`).
- Alternative flows: still no credential (12) stops the sweep (`scripts/sdlc_ci.py:166-168`); never ran: usage error (`scripts/sdlc_run.py:626-627`).

### UC-031 - Review a card's pull request by agents and close the card

- Preconditions: all run-segment stages done (`scripts/sdlc_run.py:648-653`).
- Main flow: independent review rounds; blocking findings (default `High`) go to fix and push; a round with none ends `DONE` with a Jira comment; after `max_rounds` (default 3) the card asks a person (`scripts/sdlc_run.py:655-697`, `scripts/sdlc_run.py:93-94`). After the deploy, `close` moves the card to its final status and tells the thread (`scripts/sdlc_run.py:700-714`).
- Alternative flows: each answer to "rounds over" buys one more round (`scripts/sdlc_run.py:668`).
- Postconditions: the flow never merges (`scripts/open_pr.py:11`).

### UC-032 - Follow the executions on a dashboard

- Main flow: the first skill command runs `stats.py start`, which opens the run and prints the URL (`skills/jarvis-dev/SKILL.md:98`, `scripts/stats.py:5752`); the page reads `/api/state` and `/events` (`scripts/stats_dashboard.py:284-296`); `/jarvis general-summary` opens `?view=geral` (`skills/jarvis/SKILL.md:111`, `scripts/stats_dashboard.py:296`); the central dashboard lists cards and receives snapshots on `POST /api/ingest` (`scripts/sdlc_dashboard.py:273-318`, `scripts/dashboard_client.py:3-8`).
- Alternative flows: dashboard failed: `Dashboard: unavailable - <reason>` and the flow proceeds (`skills/jarvis-dev/SKILL.md:98`); Host header other than localhost refused (`scripts/stats_dashboard.py:262`); central dashboard without a token: 401 (`scripts/sdlc_dashboard.py:279-281`).

### UC-033 - Locate code with the code graph

- Main flow: `code_graph.py <query> --root <repo>`; the index updates itself; the answer carries validity and confidence (`skills/jarvis-dev/SKILL.md:298`, `scripts/code_graph.py:885-895`).
- Alternative flows: stale or empty answers must be confirmed in the real code (`skills/jarvis-dev/SKILL.md:311`).

### UC-034 - Decide with the JEV and calibrate it

- Main flow: `jev_decide.py <decision> --company <id>` returns JSON with an `action`; the flow follows `act`, treats `hint` as a hint, ignores `defer`, records `shadow` (`skills/jarvis-dev/SKILL.md:254-262`, `scripts/jev.py:266-274`). An override is recorded with `--llm-answer ... --why` (`skills/jarvis-dev/SKILL.md:276`). `jev.py status|test|ask` checks the connection (`scripts/jev.py:419-440`).
- Alternative flows: exit 3 (disabled, no key, no network): decide as usual (`skills/jarvis-dev/SKILL.md:262`).

### UC-035 - Save tokens with RTK and read the savings

- Main flow: the PreToolUse hook rewrites shell commands through `rtk`; `rtk_bridge.py status` reports the state; `gain` prints totals as JSON; the dashboard shows the savings per run (`skills/jarvis-dev/SKILL.md:317-323`, `scripts/rtk_bridge.py:286-306`).
- Alternative flows: disabled or not installed: no rewrite (`skills/jarvis-dev/SKILL.md:317`); `git diff`, `git show` and the skills' scripts are excluded (`skills/jarvis-dev/SKILL.md:322`).

### UC-036 - Install and configure Jarvis

- Main flow: `setup.py` writes the configuration file, installs skills and agents and optionally sets artifacts, companies, Jira and JEV; `install.py --target claude|copilot|codex|all --scope project|user`; `plugin_install.py --mode links|plugin`; `github/install.py --repo` copies the four workflows (`setups/setup.py:1017-1052`, `setups/install.py:551-558`, `setups/plugin_install.py:638-647`, `setups/github/install.py:74-78`).
- Alternative flows: `--show`, `--disable`, `--enable`, `--remove` manage tools (`setups/setup.py:1020-1023`); `--dry-run` writes nothing (`setups/install.py:558`); a workflow with other content is kept unless `--force` (`setups/github/install.py:76-86`); `--jira-*` and `--company-*` without `--company` are rejected (`setups/setup.py:1054-1056`).

## Functional specifications

### Router (`/jarvis`) - FT-001 to FT-009

- Inputs: `$ARGUMENTS`, or the triggering message when the argument line is literal (`skills/jarvis/SKILL.md:73-75`). Commands: agent name, `a+b`, `quick`/`compacto`/`rapido`, `dev`, `docs`/`documentacao`/`documentation`, `general-summary`/`resumo_geral` with optional company, `agents`/`agentes` with optional name, `version`/`versao`/`--version` (`skills/jarvis/SKILL.md:81-90`). An empty command asks one sentence and shows 3-4 examples (`skills/jarvis/SKILL.md:90`).
- JEV call: `route --request ... --root <repo> [--category] [--signals] [--llm-answer --why]`, one call per request (`skills/jarvis/SKILL.md:99-107`).
- Outputs: a one-line announcement (lane or agents), the agent result, a consolidated answer in the user's language; generated documents in the configured language (`skills/jarvis/SKILL.md:141`, `skills/jarvis/SKILL.md:178`, `skills/jarvis/SKILL.md:198`).
- Validations and limits: never invents agents; at most 4 agents without confirmation; internal agents not routable; dispatch does not authorize push, deploy or posting (`skills/jarvis/SKILL.md:119-123`).
- General summary: always one company, never all; `stats.py summary --company <id>` prints the link first, numbers second; `--recompute` only on request (`skills/jarvis/SKILL.md:113-115`, `scripts/stats.py:5719`).
- Agent catalog: 57 agents; categories Development 20, Infrastructure 7, Database 7, Business 3, Design 4, Tools 16 (see Codebase inventory, Agents). In Tools, 10 agents are internal and not routable (`business-validator`, `code-reviewer-precommit`, `docs-verifier`, `feature-code-reviewer`, `github-pr`, `jira-history`, `manual-test-writer`, `phase-batch-worker`, `pull-request-writer`, `verifier`) and 6 are routable (`git-expert`, `jira-story`, `memory-query`, `project-memory-keeper`, `release-notes`, `technical-writer`) (`skills/jarvis/SKILL.md:276-291`).
- Jira comment: `NEEDS_INFO` drafts are never published in the same run (`skills/jarvis/SKILL.md:190`).

### Company and workspace - FT-010

- Inputs: `list [--root] [--json]`, `resolve <ref>`, `language [ref]`, `site <ref>`, `env <ref> [--shell]`, `custom-agent <ref> --stage`, `guardrails <ref>` (`scripts/jarvis_company.py:737-767`). The company comes from `company <id>` in the request, an option choice, or the suggestion.
- Outputs: companies with origin of the token, never the token; exit 2 for an unknown company (`skills/jarvis-dev/SKILL.md:178`, `scripts/jarvis_company.py:66-68`).
- Language: the company's `language`, else the root's, else `en`; a code starting with `pt` selects the Portuguese structure (`scripts/jarvis_company.py:55-57`).

### jarvis-dev stages - FT-011 to FT-021

- Inputs: the request; `company <id>`, a Jira key or URL, an advance mode, a language (`skills/jarvis-dev/SKILL.md:88`). Triggers per phase: `skills/jarvis-dev/SKILL.md:330-348`.
- Gates (all take `--company` and `--root`; exit code decides; never piped): `skills/jarvis-dev/SKILL.md:126-150`.

| Stage | Entry gate | Exit gate | Evidence |
| --- | --- | --- | --- |
| Constitution | none | `validate_constitution.py` | `skills/jarvis-dev/SKILL.md:216` |
| Specify | Constitution gate | `validate_spec.py --checkpoint` | `skills/jarvis-dev/SKILL.md:217` |
| Plan | spec checkpoint | `validate_plan.py --checkpoint` | `skills/jarvis-dev/SKILL.md:218` |
| Tasks | plan or spec checkpoint | `validate_tasks.py --checkpoint` | `skills/jarvis-dev/SKILL.md:219` |
| Execute | tasks checkpoint | Verifier PASS and `validate_state.py` | `skills/jarvis-dev/SKILL.md:220` |
| Validation | `validate_state.py` | `validate_validation.py` and `push_feature.py` | `skills/jarvis-dev/SKILL.md:221` |
| Delivery | `validate_validation.py` and the selection | `validate_resume.py --docs` | `skills/jarvis-dev/SKILL.md:222` |

- `run_gate.py`: `target`, `--level check|quick|full|build|sensor` (required), `--task`, `--stage execute|verifier|validation`, `--tests`, `--allow-decrease`, `--timeout`, `--no-cache`, `--no-eol`, `--dry-run`; the last line is `result=PASS|FAIL` (`scripts/run_gate.py:578-587`, `skills/jarvis-dev/SKILL.md:126`).
- `check_commit.py`: `--message` or a message file, `--task`, `--jira` (requires the `Refs: <KEY>` footer), `--root`, `--no-eol` (`scripts/check_commit.py:160-166`).
- `push_feature.py`: `target`, `--remote`, `--allow-protected`, `--dry-run`, `--no-chain`, `--timeout`; results `PUSHED`, `UP_TO_DATE`, `NO_REMOTE`, `DRY_RUN`, `PROTECTED`, `REJECTED`, `BLOCKED` (`scripts/push_feature.py:113-120`, `scripts/push_feature.py:35`).
- `validate_resume.py --docs`: `pr`, `tests`, `decisions`, `all` (default), `none` (`scripts/validate_resume.py:639`).
- Sizing: Small (up to 3 files), Medium (under 10 tasks), Large, Complex (adds discuss, research, UAT) (`skills/jarvis-dev/SKILL.md:189-194`).
- Advance modes: confirmed (one question per transition, default) and automatic (only on a literal quote); false signals are listed (`skills/jarvis-dev/SKILL.md:205-209`).
- Side effects: artifacts versioned `_vN` outside the repository; one local commit per task; one push at Validation (`skills/jarvis-dev/SKILL.md:115`, `skills/jarvis-dev/SKILL.md:119`).
- Limits: Verifier at most 3 iterations; Validation at most 5 rounds; compact flow Validation at most 2 rounds; gate stops after 3 red attempts in automatic mode (`skills/jarvis-dev/SKILL.md:113`, `skills/jarvis-dev/SKILL.md:207`, `skills/jarvis-dev/SKILL.md:285`, `skills/jarvis-dev/references/quick.md:9-10`).

### Compact flow - FT-007

- Inputs: request, optional Jira key (becomes the ID_Task and `Refs:` footer), otherwise a kebab-case slug (`skills/jarvis-dev/references/quick.md:26`, `skills/jarvis-dev/references/quick.md:31`).
- Outputs: `tasks_vN.md` with `**Profile**: quick`, `final-validation_vN.md`, commits, push (`skills/jarvis-dev/references/quick.md:34`, `skills/jarvis-dev/references/quick.md:64`).
- Validations: Constitution precondition; the single question approves spec and tasks together; no Verifier and no Entrega documents (`skills/jarvis-dev/references/quick.md:3`, `skills/jarvis-dev/references/quick.md:32`, `skills/jarvis-dev/references/quick.md:71`).

### Decisions, lessons, guardrails, JEV - FT-022 to FT-024

- `decisions_log.py add <ID_Task> --stage --kind gap|flow --context --question --options --recommended --decision [--by user|assumption|automatic]` (`skills/jarvis-dev/SKILL.md:120`); never a secret.
- `lessons.py`: `init`, `add`, `penalize`, `list`, `prune`, `status`, `selftest` (`scripts/lessons.py:505-540`); policy: promotion at 2 features, window 45 days, quarantine after 2 penalties (`scripts/lessons.py:68`, `scripts/lessons.py:400-415`).
- `stats.py custom-agent` and `guardrail`: `--stage`, `--agent`, `--phase start|end`, `--result PASS|WARN|FAIL|MISSING` (`scripts/stats.py:5865-5883`, `scripts/stats.py:5561`).
- JEV decisions: `catalog`, `scope`, `spec`, `agent`, `dimensions`, `sensitive`, `skip-plan`, `uat`, `route` (`scripts/jev_decide.py:960-1003`); actions `act`, `hint`, `defer`, `shadow`, `unavailable` (exit 3) (`skills/jarvis-dev/SKILL.md:256-262`). Only artifact text and the request are sent (`skills/jarvis-dev/SKILL.md:278`).

### jarvis-docs - FT-025 to FT-027

- Inputs: `company`, mode (`as-is`, `to-be`, `sync`, `publish`, `status`), packages (`D1,D4`) or `service <name>`, advance mode, language (`skills/jarvis-docs/SKILL.md:92`). Commands: `as-is`, `to-be`, `sync [--range A..B]`, `publish`, `status`, `version` (`skills/jarvis-docs/SKILL.md:175-180`).
- `jarvis_docs.py`: `config`, `catalog`, `start [--commit]`, `path [--service] [--write]`, `tasks [--packages] [--service]`, `status`, `stamp`, `approve --by`, `sync-plan [--range] [--json]`, `trace`, `copy-to-repo`, `finish` (`scripts/jarvis_docs.py:1196-1222`).
- `publish_docs.py`: `local`, `confluence --parent [--title] [--create-path] [--dry-run]`, `confluence-plan --space --parent-id [--site]`, `confluence-record --results`, `attach --page-id --company`, `convert` (`scripts/publish_docs.py:735-770`).
- Validations: `validate_docs.py` checks front matter, headings, no leftover fill markers, cited evidence, diagrams, unique IDs, links; `--coverage`, `--approved` (`skills/jarvis-docs/SKILL.md:129`, `skills/jarvis-docs/SKILL.md:131`).
- Outputs: `<slug>_vN.md` under `<docs.dir>/<group>/<Project>/<mode>/`, `runs.json`, `publish.json`, optional repository copy (`skills/jarvis-docs/SKILL.md:106`, `scripts/jarvis_docs.py:10-22`).
- Limits: verification at most 3 rounds; one open run per mode (`skills/jarvis-docs/SKILL.md:156`, `scripts/jarvis_docs.py:312-321`).

### jarvis-sdlc - FT-028 to FT-031

- Commands: `plan`, `run`, `resume`, `review`, `close`, `answer --text [--by] [--no-resume]`, `approve --approver --reference`, `status [--json]`, `pending`; options `--tool`, `--offline`, `--from <stage>` on `plan` and `run`, `--card-file` on `run` (`scripts/sdlc_run.py:978-1007`). The company is mandatory (`skills/jarvis-sdlc/SKILL.md:30`). `plan`, `run`, `resume`, `review`, `close` and an `answer` that resumes the card refuse to start without Slack, except with `--offline` (`scripts/sdlc_run.py:1034-1039`).
- Outputs: last line `status=<STATUS> key=<KEY>`; exit 0 DONE, 10 NEEDS_INPUT, 11 AWAITING_APPROVAL, 1 FAILED, 12 no credential (`skills/jarvis-sdlc/SKILL.md:42-47`, `scripts/sdlc_result.py:44-47`).
- Readiness conditions (messages): flow not enabled, no approval record, approver unknown or no approvers configured, no reference, no acceptance criteria, card not in the approved status (`scripts/card_ready.py:60-94`).
- CI input: `SDLC_COMMAND` plan, answer, approve, run, resume, review, close or retry; `SDLC_CHAIN=false` runs only the command; green job for card stops, red only for `FAILED` or a configuration error (`scripts/sdlc_ci.py:8-26`, `scripts/sdlc_ci.py:150-153`).
- Slack bridge: `@bot plan KEY`, `@bot <text>`, `@bot ok [KEY]`, `@bot help`; signature and 5-minute freshness required; only the configured channel; one company per bridge; `GET /healthz`, `POST /slack/events` (`setups/slack/bridge.py:10-13`, `setups/slack/bridge.py:22-27`, `setups/slack/bridge.py:356-362`). `slack_notify.py`: `check`, `send`, `thread` (`scripts/slack_notify.py:227-234`).
- Side effects: Jira transitions and comments, branch and pull request through the GitHub API, messages in the Slack thread, artifacts pushed to the artifacts repository (`scripts/sdlc_run.py:1041-1053`, `scripts/open_pr.py:3-11`).

### Dashboards - FT-032, FT-037

- Local: `GET /`, `/api/state`, `/events`, `/api/geral`, `/geral-arquivo`, `/artifact`; 127.0.0.1 only, first free port from 8765 (`scripts/stats_dashboard.py:280-322`, `scripts/stats_dashboard.py:380-389`). Commands: `stats.py start`, `url [--router]`, `summary [--recompute]`, `lanes`, `mark`, `scope`, `profile`, `prompt`, `bind`, `render` (`scripts/stats.py:5865-5883`).
- Central: `GET /healthz` open; pages and read APIs need the read token; `POST /api/ingest` needs the write token; wrong token waits before the reply (`scripts/sdlc_dashboard.py:273-322`). `dashboard_client.py check` tells whether it is configured (`scripts/dashboard_client.py:162`).
- Hooks: the harness fires `stats.py hook` and `ask-link` per event; the hook always exits 0 and records no transcript content (`scripts/stats.py:5358`, `scripts/stats.py:5335`, `scripts/stats.py:53-56`).

### Code graph, RTK - FT-033, FT-034

- `code_graph.py`: `build`, `outline FILE...`, `symbol NAME [--file] [--body] [--lines]`, `usages`, `impact`, `tests-for` (both take files or `--range`, `--depth`), `search`, `slice`, `callers --range`, `features`, `structure [--md] [--hash]`, `check`; Portuguese aliases exist (`scripts/code_graph.py:61`, `scripts/code_graph.py:1366-1393`).
- `rtk_bridge.py`: `status [--json]` (exit 3 unless active), `hook [codex]`, `quiet`, `gain [--root]` (exit 3 when unavailable) (`scripts/rtk_bridge.py:288-318`).

### Installation and configuration - FT-035, FT-036

- `setup.py` flags: `--config`, `--show`, `--remove`, `--disable`, `--enable`, `--non-interactive`, `--skip-test`, `--target`, `--scope`, `--project-dir`, `--artifacts-dir`, `--stats-dir`, `--docs-dir`, `--docs-repo-copy`, `--projects-root`, `--language`, `--company*`, `--jira-*`, `--jev-*` (`setups/setup.py:1019-1052`). Secrets are typed at a secure prompt, never required as flags (`setups/setup.py:1050-1052`).
- `install.py`: `--target` required, `--scope`, `--project`, `--dry-run`, `--codex-hooks all|stats|none` (`setups/install.py:553-558`). `plugin_install.py`: `--project-dir`, `--mode links|plugin`, scope `user|project|local` (`setups/plugin_install.py:640-647`).
- `github/install.py`: `--repo` (must be a git root, else exit 2), `--force`, `--dry-run`; prints the variables to set (`setups/github/install.py:76-92`).
- Environment variables and the configuration schema: see Codebase inventory, Configuration; schema `setups/config_template.py:119-169`.

## Open questions

1. What does "reduced mode" of an unattended feature mean for the result a person sees? The code merges a `reduced` list per stage, but the visible consequence was not traced (`scripts/sdlc_run.py:91-95`, `skills/jarvis-sdlc/SKILL.md:44`).
2. Is the compact flow's two-round Validation limit enforced by a gate or only by the reference? (`skills/jarvis-dev/references/quick.md:9-10`, `scripts/validate_validation.py:74`)
3. Which store is authoritative for project-level decisions, `AD-NNN` in `state.md` or the per-feature decisions log? (`scripts/jarvis_paths.py:15`, `scripts/decisions_log.py:7-10`)
4. No command reviews or removes quarantined lessons; who curates them? (`scripts/lessons.py:232`, `scripts/lessons.py:400-415`)
5. Codex and Copilot drivers are flagged unvalidated, so the unattended flow on those tools is documented only as far as the code goes (`scripts/agent_driver.py:61-111`, `scripts/tests/test_codex.py:7`).
6. The `sdlc_run.py` line citations of the plan and run segments were taken from the function bodies; the full path of `--from <stage>` re-runs (which stage results are discarded) was not traced beyond `scripts/sdlc_run.py:570-575`.
