# As-Is Quality - jarvis

## Testing inventory

The repository has one automated suite: 31 `unittest` test modules in `scripts/tests/` with 900 test methods, one helper module and one JSON fixture, run on Windows and Ubuntu by one workflow (`scripts/tests/lang_util.py:1`, `scripts/tests/fixtures/single_flow_before_multi_system.json`, `.github/workflows/ci.yml:12-53`). There is no pytest, no coverage report, no end-to-end test against a real LLM tool, Jira, Confluence, Slack or GitHub: every network peer is a fake (`scripts/tests/test_jev.py:61`, `scripts/tests/test_docs.py:463`, `scripts/tests/test_sdlc.py:138-270`, `scripts/tests/test_sdlc_pipeline.py:313,436`). Debts about the suite are already recorded as TD-004 (Linux run of the whole suite does not fail the job) and TD-010 (scripts with no or one test module) of the Codebase and dependencies document and are not restated here.

Note on the module count: `scripts/tests/` holds 32 Python files; `scripts/tests/lang_util.py:1` is a helper (107 lines, no tests), so there are 31 test modules (`scripts/tests/test_stats.py:1` to `scripts/tests/test_validators.py:1`).

### Levels and kinds

| Level | What it is here | Examples |
| --- | --- | --- |
| Unit | Pure functions and CLI `main()` calls with arguments, run in-process, with temporary folders | `scripts/tests/test_validators.py:910` (`check_commit.check`), `scripts/tests/test_run_gate.py:183` (test-count parsers) |
| Integration with real git | Real `git init` repositories in temporary folders, real commits, real `diff`/`push` to a bare remote | `scripts/tests/test_validators.py:83` (`GitEnv`), `scripts/tests/test_run_gate.py:501` (`GitTest`), `scripts/tests/test_delivery.py:397` (`TestPushFeature`), `scripts/tests/test_sdlc_pipeline.py:226` (`ArtifactsSyncTest`), `scripts/tests/test_code_graph.py:63` (`Repo`) |
| Integration with a fake peer | Real server code or client code against a fake: local HTTP server in place of the JEV API, a fake Confluence, a real central dashboard on a free `127.0.0.1` port, fake LLM tool, fake Jira, GitHub and Slack | `scripts/tests/test_jev.py:61`, `scripts/tests/test_docs.py:463-517`, `scripts/tests/test_sdlc_central.py:138-177`, `scripts/tests/test_sdlc.py:375-412` |
| Compatibility (old names and old data) | Portuguese names kept as aliases and JSON written before the English names | `scripts/tests/test_names_compat.py:37`, `scripts/tests/test_names_compat_constitution.py:49`, `scripts/tests/test_stats_compat.py:47,140` |
| Structural language (English / Portuguese) | The same gate reads artifacts written in either structure | `scripts/tests/test_lang_constitution.py:446`, `scripts/tests/test_lang_specify.py:311`, `scripts/tests/test_lang_plan_tasks.py:344`, `scripts/tests/test_lang_validation.py:91`, `scripts/tests/test_lang_verifier.py:124`, `scripts/tests/test_lang_delivery.py:225`, `scripts/tests/test_lang_stats.py:398` |
| Fixture snapshot | `statistics.json` of a single-system flow written before multi-system support; the test checks the new code reproduces it | `scripts/tests/test_stats.py:1846-1853`, `scripts/tests/test_lang_stats.py:37` |
| Page checks | JavaScript of the dashboard page is syntax-checked with `node` and every text key has a Portuguese entry | `scripts/tests/test_dashboard_i18n.py:88,226` |
| Documentation text checks | Agents and skills are read as text and must cite the right scripts and keep the right `tools` list | `scripts/tests/test_atlassian_access.py:78,87`, `scripts/tests/test_rtk.py:272`, `scripts/tests/test_sdlc.py:610-639` |
| End-to-end against the real tool | None | `scripts/tests/test_codex.py:7` (Codex "is not exercised here") |

### Test modules

Counts are methods named `test_*` indented in classes (`grep` of `    def test_`), 900 in total. A plain text search for `def test_` finds 902 because two matches are sample code inside fixture strings (`scripts/tests/test_code_graph.py:51`, `scripts/tests/test_names_compat_constitution.py:213`), not tests.

