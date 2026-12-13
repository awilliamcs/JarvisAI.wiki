# Security - jarvis

## Authentication

Jarvis IA has no user accounts, no identity provider, no JWT and no sessions that expire. Its three HTTP servers use loopback binding (local dashboard), static shared tokens (central dashboard) and Slack request signatures (Slack bridge). Every outbound call uses static credentials of one company: API tokens, API keys, bot tokens and subscription tokens, read from the configuration file or from environment variables.

### Inbound surfaces

| Surface | Mechanism | Identity established | Lifetime | Configured in | Evidence |
| --- | --- | --- | --- | --- | --- |
| Local statistics dashboard (first free port from 8765) | None. It listens only on 127.0.0.1 and answers 403 to any request whose `Host` header is not `127.0.0.1:<port>` or `localhost:<port>` (protection against DNS rebinding). Responses send `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` and no CORS header | None: any process or user that can reach the loopback port of the machine | The process stops by itself after `--idle-minutes` (default 30) with no change | `--port` / `JARVIS_STATS_PORT` | `scripts/stats_dashboard.py:26`, `scripts/stats_dashboard.py:30`, `scripts/stats_dashboard.py:262`, `scripts/stats_dashboard.py:270-282`, `scripts/stats_dashboard.py:377-383`, `scripts/stats_dashboard.py:389` |
| Central dashboard (default 127.0.0.1:8780; the container image sets 0.0.0.0) | Static shared tokens: a required write token and an optional read token, each at least 16 characters. A caller sends one as `Authorization: Bearer`; a browser signs in once and gets a cookie | Holder of a token. No user identity | Tokens last until someone rotates them; the cookie has `Max-Age` 30 days | `JARVIS_DASHBOARD_TOKEN` / `--token-file`, `JARVIS_DASHBOARD_READ_TOKEN` / `--read-token-file`, `--host`, `--port` | `scripts/sdlc_dashboard.py:16-20`, `scripts/sdlc_dashboard.py:47-52`, `scripts/sdlc_dashboard.py:362-391` |
| Slack bridge (default 127.0.0.1:8790) | Slack request signing: `v0=HMAC-SHA256(signing secret, "v0:<timestamp>:<body>")`, compared in constant time, and the request must be at most 300 seconds old | The Slack workspace (signed request) and the Slack user id carried in the event | One request | `SLACK_SIGNING_SECRET` (environment only), `BRIDGE_HOST`, `BRIDGE_PORT` | `setups/slack/bridge.py:18-20`, `setups/slack/bridge.py:65`, `setups/slack/bridge.py:135-144`, `setups/slack/bridge.py:322-326`, `setups/slack/bridge.py:385-386` |
| jarvis-sdlc workflows (GitHub Actions) | Handled entirely by GitHub: `repository_dispatch` needs a token with access to the repository; `workflow_dispatch` needs permission to run workflows (inferred from the triggers). The workflow does not read the caller's GitHub identity and does not pass it on | The `approver`/`by` fields of the payload, given as free text | GitHub's own | GitHub repository settings | `setups/github/workflows/jarvis-sdlc.yml:8-30`, `setups/github/workflows/jarvis-sdlc.yml:48-56`, `setups/github/README.md:36-50` |

The HTTP servers speak plain HTTP and expect TLS from a reverse proxy in front of them (see Codebase and dependencies, TD-012).

### Central dashboard: tokens and login

