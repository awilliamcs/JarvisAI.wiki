# Non-functional assessment - jarvis

## Performance baseline

N/A because no measurement exists in the repository: there is no load test, benchmark, SLO file, APM export or committed timing report for latency, throughput, error rate or resource use (`git ls-files` shows no such file; the only committed performance-related data is the code below). Jarvis is a toolkit run on a developer machine or a CI runner, not a service with traffic, so the useful indicators are the time and tokens of a flow, which the statistics store records per execution (see Observability). What to collect before a migration: the duration and token totals per stage from `statistics.json` of real executions, the gate durations from `gate-log.jsonl` (`duration_s`), the cache-hit ratio of the gate log (`cached: true`) and the size of the stats store.

What the code does for speed and cost, and the limits it declares (no number below is a measured result):

| Mechanism | What it does | Declared limit or setting | Evidence |
| --- | --- | --- | --- |
| Gate cache per tree | Each gate record carries `tree` (HEAD plus local changes); a PASS of the same level and command, or of a Build, for the same tree is not run again (a `cached` record is written, exit 0). `--no-cache` forces a run | Fingerprint from `git diff HEAD --binary` and untracked files | `scripts/run_gate.py:43-45`, `scripts/run_gate.py:219-224`, `scripts/run_gate.py:472-482`, `scripts/run_gate.py:667-681` |
| Gate timeout | The gate command is killed with its children when it exceeds the level limit; exit 124 is recorded | Defaults in seconds: check 900, quick 900, full 1800, build 2700, sensor 900; `--timeout S` or `JARVIS_GATE_TIMEOUT` override, `0` = no limit | `scripts/run_gate.py:106-108`, `scripts/run_gate.py:487-495`, `scripts/run_gate.py:504-518`, `scripts/run_gate.py:543-546` |
| Gate scope and parallelism | `{changed}`, `{affected_tests}` placeholders shrink the command to changed files or to the tests the code graph reaches; parts separated by ` +++ ` run at once and the first failure brings down the others | More than 60 affected tests collapse into their folders | `scripts/run_gate.py:48-56`, `scripts/run_gate.py:524-551`, `scripts/code_graph.py:78` |
| Line-ending check before the gate | Normalizes LF/CRLF only on changed files so a gate is not lost to line endings | Skipped with `--no-eol` | `scripts/run_gate.py:41-42`, `scripts/run_gate.py:620-630` |
| Incremental verification | A second Verifier pass diffs `<verified HEAD>..HEAD`, reuses the rows of criteria that were passing and whose test and code were not touched, and inherits unchanged mutation results; the report states how many were reused | Falls back to full verification without the previous report | `skills/jarvis-dev/references/validate.md:26-32` |
| Reuse digest | `validate_state.py --reuse-digest` prints only the sections a re-verification reuses (header, criteria, sensor, edge cases, gate, fix plans) | n/a | `scripts/validate_state.py:586`, `scripts/validate_state.py:641-644` |
| Constitution digest per phase | Workers receive a phase digest of the Constitution pasted in the payload instead of the three whole documents | One digest per phase (`specify`, `plan`, `tasks`, `execute`, `verifier`, `resume`, `tests`) | `skills/jarvis-dev/references/constitution.md:145-155`, `skills/jarvis-dev/references/delegation.md:54` |
| Code graph index | An index of files, symbols, imports, tests and routes is queried by command instead of reading whole files; the stated reason is that phases spent about 38% of what they read navigating code. It updates itself on each query, re-reading only files whose size or mtime changed | Files above 1,500,000 bytes are skipped; symbol bodies are capped at 1,500 lines | `scripts/code_graph.py:2-8`, `scripts/code_graph.py:30-31`, `scripts/code_graph.py:76-77`, `scripts/code_graph.py:483-496` |
| Incremental transcript reading | The statistics read each Claude Code transcript from the last byte offset kept in a per-transcript cache; tokens are counted once per `message.id` | Cache rebuilt only on schema change or when the file shrank | `scripts/stats.py:1544-1569`, `scripts/stats.py:42-43` |
| Throttled consolidation | A hook without an important event consolidates at most every 5 s | `CONSOLIDATE_EVERY = 5` | `scripts/stats.py:247`, `scripts/stats.py:5317-5328` |
| Hooks off the critical path | Statistics hooks are `async: true`; the two synchronous hooks carry `timeout: 5` | 5 s on the RTK `PreToolUse` hook and on `ask-link` | `skills/jarvis-dev/SKILL.md:16-25`, `skills/jarvis-dev/SKILL.md:29-30`, `skills/jarvis-dev/SKILL.md:61-62` |
| RTK output compression | A `PreToolUse` hook on `Bash\|PowerShell` hands the command to `rtk hook claude` so output is filtered before it reaches the model; `git diff` and `git show` are excluded by default, and the hook skips sessions in `auto` permission mode | RTK subprocess limit 3 s (`HOOK_TIMEOUT_S`); `JARVIS_RTK=0` disables it | `scripts/rtk_bridge.py:3-7`, `scripts/rtk_bridge.py:54-55`, `scripts/rtk_bridge.py:61`, `scripts/rtk_bridge.py:237-266` |
| Token and cost accounting | `stats.py` prices every model's tokens (input, output, 5-minute and 1-hour cache write, cache read) from a built-in table dated 2026-09-30, overridable by `.stats/llm-prices.json`; tokens with no price are counted apart as `unpriced_tokens` | US$ per million tokens | `scripts/stats.py:269-275`, `scripts/stats.py:308-360`, `scripts/stats.py:2933-2954` |
| RTK saving estimate | The saving per execution is the difference of two `rtk gain` readings (start and end), converted to an estimated cost avoided at the main model's input price | `rtk gain` read with a 10 s timeout | `scripts/stats.py:4814-4842`, `scripts/rtk_bridge.py:269-283` |
| JEV answer cache | Identical JEV requests (canonical JSON hashed) are answered from disk; JEV cost is shown with a fixed input price | `JARVIS_JEV_CACHE=0` turns it off; price constant 0.042 US$ per million input tokens | `scripts/jev.py:61-66`, `scripts/jev.py:93-94`, `scripts/jev.py:171-185`, `scripts/stats.py:2219` |
| Dashboard send throttling | The central-dashboard forwarder keeps only the newest snapshot per flow and sends at most one per flow every 5 s, from its own thread | `MIN_INTERVAL = 5.0` | `scripts/dashboard_client.py:36`, `scripts/dashboard_client.py:104-146` |
| LLM run limit (unattended flow) | One headless tool run is limited in time; the review loop is limited in rounds; each stage in attempts | 3600 s per run, 3 review rounds, 3 attempts per stage | `scripts/agent_driver.py:40`, `scripts/agent_driver.py:281`, `scripts/sdlc_run.py:93`, `scripts/sdlc_run.py:72` |
| CI job limits | jarvis-sdlc job 350 minutes, retry job 350 minutes, close job 15 minutes, test job 5 minutes | `timeout-minutes` | `setups/github/workflows/jarvis-sdlc.yml:44`, `setups/github/workflows/jarvis-sdlc-retry.yml:22`, `setups/github/workflows/jarvis-sdlc-close.yml:34`, `setups/github/workflows/jarvis-sdlc-test.yml:27` |