| ID | Module | Tests | Covers | Kind | Evidence |
| --- | --- | --- | --- | --- | --- |
| TM-001 | `test_validators.py` | 104 | `validate_state`, `validate_validation`, `validate_resume`, `validate_tasks` (including `--commits`), `validate_spec` EARS, `validate_constitution` sources and carencia, `check_commit`, `jarvis_paths` group, `jarvis_company`, `agent_conventions`, the `quick` profile | unit + real git | `scripts/tests/test_validators.py:83,226,404,571,708,816,910,955,1040,1267,1526,1731,1771,1863` |
| TM-002 | `test_stats.py` | 71 | `stats.py`: hook classification, full flow with a fake transcript and clock, forecast, dashboard server and page, profiles (`full`, `quick`, `docs`), multi-system lanes, gate log, robustness | unit + fixture snapshot | `scripts/tests/test_stats.py:36,127,314,764,904,1103,1487,1638,1766,1846,1883` |
| TM-003 | `test_sdlc.py` | 53 | jarvis-sdlc approval rule, config blocks, result contract, tool adapter, Jira client, `card_ready`, orchestrator state machine, prompts, card lock | unit with fake tool, fake Jira, fake gates | `scripts/tests/test_sdlc.py:41,102,143,271,335,412,603,653` |
| TM-004 | `test_sdlc_central.py` | 52 | `dashboard_client`, central dashboard server (tokens, login, ingest), orchestrator reporting, Slack bridge (signature, threads), workflow text | integration with a real local server and fake Slack/GitHub | `scripts/tests/test_sdlc_central.py:67,177,296,324,409,509,650` |
| TM-005 | `test_sdlc_pipeline.py` | 46 | `agent_pool` (busy/limit switching), lock backends, `artifacts_sync` between two runners, `open_pr` branch and PR, `slack_notify`, orchestrator wiring | real git + fakes | `scripts/tests/test_sdlc_pipeline.py:58,199,226,327,449,517` |
| TM-006 | `test_rtk.py` | 43 | `rtk_bridge`, `rtk` prefix in `stats.py`, per-execution saving, agent hook injection, `quiet`, `jarvis_version`, `bump_version`, hidden console windows on Windows | unit | `scripts/tests/test_rtk.py:38,70,231,315,381,439,505` |
| TM-007 | `test_docs.py` | 38 | jarvis-docs: catalog, skeleton per language, gate, sync plan, trace, plain-language guide gate, pinned commit, publication to Local and Confluence (fake HTTP), tasks, artifacts, `docs` profile | unit + fake Confluence | `scripts/tests/test_docs.py:108,166,220,271,377,517,628,705,761` |
| TM-008 | `test_lang_specify.py` | 34 | `validate_spec` on spec/clarify/context in English, Portuguese and mixed | unit | `scripts/tests/test_lang_specify.py:370,397,515` |
| TM-009 | `test_guardrails.py` | 33 | approval wording (no presumed approval), statistics `--company`/`--root` binding, hook health, Git Bash paths, concurrent sessions, waiting and alert rules | unit | `scripts/tests/test_guardrails.py:36,87,220,259,312,453,492` |
| TM-010 | `test_run_gate.py` | 30 | `run_gate.py`: Gate Check table parser, runner count parsers, timeout, count-drop rule, tree cache, scope markers, line-ending check inside the gate and commit | unit + real git | `scripts/tests/test_run_gate.py:183,295,501,654` |
| TM-011 | `test_lang_delivery.py` | 30 | Delivery documents and `decisions_log` tables in both structures | unit | `scripts/tests/test_lang_delivery.py:225,451` |
| TM-012 | `test_sdlc_review.py` | 30 | review rounds, fix loop, PR comment, card closing, Codex adapter, `sdlc_ci.py` entry, retry sweep, workflow installer, Slack text | unit with fakes | `scripts/tests/test_sdlc_review.py:47,170,243,353` |
| TM-031 | `test_lang_plan_tasks.py` | 29 | `validate_plan` and `validate_tasks` in both structures | unit | `scripts/tests/test_lang_plan_tasks.py:395,491` |
| TM-013 | `test_lang_verifier.py` | 29 | Verifier report, `state.md` and `lessons.md` in both structures | unit + real git | `scripts/tests/test_lang_verifier.py:186,280,323` |
| TM-014 | `test_lang_constitution.py` | 26 | Constitution and Jira card history in both structures, `--stamp` | unit | `scripts/tests/test_lang_constitution.py:550,768` |
| TM-015 | `test_codex.py` | 25 | `install.py --target codex` (skill, TOML agents, `hooks.json`), Codex session id, `stats.py hook codex`, `rtk_bridge.py hook codex`, driver | unit (formats from documentation) | `scripts/tests/test_codex.py:41,83,112,178,208,283,376,403` |
| TM-016 | `test_delivery.py` | 25 | `push_feature.py`, `validate_resume.py` (pull request, QA tests, decisions, document selection) | unit + real git with bare remote | `scripts/tests/test_delivery.py:213,252,296,354,397` |
| TM-017 | `test_company_guardrails.py` | 24 | company guardrails: template, `jarvis_company guardrails`, `stats.py guardrail`, orchestrator check after each stage | unit | `scripts/tests/test_company_guardrails.py:41,53,126,206` |
| TM-018 | `test_lang_validation.py` | 24 | `validate_validation` in both structures | unit + real git | `scripts/tests/test_lang_validation.py:158` |
| TM-019 | `test_jev.py` | 23 | `jev.py` client, `jev_decide.py`, gates consulting JEV, lessons dedup, statistics record, company config | integration with a fake JEV HTTP server | `scripts/tests/test_jev.py:61,172,264,508,661,684` |
| TM-020 | `test_code_graph.py` | 22 | `code_graph.py` index, queries, `{affected_tests}` in `run_gate`, `Where` in `validate_tasks`, `grafo:estrutura` in `validate_constitution`, code-reading stats | unit + real git | `scripts/tests/test_code_graph.py:63,91,195,274,298,322,390` |
| TM-021 | `test_names_compat.py` | 15 | old Portuguese file names and option aliases still read and accepted | compatibility | `scripts/tests/test_names_compat.py:37,86,105,155,190` |
| TM-022 | `test_lang_stats.py` | 14 | `statistics.md` language, language resolution, flow language | unit + fixture | `scripts/tests/test_lang_stats.py:398,422,489,512,660` |
| TM-023 | `test_names_compat_constitution.py` | 12 | Constitution options, `.sources.json` vs `.fontes.json`, code-graph aliases | compatibility | `scripts/tests/test_names_compat_constitution.py:61,128,187,218` |
| TM-024 | `test_custom_agents.py` | 11 | per-company custom agents, `custom-agent` commands, statistics | unit | `scripts/tests/test_custom_agents.py:33,46,117` |
| TM-025 | `test_dashboard_i18n.py` | 11 | dashboard page dictionary, default language from config, JavaScript syntax via `node` | page checks | `scripts/tests/test_dashboard_i18n.py:84,185,245` |
| TM-026 | `test_reading.py` | 11 | `diff_blocks.py`, `validate_state.py --reuse-digest` | unit + real git | `scripts/tests/test_reading.py:34,253` |
| TM-027 | `test_setup_config.py` | 11 | configuration template, upgrade of an earlier installation keeping values, `null` equals absent, usage file choice by `setup.py` | unit | `scripts/tests/test_setup_config.py:55,109,151,172` |
| TM-028 | `test_stats_compat.py` | 11 | command aliases, English values vs old Portuguese JSON | compatibility | `scripts/tests/test_stats_compat.py:47,117,140,277` |
| TM-029 | `test_atlassian_access.py` | 7 | `jarvis_company.py site`, text of Jira agents and skills pointing to the MCP check | unit + text | `scripts/tests/test_atlassian_access.py:39,77` |
| TM-030 | `test_root_and_stdin.py` | 6 | `--root` realignment in `stats.py` and `decisions_log.py`, UTF-8 stdin | unit | `scripts/tests/test_root_and_stdin.py:36,55,86` |