- The server does not start without a write token of at least 16 characters. A read token, if given, must meet the same minimum (`scripts/sdlc_dashboard.py:387-391`). Tokens come from a file (`--token-file`, `--read-token-file`) or from the environment (`scripts/sdlc_dashboard.py:362-367`).
- `POST /api/ingest` accepts only the write token, sent as a Bearer header. A wrong token waits `fail_delay` (0.5 s) and gets 401 (`scripts/sdlc_dashboard.py:312-315`). Bodies that are empty or larger than 8 MiB get 413 (`scripts/sdlc_dashboard.py:50`, `scripts/sdlc_dashboard.py:251-258`, `scripts/sdlc_dashboard.py:316-317`).
- Every `GET` route except `/healthz` requires the write token or the read token: as a Bearer header, or as the `jarvis_dashboard` cookie (`scripts/sdlc_dashboard.py:241-249`, `scripts/sdlc_dashboard.py:276-281`). Without one, the pages show the login form and the APIs answer 401 with `WWW-Authenticate: Bearer`.
- `POST /login` hashes the submitted token with a fixed prefix (`_digest`, SHA-256) and compares it in constant time (`hmac.compare_digest`) with the digests of the two tokens. On a match it sets the cookie to that digest, not to the token, with `Path=/; HttpOnly; SameSite=Lax; Max-Age=2592000`, and adds `Secure` only when the request carries `X-Forwarded-Proto: https`. A failed login waits 0.5 s (`scripts/sdlc_dashboard.py:68-73`, `scripts/sdlc_dashboard.py:301-311`).
- The redirect target after login (`next`) is accepted only as a local path: it must start with a single `/`, with no backslash and no newline (`scripts/sdlc_dashboard.py:76-79`).
- Every response sends `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff` and `Cache-Control: no-store` (`scripts/sdlc_dashboard.py:223-235`).
- The container image runs as a non-root user (uid 10001) and sets the bind address to 0.0.0.0 (`setups/dashboard/Dockerfile`, lines 4, 7 and 8).
- The client (`dashboard_client.py`) sends snapshots only when both `dashboard.url` (or `JARVIS_DASHBOARD_URL`) and a token are set. It accepts `http://` and `https://` URLs and sends the token as a Bearer header (`scripts/dashboard_client.py:39-47`, `scripts/dashboard_client.py:62-63`, `scripts/dashboard_client.py:81-93`).

### Slack bridge: request verification

- The bridge refuses to start unless `SLACK_SIGNING_SECRET`, `SLACK_BOT_TOKEN` and `GITHUB_DISPATCH_TOKEN` are all in the environment (`setups/slack/bridge.py:200-211`, `setups/slack/bridge.py:397-399`). Its configuration file is refused if it contains any key ending in `TOKEN` or `SECRET` that has a value (`setups/slack/bridge.py:124-125`).
- `POST /slack/events` checks the body size (at most 1 MiB) and then the signature, before it parses any JSON. The `url_verification` challenge is answered only after the signature passes (`setups/slack/bridge.py:359-368`, `setups/slack/bridge.py:322-334`).
- Replays are limited by the 5-minute timestamp window and by an in-memory list of the last 500 `event_id` values (`setups/slack/bridge.py:313-320`).
- Only `app_mention` events count. Events from bots, messages with a subtype, other channels and malformed user ids or timestamps are ignored (`setups/slack/bridge.py:267-273`).

### Outbound credentials

| Integration | Credential | Sent as | Resolution order | Evidence |
| --- | --- | --- | --- | --- |
| Jira Cloud REST v3 (unattended) | Account e-mail + API token of the company | HTTP Basic | The `companies[].jira.token` field of the file, then `JIRA_API_TOKEN_<ID>`. No fallback to another company or to a generic variable | `scripts/jira_client.py:9-11`, `scripts/jira_client.py:84-95`, `scripts/jira_client.py:177-190`, `scripts/jarvis_company.py:382-390` |
| Jira (interactive, PowerShell) | Same pair | HTTP Basic | Token from the file, then the company's variable | `setups/jira/jira.ps1:6`, `setups/jira/jira.ps1:144-151` |
| Confluence (publication) | Same Atlassian e-mail + token of the company | HTTP Basic | Same as Jira | `scripts/publish_docs.py:10-13`, `scripts/publish_docs.py:303-306`, `scripts/publish_docs.py:508-515` |
| JEV (TypeSafe API) | API key per company, or the root key for the `/jarvis` router | `Authorization: Bearer` | `api_key` in the block, then `TYPESAFE_API_KEY_<ID>` (company) or `TYPESAFE_API_KEY` (root). JEV is disabled unless set to `enabled: true` | `scripts/jarvis_company.py:310-348`, `scripts/jev.py:97-124`, `scripts/jev.py:186-189` |
| GitHub API (branch and pull request) | Forge token | `Authorization: Bearer` | `sdlc.pr.token`, then `JARVIS_GITHUB_TOKEN_<ID>`, then `GITHUB_TOKEN` / `GH_TOKEN` | `scripts/open_pr.py:19-20`, `scripts/open_pr.py:115-122`, `scripts/open_pr.py:125-134` |
| GitHub `repository_dispatch` (bridge) | `GITHUB_DISPATCH_TOKEN` | `Authorization: Bearer` | Environment only | `setups/slack/bridge.py:248-263` |
| Slack (messages of the flow) | Bot token or incoming webhook of the company | `Authorization: Bearer` / webhook URL | `sdlc.slack.token` / `.webhook`, then `JARVIS_SLACK_TOKEN_<ID>` / `JARVIS_SLACK_WEBHOOK_<ID>` | `scripts/slack_notify.py:85-97` |
| Slack (bridge replies) | `SLACK_BOT_TOKEN` | `Authorization: Bearer` | Environment only | `setups/slack/bridge.py:218-246` |
| Central dashboard | Write token | `Authorization: Bearer` | `JARVIS_DASHBOARD_TOKEN`, then `dashboard.token` | `scripts/dashboard_client.py:39-47` |
| Artifacts repository and lock refs (git) | `JARVIS_PR_TOKEN` in CI | Placed in the global git `url.insteadOf` rule of the runner | Workflow step | `setups/github/workflows/jarvis-sdlc.yml:98-106` |

