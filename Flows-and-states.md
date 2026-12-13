# Flows and states - jarvis

## User journeys

Jarvis has four kinds of actor: the developer (jarvis-dev, compact flow), the documenter (jarvis-docs), the delivery team (jarvis-sdlc: planners, an approver, reviewers), and the administrator who installs and configures. Each journey below lists the steps in order, with the capability (BC) of the Domain document it uses (see Domain, BC-001 to BC-035). Features and use cases are defined in another document; here only the path is described.

### Developer: one feature end to end with /jarvis-dev

Capabilities: Domain BC-001, BC-002, BC-004 to BC-011, BC-014, BC-016, BC-017.

| Step | What the developer does or sees | Evidence |
| --- | --- | --- |
| 1 | Types `/jarvis-dev <request>`. The request may carry a company, a Jira key and an explicit "automatic advance" phrase | `skills/jarvis-dev/SKILL.md:88` |
| 2 | The run opens first (`stats.py start`); the first message shows the dashboard link | `skills/jarvis-dev/SKILL.md:98` |
| 3 | Picks the company (options from the configuration file; a single company is only announced) | `skills/jarvis-dev/SKILL.md:174-179` |
| 4 | Constitution: the plan says GENERATE, UPDATE or KEEP per document; with a card, the `jira-history` agent writes the card file; the gate runs | `skills/jarvis-dev/SKILL.md:130-132`, `skills/jarvis-dev/SKILL.md:230` |
| 5 | Confirms the announced scope (Small, Medium, Large, Complex), in the same question as the Constitution | `skills/jarvis-dev/SKILL.md:187` |
| 6 | Specify: spec in EARS, clarify questions, optional discuss; approves the checkpoint | `skills/jarvis-dev/SKILL.md:133-134`, `skills/jarvis-dev/SKILL.md:197-198` |
| 7 | Plan (optional, may be skipped with a stated reason and confirmation) | `skills/jarvis-dev/SKILL.md:197` |
| 8 | Tasks: approves `tasks.md`, and in the same question chooses inline or batches when there are more than about 8 tasks | `skills/jarvis-dev/SKILL.md:117`, `skills/jarvis-dev/SKILL.md:284` |
| 9 | Execute: per task, tests, code, gate, one commit, hash recorded. No question until the Verifier verdict | `skills/jarvis-dev/references/implement.md:98-129`, `skills/jarvis-dev/references/implement.md:218-224` |
| 10 | The Verifier runs automatically after the last task; its PASS plus `validate_state.py` close Execute | `skills/jarvis-dev/SKILL.md:108`, `skills/jarvis-dev/SKILL.md:220` |
| 11 | Validation runs without questions (business-validator and feature-code-reviewer, up to 5 rounds, automatic fixes). The only question is discarding a High finding | `skills/jarvis-dev/SKILL.md:113`, `skills/jarvis-dev/references/final-validation.md:88-91` |
| 12 | The commits are pushed by `push_feature.py` without asking; a protected branch or a rejected push stops and asks | `skills/jarvis-dev/references/final-validation.md:122-139` |
| 13 | Delivery: chooses All, Select or None among `pull-request.md`, `qa-tests.md`, `decisions.md`; the documents are generated and gated | `skills/jarvis-dev/SKILL.md:114`, `skills/jarvis-dev/SKILL.md:150` |
| 14 | Opens the pull request by hand (the flow never does) | `skills/jarvis-dev/SKILL.md:113` |

Between stages the developer gets one question with a recommended option (approve and advance, approve and skip the next optional stage, or adjust). Automatic mode exists only when the developer wrote a literal request for it (`skills/jarvis-dev/SKILL.md:205-209`). A paused feature is resumed from `state.md` and git (`skills/jarvis-dev/SKILL.md:234`).

### Developer: a small change through the compact flow

Capability: Domain BC-012, BC-028.

| Step | What happens | Evidence |
| --- | --- | --- |
| 1 | `/jarvis quick <request>` (or the router triage picks the compact lane) | `skills/jarvis/SKILL.md:84`, `skills/jarvis/SKILL.md:133` |
| 2 | Run opens with the compact profile; company chosen; Constitution digest read, never generated | `skills/jarvis-dev/references/quick.md:30-32` |
| 3 | Inline spec (problem, 1-3 acceptance criteria, out of scope, assumptions) | `skills/jarvis-dev/references/quick.md:40-49` |
| 4 | `tasks.md` with 1-3 tasks, `Profile: quick`; the single question: approve and implement, full flow instead, or adjust | `skills/jarvis-dev/references/quick.md:57-71` |
| 5 | Execute per task without Verifier; `validate_state.py` in the quick profile | `skills/jarvis-dev/references/quick.md:79-89` |
| 6 | Validation, at most 2 rounds, then push; closing summary with no Delivery question | `skills/jarvis-dev/references/quick.md:93-120` |
| 7 | If the change grows (a fourth file, a new component, a sensitive surface, a task that fails the gate 3 times) the flow offers the full flow | `skills/jarvis-dev/references/quick.md:55`, `skills/jarvis-dev/references/quick.md:91` |

### Documenter: a system with /jarvis-docs (as-is, then sync and publish)

Capabilities: Domain BC-018, BC-020, BC-021, BC-022.

| Step | What happens | Evidence |
| --- | --- | --- |
| 1 | `/jarvis-docs as-is`; run opens with the documentation profile; company chosen | `skills/jarvis-docs/SKILL.md:102`, `skills/jarvis-docs/SKILL.md:139-141` |
| 2 | Mode (as-is, to-be, sync, publish, status); `status` shows versions and staleness and warns when the checkout lacks the documented commit, with one question (pin, update, cancel) | `skills/jarvis-docs/SKILL.md:124`, `skills/jarvis-docs/SKILL.md:152` |
| 3 | Scope: run N opens, packages selected (all is recommended in a first run) | `skills/jarvis-docs/SKILL.md:153` |
| 4 | Tasks: one task per document, in waves, written to `tasks_vN.md` | `skills/jarvis-docs/SKILL.md:154`, `scripts/jarvis_docs.py:460-468` |
| 5 | Generation wave by wave: Discovery (D2) first, then independent packages, then those that depend on the domain and data, then D12 | `scripts/jarvis_docs.py:460-465`, `skills/jarvis-docs/SKILL.md:155` |
| 6 | Verification: `validate_docs.py --coverage`, then `docs-verifier`, at most 3 rounds | `skills/jarvis-docs/references/stages.md:106-112` |
| 7 | Approval: one question; `jarvis_docs.py approve` sets `status: approved` | `skills/jarvis-docs/references/stages.md:114-116`, `scripts/jarvis_docs.py:1123-1131` |
| 8 | Publication: always asks Local or Confluence (and the base path for Confluence); `finish` closes the run | `skills/jarvis-docs/SKILL.md:112`, `skills/jarvis-docs/references/stages.md:118-120`, `scripts/jarvis_docs.py:1170-1174` |
| 9 | Later, after code changes: `sync` computes the stale packages, the documenter picks all, a selection or none, and the run repeats on that selection | `skills/jarvis-docs/references/sync.md:19-25`, `scripts/jarvis_docs.py:880-933` |
| 10 | `publish` alone republishes approved documents | `skills/jarvis-docs/SKILL.md:152`, `skills/jarvis-docs/SKILL.md:178` |