### How to run

| Where | Command | Evidence |
| --- | --- | --- |
| Whole suite, locally and in CI | `cd scripts && python -m unittest discover -s tests -p "test_*.py"` | `.github/workflows/ci.yml:50-53` |
| jarvis-sdlc modules only | `cd scripts && python -m unittest discover -s tests -p "test_sdlc*.py"` | `.github/workflows/ci.yml:44-46` |
| One module | the modules document their own call, for example `python3 scripts/tests/test_delivery.py`, `python3 -B -m unittest tests.test_lang_validation` (from `scripts/`) | `scripts/tests/test_delivery.py:5`, `scripts/tests/test_lang_validation.py:4`, `scripts/tests/test_lang_plan_tasks.py:7` |
| Prerequisites | `git` on the PATH (tests skip when it is missing in two modules; others create repositories unconditionally); `node` for the page script check; Python standard library only | `scripts/tests/test_reading.py:33`, `scripts/tests/test_run_gate.py:500`, `scripts/tests/test_dashboard_i18n.py:226` |
| Windows-only test | hidden console window of the dashboard process | `scripts/tests/test_rtk.py:534` |

### CI workflow

The workflow `CI` runs on push to `main` and on every pull request, in a matrix of `windows-latest` and `ubuntu-latest` with `fail-fast: false` and a 30-minute limit (`.github/workflows/ci.yml:3-19`). Steps, in order:

| Step | Command | Lines | Required |
| --- | --- | --- | --- |
| Checkout and Python (`3.x`) | `actions/checkout@v4`, `actions/setup-python@v5` | `.github/workflows/ci.yml:21-25` | yes |
| Git identity of the tests | `git config --global` of name, email and `init.defaultBranch` (tests create real repositories) | `.github/workflows/ci.yml:27-32` | yes |
| Same version everywhere | `python setups/bump_version.py --check` | `.github/workflows/ci.yml:34-35` | yes |
| Agent catalog up to date | `python setups/gen_agents_doc.py --check` | `.github/workflows/ci.yml:37-38` | yes |
| Documentation indexes up to date | `python setups/gen_docs_toc.py --check` | `.github/workflows/ci.yml:40-41` | yes |
| Tests of jarvis-sdlc | `unittest ... "test_sdlc*.py"` | `.github/workflows/ci.yml:43-46` | yes, both systems |
| Tests (whole suite) | `unittest ... "test_*.py"`, with `continue-on-error` when the system is not Windows | `.github/workflows/ci.yml:48-53` | yes on Windows, reports only on Linux (TD-004) |

The four jarvis-sdlc workflows installed into code repositories have no test run of the code under test: `jarvis-sdlc-test.yml` is a placeholder called with `workflow_call` that "runs nothing and always ends green" (`setups/github/workflows/jarvis-sdlc-test.yml:1-8`). This answers the earlier open question about that file. Their text is checked by `scripts/tests/test_sdlc_review.py:353-395` and `scripts/tests/test_sdlc_central.py:650`.

### Fixtures and mocks