### LLM tool credentials and the credential pool

- Unattended runs call the CLIs `claude`, `codex exec` and `copilot`. The orchestrator puts exactly one credential in the variable each tool reads: `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`, `CODEX_API_KEY`, `COPILOT_GITHUB_TOKEN` (`scripts/agent_driver.py:61-112`).
- The pool (`agent_pool.py`) holds, per tool, a list of subscription tokens (`agents.tools.<tool>.credentials`) and an optional API key that is used last. On a runner they come from `JARVIS_AGENT_<TOOL>_CREDENTIALS` and `JARVIS_AGENT_<TOOL>_API_KEY`, and the file takes precedence when both exist (`scripts/agent_pool.py:6-15`, `scripts/agent_pool.py:72-83`).
- Only one run uses a token at a time, enforced by a directory lock or a git-ref lock. A token that hit its limit is set aside for `cooldown_s` (default 3600 s). A tool with no credential configured runs with whatever login the machine has ("ambient") (`scripts/agent_pool.py:17-28`, `scripts/agent_pool.py:217-234`, `scripts/agent_pool.py:258-277`). A limit is detected by matching text in the tool's output (see Codebase and dependencies, TD-016).
- Before a run, the chosen credential replaces any leftover value of the other kind in the tool's variables (`scripts/agent_pool.py:236-254`). Credentials are named `<tool>-<n>` and never printed (`scripts/agent_pool.py:30`, `scripts/agent_pool.py:201-202`).
- In CI, the job secrets under fixed names are copied to the company-specific names: `JIRA_TOKEN` becomes `JIRA_API_TOKEN_<ID>`, `PR_TOKEN` becomes `JARVIS_GITHUB_TOKEN_<ID>`, `AGENT_CREDENTIALS` becomes `JARVIS_AGENT_<TOOL>_CREDENTIALS`, and so on (`scripts/sdlc_ci.py:24-31`, `scripts/sdlc_ci.py:56-58`, `scripts/sdlc_ci.py:95-102`).

### Atlassian access in interactive sessions

The tool's Atlassian MCP is the default channel and the REST API is the fallback. The MCP is set up in the tool with the user's own account, never by Jarvis. On every run, its site is compared with the host of the company's `jira.base_url` (`skills/jarvis-dev/references/jira.md:47`, `scripts/jarvis_company.py:645-662`, `documents/atlassian-access.md:47-48`).

## Authorization

The code has no role model. Authorization comes from six mechanisms: human approval checkpoints in the flows, a per-company list of approvers in jarvis-sdlc, credential scoping by company, skill rules on remote and destructive actions, the two token levels of the central dashboard, and path containment on the routes that serve files.

### Actor x action matrix