### Delivery team: a card through jarvis-sdlc

Capabilities: Domain BC-023 to BC-027.

| Step | Actor | What happens | Evidence |
| --- | --- | --- | --- |
| 1 | Planner in Slack | Mentions the bot with `plan <KEY>` in the configured channel; the bridge validates the key and dispatches a `repository_dispatch` | `setups/slack/bridge.py:279-292`, `setups/slack/bridge.py:155-163` |
| 2 | GitHub Actions | `jarvis-sdlc.yml` runs `sdlc_ci.py`, which runs `sdlc_run.py plan` | `setups/github/workflows/jarvis-sdlc.yml:9-10`, `setups/github/workflows/jarvis-sdlc.yml:120`, `scripts/sdlc_ci.py:157-178` |
| 3 | Orchestrator | Constitution, Specify and optional Plan; every doubt becomes a question in the thread (status NEEDS_INPUT) | `scripts/sdlc_run.py:78-81`, `skills/jarvis-sdlc/references/policy.md:5` |
| 4 | Team in Slack | Answers in the thread; the bridge turns any other message into an `answer` command, attributed to the approver name or the Slack user | `setups/slack/bridge.py:299-301`, `scripts/sdlc_run.py:716-727` |
| 5 | Orchestrator | Planning ends in AWAITING_APPROVAL | `scripts/sdlc_run.py:579-580` |
| 6 | Approver in Slack | Writes `ok` or `approve`; the bridge accepts it only from a configured approver and sends the permalink of the message as the reference | `setups/slack/bridge.py:62-64`, `setups/slack/bridge.py:293-298` |
| 7 | Orchestrator | `approve` is checked against the company approvers; the default chain then runs `approve`, `run`, `review` in one job | `scripts/sdlc_run.py:729-746`, `scripts/sdlc_ci.py:149-154` |
| 8 | Orchestrator | `run` checks the card (criteria, status, approval), puts the repository on the card branch, moves the card to in progress, then runs tasks, execute, validation, push, delivery and the pull request | `scripts/sdlc_run.py:598-622`, `scripts/sdlc_run.py:588-596`, `scripts/sdlc_run.py:82-89` |
| 9 | Orchestrator | On DONE the card moves to in review with the pull request link | `scripts/sdlc_run.py:581-583` |
| 10 | Review agents | Review rounds with fix and push rounds up to a limit; the last round with a blocking finding asks a person | `scripts/sdlc_run.py:655-698` |
| 11 | Human reviewer | Reviews and merges the pull request; the flow never merges | `scripts/sdlc_run.py:27-29` |
| 12 | Close workflow | After the deploy (or the merge, when configured) `close` moves the card to done and tells the thread | `scripts/sdlc_run.py:700-712`, `setups/github/workflows/jarvis-sdlc-close.yml:19-33` |

Every execution sends a start and an end message to the card thread (`scripts/sdlc_run.py:336-351`).

### Administrator: installing and configuring

Capability: Domain BC-035.

| Step | What happens | Evidence |
| --- | --- | --- |
| 1 | Runs `setups/setup.py`: it picks the configuration file, creating it from a seed on first use and backing it up when new properties must be added | `setups/setup.py:1062-1077` |
| 2 | Step 1 of 5, installation of skills and agents (target claude, copilot, codex or all; scope user or project; mode links or plugin) | `setups/setup.py:1132-1133`, `setups/install.py:553-558`, `setups/plugin_install.py:640-647` |
| 3 | Step 2 of 5, artifacts directory | `setups/setup.py:1134-1135` |
| 4 | Step 3 of 5, Jira credentials per company (optional) | `setups/setup.py:1136-1137` |
| 5 | Step 4 of 5, JEV (optional); step 5 of 5, RTK (optional) | `setups/setup.py:1138-1141` |
| 6 | Saves the configuration and persists the path in an environment variable | `setups/setup.py:1143-1145` |
| 7 | Later operations: `--show`, `--disable`, `--enable`, `--remove`, JEV-only changes | `setups/setup.py:1084-1131` |
| 8 | For jarvis-sdlc: installs the four workflows in the code repository, runs the Slack bridge and optionally the central dashboard | `setups/github/install.py:74`, `setups/slack/bridge.py:382`, `scripts/sdlc_dashboard.py:370` |

## Business workflows

Seven pipelines carry the business weight. Each is a sequence of stages with an entry gate, an exit gate and decision points; a gate is a script whose non-zero exit stops the flow (`skills/jarvis-dev/SKILL.md:126`).

### jarvis-dev full flow

| Stage | Performed by | Entry gate | Exit gate | Decision point | Evidence |
| --- | --- | --- | --- | --- | --- |
| Company | orchestrator | none | `jarvis_company.py resolve` = 0 | which company when two or more | `skills/jarvis-dev/SKILL.md:213-215`, `skills/jarvis-dev/SKILL.md:177` |
| Constitution | orchestrator, `jira-history` | none | `validate_constitution.py` | scope confirmation | `skills/jarvis-dev/SKILL.md:216` |
| Specify | orchestrator | Constitution gate | `validate_spec.py --checkpoint` | approve, skip Plan | `skills/jarvis-dev/SKILL.md:217` |
| Plan (optional) | orchestrator | spec checkpoint | `validate_plan.py --checkpoint` | skip with reason | `skills/jarvis-dev/SKILL.md:218` |
| Tasks | orchestrator | plan or spec checkpoint | `validate_tasks.py --checkpoint` | inline or batches | `skills/jarvis-dev/SKILL.md:219` |
| Execute | orchestrator or `phase-batch-worker`, then `verifier` | tasks checkpoint | Verifier PASS and `validate_state.py` | none asked | `skills/jarvis-dev/SKILL.md:220` |
| Validation | two fresh reviewers per round | `validate_state.py` | `validate_validation.py` and `push_feature.py` | discard of a High finding | `skills/jarvis-dev/SKILL.md:221` |
| Delivery | writers selected by the user | `validate_validation.py` and the selection | `validate_resume.py --docs` | which documents | `skills/jarvis-dev/SKILL.md:222` |