| Item | What it provides | Evidence |
| --- | --- | --- |
| `GitEnv` | temporary git repository with a feature folder for the gates | `scripts/tests/test_validators.py:83` |
| `Env` (run gate) | repository plus `tasks.md` whose Gate Check Commands are the Python interpreter itself printing a runner-like output | `scripts/tests/test_run_gate.py:256-295` |
| `Env` and `Transcript` (stats) | controlled clock, hook payloads, Claude Code transcript format and subagent transcripts | `scripts/tests/test_stats.py:36,72` |
| `single_flow_before_multi_system.json` | snapshot of a statistics file written before multi-system support | `scripts/tests/test_stats.py:1353,1853`, `scripts/tests/test_lang_stats.py:37` |
| `FakeJev` | local HTTP server answering the JEV API; each test sets the answer | `scripts/tests/test_jev.py:61,125` |
| `FakeConfluence`, `_Resp` | fake Confluence REST server and response | `scripts/tests/test_docs.py:463,509` |
| `FakeProc`, `FakeResponse`, `FakeJira`, `FakeTool`, `FakeGates` | fake LLM process, HTTP response, Jira, tool adapter and gates for the orchestrator | `scripts/tests/test_sdlc.py:138,228,242,375,398` |
| `FakeGitHub`, `FakeSlack`, `Clock` | GitHub, Slack and time for pool and PR tests | `scripts/tests/test_sdlc_pipeline.py:47,313,436` |
| `Outside` | stand-in for the outside world of the Slack bridge | `scripts/tests/test_sdlc_central.py:481` |
| `lang_util.py` | helper for the language test modules | `scripts/tests/lang_util.py:1` |

### Coverage and untested areas

No coverage report or configuration is committed (no file in `git ls-files` for it); coverage is therefore unknown. What the suite does not reach, by script (searched by the script name in `scripts/tests/test_*.py`):

| Area | Script or behaviour | Finding |
| --- | --- | --- |
| Generators | `setups/gen_agents_doc.py`, `setups/gen_docs_toc.py`, `setups/gen_diagrams.py` | no test module names them; the first two are guarded only by `--check` in CI (`.github/workflows/ci.yml:37-41`); diagrams are not checked |
| Installer of workflows | `setups/github/install.py` | no test names the module; the install of workflows is exercised through `scripts/tests/test_sdlc_review.py:353-375` (inferred from the test names) |
| `setup.py` main flow | interactive and flag-driven install (`setups/setup.py:1017`) | only the configuration upgrade and usage-file choice are tested (`scripts/tests/test_setup_config.py:55-223`); the flow with Jira, JEV and RTK prompts has no test |
| Plugin install | `setups/plugin_install.py` | one test (`scripts/tests/test_rtk.py:304`); links mode, plugin mode and Copilot registration have none |
| PowerShell | `setups/jira/jira.ps1`, `setups/jarvis/set-artifacts-dir.ps1` | no tests |
| Network clients (real) | `scripts/jira_client.py`, `scripts/publish_docs.py` Confluence, `scripts/open_pr.py`, `scripts/slack_notify.py`, `scripts/jev.py`, `setups/slack/bridge.py` | tested against fakes only; wire compatibility with the real services is not checked |
| LLM tools | `scripts/agent_driver.py` Codex and Copilot, `agent_pool` against real limit messages | formats from documentation (`scripts/tests/test_codex.py:7`, `scripts/agent_driver.py:75,96`) |
| Dashboard container | `setups/dashboard/Dockerfile` | no build or run test |
| Hook block in `SKILL.md` | shell loop over candidate roots in the front matter of three skills | only the Python side of the hooks is tested (`scripts/tests/test_guardrails.py:220`); the front matter shell block is not run |
| `stats_dashboard.html` behaviour | rendering, charts, interactions | only script syntax and dictionary (`scripts/tests/test_dashboard_i18n.py:88,226`) and some page assertions (`scripts/tests/test_stats.py:904`) |
| Agents and skills prompts | behaviour of the 57 agents and the stage guides | not testable by this suite; only text rules (`scripts/tests/test_sdlc.py:610-639`) |

## Regression scenarios

The 61 scenarios below are the behaviours that must stay the same after any change, most important first. Each has the existing test that covers it or "no automated test"; the test line is the first line of the test method.

### Gates of the jarvis-dev flow, commits and gate runner