The dashboard servers cap request bodies (central dashboard 8 MiB, Slack bridge 1 MiB) and the code graph and gate log are plain files; no pool size, connection pool or cache eviction setting exists because there is no database (`scripts/sdlc_dashboard.py:50`, `setups/slack/bridge.py:67`).

## Observability

Evidence: observability is a set of local statistics files plus two optional dashboards; there is no logging library, metrics endpoint or tracing. Output of the scripts is `print` to stdout and stderr, and the only error log is the statistics `errors.log` (see Codebase and dependencies, TD-013).

### Logs

| Item | What it is | Evidence |
| --- | --- | --- |
| Console output | The scripts print their results and a machine-readable last line, for example `run_gate: level=... result=PASS\|FAIL ... log=<path>`, which the statistics hook reads because the exit code is lost when output is piped | `scripts/run_gate.py:34-38`, `scripts/run_gate.py:571-573` |
| `errors.log` | Append-only text file in the stats store; each line holds a timestamp, the place and the exception, plus a traceback limited to 4 frames. Write failures are swallowed | `scripts/stats.py:811`, `scripts/stats.py:851-858` |
| `dashboard.log` | Standard output and error of the detached local dashboard process, appended in the stats store | `scripts/stats.py:5119-5121` |
| Gate log | `Plan/<ID_Task>/gate-log.jsonl`: one JSON line per gate run with level, command, task, stage, HEAD, tree, exit, test counts, runner, duration, result, `cached`, `timeout` and the execution number | `scripts/run_gate.py:439-450`, `scripts/run_gate.py:653-665`, `scripts/run_gate.py:705-708` |
| jarvis-sdlc card events | `events.jsonl` per card (stage start and end with attempts, `slack_error`, `pr_comment_error`) | `scripts/sdlc_run.py:468`, `scripts/sdlc_run.py:474`, `scripts/sdlc_run.py:863`, `scripts/sdlc_run.py:931` |
| Correlation | Statistics are keyed by session id and task id (`<sid>.<project>.<task>.vN.statistics.json`); gate records carry feature, task, stage and execution number. No request or trace id exists | `scripts/stats.py:837-839`, `scripts/run_gate.py:653-665` |
| Secrets in logs | The hook records numbers, stage names and commands of the skill's scripts, never transcript content or code; credentials in the agent pool are named `<tool>-<n>`, never printed | `scripts/stats.py:53-56`, `scripts/agent_pool.py:30` |