| Actor | May | May not / limits | Enforced by | Evidence |
| --- | --- | --- | --- | --- |
| User of an interactive jarvis-dev session | Approve each stage transition; turn on automatic mode only by asking for it in the prompt, with the request quoted literally | An approval is never presumed: "non-interactive session", "assumption", "presumed" and "inferred" fail the checkpoint | Gates through `approval.check_approval` (code) | `scripts/approval.py:5-18`, `scripts/approval.py:41-54`, `scripts/approval.py:62-88`, `skills/jarvis-dev/SKILL.md:207` |
| Named approver of a company (`companies[].sdlc.approvers`) | Approve a planned card for development | An empty list approves nobody; the approval needs the approver's name and a reference to the OK message | `card_ready.check_approval` in `sdlc_run.py approve` and in the entry gate (code) | `scripts/card_ready.py:5-13`, `scripts/card_ready.py:49-74`, `scripts/card_ready.py:91-95`, `scripts/sdlc_run.py:729-746`, `setups/config_template.py:59` |
| Slack user listed in the bridge's `approvers` map | Give the OK (`@jarvis ok`) in the card's thread; the mapped name is forwarded and checked again against `sdlc.approvers` | A user who is not in the map gets "not approver" | Bridge (code) | `setups/slack/bridge.py:18-23`, `setups/slack/bridge.py:288-298` |
| Any member of the configured Slack channel | Start a planning (`@jarvis plan KEY`); answer a pending question, recorded as the mapped name or `slack:<user id>` | Cannot approve | Bridge (code) | `setups/slack/bridge.py:279-301` |
| Caller of `repository_dispatch` or `workflow_dispatch` | Run any command (`plan`, `answer`, `approve`, `run`, `resume`, `review`, `close`) with any `approver` / `by` value | `approve` still needs a name in `sdlc.approvers` and a reference; the caller's GitHub identity is not checked against the approver | Workflow inputs, then `sdlc_ci.read_request` (code); the documentation states that "whoever can send this request can record an approval" | `setups/github/workflows/jarvis-sdlc.yml:8-30`, `scripts/sdlc_ci.py:69-92`, `setups/github/README.md:50` |
| Person answering a guardrail FAIL in jarvis-sdlc | An answer starting with "proceed", "accept", "continue" (or the Portuguese words) accepts the stage as it is; any other answer sends it back to be fixed | No approver check on that answer; `accepted_by` takes the `by` value, or "not informed" | `sdlc_run._guardrail_answer` (code) | `scripts/sdlc_run.py:98-100`, `scripts/sdlc_run.py:430-442` |
| LLM agent in an unattended run (Claude driver) | Edit files (`--permission-mode acceptEdits`) and use `Bash, PowerShell, Read, Edit, Write, Glob, Grep, Agent, Skill`; Copilot driver: `--allow-all-tools`; Codex: `--sandbox workspace-write` | Blast-radius actions, destructive actions and pushes are forbidden by the stage policy (prompt rules, not a sandbox); a needed or leaked secret ends the run segment as `failed`. Isolation is left to the runner | Driver arguments (code) + policy (prompt) | `scripts/agent_driver.py:64-66`, `scripts/agent_driver.py:79-84`, `scripts/agent_driver.py:101-104`, `skills/jarvis-sdlc/references/policy.md:12`, `skills/jarvis-sdlc/references/policy.md:15-16`, `skills/jarvis-sdlc/references/policy.md:24` |
| Holder of the central dashboard write token | Store `sdlc` and `stats` snapshots for any company id | The company id and card key must match their formats | `Store.ingest` (code) | `scripts/sdlc_dashboard.py:132-162` |
| Holder of the central dashboard read token | Read every card and every flow of every company | Cannot ingest | `_can_read` (code) | `scripts/sdlc_dashboard.py:214-215`, `scripts/sdlc_dashboard.py:241-249`, `scripts/sdlc_dashboard.py:283-296` |
| Any local process or user on the machine | Read everything the local dashboard serves (state, events, company summaries, artifacts) | Host header check; loopback only | `make_handler` (code) | `scripts/stats_dashboard.py:261-339` |
| Company guardrails agent | Read-only check after each stage's exit gate: PASS, WARN or FAIL | FAIL becomes a question to a person and is never a gate; the agent gets no secrets and never changes code or artifacts | Skill rules (prompt) | `skills/jarvis-dev/SKILL.md:122`, `skills/jarvis-dev/references/delegation.md:217`, `skills/jarvis-sdlc/references/policy.md:28` |
| Company custom agent | Runs at the end of Execute, Validation and Delivery | Gets no secrets; replaces no gate | Skill rules (prompt) | `skills/jarvis-dev/references/delegation.md:170` |

### Remote and destructive actions