| ID | Behaviour | Precondition | Steps / command | Expected result | Covered by |
| --- | --- | --- | --- | --- | --- |
| RS-001 | A verifier report with `PASS` but a GAP row in the acceptance criteria is refused | A feature folder whose `validation.md` has verdict PASS and one criterion row marked GAP | `python3 scripts/validate_state.py --base <artifacts> --project <p> --root <repo>` | Exit code 1 | `scripts/tests/test_validators.py:242` |
| RS-002 | A consistent PASS report with evidence, completed tasks and a diff range is approved | A feature folder with `validation.md` verdict PASS, evidence `file:line` with an assertion, all task boxes checked | same command | Exit code 0 | `scripts/tests/test_validators.py:237,428` |
| RS-003 | The gate never exits 0 when nothing was verified, and does not crash when given a directory | Empty artifacts base | `validate_state.py --base <empty> --project proj --root <empty>` | Exit code 1 | `scripts/tests/test_validators.py:298,305` |
| RS-004 | Evidence that is a bare network address (host and port, no file), has no assertion or cites a missing line is refused | A report whose evidence cell is such a value | `validate_state.py` on the folder | Exit code 1 | `scripts/tests/test_validators.py:267,437,445` |
| RS-005 | A dirty working tree fails the completion gate; `--allow-dirty` downgrades it | Real git repository with uncommitted change | `validate_state.py ... ` and with `--allow-dirty` | Fails without the flag, passes with the flag | `scripts/tests/test_validators.py:470` |
| RS-006 | Every checked task must carry the commit hash that implemented it | `tasks.md` with a done task with no **Hash** | `python3 scripts/validate_tasks.py <tasks.md> --commits --root <repo>` | Exit code 1 and the line "1 done task(s) without **Hash** (T3)"; exit 0 when hashes match; exit 2 outside a git repository | `scripts/tests/test_validators.py:742,753,786,812` |
| RS-007 | Commit messages follow Conventional Commits, do not cite task or requirement IDs, and end with the Jira key in `Refs:` | A commit message and the feature Jira key | `python3 scripts/check_commit.py <msg-file>` or `check_commit.check(msg, jira=...)` | Errors for IDs such as `CT-02` or `spec.md` in the message; error when `Refs: <key>` is missing or another key; merge commits pass in hook mode; `revert` is a valid type | `scripts/tests/test_validators.py:911,915,926,941` |
| RS-008 | The Validation stage gate refuses a missing report, a FAIL verdict, a last round with a medium finding, more than five rounds, an unapproved discarded high finding and a partial business item | A `final-validation.md` in each of those states | `python3 scripts/validate_validation.py ...` | Exit code 1 for each; approved complete report passes | `scripts/tests/test_validators.py:589,596,602,608,615,629,641` |
| RS-009 | The `quick` profile accepts a feature with no Validation report only when the last gate is green and the commit hashes are in the repository | `tasks.md` with profile `quick` | `validate_state.py` with the profile | Passes with green last gate; fails with a red last gate or a hash outside the repository; without the profile the Validation report is required | `scripts/tests/test_validators.py:1881,1898,1910,1916` |
| RS-010 | The gate runner executes the command of the Gate Check Commands table, counts tests, appends to `gate-log.jsonl` and exits with the command result | `tasks.md` with a gate table; fake runner output such as `3 passed` | `python3 scripts/run_gate.py <ID_Task> --level quick` | Exit 0 and one JSON log line; a failing command exits 1 but is still logged | `scripts/tests/test_run_gate.py:309,340` |
| RS-011 | A drop in test count fails the gate unless `--allow-decrease "<reason>"` is given | Previous run counted 3 tests, current run prints 2 | `run_gate.py ... --level quick` then with `--allow-decrease` | Exit 1 and message "test count dropped (3 -> 2)"; with a reason exit 0, the reason is logged and 2 becomes the new base | `scripts/tests/test_run_gate.py:349` |
| RS-012 | The runner counts tests for pytest, jest, vitest, go, dotnet and cargo output | Sample output of each runner | `run_gate.parse_tests` | The right total per runner; unknown output gives no count | `scripts/tests/test_run_gate.py:187-217` |
| RS-013 | The gate result is cached per source tree: the same tree is not run again, a failed gate is never cached, `--no-cache` or a changed tree runs again | Same HEAD and tree | `run_gate.py` twice | Second run prints "not run again" and "(cache)"; a failed gate runs again; changed file runs | `scripts/tests/test_run_gate.py:533,562` |
| RS-014 | A command exceeding the gate timeout is killed and fails the gate | `JARVIS_GATE_TIMEOUT` or the default timeout shorter than the command | `run_gate.py` | Command stopped, exit 1 | `scripts/tests/test_run_gate.py:424,434` |
| RS-015 | Line endings of changed files follow `.gitattributes`, `.editorconfig` or autocrlf; wrong endings are normalized before the gate and block the commit when staged | Repository with a file with the wrong end of line | `python3 scripts/check_eol.py --root <repo> --staged --fix`; `run_gate.py` | Files normalized, exit 0; the commit check fails on a staged file with wrong endings | `scripts/tests/test_run_gate.py:588,609,636` |
| RS-016 | Delivery documents (pull request, QA tests, decisions) pass the gate in the new template and fail when they cite flow documents or tools, internal IDs, drop sections, or list an endpoint with no example | Documents of the Delivery stage | `python3 scripts/validate_resume.py ... [--docs ...]` | Exit 1 for each listed violation; only selected documents are required | `scripts/tests/test_delivery.py:214,217,224,230,246,282,289,372` |
| RS-017 | Push after Validation: publishes a new branch with upstream, refuses a protected branch without authorization, a dirty tree and a rejected push without force; `--dry-run` does not publish | Repository with a bare remote | `python3 scripts/push_feature.py ...` | Branch published; refusals exit non-zero; no forced push ever | `scripts/tests/test_delivery.py:420,425,442,450,465,472` |
| RS-018 | Spec, plan and tasks gates accept the English and the Portuguese structure and mixed documents, and refuse the same omissions in both | Artifacts in each structure | `validate_spec.py`, `validate_plan.py`, `validate_tasks.py` | Same verdict in both languages | `scripts/tests/test_lang_specify.py:370,515`, `scripts/tests/test_lang_plan_tasks.py:395,491` |
| RS-019 | The Constitution gate checks sources, carencia of four days, per-document hash and incremental plan | Constitution folder with sources | `python3 scripts/validate_constitution.py ...` | Plan lists changed files and sections; carencia downgrades then fails after the period | `scripts/tests/test_validators.py:1562,1587,1610,1647` |
| RS-020 | Approval by "automatic advance" is accepted only when the user's literal request is quoted; presumed or non-interactive approval fails | `tasks.md` checkpoint with approval fields | the validator of the checkpoint | Pass with quotation; fail for "non-interactive session" or "recorded as assumption" | `scripts/tests/test_guardrails.py:37,44,52,72` |