### Statistics events and dashboards

| Item | What it is | Evidence |
| --- | --- | --- |
| Event capture | `stats.py hook` is called on `PreToolUse` (AskUserQuestion), `PermissionRequest`, `PostToolUse`, `PostToolUseFailure`, `SubagentStart`, `SubagentStop`, `UserPromptSubmit` and `Stop`; records go to `sessions/<sid>.events.jsonl` under a per-flow lock | `skills/jarvis-dev/SKILL.md:12-62`, `scripts/stats.py:5314-5316` |
| What is measured | Active time and waiting time, tokens per message and per model, agents used, start and end, artifacts, gates, commits, RTK saving, JEV calls | `scripts/stats.py:36-51`, `scripts/stats.py:4814-4842`, `scripts/stats.py:3445-3467` |
| Stats store | `sessions/`, `tasks/`, `cache/`, `history.json`, `locks/`, `dashboard.json`, `dashboard.log`, `errors.log`, `jev-cache/` in one directory | `scripts/stats.py:8-18`, `scripts/stats.py:802-811` |
| Local dashboard | Stdlib HTTP server on 127.0.0.1 (first free port from 8765), one per machine, started detached by the first hook that records an important event; pages `/`, `/api/state`, `/events` (SSE), `/api/geral`, `/artifact`; refuses a `Host` other than 127.0.0.1 or localhost | `scripts/stats.py:5101-5133`, `scripts/stats.py:5330-5331`, `scripts/stats_dashboard.py:26`, `scripts/stats_dashboard.py:280-322` |
| Central dashboard | Optional `sdlc_dashboard.py`: cards list, flow page, SSE; receives `POST /api/ingest` snapshots of kind `sdlc` (card result and the last 200 events) and `stats`; one JSON file per card or flow | `scripts/sdlc_dashboard.py:73`, `scripts/sdlc_dashboard.py:273-324`, `scripts/dashboard_client.py:11-13`, `scripts/dashboard_client.py:35`, `scripts/dashboard_client.py:96-101` |
| Configuration of the central dashboard | Enabled only when both URL and token exist; otherwise nothing leaves the machine | `scripts/dashboard_client.py:5-6`, `scripts/dashboard_client.py:62-63` |
| Notifications | Slack messages at start and end of each jarvis-sdlc card execution, in the card's thread | `scripts/slack_notify.py:1-12`, `scripts/sdlc_run.py:856-865` |
| Alerts | N/A because no alert rule, pager or threshold exists in the repository; failures surface as a card status (`FAILED`, `NEEDS_INPUT`, `LIMIT`), a Jira comment and a Slack message | `scripts/sdlc_ci.py:54-55`, `scripts/sdlc_run.py:576-578`, `scripts/sdlc_run.py:788-792` |

### Health checks