- Approving a spec or tasks authorizes only implementation and local commits. `git push`, force-push, opening a pull request, deploys and changes in production each need explicit authorization, even in automatic mode (`skills/jarvis-dev/SKILL.md:115`, `skills/jarvis-dev/references/implement.md:321`).
- The one exception, authorized permanently, is `push_feature.py` at the close of Validation: green gate, clean tree, branch of the same name, never `--force`. It stops and asks on a protected branch or a rejected push (`skills/jarvis-dev/references/final-validation.md:130`, `skills/jarvis-dev/references/final-validation.md:138`).
- The `git-expert` agent runs a history-rewriting or discarding operation only when the request explicitly authorizes it, and uses `--force-with-lease` instead of `--force` (`agents/tools/git-expert.md:25-27`).
- In jarvis-sdlc, the push and the pull request are done by the orchestrator, not by the LLM (`skills/jarvis-sdlc/references/policy.md:24`). The workflow grants `contents: write` and `pull-requests: write` (`setups/github/workflows/jarvis-sdlc.yml:32-34`). The close workflow has `contents: read` and runs on `pull_request: closed` only for a merged pull request whose branch has the configured prefix (`setups/github/workflows/jarvis-sdlc-close.yml:21-32`).

### Company scoping of credentials

- The rule: one company's credentials are never used for another company's card, page or test. It appears in the clients and in the instructions: `scripts/jira_client.py:9-11`, `scripts/publish_docs.py:12-13`, `scripts/jev.py:17-18`, `skills/jarvis-dev/references/jira.md:49`, `skills/jarvis-sdlc/references/contract.md:19`, `setups/slack/bridge.py:25-26`, `setups/github/README.md:82`.
- How it is enforced in code: credentials are looked up only through the company id (`jarvis_company.resolve`), and the variable names carry that id (`JIRA_API_TOKEN_<ID>`, `TYPESAFE_API_KEY_<ID>`, `JARVIS_GITHUB_TOKEN_<ID>`, `JARVIS_SLACK_TOKEN_<ID>`) (`scripts/jarvis_company.py:182-184`, `scripts/jarvis_company.py:310-312`, `scripts/jarvis_company.py:433-446`).
- A card from another company's Jira ends the stage as `failed` (`skills/jarvis-sdlc/references/policy.md:26`). A 404 on a card or page is never retried on another site or company (`documents/atlassian-access.md:47`).
- Exceptions in the configuration schema: the LLM tool credentials (`agents` block) and the central dashboard token (`dashboard` block) are root properties shared by every company in the file, and `open_pr.py` falls back to the generic `GITHUB_TOKEN` / `GH_TOKEN` (`setups/config_template.py:152-166`, `scripts/open_pr.py:119`). In CI, one repository serves one company, so its secrets belong to that company (`scripts/sdlc_ci.py:24-25`).

### File access through the dashboards

- `GET /artifact?key=<flow>&file=<relative path>` serves only files of a flow the dashboard already knows. Inside the task's `<artifacts>/<Project>` it serves `.md`, `.json`, `.jsonl` and `.txt`. With `root=docs`, inside the run's documentation directory, it serves `.md`, `.json`, `.txt`, `.yaml`, `.yml` and `.png` (`scripts/stats_dashboard.py:21-23`, `scripts/stats_dashboard.py:60-64`, `scripts/stats_dashboard.py:322-338`).
- `resolve_artifact` blocks path traversal in four steps: it rejects empty, `.` and `..` path segments; resolves symbolic links with `realpath`; requires `commonpath([base, full]) == base`, so a path on another Windows drive fails; and serves only regular files (`scripts/stats_dashboard.py:80-94`).
- `GET /geral-arquivo` accepts only a company id that matches `COMPANY_ID_RE`, a task listed in that company's summary, and a file named `statistics(_vN).md|json` in that task's folder (`scripts/stats_dashboard.py:307-321`).
- The central dashboard serves no artifact files. Its storage paths are built only from a company id that matches `ID_RE`, an upper-case card key that matches `KEY_RE`, or the SHA-1 of the flow key (`scripts/sdlc_dashboard.py:53-54`, `scripts/sdlc_dashboard.py:95-96`, `scripts/sdlc_dashboard.py:136-157`).

### Audit trail of decisions