### Installers, configuration, companies and language

| ID | Behaviour | Precondition | Steps / command | Expected result | Covered by |
| --- | --- | --- | --- | --- | --- |
| RS-021 | Re-running the setup over an earlier configuration adds the missing properties as null without changing filled values, and a second run changes nothing | Configuration file from an earlier version | `python3 setups/setup.py` (configuration step) | Filled, empty and null values kept; missing ones added; second run writes nothing | `scripts/tests/test_setup_config.py:56,89,223` |
| RS-022 | A property with value `null` behaves as absent; a path variable such as `JARVIS_PROJECTS_ROOT` overrides the file, while for Jira, JEV and LLM credentials the file wins over the variable | Config with null properties | read through `jarvis_company.py` / skills | Blocks with null mean off; path variable wins over file; stored credential wins over variable | `scripts/tests/test_setup_config.py:109-154`, `scripts/tests/test_sdlc.py:94` |
| RS-023 | The setup picks the usage file: copies the home file to the install folder on first install, uses the earlier installation's file, or starts from the example | Three starting states | `setup.py` | The right file chosen in each case | `scripts/tests/test_setup_config.py:202,207,213` |
| RS-024 | Installer for Codex writes skills, one TOML per agent and `hooks.json`, merges without losing the user's hooks, backs up and leaves invalid JSON untouched | Empty Codex home or project | `python3 setups/install.py --target codex --scope user|project` | Files written in the documented layout; user hooks kept | `scripts/tests/test_codex.py:84,143,158,179,199` |
| RS-025 | Plugin install writes the agents with the RTK hook and Claude and Copilot receive the right form (Copilot without the hook) | Install folder | `python3 setups/plugin_install.py` | Agents carry the hook once (idempotent); Copilot ones have none | `scripts/tests/test_rtk.py:245,258,263,304` |
| RS-026 | Company resolution: by id, name or number; token from the environment variable; the list never exposes a token; with no companies it is an error | A configuration with companies | `python3 scripts/jarvis_company.py list|resolve|env` | Company found by id, name or number; token not printed; error when none | `scripts/tests/test_validators.py:1061,1072,1079,1101,1193` |
| RS-027 | Credentials of one company are never used for another (Jira, JEV, GitHub, Slack) | Two companies with different credentials | `jira_client` and `card_ready` with company A | Only A's credentials are read | `scripts/tests/test_sdlc.py:311`, `scripts/tests/test_sdlc_pipeline.py:420` |
| RS-028 | Output language: company language, then root, then English by default; the `language` command prints the code only | Config with and without language | `jarvis_company.py language` | Precedence company > root > English | `scripts/tests/test_validators.py:1804,1813,1823,1844` |
| RS-029 | Artifact folders per company and project group are derived from the projects root; a repository outside the root is flagged | Config with projects root | `python3 scripts/jarvis_paths.py ...` | Group derived from the path; `JARVIS_GROUP` forces; outside the root is signalled | `scripts/tests/test_validators.py:968,979,988,996,1123` |
| RS-030 | Old Portuguese file names, options and JSON written before the English names are still read and a feature already using the old name keeps it | Artifacts with `validacao-final.md`, `execucoes.json` etc. | scripts with old names or `--idioma`, `--escrever` | Same behaviour as the English names | `scripts/tests/test_names_compat.py:37,86,105`, `scripts/tests/test_names_compat_constitution.py:61,128`, `scripts/tests/test_stats_compat.py:47,140` |
| RS-031 | Guardrails and custom agents of a company run after each stage and a FAIL turns into a question, never a gate | Company with a guardrails file | `jarvis_company.py guardrails`; sdlc stages | Check recorded apart from custom agents; repeated FAIL asks again; invalid answer retried then a warning | `scripts/tests/test_company_guardrails.py:197,253,297,330`, `scripts/tests/test_custom_agents.py:46` |

### Statistics, dashboard and code graph