| Item | What it is | Evidence |
| --- | --- | --- |
| Central dashboard `/healthz` | Answers `{"ok": true}` without a token; says only that the server is up | `scripts/sdlc_dashboard.py:14`, `scripts/sdlc_dashboard.py:276-277` |
| Slack bridge `/healthz` | Answers `ok`; every other GET is 404 | `setups/slack/bridge.py:357` |
| Docker `HEALTHCHECK` | Every 30 s, 3 s timeout, requests `/healthz` on port 8780 and exits 1 on any status other than 200 | `setups/dashboard/Dockerfile:11` |
| Client check | `dashboard_client.py check` reports `NOT_CONFIGURED`, `NO_TOKEN`, `OK` or `UNREACHABLE` using `/healthz` with a 4 s timeout | `scripts/dashboard_client.py:158-178` |
| Local dashboard | No health route; liveness is the `dashboard.json` pointer in the stats store (inferred from `scripts/stats.py:5090-5091`, `scripts/stats.py:5105-5107`) | `scripts/stats.py:810` |
| RTK status | `rtk_bridge.py status` exits 0 if RTK is active and 3 if not | `scripts/rtk_bridge.py:18-19` |

Tracing and metrics endpoints: N/A because no OpenTelemetry, Prometheus or similar code exists in `scripts/` or `setups/` (no import of such a library; the scripts use the standard library only, see Codebase and dependencies, dependency map).

## Resilience

Evidence: resilience is built on bounded runs, file locks, atomic writes, resumable state files and a rule that observability components never stop the flow. There is no circuit breaker and no general retry library; retries exist in the JEV client, the Slack notifier, the artifacts sync and the stage loop of jarvis-sdlc.

### Timeouts and retries per integration

| Integration | Timeout | Retry | On failure | Evidence |
| --- | --- | --- | --- | --- |
| Jira REST (`jira_client.py`) | 30 s | none (one call) | raises to the caller | `scripts/jira_client.py:37`, `scripts/jira_client.py:100` |
| GitHub API (`open_pr.py`) | 30 s; fetch with 120 s | none | `PrError`; a PR comment failure is recorded as an event and does not stop the card | `scripts/open_pr.py:48`, `scripts/open_pr.py:78`, `scripts/open_pr.py:139`, `scripts/sdlc_run.py:922-932` |
| Slack (`slack_notify.py`) | 15 s | 3 tries, waits of 2 s and 4 s; no retry on permanent errors (channel not found, not in channel, invalid or revoked token, missing scope) (`scripts/slack_notify.py:46`, `scripts/slack_notify.py:149-171`) | `SlackError` is recorded as `slack_error` and printed; the card goes on | `scripts/slack_notify.py:47`, `scripts/slack_notify.py:137`, `scripts/sdlc_run.py:856-865` |
| Slack bridge to Slack API | 10 s | none; Slack re-deliveries are deduplicated by event id (last 500 kept) | answers Slack within the 3 s window and handles the event in a background thread | `setups/slack/bridge.py:68`, `setups/slack/bridge.py:223`, `setups/slack/bridge.py:312-319`, `setups/slack/bridge.py:372-380` |
| JEV API | `timeout_s`, default 10 s | 3 attempts in total (delays 0, 0.6, 1.8 s), only on HTTP 429 and 529 | `JevUnavailable`; the caller proceeds without JEV (exit code 3 on the CLI) | `scripts/jarvis_company.py:103`, `scripts/jev.py:67-70`, `scripts/jev.py:193-215`, `scripts/jev.py:81-83` |
| Central dashboard (client) | 4 s | none; after two refusals in a row `make_report` stops sending for that execution | every error swallowed, returns `False`; the card is never stopped | `scripts/dashboard_client.py:15-16`, `scripts/dashboard_client.py:34`, `scripts/dashboard_client.py:81-93`, `scripts/sdlc_run.py:868-893` |
| Final statistics push of a card | subprocess limit 90 s | none | best effort, exceptions swallowed | `scripts/sdlc_run.py:896-906` |
| LLM CLI run | 3600 s default, `agents.tools.<tool>.timeout_s` overrides | up to `sdlc.attempts` attempts per stage (default 3) | time-out gives exit 124; the stderr tail and exit code go back into the next attempt's prompt | `scripts/agent_driver.py:22`, `scripts/agent_driver.py:281`, `scripts/agent_driver.py:289-303`, `scripts/sdlc_run.py:72`, `scripts/sdlc_run.py:515-521` |
| Deterministic gate scripts of jarvis-sdlc | 1800 s | the stage's attempt loop | exit 124 with a message; the output tail (6,000 characters) is fed back to the next attempt | `scripts/sdlc_run.py:73-74`, `scripts/sdlc_run.py:165-174`, `scripts/sdlc_run.py:552-555` |
| Feature gate (`run_gate.py`) | 900 to 2700 s per level | none automatic; `cached` PASS for the same tree | FAIL record, exit 1; timeout records `timeout: true` and kills the process tree | `scripts/run_gate.py:106`, `scripts/run_gate.py:716-725` |
| Artifacts repository (git) | 180 s per command | `pull --rebase` and retry | a rebase conflict aborts the rebase and raises `SyncError` | `scripts/artifacts_sync.py:37`, `scripts/artifacts_sync.py:44-50`, `scripts/artifacts_sync.py:98-100`, `scripts/artifacts_sync.py:129-132` |
| Push of the feature | 180 s by default, `--timeout` (`scripts/push_feature.py:54`, `scripts/push_feature.py:120`) | none; never `--force`, never pull or rebase on its own | `result=REJECTED`, exit 4, the orchestrator stops and asks | `scripts/push_feature.py:21-22`, `scripts/push_feature.py:180-181`, `scripts/sdlc_run.py:486-489` |
| RTK subprocess | 3 s in the hook, 10 s for `config` and `gain`, 5 s for `--version` | none | in doubt the command runs without RTK | `scripts/rtk_bridge.py:61`, `scripts/rtk_bridge.py:104`, `scripts/rtk_bridge.py:264-265` |