- Approvals are written to `approval.json` and `events.jsonl` and posted as a Jira comment that names the approver and the reference (`scripts/sdlc_run.py:735-744`).
- Accepted guardrail FAILs are recorded as `guardrail_accepted` events (`scripts/sdlc_run.py:439-441`).
- Each person's answer and each transition goes to the decisions log (`skills/jarvis-sdlc/references/policy.md:34`).
- There is no central audit log (see Codebase and dependencies, TD-013).

## Sensitive data

Jarvis IA handles credentials (API tokens, API keys, bot tokens, signing secrets, LLM subscription tokens) and some personal data: account e-mails, approver names, Slack user ids, Jira assignees and comments, prompts typed by users, and local paths that contain the OS user name. Everything is stored in plain JSON, JSONL or Markdown files. Nothing is encrypted at rest. Secrets are masked when printed and in the recorded prompts.

### Inventory

| Data | Kind | Where it is stored | Protection | Evidence |
| --- | --- | --- | --- | --- |
| Jira/Confluence API token per company | Credential | Configuration file (`store_token: true`, plain text) or the user variable `JIRA_API_TOKEN_<ID>` | Never printed by `list`/`resolve` (only its source); masked by `setup.py --show` | `scripts/jarvis_company.py:20-25`, `scripts/jarvis_company.py:66-68`, `setups/setup.py:524-536`, `setups/setup.py:223-228` |
| JEV API key (per company and root) | Credential | File (`store_key: true`) or `TYPESAFE_API_KEY[_<ID>]` | Kept in `_key`, stripped from every printout | `scripts/jarvis_company.py:315-348`, `scripts/jarvis_company.py:482-489` |
| LLM subscription tokens and API keys | Credential | Root `agents.tools.<tool>` block of the file, or `JARVIS_AGENT_<TOOL>_*` | Named `<tool>-<n>`, never printed | `setups/config_template.py:45-55`, `scripts/agent_pool.py:14-15`, `scripts/agent_pool.py:30` |
| GitHub, Slack and webhook tokens of jarvis-sdlc | Credential | `sdlc.pr.token`, `sdlc.slack.token` / `.webhook`, or the company variables; in CI, repository secrets | GitHub secret masking (platform) | `setups/config_template.py:63-73`, `setups/github/README.md:68-78` |
| Bridge secrets (signing secret, bot token, dispatch token) | Credential | Environment only; the bridge configuration file must not contain them | Configuration check refuses any key ending in `*TOKEN`/`*SECRET` that has a value | `setups/slack/bridge.py:28-35`, `setups/slack/bridge.py:124-125` |
| Central dashboard tokens | Credential | Environment or token files on the server; `dashboard.token` or `JARVIS_DASHBOARD_TOKEN` on clients | Browser cookie holds a SHA-256 digest, not the token | `scripts/sdlc_dashboard.py:68-69`, `scripts/dashboard_client.py:8-9` |
| Jira account e-mail per company | Personal | Configuration file | None (shown by `list`/`resolve`) | `scripts/jarvis_company.py:380`, `scripts/jarvis_company.py:596-599` |
| Approver names, Slack user ids of approvers and of people who answer | Personal | `sdlc.approvers` in the file, bridge `approvers` map, `approval.json`, `answers.jsonl`, `events.jsonl`, Jira comment, central dashboard records | None | `scripts/card_ready.py:49-53`, `setups/slack/bridge.py:288-300`, `scripts/sdlc_run.py:735-744` |
| Jira card content (assignee, description, relevant comments) | Business and personal | `Constitution/jira/<key>.md` in the artifacts directory | None | `agents/tools/jira-history.md:39`, `agents/tools/jira-history.md:88` |
| Initial prompt typed by the user | Free text | Session events, `statistics.json` / `statistics.md`, and the snapshot sent to the central dashboard when one is configured | Secrets masked by `redact_secrets`, cut to 4,000 characters | `scripts/stats.py:48-49`, `scripts/stats.py:4984-4993`, `scripts/stats.py:4126-4132`, `scripts/stats.py:3115` |
| Final prompt (summary written by the skill) | Free text | Statistics | Cut to 1,500 characters; not passed through `redact_secrets` | `scripts/stats.py:112`, `scripts/stats.py:5616-5630` |
| Local paths (session `cwd`, transcript path, artifact paths) | Personal (inferred: they usually contain the OS user name) | Session events and snapshots, also sent to the central dashboard | None | `scripts/stats.py:5237`, `scripts/stats.py:3120`, `scripts/stats_dashboard.py:203-204` |
| Git identity of the CI runner | Personal or technical | Global git configuration of the runner (`vars.JARVIS_GIT_NAME` / `JARVIS_GIT_EMAIL`, default `jarvis-sdlc`); lock refs use a fixed `jarvis-sdlc@localhost` | None | `setups/github/workflows/jarvis-sdlc.yml:102-103`, `scripts/agent_pool.py:162-163` |