| ID | Behaviour | Precondition | Steps / command | Expected result | Covered by |
| --- | --- | --- | --- | --- | --- |
| RS-032 | A full jarvis-dev execution driven by hook events produces consistent stage timings, tokens and forecast | Simulated hook payloads, clock and transcript | `python3 scripts/stats.py hook` events, then `render` | Stages, durations and tokens match the simulated flow; forecast mid-execution | `scripts/tests/test_stats.py:383,456` |
| RS-033 | The statistics output of a single-system flow is unchanged after multi-system support | Fixture snapshot | `stats.py` consolidation | `statistics.json` identical to the earlier version | `scripts/tests/test_stats.py:1852` |
| RS-034 | Hooks never break the session: a hook without a base, partial transcript lines, and statistics errors end silently | Bad payloads | `stats.py hook` | Exit without exception; error in `errors.log` | `scripts/tests/test_stats.py:1651,1669` |
| RS-035 | Statistics of the right project and company: `--company` and `--root` bind the session; two simultaneous sessions on the same task do not mix; a resumed session inherits completed stages | Sessions with folders and IDs | `stats.py bind|prompt` with `--company/--root` | Files written under the company folder; sessions kept apart | `scripts/tests/test_guardrails.py:105,117,336,375`, `scripts/tests/test_root_and_stdin.py:55` |
| RS-036 | The alert is not raised while the skill waits for the user, a subagent works or a background command runs | Stop events in those states | `stats.py hook` Stop | No alert in those states; alert otherwise | `scripts/tests/test_guardrails.py:465,504,553,578` |
| RS-037 | The local dashboard answers only on 127.0.0.1 and serves state and page; the central dashboard demands tokens, refuses invalid snapshots and keeps data across restart | Server started on a free port | `GET /api/state`; central `POST /api/ingest` with and without token; `GET /healthz` | Local: only allowed Host; central: 401 without token, health without token, snapshot persisted | `scripts/tests/test_stats.py:764`, `scripts/tests/test_sdlc_central.py:178,181,188,235,276,310,318` |
| RS-038 | The code graph indexes Go, TypeScript and Python symbols with ranges, resolves imports and tests, updates incrementally, never crashes on a failing extractor and runs only inside a git repository | Small repositories per language | `python3 scripts/code_graph.py build|symbol|usages|impact|tests-for` | Symbols and ranges returned; empty usage does not prove absence; non-git folder refused | `scripts/tests/test_code_graph.py:95,106,119,127,138,160,186,210,305` |
| RS-039 | The gate expands `{affected_tests}` from the graph and `validate_tasks` checks `Where` against it; Constitution fidelity refuses a missing path | Repository with a graph | `run_gate.py`, `validate_tasks.py`, `validate_constitution.py` | Marker replaced by the reached tests; missing path fails | `scripts/tests/test_code_graph.py:275,308,369` |

### jarvis-docs

| ID | Behaviour | Precondition | Steps / command | Expected result | Covered by |
| --- | --- | --- | --- | --- | --- |
| RS-040 | The documentation gate fails an unfilled skeleton, evidence to a missing line, duplicated IDs and a missing diagram, and passes a filled document | A document per state | `python3 scripts/validate_docs.py <doc>` | Fail for the first three; pass when filled; `N/A because` accepted | `scripts/tests/test_docs.py:170,186,197` |
| RS-041 | Pinned runs stamp source hashes and check the documented commit; hashes ignore line endings; a guide goes stale when its technical package changes | Run started with a commit | `python3 scripts/jarvis_docs.py start --commit ...` then `stamp` | Hashes stored; stale guide reported; divergence reported | `scripts/tests/test_docs.py:355,395,405,430` |
| RS-042 | The plain-language guide gate requires one block per live business rule, refuses technical content and reports missing rules | D4 and D12 documents | `validate_docs.py` on D12 | Every live rule explained and nothing invented; technical text refused | `scripts/tests/test_docs.py:299,315,322` |
| RS-043 | Publication: only approved documents go to Local with the repository copy; Confluence creates, then skips unchanged, then updates; dry run only reads; credentials required; MCP plan and record share the record of the REST path | Approved run; fake Confluence | `python3 scripts/publish_docs.py local|confluence|confluence-plan|confluence-record` | As described; no write on dry run | `scripts/tests/test_docs.py:518,531,554,565,572,607` |
| RS-044 | Tasks per document: waves and boxes follow the documents; the run works without a tasks file; the `docs` profile reaches statistics | Run with services | `python3 scripts/jarvis_docs.py tasks|status|trace|sync-plan` | Boxes follow the documents; trace counts As-Is IDs cited in To-Be | `scripts/tests/test_docs.py:221,237,641,689,768` |

### jarvis-sdlc, JEV, RTK, version and generators