### Credential pool, limits and fallback between tools

- Each credential of a tool is used by one run at a time through a lock; a credential that reached its limit is set aside for `agents.cooldown_s` (default 3600 s) and the next one is tried. A lock older than 6 hours is treated as left by a dead run and is reclaimed (`scripts/agent_pool.py:17-20`, `scripts/agent_pool.py:50-51`, `scripts/agent_pool.py:217-234`).
- The API key is the last option, used only when every token is at its limit (never because they are only busy); when a tool has nothing left, the next tool of `agents.order` is tried (`scripts/agent_pool.py:20-22`, `scripts/agent_pool.py:274-278`, `scripts/agent_pool.py:287-296`).
- Waiting for a busy credential is bounded by `agents.wait_s` (default 0), polling every 15 s (`scripts/agent_pool.py:52`, `scripts/agent_pool.py:212`, `scripts/agent_pool.py:284-296`).
- A run that reports a limit marks the credential and retries with the next; with none left it returns `exhausted` as `busy` or `limit` (`scripts/agent_pool.py:331-351`).
- Locks live in files (`DirLocks`, one machine) or as refs `refs/jarvis-sdlc/<name>` of the artifacts repository (`GitRefLocks`), where pushing an unrelated commit to an existing ref is refused so only one runner takes a token (`scripts/agent_pool.py:25-28`, `scripts/agent_pool.py:150-156`, `scripts/sdlc_run.py:845-848`).
- A limit is detected by text patterns in the tool output (see Codebase and dependencies, TD-016): `usage limit`, `rate limit`, `quota`, `429`, `overloaded` and others (`scripts/agent_driver.py:56-58`).
- A stage that ends with a limit becomes `FAILED` with `limit=true`, status `LIMIT` and exit 12; a scheduled workflow (cron `17,47 * * * *`) resumes every card in that state and stops at the first one that still has no credential (`scripts/sdlc_run.py:508-512`, `scripts/sdlc_run.py:935-946`, `scripts/sdlc_ci.py:54-55`, `scripts/sdlc_ci.py:160-171`, `setups/github/workflows/jarvis-sdlc-retry.yml:6-8`).

### Locks and concurrency

| Lock | Scope | Behaviour | Evidence |
| --- | --- | --- | --- |
| `FileLock` (stats) | per flow, exclusive file | waits 2 s, discards a lock older than 15 s, and then goes on without the lock ("a duplicated record is better than a stuck hook") | `scripts/stats.py:608-642`, `scripts/stats.py:5315` |
| `CardLock` (`run.lock`) | one orchestrator per card | created with `O_EXCL`; a second run fails with a message to remove the file if the first died; there is no stale-lock expiry | `scripts/sdlc_run.py:799-817` |
| Credential locks | per credential | see above | `scripts/agent_pool.py:226-234` |
| Workflow concurrency | per card key for the main workflow; one retry sweep at a time; no cancellation of running jobs | `concurrency` groups with `cancel-in-progress: false` | `setups/github/workflows/jarvis-sdlc.yml:37-39`, `setups/github/workflows/jarvis-sdlc-retry.yml:14-16` |
| Dashboard starter | one local dashboard per machine; a `dashboard.starting` marker younger than 10 s makes other hooks wait instead of starting another | | `scripts/stats.py:5108-5111` |