After the exit gate of any stage, the guardrails check of the company runs when configured, and after Execute, Validation and Delivery the company custom agent runs; a FAIL is never a gate but becomes a question (`skills/jarvis-dev/SKILL.md:121-122`, `skills/jarvis-dev/SKILL.md:205`). Gates chain backwards: the tasks checkpoint re-checks the spec, Validation re-checks completion, Delivery re-checks Validation (see Domain, CTX-003).

### The Execute loop per task

1. Pick the task, check dependencies, load only the conventions of the task agent (`skills/jarvis-dev/references/implement.md:37-48`).
2. State the plan, write tests derived from the acceptance criteria, implement (`skills/jarvis-dev/references/implement.md:49-97`).
3. Run `run_gate.py` at the task level (`check`, `quick` or `full`). Non-zero stops; the script normalizes line endings, reuses a passing result for the same tree, kills a hung command, and fails a lower test count (`skills/jarvis-dev/references/implement.md:98-114`).
4. Post-gate review, then add only the task files and make one atomic commit checked by `check_commit.py` (`skills/jarvis-dev/references/implement.md:218-224`, `skills/jarvis-dev/SKILL.md:107`).
5. Record `Hash` and mark the task, commit first. A session that dropped between the two is recovered by `validate_tasks.py --commits` (`skills/jarvis-dev/references/implement.md:224`, `skills/jarvis-dev/SKILL.md:142`).
6. Last task of a phase: run the `check` level. Full build only once, in the Verifier (`skills/jarvis-dev/SKILL.md:106`).
7. In batch mode, a worker runs a batch of about 7 tasks and returns a summary; the orchestrator owns `tasks.md` (`skills/jarvis-dev/references/implement.md:27`, `skills/jarvis-dev/SKILL.md:284`).
8. A gate still red after 3 attempts stops the flow even in automatic mode (`skills/jarvis-dev/SKILL.md:207`).
9. After the last task, a fresh Verifier runs, at most 3 iterations before escalating; its signals become lessons (`skills/jarvis-dev/SKILL.md:108`, `skills/jarvis-dev/SKILL.md:285`).

### The Validation rounds

1. Entry gate `validate_state.py`; path of the report; the git surface is computed once per round (`skills/jarvis-dev/references/final-validation.md:37-56`).
2. Round N (1 to 5): `business-validator` and `feature-code-reviewer` run in parallel as fresh agents; from round 2 the business validator runs only after a DOES_NOT_MEET, and the reviewer gets the delta of the fixes (`skills/jarvis-dev/references/final-validation.md:58-69`).
3. Clean round means reviewer APPROVED and business MEETS (`skills/jarvis-dev/references/final-validation.md:69`).
4. Otherwise all findings are fixed without asking: tests first, one gate for the round, one commit per fix, hash in the Fixes table. Medium and Low may be discarded with a reason, a High only with user approval (`skills/jarvis-dev/references/final-validation.md:71-91`).
5. Round 5 not clean: fix and escalate to the user with three paths (a sixth round, manual adjustment, accept the risk on record) (`skills/jarvis-dev/references/final-validation.md:98-102`).
6. If any fix was made, a fresh Verifier runs once, incrementally, at most 3 times (`skills/jarvis-dev/references/final-validation.md:104-108`).
7. Report, lessons, `validate_validation.py`, guardrails and custom agent, then `push_feature.py` (`skills/jarvis-dev/references/final-validation.md:110-139`).

### Compact flow

Four stages (Specify inline, Tasks, Execute, Validation), one question, at most 2 validation rounds, push, no Verifier and no Delivery (`skills/jarvis-dev/references/quick.md:3-12`, `skills/jarvis-dev/references/quick.md:93-98`). A round 2 that is not clean escalates to the user even in automatic mode (`skills/jarvis-dev/references/quick.md:98`). The Constitution is a precondition, never a stage (`skills/jarvis-dev/references/quick.md:32`).

### Router triage

1. Without a named agent, the JEV route call runs first, with action act, hint, defer, shadow or unavailable (`skills/jarvis/SKILL.md:94-107`).
2. Does the request change code? No: direct lane, one or more agents (`skills/jarvis/SKILL.md:138`).
3. Yes: size it with the code graph; the compact lane needs all the criteria (3 files, nothing new, nothing sensitive); otherwise full (`skills/jarvis/SKILL.md:133`, `skills/jarvis/SKILL.md:139`).
4. In doubt, full. The lane is announced in one line (`skills/jarvis/SKILL.md:140-141`).
5. Documenting a whole system goes to jarvis-docs regardless of lane (`skills/jarvis/SKILL.md:136`).

### jarvis-docs stages

| Stage | Exit | Wait or limit | Evidence |
| --- | --- | --- | --- |
| Mode | the mode | to-be without as-is: warn and offer | `skills/jarvis-docs/SKILL.md:152` |
| Scope | packages confirmed | run pinned to a commit cannot be pinned to another until finished | `skills/jarvis-docs/SKILL.md:153`, `scripts/jarvis_docs.py:312-321` |
| Tasks | tasks confirmed | one task per document | `skills/jarvis-docs/SKILL.md:154` |
| Generation | every task written and stamped | waves of independent packages | `skills/jarvis-docs/SKILL.md:155` |
| Verification | gate green and no High finding | at most 3 rounds | `skills/jarvis-docs/SKILL.md:156` |
| Approval | approved packages | one question | `skills/jarvis-docs/SKILL.md:157` |
| Publication | published | destination always asked, even in automatic mode | `skills/jarvis-docs/SKILL.md:112`, `skills/jarvis-docs/SKILL.md:158` |

Confluence publication goes through the Atlassian MCP when it reaches the company site, otherwise through the REST API with the company credentials, otherwise Local is offered (`skills/jarvis-docs/references/publishing.md:20-30`). A sync run starts from the staleness plan (`skills/jarvis-docs/references/sync.md:19-25`).