| ID | Behaviour | Precondition | Steps / command | Expected result | Covered by |
| --- | --- | --- | --- | --- | --- |
| RS-045 | A card flows from planning to Done: planning ends waiting for approval; run refuses without planning or approval; only listed approvers approve; the happy path reaches Done | Fake tool and gates | `python3 scripts/sdlc_run.py plan|approve|run` | State machine follows the order; approval by a non-approver refused | `scripts/tests/test_sdlc.py:431,441,451,463` |
| RS-046 | Stage retries: a red gate returns to the stage with the output, until the attempt limit; a stage without `stage.json` repeats then fails; required stages cannot be skipped; a refused push becomes a question | Fake gates | `sdlc_run.py run` | Retry up to the limit then failure; question recorded, answer resumes | `scripts/tests/test_sdlc.py:479,487,494,503,511,518,566` |
| RS-047 | Entry gate: a card is developed only when a named approver approved it with acceptance criteria and the configured status; a disabled company does not develop | Fake Jira card | `python3 scripts/card_ready.py` | Each refusal reason reported; accents and case ignored | `scripts/tests/test_sdlc.py:340,343,346,366,595` |
| RS-048 | Review rounds: first round clean ends; a high finding returns to the fix, push and new review; round limit calls a person; blocking levels configurable | Fake reviewer | `sdlc_run.py review` | As described | `scripts/tests/test_sdlc_review.py:78,92,111,123` |
| RS-049 | Credential pool: a busy token passes to the next, a limit on all uses the API key last, limits expire, abandoned locks are taken over, secrets never appear in state | Fake clock | `agent_pool.py` via the runner | As described | `scripts/tests/test_sdlc_pipeline.py:64,80,105,127,165` |
| RS-050 | Branch and pull request of a card: branch created or reused, born from the remote default, dirty tree refused, existing PR updated, protected branch refused, text from the delivery | Fake GitHub, real git | `python3 scripts/open_pr.py branch|open` | As described | `scripts/tests/test_sdlc_pipeline.py:355,363,371,380,393,407` |
| RS-051 | Artifacts of two runners sync through a git repository without trampling each other; a conflict on one file fails without losing the local copy | Two clones | `python3 scripts/artifacts_sync.py pull|push` | As described | `scripts/tests/test_sdlc_pipeline.py:260,277,290` |
| RS-052 | The CI job entry validates the request, never passes arguments through a shell, ends green on terminal states, red on an invalid request, and the retry sweep resumes cards waiting for credentials | Environment of a workflow | `python3 scripts/sdlc_ci.py` | As described | `scripts/tests/test_sdlc_review.py:249,261,288,300,328` |
| RS-053 | The Slack bridge verifies the request signature, handles a repeated event once, ignores other channels, bots and non-approvers, and survives restart | Signed fake events | `python3 setups/slack/bridge.py` | As described | `scripts/tests/test_sdlc_central.py:584,599,609,619` |
| RS-054 | Slack messages: first message opens the thread, later ones reply, three attempts then the error, start and end sent on success and failure | Fake Slack | `python3 scripts/slack_notify.py send` | As described | `scripts/tests/test_sdlc_pipeline.py:461,478,530,543` |
| RS-055 | The JEV client resolves company or root settings, retries on 429, fails on 401, answers exit 3 when unavailable, caches answers and runs in shadow mode; gates consult JEV by default and `--no-jev` disables | Fake JEV server | `python3 scripts/jev.py status|test|ask`; `jev_decide.py` | As described | `scripts/tests/test_jev.py:173,193,218,287,810` |
| RS-056 | The RTK hook rewrites a command only when RTK is on and installed, never reshuffles `diff` or `show`, stays silent on errors and in automatic mode, and reads UTF-8 | Fake `rtk` binary | `python3 scripts/rtk_bridge.py hook` | Rewrite passed through; silent otherwise | `scripts/tests/test_rtk.py:56,97,128,134,145` |
| RS-057 | One version everywhere: `VERSION` drives `jarvis_version.py` and every place that cites it; the bump writes both READMEs and both changelogs | Repository files | `python3 setups/bump_version.py --check`; `jarvis_version.py` | All places equal to `VERSION`; check fails on any difference | `scripts/tests/test_rtk.py:440,455,464`, `.github/workflows/ci.yml:34-35` |
| RS-058 | Generated catalogs stay current: the agent index and the documentation index equal what the generators write | Any change in agent front matter or documents | `python setups/gen_agents_doc.py --check`; `python setups/gen_docs_toc.py --check` | Exit 0 when current | no automated test of the generators; only the CI steps `.github/workflows/ci.yml:37-41` |
| RS-059 | The dashboard page has a Portuguese entry for every text key and valid scripts | The page | `python -m unittest tests.test_dashboard_i18n` | All keys translated; scripts pass `node` | `scripts/tests/test_dashboard_i18n.py:88,226` |
| RS-060 | Real services: Jira card read and transition, Confluence page write, GitHub pull request, Slack post, JEV call, Codex and Copilot runs against the real tools | Real credentials and tools | the respective scripts | Same behaviour as the fakes | no automated test |
| RS-061 | Interactive install with `setup.py` (Jira, JEV and RTK questions, `--remove`, `--disable`, `--enable`) and the PowerShell helpers | A clean machine | `python3 setups/setup.py ...` | Skills, agents and configuration installed or removed | no automated test (only the configuration part, RS-021) |

## Open questions

| ID | Question | Where it came from |
| --- | --- | --- |
| 1 | Whether the whole suite has ever been green on Linux; the workflow says to remove `continue-on-error` after the first green run | `.github/workflows/ci.yml:48-52` |
| 2 | Percentage of lines or branches covered: no coverage tool or report exists, so it is unknown | N/A (no coverage file in the repository) |
| 3 | Whether `jarvis-test` (the automated tests of a card between agent review and person review) is planned to replace the placeholder workflow | `setups/github/workflows/jarvis-sdlc-test.yml:1-8` |
| 4 | Which of the 900 tests are sensitive to the machine (Windows paths, `node`, `git` version); only two modules declare skip conditions | `scripts/tests/test_reading.py:33`, `scripts/tests/test_rtk.py:534` |
| 5 | Whether `setups/github/install.py` is exercised by a module that does not name it; the workflow installer test names the workflows, not the script | `scripts/tests/test_sdlc_review.py:353` |