### Resume, state and idempotency

| Item | Behaviour | Evidence |
| --- | --- | --- |
| Resume of a card | `resume` reloads `result.json` and continues the segment (`plan`, `run` or `review`) where it was; stages already done are skipped; `--start` re-runs from a named stage | `scripts/sdlc_run.py:571-574`, `scripts/sdlc_run.py:624-634`, `scripts/sdlc_run.py:563-570` |
| Atomic writes | Result files, jarvis-docs pointers and dashboard records are written to a temporary file and moved with `os.replace` | `scripts/sdlc_result.py:54-61`, `scripts/jarvis_docs.py:265-269`, `scripts/sdlc_dashboard.py:120-123` |
| Append-only logs | Gate log, events and statistics use appended JSON lines; unreadable lines are skipped when read | `scripts/run_gate.py:422-436`, `scripts/stats.py:599-605` |
| Gate idempotency | The same tree and command are not re-run (see Performance baseline) | `scripts/run_gate.py:472-482` |
| Branch and pull request | The card branch is checked out if it exists; an open pull request for the branch is updated, not duplicated | `scripts/open_pr.py:69-91`, `scripts/open_pr.py:156-160` |
| Push | A branch already at its remote answers `UP_TO_DATE` without pushing | `scripts/push_feature.py:164` |
| Confluence publication | `publish.json` stores each page id and a content hash; a republication updates the same page and skips unchanged ones, through the REST path or the MCP path | `scripts/publish_docs.py:11-19`, `scripts/publish_docs.py:519-529`, `scripts/publish_docs.py:653` |
| Slack events | Handled once per event id (memory only, last 500) | `setups/slack/bridge.py:312-319` |
| Ingest to the central dashboard | A snapshot replaces the previous file of the same card or flow, so a re-sent snapshot is harmless (inferred from `scripts/sdlc_dashboard.py:96`, `scripts/sdlc_dashboard.py:120-123`) | `scripts/sdlc_dashboard.py:132` |
| Rounds, attempts | Review rounds default to 3 (`review.max_rounds`); stage attempts default to 3 (`sdlc.attempts`); each answer of a person to "rounds are over" buys one more | `scripts/sdlc_run.py:93`, `scripts/sdlc_run.py:641`, `scripts/sdlc_run.py:123-125` |

Transactions: N/A because no database exists; consistency relies on atomic file replacement and the locks above (see Codebase and dependencies, TD-014 for the ad-hoc locks and the absence of a schema version).

### Fallbacks

| Fallback | Behaviour | Evidence |
| --- | --- | --- |
| Atlassian MCP then REST API | The MCP is used when the session has one that answers and reaches the company's Jira site; otherwise the REST API with the company's credentials. One retry with corrected input on an error mid-run, then the REST API for the rest of the run. The channel is kept for the whole run | `documents/atlassian-access.md:1-5`, `documents/atlassian-access.md:34-42`, `documents/atlassian-access.md:46-47` |
| Tools in order | `agents.order` lists the tools tried in order; the default tool is `claude` | `scripts/agent_pool.py:22`, `scripts/agent_pool.py:287-296`, `scripts/agent_driver.py:39` |
| Features missing in a tool | A feature a tool lacks (structured output, subagents, resume, usage, budget, skills) falls back to a neutral path (a stage file checked by a script, one process per role, a fresh session from the files, a time limit) and is reported as `reduced` | `scripts/agent_driver.py:42-54`, `scripts/agent_driver.py:305` |
| Without the code graph | `{affected_tests}` falls back to the tests among the changed files, with a warning; a graph that cannot load does not stop the gate | `scripts/run_gate.py:48-55`, `scripts/run_gate.py:634-643` |
| Without JEV | `JevUnavailable` makes the caller go on without the assisted decision | `scripts/jev.py:81-83`, `scripts/jev.py:211-217` |
| Without RTK | A missing, disabled or failing RTK means the command runs unmodified | `scripts/rtk_bridge.py:23-29`, `scripts/rtk_bridge.py:255-265` |
| Gate without a Check row | The Check level falls back to Build | `scripts/run_gate.py:57`, `scripts/run_gate.py:607-608` |

