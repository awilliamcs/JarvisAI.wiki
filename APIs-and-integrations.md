# APIs and integrations - jarvis

## API inventory

The system exposes no business API. It runs three HTTP servers built on the Python standard library (`http.server`): a local statistics dashboard, a central dashboard for jarvis-sdlc and a Slack bridge. The table has one row per method and route: 6 on the local dashboard, 9 on the central dashboard and 2 on the bridge. None of the servers has a framework, a router table or an API version prefix: routes are `if path == ...` branches in `do_GET` and `do_POST`.

| ID | Server | Method and route | Handler | Authentication | Request | Response | Consumers |
| --- | --- | --- | --- | --- | --- | --- | --- |
| API-001 | Local statistics dashboard (`scripts/stats_dashboard.py`, 127.0.0.1, first free port from 8765) | `GET /` | `do_GET` `scripts/stats_dashboard.py:280-291` | none; `Host` must be `127.0.0.1:<port>` or `localhost:<port>`, otherwise 403 (`scripts/stats_dashboard.py:262`, `scripts/stats_dashboard.py:281-282`) | none | HTML page with the default language injected, 200 | browser of the user (link printed by `stats.py url`) |
| API-002 | same | `GET /api/state` | `do_GET` `scripts/stats_dashboard.py:292-293` | same Host check | none | JSON `{version, generated, base, sessions, tasks[<=30], router}` (`scripts/stats_dashboard.py:255-258`) | the page `scripts/stats_dashboard.html` |
| API-003 | same | `GET /events` | `do_GET` `scripts/stats_dashboard.py:294-295`, `_sse` `scripts/stats_dashboard.py:341-362` | same Host check | none | `text/event-stream`; event `state` with the API-002 JSON on each change, `: ping` every 15 s | the page |
| API-004 | same | `GET /api/geral` | `do_GET` `scripts/stats_dashboard.py:296-306` | same Host check | query `empresa` (required, company id), `atualizar=1` (rebuild) | JSON summary of one company; 400 `{"erro"}` without a valid id; 404 `{"erro"}` for an unknown company | the page (general summary view) |
| API-005 | same | `GET /geral-arquivo` | `do_GET` `scripts/stats_dashboard.py:307-321` | same Host check | query `empresa`, `task`, `nome` (must match `statistics(_vN)?.(md\|json)`) | file content as `text/plain` or JSON; 404 | the page |
| API-006 | same | `GET /artifact` | `do_GET` `scripts/stats_dashboard.py:322-338`, `resolve_artifact` `scripts/stats_dashboard.py:80` | same Host check | query `key` (flow), `file` (relative path), optional `root=docs` | file content; only `.md .json .jsonl .txt` (docs run: `.md .json .txt .yaml .yml .png`, `scripts/stats_dashboard.py:60,63`); 404 | the page (artifact links) |
| API-007 | Central dashboard (`scripts/sdlc_dashboard.py`, default 127.0.0.1:8780, `0.0.0.0` in the image) | `GET /healthz` | `do_GET` `scripts/sdlc_dashboard.py:276-277` | none | none | `{"ok": true}` | Docker `HEALTHCHECK` (`setups/dashboard/Dockerfile:11`), `dashboard_client.py check` (`scripts/dashboard_client.py:173`) |
| API-008 | same | `GET /`, `GET /login` | `do_GET` `scripts/sdlc_dashboard.py:278-284` | read token: `Authorization: Bearer` or cookie `jarvis_dashboard` (`scripts/sdlc_dashboard.py:237-249`); without it the sign-in page is returned with status 200 (`scripts/sdlc_dashboard.py:278-280`) | none | HTML cards page (`scripts/sdlc_dashboard.html`) | people with the read token |
| API-009 | same | `POST /login` | `do_POST` `scripts/sdlc_dashboard.py:301-311` | none (it checks the token in the form) | form `token`, `next` | 303 with `Location` (a local path only, `safe_next` `scripts/sdlc_dashboard.py:76-79`) and `Set-Cookie` holding a SHA-256 digest of the token (`scripts/sdlc_dashboard.py:308`); wrong token: 0.5 s delay and 401 sign-in page | browser of a person |
| API-010 | same | `GET /flow` | `do_GET` `scripts/sdlc_dashboard.py:285-286` | read token as API-008 | query `sid`, `flow`, `task` (used by the page) | HTML flow page (`scripts/stats_dashboard.html`) | people with the read token |
| API-011 | same | `GET /api/cards` | `do_GET` `scripts/sdlc_dashboard.py:287-288`, `card_list` `scripts/sdlc_dashboard.py:175-187` | read token; 401 with `WWW-Authenticate: Bearer` (`scripts/sdlc_dashboard.py:281`) | none | JSON `{version, cards[]}` | the cards page |
| API-012 | same | `GET /api/card` | `do_GET` `scripts/sdlc_dashboard.py:289-291`, `card` `scripts/sdlc_dashboard.py:189-190` | read token | query `company`, `key` | the stored card record; 404 `{"error": "card not found"}` | the cards page |
| API-013 | same | `GET /api/state` | `do_GET` `scripts/sdlc_dashboard.py:292-293`, `state` `scripts/sdlc_dashboard.py:192-211` | read token | query `sid`, `flow`, `task` | JSON as API-002 plus `central: true` | the flow page |
| API-014 | same | `GET /events` | `do_GET` `scripts/sdlc_dashboard.py:294-295`, `_sse` `scripts/sdlc_dashboard.py:326-348` | read token | query `sid`, `flow`, `task` | SSE `state` events, ping every 15 s | the flow page |
| API-015 | same | `POST /api/ingest` | `do_POST` `scripts/sdlc_dashboard.py:312-323`, `Store.ingest` `scripts/sdlc_dashboard.py:132-162` | write token only (`Authorization: Bearer`, compared by digest in constant time, `scripts/sdlc_dashboard.py:313`); wrong token: 0.5 s delay and 401 | JSON body, 1 byte to 8 MiB (`scripts/sdlc_dashboard.py:50,251-258`) | 200 `{"ok": true}`; 400 (not JSON, bad company, bad key, unknown kind); 401; 413 | `scripts/dashboard_client.py:81-93`, called by `scripts/sdlc_run.py:888` and the forwarder of `scripts/stats_dashboard.py:409` |
| API-016 | Slack bridge (`setups/slack/bridge.py`, default 127.0.0.1:8790) | `GET /healthz` | `do_GET` `setups/slack/bridge.py:356-357` | none | none | 200 `ok` (exact path; anything else 404) | process supervisor or proxy (inferred: no consumer is in the repository) |
| API-017 | same | `POST /slack/events` | `do_POST` `setups/slack/bridge.py:359-377`, `Bridge.handle` `setups/slack/bridge.py:322-338` | Slack signature: headers `X-Slack-Request-Timestamp` and `X-Slack-Signature`, HMAC-SHA256 with the signing secret, at most 5 minutes old (`setups/slack/bridge.py:135-144`) | JSON `url_verification` or `event_callback`, 1 byte to 1 MiB (`setups/slack/bridge.py:67,363-367`) | 200 challenge JSON, or 200 empty body (the event is handled afterwards in a thread); 400; 401 `invalid signature`; 413 | Slack Events API |