### Secrets management

- **Storage choices.** `setup.py` asks for the Jira token without echo (`getpass`), tests it against Jira, then asks whether to keep it in the configuration file, warning that the file stores it in plain text (`setups/setup.py:25`, `setups/setup.py:327-333`, `setups/setup.py:498-536`). If it is not kept in the file, it becomes a user environment variable: the `HKCU\Environment` registry key on Windows, or a marked block in `~/.profile` and the PowerShell profile on other systems (`setups/setup.py:246-261`, `setups/setup.py:295-320`). The CLI flag `--jira-token` exists, but its help text recommends the secure prompt instead (`setups/setup.py:1047`). Plain-text storage is tracked in Codebase and dependencies, TD-011.
- **Precedence.** For Jira and JEV, the value in the file wins over the environment variable (`scripts/jarvis_company.py:382-390`, `scripts/jarvis_company.py:323-330`). For the LLM pool, the file also wins (`scripts/agent_pool.py:15`).
- **Out of the repository.** The usage file lives outside the repository. `.gitignore` excludes `setups/jarvis.config.json`, its `.bak-*` backups, `*.bak*`, `.backup/`, `.stats/`, `setups/slack/bridge.json` and the bridge state (`.gitignore`, lines 1-20). Before changing the structure of the file, `setup.py` copies it to `<file>.bak-<timestamp>` (`setups/setup.py:198-205`).
- **CI.** `JARVIS_CONFIG_JSON` is a repository variable that must not contain secrets. Secrets arrive as repository secrets through the step environment, and the job writes the configuration to `RUNNER_TEMP` (`setups/github/README.md:58`, `setups/github/workflows/jarvis-sdlc.yml:108-120`, `scripts/sdlc_ci.py:105-134`). `PR_TOKEN` is set at job level (`setups/github/workflows/jarvis-sdlc.yml:58`). Workflow values reach the scripts through environment variables, never pasted into a shell command (`setups/github/workflows/jarvis-sdlc.yml:3-5`, `scripts/sdlc_ci.py:5-7`).
- **Printing.** `public()` strips every `_`-prefixed key (`_token`, `_key`) before output (`scripts/jarvis_company.py:482-489`). `jarvis_company.py env` is the only command that prints the token and the key, and it is meant to be consumed only through `eval` / `Invoke-Expression` (`scripts/jarvis_company.py:66-68`, `scripts/jarvis_company.py:665-681`). The agents are told never to display or write a token and never to ask for one in the chat (`agents/tools/jira-history.md:42`, `skills/jarvis-dev/references/jira.md:49`). A secret that a stage needs, or finds, stops the unattended flow (`skills/jarvis-sdlc/references/policy.md:15`).
- **What goes to JEV.** Only artifact and request text, never source code, secrets or tokens (rule stated at `scripts/jev.py:26`). JEV is disabled by default, because turning it on sends text to an external API (`setups/config_template.py:34`). JEV answers are cached under the SHA-256 of the request (`scripts/jev.py:170-175`, `scripts/jev.py:219-223`).

### What the hooks see and record

- **Hook registration.** The skills register hooks in their front matter for `PreToolUse` (Bash/PowerShell for RTK; AskUserQuestion), `PermissionRequest`, `PostToolUse`, `PostToolUseFailure`, `SubagentStart`, `SubagentStop`, `UserPromptSubmit` and `Stop`. They are active only while the skill is in use (`skills/jarvis-dev/SKILL.md:8-62`). Under Codex, the same hooks go to the global `hooks.json` and run only after the user trusts them (`setups/install.py:49-52`).
- **What is recorded per event.** `stats.py hook` stores only metadata (`scripts/stats.py:5239-5307`):
  - gate and commit events: script name, target id, level and task id, not the command line (`scripts/stats.py:1245-1273`);
  - questions: the number of questions and short headers of at most 24 characters, never the question text;
  - permission requests: the tool name;
  - prompts: a timestamp only;
  - subagents: their id and type.

  The stated rule is: numbers, stage names and commands of the skill's own scripts, never transcript content or code (`scripts/stats.py:53-56`).