### jarvis-sdlc plan and run segments

| Segment | Stage | Runs the LLM tool | Optional | Evidence |
| --- | --- | --- | --- | --- |
| plan | constitution, specify | yes | no | `scripts/sdlc_run.py:79-80` |
| plan | plan | yes | yes | `scripts/sdlc_run.py:81` |
| run | approve | yes | no | `scripts/sdlc_run.py:82` |
| run | tasks, execute, validation | yes | no | `scripts/sdlc_run.py:83-85` |
| run | push | no | no | `scripts/sdlc_run.py:86` |
| run | delivery | yes | no | `scripts/sdlc_run.py:87` |
| run | pr | no | no | `scripts/sdlc_run.py:88` |

Per stage, the orchestrator does this:

1. Start the stage and call the LLM tool once per attempt, with a fresh session (`scripts/sdlc_run.py:492-498`).
2. A tool that cannot start fails the card with `tool-unavailable` (`scripts/sdlc_run.py:499-501`). A usage limit with no credential left fails with `limit` and exit 12 (`scripts/sdlc_run.py:508-512`, `scripts/sdlc_result.py:215-216`).
3. A stage result of `needs_input` stops with NEEDS_INPUT; `failed` stops with FAILED; a skip is accepted only for an optional stage (`scripts/sdlc_run.py:523-535`).
4. The gates of the stage run (the same scripts as jarvis-dev). Red feeds the output back to the next attempt, up to the configured attempts (default 3), then FAILED with `gate-red` (`scripts/sdlc_run.py:143-162`, `scripts/sdlc_run.py:552-555`, `scripts/sdlc_run.py:72`).
5. After a green gate, the guardrails check runs; a FAIL stops with NEEDS_INPUT and marker `guardrail-fail`. An answer starting with "proceed" accepts it, any other is the fix instruction (`scripts/sdlc_run.py:544-548`, `scripts/sdlc_run.py:430-443`).
6. Deterministic stages: `push` refused becomes NEEDS_INPUT `push-protected`; `pr` failure becomes FAILED `pr-open` (`scripts/sdlc_run.py:476-490`).
7. The run segment starts only when `card_ready.py` rules pass: flow enabled, approval from a listed approver with a reference, acceptance criteria on the card, card in the approved status (`scripts/card_ready.py:5-13`, `scripts/card_ready.py:60-95`). Otherwise the card stays AWAITING_APPROVAL with `card-not-ready` (`scripts/sdlc_run.py:618-621`). A new run after development started re-checks only that the flow is still enabled for the company and that the approval is still valid; the acceptance-criteria and status checks are skipped (`scripts/sdlc_run.py:612-617`).
8. A stop in the run segment adds a blocked comment on the card (`scripts/sdlc_run.py:576-578`).
9. Retries: a workflow on cron `17,47 * * * *` resumes cards that failed with `limit`, in order, and stops at the first card that still has no credential (`setups/github/workflows/jarvis-sdlc-retry.yml:5-8`, `scripts/sdlc_ci.py:160-171`).
10. Locks: one orchestrator per card (`run.lock`) and one workflow job per card key (`scripts/sdlc_run.py:799-808`, `setups/github/workflows/jarvis-sdlc.yml:37-39`).
11. Review: round N reviews the pull request; blocking findings (High by default) go to a fix stage and a push, then round N+1; at `max_rounds` (default 3) a person is asked, and each answer buys one more round (`scripts/sdlc_run.py:93-94`, `scripts/sdlc_run.py:662-698`).

The policy for what stops a stage in each segment is in `skills/jarvis-sdlc/references/policy.md:5-29`.

## Sequence diagrams

Four flows are drawn. Each has the image reference and the structured description a diagram agent draws from.

### jarvis-dev feature flow

![jarvis-dev feature flow](assets/seq-jarvis-dev.png)

Participants: Developer; Orchestrator (the LLM tool running the jarvis-dev skill); Gate scripts (`run_gate.py`, `validate_*.py`, `check_commit.py`); Verifier and Validation agents (subagents); Git remote.

1. Developer -> Orchestrator: `/jarvis-dev <request>` (sync) `skills/jarvis-dev/SKILL.md:88`
2. Orchestrator -> Gate scripts: `stats.py start`, then company list and resolve (sync) `skills/jarvis-dev/SKILL.md:98`, `skills/jarvis-dev/SKILL.md:174-178`
3. Orchestrator -> Gate scripts: `validate_constitution.py --plan`, generate or update, `--stamp`, gate (sync) `skills/jarvis-dev/SKILL.md:130-132`
4. Orchestrator -> Developer: summary and one question (scope, approve and advance) (sync) `skills/jarvis-dev/SKILL.md:205`
5. Developer -> Orchestrator: approval (return)
6. Orchestrator -> Gate scripts: `validate_spec.py --checkpoint`, `validate_plan.py --checkpoint` when a Plan exists, `validate_tasks.py --checkpoint` (sync) `skills/jarvis-dev/SKILL.md:134-137`
7. opt [Plan not skipped] Orchestrator -> Developer: question with the reason to skip the Plan `skills/jarvis-dev/SKILL.md:197`
8. loop [each task] Orchestrator -> Gate scripts: `run_gate.py --level quick|full|check --task` (sync) `skills/jarvis-dev/references/implement.md:98-114`
9. alt [gate red, fewer than 3 attempts] Gate scripts -> Orchestrator: non-zero exit, fix and run again; [3 attempts] Orchestrator -> Developer: stop and ask `skills/jarvis-dev/SKILL.md:207`
10. Orchestrator -> Gate scripts: `check_commit.py`, then `git commit`, then record `Hash` (sync) `skills/jarvis-dev/references/implement.md:218-224`
11. Orchestrator -> Verifier: dispatch after the last task (sync) `skills/jarvis-dev/SKILL.md:108`
12. Verifier -> Orchestrator: verdict and signals (return); Orchestrator -> Gate scripts: `validate_state.py`
13. loop [Validation round, at most 5] Orchestrator -> Validation agents: business-validator and feature-code-reviewer in parallel (async) `skills/jarvis-dev/references/final-validation.md:58-65`
14. Validation agents -> Orchestrator: findings (return)
15. opt [findings] Orchestrator -> Gate scripts: one gate for the round, one commit per fix `skills/jarvis-dev/references/final-validation.md:75-82`
16. alt [High finding to discard] Orchestrator -> Developer: ask approval `skills/jarvis-dev/references/final-validation.md:91`
17. opt [fixes made] Orchestrator -> Verifier: run again, incremental `skills/jarvis-dev/references/final-validation.md:104-106`
18. Orchestrator -> Gate scripts: `validate_validation.py`, then `push_feature.py` (sync) `skills/jarvis-dev/references/final-validation.md:119-130`
19. Gate scripts -> Git remote: `git push` (sync); alt [PROTECTED or REJECTED] Orchestrator -> Developer: stop and ask `skills/jarvis-dev/references/final-validation.md:137-138`
20. Orchestrator -> Developer: Delivery selection question, then documents and `validate_resume.py` `skills/jarvis-dev/SKILL.md:114`