The count is 17 rows (API-001 to API-017); `GET /` and `GET /login` of the central dashboard share API-008. Authentication details of the central dashboard: tokens must have at least 16 characters and the server refuses to start without the write token (`scripts/sdlc_dashboard.py:387-391`). The write token also reads (`scripts/sdlc_dashboard.py:215`).

## API contracts

The contract of each server is attached as an OpenAPI 3.0.3 file written from the handlers. The three servers reuse the routes `/`, `/api/state` and `/events`, so they cannot share one `paths` object; there is one file per server.

| File | Server | Content |
| --- | --- | --- |
| [openapi.yaml](assets/openapi.yaml) | Central dashboard (`scripts/sdlc_dashboard.py`) | API-007 to API-015, bearer and cookie security schemes, ingest schemas |
| [openapi-stats-dashboard.yaml](assets/openapi-stats-dashboard.yaml) | Local statistics dashboard (`scripts/stats_dashboard.py`) | API-001 to API-006 |
| [openapi-slack-bridge.yaml](assets/openapi-slack-bridge.yaml) | Slack bridge (`setups/slack/bridge.py`) | API-016, API-017 |

Notable behaviors and status codes, all taken from the handlers:

- Local dashboard: every response carries `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` (`scripts/stats_dashboard.py:270-278`); unknown paths answer 404 `not found` (`scripts/stats_dashboard.py:339`); the only methods implemented are GET (no `do_POST`). The Portuguese query names `empresa`, `atualizar`, `nome` and the error key `erro` are part of the contract (`scripts/stats_dashboard.py:298-305`).
- Central dashboard: security headers `X-Frame-Options: DENY` and `Referrer-Policy: no-referrer` on every answer (`scripts/sdlc_dashboard.py:230-231`); an unauthenticated browser request to `/`, `/flow` or `/login` gets the sign-in page with status 200, an unauthenticated API request gets 401 (`scripts/sdlc_dashboard.py:278-281`); unknown routes answer 404 `{"error": "not found"}` (`scripts/sdlc_dashboard.py:296,324`).
- Ingest validation (`scripts/sdlc_dashboard.py:132-162`): `company` must match `^[A-Za-z0-9][A-Za-z0-9_.-]{0,63}$` (`scripts/sdlc_dashboard.py:53`); `kind` is `sdlc` (needs `key` matching `^[A-Za-z][A-Za-z0-9_]{0,31}-[0-9]{1,9}$` and an object `result`; the last 200 `events` are kept) or `stats` (needs `key` of at most 300 characters and an object `snapshot`); the card is stored at `<data>/<company>/sdlc/<KEY>.json`, the flow at `<data>/<company>/stats/<sha1(key)>.json`; flows older than `--keep-days` (default 30) are deleted at each stats ingest (`scripts/sdlc_dashboard.py:164-171`, `scripts/sdlc_dashboard.py:378`).
- Slack bridge: `GET /healthz` only matches the exact path (`setups/slack/bridge.py:357`); `POST` accepts the path with a query string stripped (`setups/slack/bridge.py:360`). A valid `event_callback` is always answered 200 within the request and handled by a daemon thread (see JOB-005); duplicates are dropped by `event_id` (`setups/slack/bridge.py:313-320`). Only `app_mention` events without `bot_id` or `subtype`, in the configured channel, from a user id, are acted on (`setups/slack/bridge.py:269-273`).
- There is no pagination, no API versioning and no error format shared among the servers: the local dashboard errors use `{"erro": ...}` or plain text, the central one `{"error": ...}`, the bridge plain text.

## Integration map

The system integrates with seven kinds of outside systems, all from Python scripts that use `urllib` or `subprocess`; there is no message broker. The diagram below is drawn from the structured list that follows it.

![Integration map](assets/integration-map.png)

### Systems