- **Transcripts.** The hook reads the harness transcripts to collect token usage, models, agents and read activity (`scripts/stats.py:42-45`). Its per-transcript cache keeps the first 300 characters of the last 64 shell commands, and up to 600 characters of the commands that call the skill's gates, without masking (`scripts/stats.py:1516`, `scripts/stats.py:1611-1616`).
- **Initial prompt.** The only literal user text stored is the typed call to `/jarvis-dev` or `/jarvis-docs`. Before storage it is cleaned of injected tags and passed through `redact_secrets`, which masks private keys, Bearer/Basic values, Atlassian, OpenAI/Anthropic, GitHub, Slack and AWS key formats, JWTs, `password=` / `token=` style pairs and credentials inside URLs (`scripts/stats.py:4867-4879`, `scripts/stats.py:4888-4906`).
- **Company summary.** The general summary of a company keeps only numbers and labels, with no literal prompt and no code (`scripts/stats.py:2361`).
- **Errors.** Hook errors go to `errors.log` in the statistics store, never to stdout (`scripts/stats.py:805-811`, `scripts/stats.py:851`).

### Encryption, masking and retention

- **Encryption.** None at rest. Credentials and personal data sit in plain files. Base64 is used only for HTTP Basic, and SHA-256 only for the dashboard cookie and for cache keys (`scripts/jira_client.py:89`, `scripts/sdlc_dashboard.py:68-69`, `scripts/jev.py:175`).
- **Encryption in transit.** It depends on the configured URLs. JEV, Slack and the GitHub API are called over `https://` (`scripts/jarvis_company.py:102`, `setups/slack/bridge.py:229`, `scripts/open_pr.py:100-101`). The Jira base URL is used as configured. The central dashboard client accepts `http://` (`scripts/dashboard_client.py:45`).
- **Masking.** Console output masks tokens as the first and last 4 characters plus the length (`setups/setup.py:223-228`). Recorded prompts are masked (`scripts/stats.py:4888-4892`).
- **Retention.** The central dashboard deletes flows not updated for `--keep-days` (default 30) and keeps cards (`scripts/sdlc_dashboard.py:22-23`, `scripts/sdlc_dashboard.py:164-171`, `scripts/sdlc_dashboard.py:378`). Each card keeps its last 200 events (`scripts/sdlc_dashboard.py:143-145`). The bridge keeps at most 2,000 thread-to-card entries (`setups/slack/bridge.py:174-192`). The router view shows the last 30 days, but nothing is deleted (`scripts/stats.py:2483-2486`). No automatic deletion of artifacts, statistics or the JEV cache was found in the scripts.
- **Published guidance.** The security policy tells users to protect the configuration file like any credential, and lists where data goes: Jira, JEV when enabled, the local dashboard on 127.0.0.1 (`SECURITY.md:16`, `SECURITY.md:22-32`).

## Open questions

1. Where are the central dashboard and the Slack bridge deployed, and is a TLS reverse proxy in front of them that sets `X-Forwarded-Proto`? The code sets the cookie `Secure` flag only from that header (`scripts/sdlc_dashboard.py:307`, `setups/dashboard/Dockerfile`).
2. Do the company repositories limit who may run `workflow_dispatch` or create a `repository_dispatch`? The code relies on this to keep approvals genuine (`setups/github/README.md:50`).
3. Are the jarvis-sdlc runners ephemeral? The workflow writes `JARVIS_PR_TOKEN` into the global git configuration of the runner (`setups/github/workflows/jarvis-sdlc.yml:104-106`).
4. Are the configuration file and its `.bak-*` copies protected by operating-system permissions? The scripts do not set file permissions (`setups/setup.py:198-205`).
5. What retention policy (LGPD) applies to artifacts, statistics, Jira card copies and the JEV cache? No deletion exists in the code for them.
6. Is the Jira account used in CI a service account limited to the company's projects (`setups/github/README.md:75`)?
7. Is a central dashboard ever shared by more than one company? Its tokens give every reader access to every company's records (`scripts/sdlc_dashboard.py:214-215`).