### Hook events to the dashboards

![Hook events to the dashboards](assets/seq-stats-hooks.png)

Participants: LLM tool harness; `stats.py hook`; Statistics store (JSONL files); Local dashboard (detached process); Browser; Central dashboard (optional).

1. Harness -> stats.py hook: hook event JSON on stdin (async) `skills/jarvis-dev/SKILL.md:12-62`, `scripts/stats.py:5358-5367`
2. stats.py hook -> stats.py hook: ignore the payload when the session id or event name is missing `scripts/stats.py:5219-5223`
3. stats.py hook -> Statistics store: append records (gate, commit, ask, answer, prompt, stop, subagent start and stop) `scripts/stats.py:5239-5316`
4. alt [prompt invokes a Jarvis skill, or a Skill call] stats.py hook -> Statistics store: open a new execution `scripts/stats.py:5249-5251`, `scripts/stats.py:5298-5301`
5. opt [important record or consolidation interval elapsed] stats.py hook -> Statistics store: consolidate the flow `scripts/stats.py:5317-5328`
6. opt [important record] stats.py hook -> Local dashboard: start the detached process if none runs (a marker younger than 10 s blocks a second start) `scripts/stats.py:5330-5331`, `scripts/stats.py:5101-5133`
7. stats.py hook -> Harness: exit 0 always, errors only to `errors.log` `scripts/stats.py:5358-5368`
8. loop [every scan interval] Local dashboard -> Statistics store: scan session files and reconsolidate changed flows `scripts/stats_dashboard.py:423-434`
9. Browser -> Local dashboard: `GET /events` (SSE) `scripts/stats_dashboard.py:341-362`
10. Local dashboard -> Browser: `state` events on change, ping when idle (async)
11. opt [central dashboard configured] Local dashboard -> Central dashboard: `POST /api/ingest` with flow snapshots (async, errors ignored) `scripts/stats_dashboard.py:407-410`, `scripts/dashboard_client.py:104-155`
12. alt [no change for the idle limit, default 30 min] Local dashboard -> Local dashboard: shut down and remove its record `scripts/stats_dashboard.py:429-433`, `scripts/stats_dashboard.py:443-445`
13. Harness -> stats.py ask-link: PreToolUse on AskUserQuestion (sync) `scripts/stats.py:5335-5352`
14. stats.py ask-link -> Harness: `systemMessage` with the dashboard link `scripts/stats.py:5352`

### jarvis-sdlc card run

![jarvis-sdlc card run](assets/seq-sdlc-card.png)

Participants: Planner and approver (Slack users); Slack bridge; GitHub Actions; Orchestrator (`sdlc_ci.py`, `sdlc_run.py`); LLM tool and gates; Jira; GitHub API; Git (local repository and remote); Slack thread.

1. Planner -> Slack bridge: mention `plan <KEY>` (async via Slack) `setups/slack/bridge.py:279-292`
2. Slack bridge -> GitHub Actions: `repository_dispatch` type `jarvis-sdlc` (sync) `setups/slack/bridge.py:289-303`
3. GitHub Actions -> Orchestrator: `sdlc_ci.py` runs `plan` `setups/github/workflows/jarvis-sdlc.yml:120`, `scripts/sdlc_ci.py:157-178`
4. Orchestrator -> Slack thread: start message `scripts/sdlc_run.py:339`
5. loop [constitution, specify, plan] Orchestrator -> LLM tool and gates: stage prompt, then the gate scripts `scripts/sdlc_run.py:492-498`, `scripts/sdlc_run.py:542`
6. alt [doubt] Orchestrator -> Slack thread: NEEDS_INPUT end message with the question; Planner -> Slack bridge: answer; Slack bridge -> GitHub Actions: `answer` command `scripts/sdlc_run.py:523-525`, `setups/slack/bridge.py:299-301`
7. Orchestrator -> Slack thread: AWAITING_APPROVAL end message `scripts/sdlc_run.py:579-580`
8. Approver -> Slack bridge: `ok`; Slack bridge -> GitHub Actions: `approve` with approver and permalink `setups/slack/bridge.py:293-298`
9. Orchestrator -> Jira: move to the approved status and comment `scripts/sdlc_run.py:744`
10. Orchestrator -> Jira: read the card, check criteria and status (`card_ready`) `scripts/sdlc_run.py:607-621`
11. alt [not ready] Orchestrator -> Slack thread: AWAITING_APPROVAL with `card-not-ready` `scripts/sdlc_run.py:618-621`
12. Orchestrator -> Git (local repository and remote): fetch, create or check out the card branch `scripts/open_pr.py:68-91`
13. Orchestrator -> Jira: move to in progress `scripts/sdlc_run.py:595`
14. loop [tasks, execute, validation, push, delivery, pr] Orchestrator -> LLM tool and gates: stage run with retry on red gate, up to the attempts `scripts/sdlc_run.py:492-555`
15. alt [no credential] Orchestrator -> Slack thread: FAILED with limit; later GitHub Actions (cron) -> Orchestrator: `retry` resumes `scripts/sdlc_run.py:508-512`, `scripts/sdlc_ci.py:160-171`
16. Orchestrator -> GitHub API: open the pull request (`open_pr.py open`) `scripts/sdlc_run.py:158`
17. Orchestrator -> Jira: move to in review with the link `scripts/sdlc_run.py:582`
18. loop [review rounds up to max_rounds] Orchestrator -> LLM tool: review, fix and push stages; Orchestrator -> GitHub API: comment per round `scripts/sdlc_run.py:665-698`
19. alt [blocking finding in the last round] Orchestrator -> Slack thread: NEEDS_INPUT `review-rounds` `scripts/sdlc_run.py:684-689`
20. GitHub Actions -> Orchestrator: `close` after the merge or deploy; Orchestrator -> Jira: move to done; Orchestrator -> Slack thread: closed message `scripts/sdlc_run.py:700-712`