| Id | System | Kind | Evidence |
| --- | --- | --- | --- |
| S-01 | LLM tool harness (Claude Code, Codex, GitHub Copilot) | external, hosts the skills and fires hooks | `skills/jarvis-dev/SKILL.md:11-62`, `setups/install.py:336-338` |
| S-02 | `stats.py hook` and the statistics store (JSONL/JSON files) | internal | `scripts/stats.py:5219`, `scripts/stats.py:599-605` |
| S-03 | Local statistics dashboard (127.0.0.1:8765) | internal HTTP server | `scripts/stats_dashboard.py:261-383` |
| S-04 | Central dashboard (8780) | internal HTTP server, optional | `scripts/sdlc_dashboard.py:214-350` |
| S-05 | Slack bridge (8790) | internal HTTP server | `setups/slack/bridge.py:341-379` |
| S-06 | `rtk_bridge.py hook` and the `rtk` executable | internal script + external binary | `scripts/rtk_bridge.py:237-268` |
| S-07 | jarvis-sdlc orchestrator (`sdlc_ci.py`, `sdlc_run.py`) in a CI runner | internal | `scripts/sdlc_ci.py:197-210`, `scripts/sdlc_run.py:973` |
| S-08 | GitHub (Actions, `repository_dispatch`, REST API) | external | `setups/slack/bridge.py:248-263`, `scripts/open_pr.py:100-151` |
| S-09 | Slack (Events API, Web API, incoming webhook) | external | `setups/slack/bridge.py:226-246`, `scripts/slack_notify.py:44,132-176` |
| S-10 | Jira Cloud REST v3 | external | `scripts/jira_client.py:84-174`, `setups/jira/jira.ps1:173-182` |
| S-11 | Confluence REST (`/wiki/rest/api`) | external | `scripts/publish_docs.py:302-382` |
| S-12 | Atlassian MCP of the user's tool | external, used by agents, never configured by Jarvis | `documents/atlassian-access.md:1-35` |
| S-13 | JEV / TypeSafe API | external | `scripts/jev.py:158-232`, `scripts/jarvis_company.py:100-103` |
| S-14 | LLM CLIs `claude`, `codex exec`, `copilot` | external processes | `scripts/agent_driver.py:61-111,270-300` |
| S-15 | `git` and the artifacts git repository | external process | `scripts/artifacts_sync.py:44-135`, `scripts/push_feature.py:61`, `scripts/agent_pool.py:150-195` |

### Integrations