### Failure of a hook, the dashboard or the statistics

- The statistics hook always exits 0, prints nothing and logs any exception to `errors.log`, so a hook failure never brings the session down (`scripts/stats.py:53-56`, `scripts/stats.py:5358-5371`). If no store can be resolved or statistics are off (`JARVIS_STATS=0`), it returns without doing anything (`scripts/stats.py:5147-5148`, `scripts/stats.py:5365-5366`).
- The synchronous `ask-link` hook prints a message only when a dashboard URL is known; on any error it prints nothing and the question goes ahead (`scripts/stats.py:5335-5355`).
- The skill hooks end with `; true` and test each candidate root before running, so a missing script or interpreter yields a no-op rather than a hook error (`skills/jarvis-dev/SKILL.md:16`). They depend on `python3` being on the PATH (see Codebase and dependencies, TD-008).
- The RTK hook returns without output on any error or timeout, and passes on only valid JSON (`scripts/rtk_bridge.py:259-265`).
- A dashboard that is down or refuses never holds a run: short timeout, swallowed errors, at most two consecutive refusals per execution (`scripts/dashboard_client.py:15-16`, `scripts/sdlc_run.py:876-892`).
- A dashboard start failure leaves the flow running: the start is skipped when the marker or the directory cannot be written (`scripts/stats.py:5112-5116`).
- The statistics lock gives way after 2 s rather than blocking a hook, accepting a possible duplicated record (`scripts/stats.py:632-633`).
- Jira transitions and comments from the orchestrator are made through a callable passed to the run; failures of notifications and PR comments are recorded as events (`scripts/sdlc_run.py:577`, `scripts/sdlc_run.py:861-864`, `scripts/sdlc_run.py:930-931`).

### Security-adjacent resilience of the servers

| Item | Behaviour | Evidence |
| --- | --- | --- |
| Request size limits | Central dashboard rejects empty or over-8 MiB bodies with 413; the bridge rejects over-1 MiB bodies | `scripts/sdlc_dashboard.py:50`, `scripts/sdlc_dashboard.py:316-317`, `setups/slack/bridge.py:67`, `setups/slack/bridge.py:366` |
| Slow guessing | A wrong token costs `fail_delay` (0.5 s by default) before the 401 | `scripts/sdlc_dashboard.py:214`, `scripts/sdlc_dashboard.py:310`, `scripts/sdlc_dashboard.py:314` |
| Replay window | Slack signatures older than 300 s are refused | `setups/slack/bridge.py:65`, `setups/slack/bridge.py:141` |
| Client disconnects | Broken-pipe and connection-reset errors on SSE streams end the handler quietly; SSE keep-alive ping every 15 s | `scripts/sdlc_dashboard.py:338-348`, `scripts/sdlc_dashboard.py:356-359`, `scripts/stats_dashboard.py:352` |

Tests that exercise these behaviours exist for the gate, RTK, jarvis-sdlc and the central dashboard (`scripts/tests/test_run_gate.py:1`, `scripts/tests/test_rtk.py:1`, `scripts/tests/test_sdlc.py:1`, `scripts/tests/test_sdlc_central.py:1`). Linux runs of the whole suite do not fail the CI job (see Codebase and dependencies, TD-004).

## Open questions

- What are the real durations, token totals and cost per stage of executions in use? The statistics store computes them, but no sample or report is committed, so no baseline can be stated.
- Which gate commands and timeouts do real repositories use? The defaults (900 to 2700 s) are untested against real projects in this repository.
- Does a stale `run.lock` of a card that died ever get removed automatically? `CardLock` only reports it (`scripts/sdlc_run.py:808`); whether the CI job or a person removes it is not in the code.
- Are the central dashboard and the Slack bridge expected to run behind a supervisor that restarts them? Only the Docker `HEALTHCHECK` is defined; no restart policy, orchestrator manifest or alert exists in the repository.
- Is any log retention or rotation expected for `errors.log`, `dashboard.log` and `gate-log.jsonl`? No rotation or size limit was found.