### Documentation run

![Documentation run](assets/seq-docs-run.png)

Participants: User; Orchestrator (jarvis-docs skill); `jarvis_docs.py`; Writer agents; `validate_docs.py`; `docs-verifier`; `publish_docs.py`; Destination (Local folder or Confluence).

1. User -> Orchestrator: `/jarvis-docs as-is` (sync) `skills/jarvis-docs/SKILL.md:92`
2. Orchestrator -> jarvis_docs.py: `status` (versions, staleness, divergence warning) `skills/jarvis-docs/SKILL.md:124`
3. Orchestrator -> jarvis_docs.py: `start --mode as-is` opens run N `scripts/jarvis_docs.py:303-329`
4. Orchestrator -> jarvis_docs.py: `tasks` writes `tasks_vN.md` `scripts/jarvis_docs.py:585-595`
5. loop [wave] Orchestrator -> jarvis_docs.py: `path <package> --write` returns the `_vN` path and checks the first box `scripts/jarvis_docs.py:429-442`
6. Orchestrator -> Writer agents: payload with the D2 inventory and the writing contract (async within a wave) `skills/jarvis-docs/references/stages.md:79-104`
7. Writer agents -> Orchestrator: document written (or returned content for read-only writers) (return)
8. Orchestrator -> jarvis_docs.py: `stamp` records commit and file hashes, checks the last box `scripts/jarvis_docs.py:785-806`
9. loop [Verification, at most 3 rounds] Orchestrator -> validate_docs.py: `--coverage` gate `skills/jarvis-docs/references/stages.md:108-112`
10. Orchestrator -> docs-verifier: sample of claims against the code; docs-verifier -> Orchestrator: findings `skills/jarvis-docs/references/stages.md:111`
11. Orchestrator -> User: summary and one approval question `skills/jarvis-docs/references/stages.md:116`
12. Orchestrator -> jarvis_docs.py: `approve` sets `status: approved` `scripts/jarvis_docs.py:1123-1131`
13. Orchestrator -> User: Local or Confluence, always asked `skills/jarvis-docs/references/publishing.md:5-12`
14. Orchestrator -> validate_docs.py: `--approved` gate `skills/jarvis-docs/SKILL.md:131`
15. alt [Local] Orchestrator -> publish_docs.py: `local` writes the `published/` folder `skills/jarvis-docs/SKILL.md:132`
16. alt [Confluence by MCP] Orchestrator -> publish_docs.py: `confluence-plan`; Orchestrator -> Destination: create or update pages through the MCP; Orchestrator -> publish_docs.py: `confluence-record` `skills/jarvis-docs/SKILL.md:132`
17. alt [Confluence by API] Orchestrator -> publish_docs.py: `confluence` (REST with the company credentials) `skills/jarvis-docs/SKILL.md:132`
18. Orchestrator -> jarvis_docs.py: `finish` closes run N `scripts/jarvis_docs.py:376-387`

## State machines

Four lifecycles are drawn; the lesson lifecycle is a table. Status values are taken from the code. Where a state is a stage name rather than a stored status, this is stated.

### Feature lifecycle

![Feature lifecycle](assets/sm-feature.png)

The feature has no single status column. Its state is the stage in progress, shown on the dashboard with the stage statuses pending, running, done, inline, skipped and na, and the feature statuses completed, in progress and idle (`scripts/stats.py:175-179`). Stage order and gates come from `skills/jarvis-dev/SKILL.md:213-222`. The stage names are stage states inferred from that table.

States (kind):

- Opened (initial): run opened by `stats.py start` `skills/jarvis-dev/SKILL.md:98`
- Company chosen (stage) `skills/jarvis-dev/SKILL.md:215`
- Constitution (stage) `skills/jarvis-dev/SKILL.md:216`
- Specify (stage) `skills/jarvis-dev/SKILL.md:217`
- Plan (optional stage) `skills/jarvis-dev/SKILL.md:218`
- Tasks (stage) `skills/jarvis-dev/SKILL.md:219`
- Execute (stage, includes the Verifier) `skills/jarvis-dev/SKILL.md:220`
- Validation (stage) `skills/jarvis-dev/SKILL.md:221`
- Pushed (stage milestone, closes Validation) `skills/jarvis-dev/SKILL.md:221`
- Delivery (stage) `skills/jarvis-dev/SKILL.md:222`
- Waiting for the user (blocking state, inferred from the stop rules) `skills/jarvis-dev/SKILL.md:207`
- Handed to the full flow (final for the compact flow) `skills/jarvis-dev/references/quick.md:55`
- Completed (final) `scripts/stats.py:175`, `scripts/stats.py:166-169`

Transitions (State A -> State B: event [guard] / action):

1. Opened -> Company chosen: company answered or single company [`resolve` = 0] / announce company
2. Company chosen -> Constitution: always [every new feature starts here] `skills/jarvis-dev/SKILL.md:88`
3. Constitution -> Specify: scope confirmed [Constitution gate = 0] / `stats.py scope`
4. Specify -> Plan: approved [`validate_spec --checkpoint` = 0, Plan not skipped]
5. Specify -> Tasks: approved and Plan skipped [reason stated, user confirmed] `skills/jarvis-dev/SKILL.md:197`
6. Plan -> Tasks: architectural review approved [`validate_plan --checkpoint` = 0]
7. Tasks -> Execute: approved [`validate_tasks --checkpoint` = 0, chains spec and plan checkpoints] `skills/jarvis-dev/SKILL.md:137`
8. Execute -> Validation: last task committed and Verifier PASS [`validate_state` = 0] / lessons added `skills/jarvis-dev/SKILL.md:108`
9. Execute -> Execute: Verifier FAIL [fewer than 3 iterations] / fix tasks and re-verify `skills/jarvis-dev/SKILL.md:285`
10. Validation -> Validation: round not clean [round fewer than 5] / fixes and a new round `skills/jarvis-dev/references/final-validation.md:100`
11. Validation -> Pushed: gate green [`validate_validation` = 0] / `push_feature.py` result PUSHED, UP_TO_DATE or NO_REMOTE `skills/jarvis-dev/references/final-validation.md:134-136`
12. Validation -> Waiting for the user: round 5 not clean, High finding to discard, PROTECTED or REJECTED push `skills/jarvis-dev/references/final-validation.md:91`, `skills/jarvis-dev/references/final-validation.md:102`, `skills/jarvis-dev/references/final-validation.md:137-138`
13. Waiting for the user -> Validation or Delivery: user decision recorded / continue
14. Pushed -> Delivery: selection answered (All, Select, None) `skills/jarvis-dev/SKILL.md:114`
15. Delivery -> Completed: `validate_resume --docs <selection>` = 0 [or `none`]
16. Any stage -> Waiting for the user: gate red after 3 attempts, Constitution conflict, blast-radius action, guardrail or custom agent FAIL `skills/jarvis-dev/SKILL.md:207`
17. Compact flow: Validation -> Completed: push done, no Delivery `skills/jarvis-dev/references/quick.md:105-107`, `scripts/stats.py:166-169`
18. Compact flow: Specify, Tasks or Execute -> Handed to the full flow: change grows and user accepts `skills/jarvis-dev/references/quick.md:55`, `skills/jarvis-dev/references/quick.md:91`