| ID | Direction | Protocol | Authentication | Timeout / retry | Evidence |
| --- | --- | --- | --- | --- | --- |
| INT-001 | S-01 -> S-02: hook events | command hook, JSON on stdin, exit 0 always | none (local process) | hook declared `async: true`, so the session does not wait (`skills/jarvis-dev/SKILL.md:22,30,36,42,47,52,57,62`); errors go to `errors.log`, never to the session (`scripts/stats.py:5361-5367`) | `scripts/stats.py:5348-5367` |
| INT-002 | S-01 -> S-06: PreToolUse on `Bash\|PowerShell` | command hook, JSON on stdin; stdout is the rewritten command (`updatedInput`) | none | hook `timeout: 5` (`skills/jarvis-dev/SKILL.md:17`); the `rtk hook` child has a 3 s limit (`scripts/rtk_bridge.py:61`); any error means "run without RTK" | `scripts/rtk_bridge.py:237-268` |
| INT-003 | S-06 -> RTK binary | subprocess `rtk hook claude\|codex`, `rtk gain -p -f json`, `rtk --version`, `rtk config` | none | 3 s hook, 5 s version, gain `timeout` argument | `scripts/rtk_bridge.py:96-99,121-125,257-262,270-283` |
| INT-004 | S-02 -> S-03: detached process | subprocess `stats_dashboard.py --base <dir>` started by the first important hook | none | one instance per machine, `dashboard.starting` marker younger than 10 s blocks a second start | `scripts/stats.py:5101-5132` |
| INT-005 | S-03 -> S-04: snapshots of flows | HTTP POST `<url>/api/ingest`, JSON | `Authorization: Bearer` (write token from `JARVIS_DASHBOARD_TOKEN` or `dashboard.token`) | 4 s timeout, errors swallowed, newest snapshot per flow, at most one per 5 s | `scripts/dashboard_client.py:34-36,81-93,104-155`, `scripts/stats_dashboard.py:407-410` |
| INT-006 | S-07 -> S-04: card result and events | HTTP POST `<url>/api/ingest`, kind `sdlc` | same bearer | 4 s timeout; after two consecutive refusals no more attempts in that execution | `scripts/sdlc_run.py:868-894`, `scripts/dashboard_client.py:96-97` |
| INT-007 | S-07 -> S-04: end-of-execution statistics | runs `stats_dashboard.py --push-once` | same bearer | best effort | `scripts/sdlc_run.py:896-906`, `scripts/stats_dashboard.py:449-464` |
| INT-008 | S-09 -> S-05: Slack events | HTTP POST `/slack/events` | Slack request signature (signing secret) | answered within the request; Slack waits three seconds | `setups/slack/bridge.py:322-338` |
| INT-009 | S-05 -> S-08: `repository_dispatch` | HTTPS POST `<api_url>/repos/<owner>/<name>/dispatches`, `X-GitHub-Api-Version: 2022-11-28`; `api_url` defaults to `https://api.github.com` and may be a GitHub Enterprise `/api/v3` | `Authorization: Bearer` with `GITHUB_DISPATCH_TOKEN` | 10 s, no retry; failure is reported in the thread | `setups/slack/bridge.py:68,132,248-263` |
| INT-010 | S-05 -> S-09: replies and permalink | HTTPS POST `chat.postMessage`, GET `chat.getPermalink` | `Authorization: Bearer` with `SLACK_BOT_TOKEN` | 10 s, no retry; failures swallowed, permalink falls back to `slack:<channel>/<ts>` | `setups/slack/bridge.py:218-246` |
| INT-011 | S-08 -> S-07: workflow triggers | GitHub Actions `repository_dispatch` type `jarvis-sdlc`, `workflow_dispatch`, `pull_request closed`, `schedule`, `workflow_call` | GitHub | job timeout 350 min (`jarvis-sdlc.yml`, `jarvis-sdlc-retry.yml`), 15 min (`close`); one job per card at a time (`concurrency`, no cancel) | `setups/github/workflows/jarvis-sdlc.yml:8-17,37-44`, `setups/github/workflows/jarvis-sdlc-retry.yml:5-22`, `setups/github/workflows/jarvis-sdlc-close.yml:9-34` |
| INT-012 | S-07 -> S-09: start/end messages in the card thread | HTTPS POST `https://slack.com/api/chat.postMessage` with a bot token, or an incoming webhook | Bearer token (`sdlc.slack.token` / `JARVIS_SLACK_TOKEN_<ID>`) or webhook URL | 15 s timeout, 3 tries with waits of 2 s and 4 s; no retry for `channel_not_found`, `invalid_auth`, `not_authed`, `token_revoked`, `missing_scope`, `not_in_channel` | `scripts/slack_notify.py:44-47,132-176` |
| INT-013 | S-07 -> S-10: read card, comments, transitions; write comment and transition | HTTPS, Jira Cloud REST v3: `GET /rest/api/3/issue/{key}`, `GET .../comment`, `POST .../comment`, `GET .../transitions`, `POST .../transitions` | HTTP Basic with the e-mail and API token of the company given in `--company`; no fallback to another company | 30 s timeout, no retry; exit codes 2 (config), 3 (Jira refused), 4 (no such transition) | `scripts/jira_client.py:20,37,84-174,177-190` |
| INT-014 | user -> S-10: interactive client | PowerShell `Invoke-WebRequest`: `myself`, `issue`, `comment`, `search/jql`, `transitions`, create and update issue | HTTP Basic, company e-mail and token | not set in the script (inferred from the absence of a timeout in the request parameters) | `setups/jira/jira.ps1:168-182,437-507` |
| INT-015 | S-07 and `publish_docs.py` -> S-11 | HTTPS Confluence REST under `<site>/wiki/rest/api`: `GET /content`, `GET /content/{id}`, `GET /content/{id}/child/page`, `GET /space/{key}`, `POST /content`, `PUT /content/{id}`, `PUT /content/{id}/child/attachment` (header `X-Atlassian-Token: nocheck`) | HTTP Basic with the company e-mail and token | 60 s timeout, no retry; 404 returns "not found", 401 and 403 raise with a hint | `scripts/publish_docs.py:67,302-382,385` |
| INT-016 | agents -> S-12: Atlassian MCP | MCP tools of the user's LLM tool; REST API (INT-013, INT-015) is the fallback when no MCP answers for the company's site | the user's own Atlassian sign-in in the tool; Jarvis never stores it | defined per session by the check in the document | `documents/atlassian-access.md:19-35` |
| INT-017 | S-07 -> S-08: branch and pull request | HTTPS GitHub REST: `GET /pulls`, `POST /pulls`, `PATCH /pulls/{n}`, `POST /issues/{n}/comments`; base `https://api.github.com` or `https://<host>/api/v3` | `Authorization: Bearer` token of the company (`sdlc.pr.token`, `JARVIS_GITHUB_TOKEN_<ID>` or `GITHUB_TOKEN`) | 30 s, no retry | `scripts/open_pr.py:48,100-101,115-163,165-184` |
| INT-018 | scripts -> S-13: JEV | HTTPS `POST <base_url>/v1/systemone`, JSON `{state, model, questions}`; default base `https://api.typesafe.ai` | `Authorization: Bearer` with the company key (`TYPESAFE_API_KEY[_<ID>]` or file) | `timeout_s` (default 10 s); 3 attempts with waits 0, 0.6 and 1.8 s, only on 429 and 529; answers cached by SHA-256 of the canonical request | `scripts/jev.py:61-68,158-232`, `scripts/jarvis_company.py:100-103` |
| INT-019 | S-07 -> S-14: stage execution | subprocess `claude -p --output-format json`, `codex exec --json`, `copilot -s --no-ask-user`; prompt on stdin | the tool's own login or a credential from the pool, set in the child's environment | stage limit `agents.tools.<tool>.timeout_s`, default 3600 s; reached limit detected by output patterns | `scripts/agent_driver.py:40,61-111,270-303` |
| INT-020 | S-07 -> credential pool | files in a directory, or refs in a git repository, as locks per credential | none (the repository's own git access) | lock TTL 6 h, cooldown after a limit 3600 s, poll 15 s | `scripts/agent_pool.py:62-65,120-195` |
| INT-021 | scripts -> S-15: git | subprocess `git`: diff, show, commit checks, `push`, `fetch`, `clone`, `pull --rebase`; artifacts repository synchronized before and after a card command | git credentials of the runner (`https://x-access-token:<token>@github.com/` rewrite in the workflow) | 180 s per git call in `artifacts_sync.py`; 120 s on fetch in `open_pr.py` | `scripts/artifacts_sync.py:37,44-135`, `scripts/open_pr.py:78`, `setups/github/workflows/jarvis-sdlc.yml:98-106` |

### Structured list for the diagram

Systems (boxes): LLM tool harness (Claude Code, Codex, Copilot); `stats.py hook` + statistics store; local statistics dashboard :8765; central dashboard :8780; Slack bridge :8790; `rtk_bridge.py` + RTK binary; jarvis-sdlc orchestrator in a CI runner; GitHub (Actions, REST, repository_dispatch); Slack; Jira Cloud; Confluence; Atlassian MCP; JEV / TypeSafe API; LLM CLIs (claude, codex, copilot); git / artifacts repository.

Arrows (A -> B: protocol / purpose):

- LLM tool harness -> `stats.py hook`: command hook, JSON on stdin, async / session events for the statistics.
- LLM tool harness -> `rtk_bridge.py`: command hook, JSON on stdin / PreToolUse command rewrite.
- `rtk_bridge.py` -> RTK binary: subprocess / filter command output.
- `stats.py hook` -> statistics store: JSONL append / one record per hook event.
- `stats.py hook` -> local statistics dashboard: detached subprocess / start once per machine.
- Statistics store -> local statistics dashboard: file reads every 1.5 s / consolidate and show.
- Browser -> local statistics dashboard: HTTP GET, SSE, loopback only / live page.
- Local statistics dashboard -> central dashboard: HTTPS POST /api/ingest, bearer / send flow snapshots (optional).
- jarvis-sdlc orchestrator -> central dashboard: HTTPS POST /api/ingest, bearer / send card result and events.
- Browser (read token) -> central dashboard: HTTP GET, cookie or bearer / cards and flows.
- Slack -> Slack bridge: HTTPS POST /slack/events, signed / mentions in the card thread.
- Slack bridge -> GitHub: HTTPS POST repository_dispatch, bearer / start `jarvis-sdlc`.
- Slack bridge -> Slack: HTTPS Web API chat.postMessage, getPermalink / reply in the thread.
- GitHub Actions -> jarvis-sdlc orchestrator: repository_dispatch, workflow_dispatch, cron, pull_request closed / run a card command.
- jarvis-sdlc orchestrator -> LLM CLIs: subprocess, prompt on stdin / run a stage.
- jarvis-sdlc orchestrator -> Jira Cloud: HTTPS REST v3, basic auth / read card, comment, transition.
- jarvis-sdlc orchestrator -> GitHub: HTTPS REST, bearer / branch and pull request.
- jarvis-sdlc orchestrator -> Slack: HTTPS chat.postMessage or webhook / start and end messages.
- jarvis-sdlc orchestrator -> git / artifacts repository: subprocess / pull and push artifacts, credential locks.
- Scripts (`publish_docs.py`) -> Confluence: HTTPS REST, basic auth / publish pages and attachments.
- Agents -> Atlassian MCP: MCP tools of the user's tool / Jira and Confluence first choice, REST as fallback.
- Scripts (`jev.py`, `jev_decide.py`) -> JEV API: HTTPS POST /v1/systemone, bearer / decision support.

## Event catalog

Events are of five kinds: hook events of the LLM tools, records the statistics store writes, snapshots sent to the central dashboard, Slack and GitHub events, and the server-sent events of the two dashboards. There is no queue or topic; the "channel" is a process stdin, a file, an HTTP route or GitHub's own event bus.

| ID | Event | Producer | Consumers | Channel | Trigger | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| EV-001 | Hook `PostToolUse` (matcher `Bash\|PowerShell\|Skill\|AskUserQuestion`) | LLM tool harness (Claude Code; Codex) | `stats.py hook` | command hook, JSON on stdin | a tool call ended | `skills/jarvis-dev/SKILL.md:31-36`, `scripts/stats.py:5241-5290` |
| EV-002 | Hook `PostToolUseFailure` (matcher `Bash\|PowerShell\|Skill`) | Claude Code | `stats.py hook` | command hook, stdin | a tool call failed | `skills/jarvis-dev/SKILL.md:37-42`, `scripts/stats.py:5241-5242` |
| EV-003 | Hook `PreToolUse` on `AskUserQuestion` | Claude Code | `stats.py hook` (record `ask`), `stats.py ask-link` (returns a `systemMessage` with the dashboard link) | command hook, stdin; stdout JSON of `ask-link` | the skill is about to ask the user a question | `skills/jarvis-dev/SKILL.md:18-25`, `scripts/stats.py:5291-5295`, `scripts/stats.py:5335-5351` |
| EV-004 | Hook `PreToolUse` on `Bash\|PowerShell` | Claude Code; Codex (as `hook codex`) | `rtk_bridge.py hook` | command hook, stdin; stdout JSON with the rewritten command | a shell command is about to run | `skills/jarvis-dev/SKILL.md:12-17`, `scripts/rtk_bridge.py:237-268` |
| EV-005 | Hook `PermissionRequest` | LLM tool harness | `stats.py hook` (record `permission`) | command hook, stdin | a permission prompt opens | `skills/jarvis-dev/SKILL.md:26-30`, `scripts/stats.py:5296-5297` |
| EV-006 | Hook `UserPromptSubmit` | LLM tool harness | `stats.py hook` (record `prompt`; opens a new execution when the prompt invokes a Jarvis skill) | command hook, stdin | the user sent a prompt | `skills/jarvis-dev/SKILL.md:53-57`, `scripts/stats.py:5298-5302` |
| EV-007 | Hook `Stop` | LLM tool harness | `stats.py hook` (record `stop`) | command hook, stdin | the agent finished its turn | `skills/jarvis-dev/SKILL.md:58-62`, `scripts/stats.py:5303-5304` |
| EV-008 | Hook `SubagentStart` | Claude Code; Codex | `stats.py hook` (record `sub_start`) | command hook, stdin | a subagent started | `skills/jarvis-dev/SKILL.md:43-47`, `scripts/stats.py:5305-5307` |
| EV-009 | Hook `SubagentStop` | Claude Code; Codex | `stats.py hook` (record `sub_stop`) | command hook, stdin | a subagent ended | `skills/jarvis-dev/SKILL.md:48-52`, `scripts/stats.py:5305-5307` |
| EV-010 | Hook `PostModelRequest` (Codex only) | Codex | `stats.py hook codex` (record `usage`) | Codex `hooks.json`, stdin | a model request finished | `setups/install.py:336-338`, `scripts/stats.py:5308-5313` |
| EV-011 | Statistics record (one line of `sessions/<sid>.events.jsonl`) | `stats.py` (hook, `mark`, `bind`, `scope`, `profile`, `guardrail`, `start`) | `consolidate()`, local dashboard `Monitor` | JSONL file append | each hook event handled, or a manual `stats.py` command | `scripts/stats.py:599-605`, `scripts/stats.py:823-825`, `scripts/stats.py:5314-5316` |
| EV-012 | Statistics `rtk` record (`kind` `inicio` or `fim`) | `stats.py` | `consolidate()` | same JSONL file | execution opened, feature delivered | `scripts/stats.py:4780-4789`, `scripts/stats.py:5268-5272` |
| EV-013 | Router record `jev` | `jev_decide.py route` through `stats.py` | router dashboard (`router.jsonl`) | JSONL file in the stats store | a JEV-assisted routing decision | `scripts/stats.py:2483-2484`, `scripts/stats.py:2562` |
| EV-014 | Central ingest `kind: sdlc` | `sdlc_run.py` | central dashboard `Store.ingest` | HTTP POST `/api/ingest` | each stage start/end and stop of a card (`stage_start`, `stage_end`, `approved`) | `scripts/sdlc_run.py:323,868-896`, `scripts/dashboard_client.py:96-97` |
| EV-015 | Central ingest `kind: stats` | `stats_dashboard.py` (`Forwarder`) and `sdlc_run.py` (`--push-once`) | central dashboard `Store.ingest` | HTTP POST `/api/ingest` | a flow snapshot changed (at most one per flow every 5 s), or the end of an execution | `scripts/dashboard_client.py:100-101,104-155`, `scripts/stats_dashboard.py:407-410,449-464` |
| EV-016 | Card event (line of `sdlc/events.jsonl`) | `sdlc_run.py` | `sdlc_run.py` reporter (tail of 200 goes to EV-014), cards page | JSONL file | stage_start, stage_end, approved, jira, jira_error, slack, slack_error, pr_comment, pr_comment_error | `scripts/sdlc_result.py:40,104-109`, `scripts/sdlc_run.py:312-315,461,468,474,743,861-863,929-931` |
| EV-017 | Dashboard state `state` (SSE) from the local server | local dashboard `Monitor` | the browser page | HTTP `GET /events` | monitor version changed; `: ping` every 15 s when idle | `scripts/stats_dashboard.py:341-362` |
| EV-018 | Dashboard state `state` (SSE) from the central server | central dashboard `Store` | the browser page | HTTP `GET /events` | an ingest bumped the store version; ping every 15 s | `scripts/sdlc_dashboard.py:125-128,326-348` |
| EV-019 | Slack `url_verification` | Slack | Slack bridge | HTTP POST `/slack/events` | Slack verifies the request URL | `setups/slack/bridge.py:333-334` |
| EV-020 | Slack `event_callback` with `app_mention` | Slack | Slack bridge (`process`) | HTTP POST `/slack/events` | someone mentions the bot in the configured channel | `setups/slack/bridge.py:335-338,267-309` |
| EV-021 | GitHub `repository_dispatch` type `jarvis-sdlc` | Slack bridge (or a Jira automation, or `curl`) | workflow `jarvis-sdlc.yml` -> `sdlc_ci.py` | GitHub REST `POST /repos/{repo}/dispatches` | commands `plan`, `answer`, `approve` coming from the thread | `setups/slack/bridge.py:248-263,289-301`, `setups/github/workflows/jarvis-sdlc.yml:9-10`, `setups/github/README.md:13` |
| EV-022 | GitHub `workflow_dispatch` / `workflow_call` | a person, or a deploy pipeline | `jarvis-sdlc.yml`, `jarvis-sdlc-close.yml`, `jarvis-sdlc-test.yml`, `jarvis-sdlc-retry.yml` | GitHub Actions | manual run, or `uses:` from another workflow | `setups/github/workflows/jarvis-sdlc.yml:11-30`, `setups/github/workflows/jarvis-sdlc-close.yml:10-20`, `setups/github/workflows/jarvis-sdlc-test.yml:9-19` |
| EV-023 | GitHub `pull_request` `closed` | GitHub | `jarvis-sdlc-close.yml` -> `sdlc_ci.py close` | GitHub Actions | a PR merged whose head branch starts with `JARVIS_BRANCH_PREFIX` (default `feature/`) and `JARVIS_CLOSE_ON_MERGE` is `true` | `setups/github/workflows/jarvis-sdlc-close.yml:21-33` |
| EV-024 | Slack message of a card execution (start, end, closed) | `slack_notify.py` | people in the card thread | Slack `chat.postMessage` or webhook | start and end of each execution; close | `scripts/slack_notify.py:141-176`, `scripts/sdlc_run.py:339-349,710` |

## Message contracts

There is no versioned message schema. Each payload is described below from the code that builds or reads it. Only two payloads carry an explicit version marker: the card `result.json` (`schema: 1`, `scripts/sdlc_result.py:36,70`) and the GitHub API header `X-GitHub-Api-Version: 2022-11-28` (`scripts/open_pr.py:135`, `setups/slack/bridge.py:256`).

### Hook payloads read by `stats.py hook` (EV-001 to EV-010)

The script reads only these fields of the JSON on stdin (`scripts/stats.py:5219-5240`, `scripts/stats.py:5241-5313`):

| Field | Type | Used for |
| --- | --- | --- |
| `hook_event_name` | string | selects the branch (`PostToolUse`, `PostToolUseFailure`, `PreToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`, `SubagentStart`, `SubagentStop`, `PostModelRequest`); missing means the payload is ignored |
| `session_id` | string | the session; missing means ignored |
| `cwd`, `transcript_path` | string | project resolution; transcript read for tokens (Codex: kept as information only) |
| `tool_name` | string | `Bash`, `PowerShell`, `Skill`, `AskUserQuestion` |
| `tool_input` | object | `command` (shell), `skill` (Skill), `questions[].header` (AskUserQuestion; only the first 24 characters of up to 4 headers are kept, never the text, `scripts/stats.py:5291-5295`) |
| `tool_response`, `tool_use_id` | object, string | gate verdicts, background task id, correlation |
| `prompt` | string | tested against the Jarvis skill prompt pattern; the text itself is not stored (`scripts/stats.py:5298-5302`) |
| `agent_id`, `agent_type` | string | subagent start/stop |
| `token_usage`, `model` | object, string | Codex `PostModelRequest` (`scripts/stats.py:5195-5215`) |

Fields read by `rtk_bridge.py hook` (EV-004): `tool_name` (only `Bash` and `PowerShell`), `tool_input.command`, `permission_mode` or `permissionMode`; the whole payload is forwarded unchanged to `rtk hook claude|codex` (`scripts/rtk_bridge.py:241-263`). Output: the JSON printed by RTK, passed on only if valid, otherwise nothing (`scripts/rtk_bridge.py:262-266`).

`ask-link` (EV-003) prints `{"systemMessage": "<dashboard link>"}` when a dashboard is running (`scripts/stats.py:5337-5347`).

### Statistics records (EV-011, EV-012)

One JSON object per line, UTF-8, appended to `<stats>/sessions/<sid>.events.jsonl` (`scripts/stats.py:599-605`, `scripts/stats.py:823-825`). Every record has `t` (type), `ts` (epoch seconds, float) and `sid`; `_stamp` adds the execution `ex` and feature `tk` in force (`scripts/stats.py:4741-4750`). Record types written by the code:

| `t` | Extra fields | Written at |
| --- | --- | --- |
| `session` | `tp` (transcript path), `cwd` | first event of a session, `scripts/stats.py:5237` |
| `skill` | `skill` | `Skill` tool call of a Jarvis skill, `scripts/stats.py:5251` |
| `gate` | `script`, `cp`, `planmode`, `target`, `ok`, `tuid`, `bg`, `lane`, `language` | a `validate_*`, `check_commit` or `run_gate` command executed, `scripts/stats.py:1256-1262` |
| `commit` | `ok`, `tuid`, `lane` | an executed `git commit` (not `--amend`, not `--dry-run`), `scripts/stats.py:1251-1253` |
| `tool` | `name`, `ok` | heartbeat, at most one per 15 s per session, `scripts/stats.py:5288-5290` |
| `ask`, `answer` | `n`, `headers` / none | question asked and answered, `scripts/stats.py:5248,5295` |
| `permission` | `name` | `scripts/stats.py:5297` |
| `prompt`, `stop` | none | `scripts/stats.py:5302,5304` |
| `sub_start`, `sub_stop` | `aid`, `atype` | `scripts/stats.py:5306-5307` |
| `usage` (Codex) | `in`, `out`, `cr`, `model`, `aid` | `scripts/stats.py:5309-5313` |
| `bind` | `task`, `tk`, `project`, `project_dir`, `company`, `tp`, `ex`, `n` | a feature ID_Task bound to the session, `scripts/stats.py:5045-5048` |
| `rtk` | `kind` (`inicio` or `fim`), `state`, `root`, `gain` (totals: `total_commands`, `total_input`, `total_output`, `total_saved`, `total_time_ms`, `oversized_excluded`) | `scripts/stats.py:4780-4789`, `scripts/rtk_bridge.py:63` |
| `mark`, `scope`, `profile`, `guardrail`, `execucao`, `user_prompt`, `prompt_summary`, `vread`, `raias` | per command | manual `stats.py` subcommands and internal events, `scripts/stats.py:5531,5545,5556,5586,4987,4993,5631,2781,4663` |

Records that count as important and start the dashboard and a consolidation: `gate`, `commit`, `sub_start`, `sub_stop`, `stop`, `prompt`, `skill`, `session`, `mark`, `scope`, `profile`, `ask`, `answer`, `permission` (`scripts/stats.py:5151-5152`). Consolidated output files are listed in PD-003 of the codebase inventory (`scripts/stats.py:8-18`).

### Central ingest payloads (EV-014, EV-015)

Envelope added by the client: `{"kind": ..., "sent": <epoch seconds>, ...}` (`scripts/dashboard_client.py:86`). Server rules in `scripts/sdlc_dashboard.py:132-162`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `kind` | string `sdlc` or `stats` | yes | anything else: 400 |
| `company` | string | yes | company id regex; stats default `default` when the snapshot has none (`scripts/dashboard_client.py:101`) |
| `key` | string | yes | `sdlc`: card key, upper-cased; `stats`: flow key up to 300 characters |
| `project` | string or null | no | `sdlc` only, base name of the artifacts folder (`scripts/sdlc_run.py:885`) |
| `result` | object | `sdlc` | the card `result.json`: `schema`, `key`, `company`, `tool`, `status` (`RUNNING`, `NEEDS_INPUT`, `AWAITING_APPROVAL`, `FAILED`, `DONE`), `command`, `stage`, `started_at`, `updated_at`, `stages[]` (`name`, `status`, `attempts`, `tool`, `seconds`, `reduced`, `gate`, `summary`, `usage`), `question`, `error`, `stop`, `limit` (`scripts/sdlc_result.py:36-37,66-72,86-93`); the client may add `approval` (`approver`, `reference`, `at`, `scripts/sdlc_run.py:880-883`) |
| `events` | array of objects | no | tail (last 200) of `events.jsonl`; each has `event`, `at` and event-specific fields (`scripts/sdlc_result.py:104-109`) |
| `snapshot` | object | `stats` | consolidated statistics of one flow; the server adds `key` and `company` (`scripts/sdlc_dashboard.py:153`) |

Answers: `{"ok": true}` or `{"error": "<text>"}`. Stored records: card `{key, company, project, result, events, received}`, flow `{key, company, snapshot, received}` (`scripts/sdlc_dashboard.py:144-145,154`).

### Slack events (EV-019, EV-020)

Inbound body fields used (`setups/slack/bridge.py:322-338`, `setups/slack/bridge.py:267-275`): `type` (`url_verification` or `event_callback`), `challenge`, `event_id`, `event.type` (must be `app_mention`), `event.bot_id` and `event.subtype` (must be absent), `event.channel` (must equal the configured channel), `event.user` (matches `^[UW][A-Z0-9]{2,20}$`), `event.ts` (`^[0-9]+\.[0-9]+$`), `event.thread_ts`, `event.text` (mentions removed, at most 4000 characters, `setups/slack/bridge.py:147-152`). Text grammar: `plan <KEY>` (also `planejar`, `planeje`, `planning`), `ok` / `approve` and Portuguese equivalents with an optional key, `help` / `ajuda` / `?`, anything else is an answer (`setups/slack/bridge.py:62-64,155-168`). The bridge configuration file holds `company`, `repository`, `channel`, `approvers` (map of Slack user id to name), optional `event_type`, `language`, `api_url`; keys ending in `TOKEN` or `SECRET` are rejected (`setups/slack/bridge.py:110-132`). Thread state: file `bridge-state.json`, map `"<channel>/<thread_ts>"` to card key, at most 2000 entries (`setups/slack/bridge.py:171-197`).

### GitHub `repository_dispatch` (EV-021)

Request body: `{"event_type": "jarvis-sdlc", "client_payload": {...}}`, empty values dropped (`setups/slack/bridge.py:251`). `client_payload` fields: `key` (card key), `thread_channel`, `thread_ts`, `command` (`plan`, `approve`, `answer`), `approver` and `reference` (approve), `text` and `by` (answer) (`setups/slack/bridge.py:289-301`). The workflow maps them to `SDLC_*` environment variables (`setups/github/workflows/jarvis-sdlc.yml:47-57`); `workflow_dispatch` inputs are `command` (`plan`, `answer`, `approve`, `run`, `resume`, `review`, `close`), `key`, `text`, `by`, `approver`, `reference`, `tool` (`setups/github/workflows/jarvis-sdlc.yml:12-30`). The job exit codes map to status: 0 `DONE`, 10 `NEEDS_INPUT`, 11 `AWAITING_APPROVAL`, 12 `LIMIT` (all green), 1 `FAILED`, 2 `CONFIG` (red) (`scripts/sdlc_ci.py:54-55,181-194`).

### Queue and topic configuration

N/A because the repository has no queue, topic or broker; the only asynchronous channels are JSONL files, GitHub's `repository_dispatch` and the SSE routes described above (`scripts/stats.py:599-605`, `setups/slack/bridge.py:248-263`).

## Background jobs

There are five background mechanisms: no scheduler other than one GitHub cron, no worker pool and no queue consumer.

| ID | Job | Schedule or trigger | What it does | Touches | Evidence |
| --- | --- | --- | --- | --- | --- |
| JOB-001 | Detached local statistics dashboard | started by the first important hook event of a session, if none runs (marker `dashboard.starting` younger than 10 s blocks a duplicate); stops by itself after `--idle-minutes` (default 30) without change | its scan thread reads the session files every 1.5 s, reconsolidates changed flows (at least every 10 s for a live task) and serves API-001 to API-006; on shutdown removes `dashboard.json` | statistics store files (PD-003), the artifacts folder for `/artifact`, optionally the central dashboard (JOB-002) | `scripts/stats.py:5101-5132`, `scripts/stats_dashboard.py:56-57,386-446` |
| JOB-002 | Central dashboard forwarder thread | starts with JOB-001 when `dashboard.url` and a token are configured; wakes every second and sends flows not sent in the last 5 s | sends the newest snapshot of each changed flow (EV-015); errors ignored | central dashboard `/api/ingest` | `scripts/dashboard_client.py:104-155`, `scripts/stats_dashboard.py:407-410` |
| JOB-003 | Asynchronous hooks | each hook event of the skills (`async: true`) | runs `stats.py hook` without blocking the session; the PreToolUse RTK hook and `ask-link` are synchronous with a 5 s timeout | statistics store, RTK binary | `skills/jarvis-dev/SKILL.md:12-62` |
| JOB-004 | jarvis-sdlc retry workflow | GitHub `schedule` cron `17,47 * * * *` (twice an hour) plus manual `workflow_dispatch`; runs only when the repository variable `JARVIS_COMPANY` is set; one run at a time (`concurrency`, no cancel); 350 min limit | `sdlc_ci.py` with `SDLC_COMMAND=retry` resumes, in order, each card whose `result.json` is `FAILED` with `limit` true (no credential left); stops at the first card that still hits the limit | card state files, Jira, GitHub, Slack, LLM CLIs, artifacts git repository | `setups/github/workflows/jarvis-sdlc-retry.yml:5-28,77-88`, `scripts/sdlc_ci.py:160-171`, `scripts/sdlc_run.py:935-946` |
| JOB-005 | Slack bridge event threads | each valid `event_callback` | a daemon thread runs `Bridge.process`: parses the mention, calls GitHub (EV-021) and replies in the thread; one failing event does not stop the server | GitHub, Slack, `bridge-state.json` | `setups/slack/bridge.py:359-377`, `setups/slack/bridge.py:267-309` |
| JOB-006 | jarvis-sdlc card workflow | `repository_dispatch`, `workflow_dispatch` | one job per card (`concurrency` by key), up to 350 min: checks out code and Jarvis, installs the LLM CLI, runs `sdlc_ci.py`; an approval chains `approve`, `run` and `review` | everything in INT-006 to INT-021 | `setups/github/workflows/jarvis-sdlc.yml:36-120`, `scripts/sdlc_ci.py:131-140,153-181` |
| JOB-007 | jarvis-sdlc close workflow | `workflow_call`, `workflow_dispatch`, or merged PR when `JARVIS_CLOSE_ON_MERGE` is `true` | moves the card to its final status and tells the thread; no LLM tool; 15 min limit | Jira, Slack | `setups/github/workflows/jarvis-sdlc-close.yml:1-34` |
| JOB-008 | Central dashboard pruning | at each stats ingest | deletes flows not updated within `--keep-days` (default 30); cards are kept | `<data>/<company>/stats/*.json` | `scripts/sdlc_dashboard.py:155-171,378` |

The placeholder workflow `jarvis-sdlc-test.yml` runs nothing and always ends green (`setups/github/workflows/jarvis-sdlc-test.yml:1-6`), so it is not listed as a job. The CI workflow of the repository itself is a build job, not a runtime job (`.github/workflows/ci.yml:3-17`).

## Open questions

- No client of API-016 (`GET /healthz` of the bridge) exists in the repository; the consumer is inferred to be the process supervisor or proxy in front of it (`setups/slack/bridge.py:356-357`).
- The PowerShell Jira client sets no explicit timeout in its request parameters (`setups/jira/jira.ps1:168-182`); whether `Invoke-WebRequest` default applies as intended is not stated.
- The `repository_dispatch` can also come from "a Jira automation" according to the workflow comment, but no Jira automation definition is in the repository (`setups/github/workflows/jarvis-sdlc.yml:3`).
- No retry policy exists for the Jira, Confluence, GitHub and Slack-bridge calls (single attempt each); whether this is intended for the unattended flow is not documented.
- `jarvis-sdlc-close.yml` and `jarvis-sdlc-retry.yml` call `sdlc_ci.py`, but the exact calls of the `close` command (Jira transition target, Slack text) were not traced further than `scripts/sdlc_run.py:710`.
- The Codex and Copilot drivers and the Codex hook payloads are built from documentation and flagged `validated: False`; the field names of their payloads were not exercised (`scripts/agent_driver.py:61-111`, `scripts/tests/test_codex.py:7`).