### Task lifecycle

![Task lifecycle](assets/sm-task.png)

A task is a block of `tasks.md`; it has no status field. Its state is inferred from the checkboxes of `Done when` and from the `Hash` field written after the commit (`skills/jarvis-dev/references/tasks-template.md:80-104`, `skills/jarvis-dev/references/implement.md:224`). States below are inferred from those fields and the steps of `implement.md`.

States:

- Pending (initial): no Hash, boxes empty
- Blocked: a dependency is not done `skills/jarvis-dev/references/implement.md:41-47`
- Implementing: plan stated, tests and code being written `skills/jarvis-dev/references/implement.md:49-97`
- Gate running `skills/jarvis-dev/references/implement.md:98-114`
- Gate green, reviewed `skills/jarvis-dev/references/implement.md:131`
- Committed: commit exists, Hash not yet written `skills/jarvis-dev/references/implement.md:218-224`
- Done (final): Hash recorded and boxes marked `skills/jarvis-dev/references/implement.md:224`
- Escalated (final for the run): gate still red after 3 attempts `skills/jarvis-dev/SKILL.md:207`, `skills/jarvis-dev/references/quick.md:91`

Transitions:

1. Pending -> Blocked: task picked [dependency not done] / ask whether to do the dependency first
2. Blocked -> Implementing: dependency done
3. Pending -> Implementing: task picked [dependencies done] / state the plan
4. Implementing -> Gate running: code and tests written / `run_gate.py --task`
5. Gate running -> Implementing: non-zero exit [fewer than 3 attempts] / fix `skills/jarvis-dev/SKILL.md:126`
6. Gate running -> Gate green, reviewed: exit 0 [test count not lower] `skills/jarvis-dev/references/implement.md:101`
7. Gate running -> Escalated: red [3 attempts] / stop and ask
8. Gate green, reviewed -> Committed: `check_commit.py` ok / `git commit` `skills/jarvis-dev/SKILL.md:107`
9. Committed -> Done: commit exists / write `Hash`, mark the task
10. Committed -> Done: session dropped before the annotation / `validate_tasks --commits` reconciles `skills/jarvis-dev/SKILL.md:142`

### Card run lifecycle

![Card run lifecycle](assets/sm-card.png)

States are the values of the `status` of `result.json`, plus the limit flag and the closed marker: RUNNING, NEEDS_INPUT, AWAITING_APPROVAL, FAILED, DONE (`scripts/sdlc_result.py:44-47`). Exit codes: 0, 10, 11, 1 and 12 when `limit` is set (`scripts/sdlc_result.py:46-47`, `scripts/sdlc_result.py:212-217`). A card that never ran has no `result.json` (`scripts/sdlc_result.py:75-80`).

States:

- Never ran (initial) `scripts/sdlc_run.py:626-627`
- RUNNING `scripts/sdlc_result.py:69-72`
- NEEDS_INPUT `scripts/sdlc_run.py:523-525`
- AWAITING_APPROVAL `scripts/sdlc_run.py:579-580`
- FAILED (with `limit` true it is the LIMIT state, exit 12) `scripts/sdlc_run.py:508-512`
- DONE `scripts/sdlc_run.py:583`
- Closed (final; `closed_at` set, status unchanged) `scripts/sdlc_run.py:707-709`

Transitions:

1. Never ran -> RUNNING: `plan` [Slack configured, or offline] / plan segment starts `scripts/sdlc_run.py:585-586`, `scripts/sdlc_run.py:1034-1039`
2. RUNNING -> NEEDS_INPUT: stage asks a question [stage result needs_input, or guardrail FAIL] / question saved `scripts/sdlc_run.py:523-525`, `scripts/sdlc_run.py:545-548`
3. NEEDS_INPUT -> RUNNING: `answer` [status is NEEDS_INPUT, text not empty] / answer appended, segment resumes `scripts/sdlc_run.py:716-727`, `scripts/sdlc_run.py:966-970`
4. RUNNING -> AWAITING_APPROVAL: plan segment ends [constitution, specify and plan done or skipped] `scripts/sdlc_run.py:579-580`
5. AWAITING_APPROVAL -> AWAITING_APPROVAL: `approve` [approver listed, reference given] / `approval.json` written; refused otherwise with `result=REFUSED` `scripts/sdlc_run.py:729-746`
6. AWAITING_APPROVAL -> RUNNING: `run` [planning done, card ready] / branch, card to in progress `scripts/sdlc_run.py:598-622`
7. AWAITING_APPROVAL -> AWAITING_APPROVAL: `run` [card not ready] / stop `card-not-ready` `scripts/sdlc_run.py:618-621`
8. RUNNING -> FAILED: gate red after the attempts / stop `gate-red` `scripts/sdlc_run.py:553-555`
9. RUNNING -> FAILED: tool cannot start / stop `tool-unavailable` `scripts/sdlc_run.py:499-501`
10. RUNNING -> FAILED with limit: no credential / stop `limit` `scripts/sdlc_run.py:508-512`
11. FAILED with limit -> RUNNING: `retry` (cron) or `resume` / run segment continues `scripts/sdlc_ci.py:160-171`
12. RUNNING -> NEEDS_INPUT: push refused / stop `push-protected` `scripts/sdlc_run.py:486-489`
13. RUNNING -> FAILED: pull request not opened / stop `pr-open` `scripts/sdlc_run.py:490`
14. RUNNING -> DONE: run segment ends [every stage done] / card to in review `scripts/sdlc_run.py:581-583`
15. DONE -> RUNNING: `review` [development stages done] `scripts/sdlc_run.py:648-653`
16. RUNNING -> DONE: review round without blocking finding `scripts/sdlc_run.py:679-683`
17. RUNNING -> NEEDS_INPUT: round `max_rounds` still blocking / stop `review-rounds` `scripts/sdlc_run.py:684-689`
18. NEEDS_INPUT -> RUNNING: answer (each answer buys one more round) `scripts/sdlc_run.py:664`
19. any -> FAILED: orchestrator exception / stop `orchestrator` `scripts/sdlc_run.py:342-348`
20. DONE -> Closed: `close` / card to done, thread told `scripts/sdlc_run.py:700-712`

### Document lifecycle

![Document lifecycle](assets/sm-document.png)

A documentation document is `<slug>_vN.md` with front matter `status` of `draft` or `approved` (`scripts/jarvis_docs.py:81`). Writing, stamping, staleness and publishing are states derived from the files `tasks_vN.md`, `.sources.json` and `publish.json`, so they are marked inferred where no status value exists.

States:

- Absent (initial)
- Draft skeleton: created with `status: draft` `scripts/jarvis_docs.py:418`, `scripts/jarvis_docs.py:436-439`
- Being written (inferred: first task box checked by `path --write`) `scripts/jarvis_docs.py:441`
- Stamped (inferred: commit and file hashes recorded, last task box checked) `scripts/jarvis_docs.py:798-805`
- Verified (inferred: gate and `docs-verifier` passed) `skills/jarvis-docs/references/stages.md:108-112`
- Approved: `status: approved`, with approver and time `scripts/jarvis_docs.py:1129`
- Published (inferred: record in `publish.json`, or `published/` folder) `skills/jarvis-docs/references/publishing.md:26-30`
- Stale (inferred: never stamped, cited file changed or removed, category changed, followed package affected) `scripts/jarvis_docs.py:880-933`
- Superseded by version N+1 (final for that file; earlier versions are never edited) `skills/jarvis-docs/SKILL.md:107`

Transitions:

1. Absent -> Draft skeleton: `path --write` [open run exists, package known] / skeleton written `scripts/jarvis_docs.py:429-439`
2. Draft skeleton -> Being written: writer opens it / first task box checked
3. Being written -> Stamped: `stamp` [file exists] / `updated_at`, `source_commit`, hashes `scripts/jarvis_docs.py:785-806`
4. Stamped -> Being written: `validate_docs.py` red or finding High or Medium [fewer than 3 rounds] / fix and stamp again `skills/jarvis-docs/references/stages.md:110-112`
5. Stamped -> Verified: gate green and no High finding
6. Verified -> Approved: `approve` [document exists] `scripts/jarvis_docs.py:1123-1131`
7. Verified -> Being written: user asks for an adjustment (same run, same `_vN` file) `skills/jarvis-docs/references/stages.md:116`
8. Approved -> Published: `publish_docs.py` [`validate_docs --approved` = 0] `skills/jarvis-docs/SKILL.md:131-132`
9. Stamped or Approved or Published -> Stale: code changes [stored hash differs, or removed, or a followed package updated] `scripts/jarvis_docs.py:888-932`
10. Stale -> Draft skeleton (version N+1): `path --write` in a new run copies the latest version `scripts/jarvis_docs.py:429-437`; see open question 3 about the copied status
11. Draft skeleton, Stamped -> not published: `publish` refuses drafts unless asked `skills/jarvis-docs/references/publishing.md:3`

The run itself has two states, open and finished (`finished` is null until `finish`) (`scripts/jarvis_docs.py:323`, `scripts/jarvis_docs.py:376-387`).

### Lesson lifecycle (table only)

| State | Entered by | Leaves by | Evidence |
| --- | --- | --- | --- |
| candidate | first `lessons.py add` of a grounded lesson (recurrence 1) | recurrence reaches the promotion threshold (2 distinct features): confirmed; no recurrence within the window (45 days): pruned | `scripts/lessons.py:349-366`, `scripts/lessons.py:326-341`, `scripts/lessons.py:168-183` |
| confirmed | promotion of a candidate | penalized until the quarantine threshold (2): quarantined | `scripts/lessons.py:326-341`, `scripts/lessons.py:400-415` |
| quarantined | `lessons.py penalize` reaches the threshold | no command leaves it (see open question 5) | `scripts/lessons.py:405-409` |
| pruned (removed) | automatic prune of a stale candidate | none | `scripts/lessons.py:168-183` |

## Open questions

1. The Domain document says the compact flow limits Validation to 2 rounds. Is that limit enforced by a gate, or only by the reference text? The gate constant counts up to 5 rounds (`skills/jarvis-dev/references/quick.md:98`, `skills/jarvis-dev/references/final-validation.md:102`).
2. After a card is DONE and its review rounds finish, the status is DONE again; nothing in `result.json` tells a finished development from a finished review except the `command` field. Whether the dashboard distinguishes them was not traced (`scripts/sdlc_run.py:583`, `scripts/sdlc_run.py:683`).
3. A new document version is copied from the latest version, and `stamp` only sets `updated_at` and `source_commit`. Inferred from `scripts/jarvis_docs.py:429-437` and `scripts/jarvis_docs.py:798`: an approved version may carry `status: approved` into the new version until someone edits it. Whether the copy resets the status was not checked (the copy is done by `jarvis_paths.doc_for_write`, not read here).
4. In the full flow, where a High finding is waiting for the user, or a push is protected, the skill says to ask; no state is stored. After a dropped session, the resume reconstructs the position from `state.md` and git (`skills/jarvis-dev/SKILL.md:234`). Which exact fields of `state.md` carry the stage was not traced.
5. Quarantined lessons have no exit: no command reviews or removes them (`scripts/lessons.py:405-409`).
6. The retry job resumes only cards that failed with `limit`; a card that failed with another stop marker waits for a person with no scheduled follow-up (`scripts/sdlc_run.py:944`).
7. The Slack bridge accepts a plain message in a thread as an answer to any pending question, even when the card is in another status; the orchestrator then refuses it with a usage error (`setups/slack/bridge.py:299-301`, `scripts/sdlc_run.py:718-719`). Whether the person sees that refusal in the thread was not traced.
