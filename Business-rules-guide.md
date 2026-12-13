# Business rules guide - jarvis

## How to read this document

This guide explains, in plain words, every one of the 149 business rules of Jarvis IA (BR-001 to BR-149): what each rule decides, when, why, and what happens when it is not met. It is written for business, product, QA and operations people who never open the code or the Business rules catalog.

**What the system does.** Jarvis IA is a toolkit that governs how AI coding assistants (such as Claude Code) deliver software. It takes a request or a Jira card through a fixed sequence of stages - project foundation, specification, optional plan, tasks, building with tests, independent verification, validation and delivery - and stops the work whenever a quality check fails or a person must decide. It also documents whole systems from their code, sends each request to the right specialist assistant, and can develop an approved Jira card unattended up to a pull request on GitHub, reporting in the team chat (Slack).

**How each rule is presented.** Rules are grouped by business theme. Each rule has its own block with the same labels: what the rule says (with every limit), why it exists, when it applies, what happens when it is not met, an example (illustrative values only, one case that passes and one that does not), and its status. Some blocks add exceptions and related rules.

**What the status tells you.** Every rule is in force. The status also says how it is enforced, which matters when deciding how much to trust it:

- **Checked automatically**: a quality check in the system refuses or stops the work when the rule is broken.
- **Instruction to the assistant**: the AI assistant is told to follow the rule, but nothing in the system detects a violation.
- **Partly checked automatically**: one part is checked by the system, another part is only an instruction.

Of the 149 rules, 85 are checked automatically, 22 are partly checked and 42 are instructions only.

**Business terms used in this guide:**

| Term | Meaning |
| --- | --- |
| Company | A client or organisation configured in Jarvis, with its own Jira site, document folder, language, credentials and policies. Every piece of work belongs to one company. |
| Company's settings | The single settings file that lists the companies and their options. |
| Project | The code repository being developed or documented. |
| Feature | One unit of development work, identified by its Jira card key or by a short name. |
| Card | A Jira issue; the starting point of a feature and the unit of the unattended flow. |
| Artifacts | The documents of a feature (specification, tasks, reports), kept outside the code repository. |
| Execution | One call of the assistant on a feature; each one is numbered and writes its own version of the documents. |
| Constitution | The three foundation documents of a project: guidelines, business rules and architecture. Every stage obeys them. |
| Specification | The requirements of a feature, written as acceptance criteria that say what the system shall do. |
| Clarification record | The questions and answers that close the gaps of the specification (edge cases, empty states, errors). |
| Plan | An optional technical blueprint of the feature. |
| Task | One small unit of work with its own quality check and its own commit. |
| Commit / push | Saving a change in the project history / sending the saved changes to the shared remote repository. |
| Pull request | The request on GitHub for people to review and merge a branch. |
| Gate (quality check) | An automatic check whose verdict decides whether the work may move on. |
| Gate level | How deep a quality check goes: quick check, fast tests, full tests, full build, or the mutation check. |
| Checkpoint | An approval written into a document: who approved and when. |
| Confirmed mode / automatic mode | Confirmed: one question to the person at each stage change (the default). Automatic: the work advances without asking, only when the person wrote that request. |
| Verifier | An independent reviewer, with no knowledge of how the work was built, that checks the feature against its specification. |
| Mutation check | Small deliberate defects injected in the code to prove the tests catch them; a defect the tests miss is a gap. |
| Validation | The stage after the Verifier: a business check plus a whole-feature code review, repeated in rounds until clean. |
| Finding | A problem raised by a reviewer, graded High, Medium or Low. |
| Delivery documents | The pull request text, the QA test document and the decisions document, produced at the end. |
| Full flow / compact flow | The complete sequence of stages / a shorter sequence for very small changes. |
| Lane | The path a code change takes: direct (no code change), compact or full. |
| Scope | The size of a feature: Small, Medium, Large or Complex. |
| Custom agent / guardrails | A company's extra reviewer for some stages / a company's own rules, checked at the end of every stage. |
| Lesson | Something learned from a verification problem, reused in later features once confirmed. |
| Decisions log | The record of every question asked and every assumption taken during a feature. |
| Documentation package | One document of the system documentation (for example this guide). |
| Unattended flow | The mode that plans a card with people and then develops it with no one at the keyboard. |
| Approver | A person listed in the company's settings who may authorise unattended development of a card. |
| Credential pool | The set of assistant accounts the unattended flow uses in turn. |
| Decision service (JEV) | An external service that answers routine decisions with a confidence level. |
| Code map | An index that helps find code quickly; it locates, it never proves. |
| Output summariser (RTK) | An optional tool that shortens command output to save assistant usage. |
| Dashboard | The live page that shows the progress, time and cost of each execution. |
| Blast-radius action | An action that reaches beyond the local machine: push, forced push, opening a pull request, deployment, production changes. |

**Rules per theme:**

| Theme | Rules |
| --- | --- |
| Choosing the company and organising the work | BR-001 to BR-013 |
| The stages of a feature and the person's approval | BR-014 to BR-020 |
| Building, verifying and validating a feature | BR-021 to BR-029 |
| Several repositories, resuming and company checks | BR-030 to BR-037 |
| Small changes through the compact flow | BR-038 to BR-043 |
| Checks on the project foundation, specification, plan and tasks | BR-044 to BR-059 |
| Checks while building: tests, commits and completion | BR-060 to BR-071 |
| Checks at the end: validation, push and delivery documents | BR-072 to BR-077 |
| Lessons learned and the decisions log | BR-078 to BR-085 |
| Documenting a whole system | BR-086 to BR-099 |
| Unattended delivery of a card: planning and approval | BR-100 to BR-104 |
| Unattended delivery of a card: running, stopping and reporting | BR-105 to BR-120, BR-148 and BR-149 |
| Sending a request to the right specialist | BR-121 to BR-128 |
| The external decision service | BR-129 to BR-134 |
| Measuring executions | BR-135 to BR-140 |
| Supporting tools: code map and output summariser | BR-141 to BR-143 |
| Installing and releasing the toolkit | BR-144 to BR-147 |

## The business end to end

Five kinds of people use Jarvis: the developer, who builds a feature (full or compact flow); the documenter, who documents a system; the delivery team (planners, an approver and reviewers), who move a Jira card through the unattended flow; and the administrator, who installs and configures the toolkit. Outside parties are Jira (the card tracker), GitHub (the code host and its automation), Slack (the team chat), Confluence (the document wiki) and the external decision service.

**1. A developer builds one feature (full flow).**

1. The developer asks for a feature, optionally naming a company, a card and the wish for automatic advance. The execution is opened and the dashboard link is shown first (BR-035). The execution gets a new number (BR-009) and its own document versions (BR-010).
2. The company is chosen: suggested when possible, otherwise asked; never chosen by the assistant between two or more (BR-001 to BR-004). The company sets the language, the document folder, the credentials and the policies (BR-005 to BR-008, BR-011 to BR-013).
3. Constitution: the foundation documents are generated, updated or kept according to their age and to code changes (BR-044), and checked (BR-045 to BR-048). A card brought from Jira is checked too (BR-049). The scope is announced and confirmed (BR-016).
4. Specify: the requirements are written and clarified (BR-050 to BR-052) and the person approves them (BR-053, BR-054). From here on, approval is never presumed and each stage ends with one question (BR-017); automatic mode exists only on a literal request and still stops on serious events (BR-018, BR-019).
5. Plan (optional, skippable only with a stated reason and confirmation) (BR-015, BR-055). Tasks: the work is split into tasks and approved (BR-056 to BR-058); long lists may run in batches (BR-029).
6. Execute: for each task, tests are written from the specification (BR-021), the task's quality check runs (BR-060 to BR-065) and exactly one commit is made with a compliant message (BR-022, BR-066 to BR-069). Nothing is pushed (BR-023).
7. The independent Verifier checks every acceptance criterion with evidence and runs the mutation check (BR-024, BR-025, BR-064). The completion check closes the stage (BR-070, BR-071).
8. Validation: two fresh reviewers per round, automatic fixes, at most 5 rounds, the last one clean (BR-026, BR-072). Then the commits are pushed automatically, never forced and never to a protected branch (BR-073).
9. Delivery: the developer picks which delivery documents to produce; each is checked (BR-027, BR-074 to BR-077). The developer opens the pull request by hand.
10. Along the way every question and assumption is logged (BR-028, BR-084), verification problems become lessons (BR-078 to BR-085), the company's guardrails and custom agent review each stage (BR-036, BR-037), and a paused feature can be resumed safely (BR-031, BR-059).

**2. A developer makes a small change (compact flow).** The request is sorted into a lane (BR-123). If it meets every condition of a small change (BR-038) and the foundation documents already exist (BR-039), a single question approves the short specification and the 1 to 3 tasks (BR-040). The tasks are built and committed as in the full flow, the completion check runs without a Verifier (BR-041), Validation runs in at most 2 rounds (BR-042) and the commits are pushed. If the change grows, the work stops and the full flow is offered (BR-043).

**3. A documenter documents a system.** The documenter opens a documentation run (BR-087), selects the documents and lets them be written outside the code repository (BR-086). Each fact is backed by evidence from the code (BR-088) and each document passes a structure check (BR-089, BR-091, BR-099) and an independent verification (BR-096). Documents are approved (BR-093) and published to a local folder or to Confluence, the destination always being asked (BR-094, BR-095). After code changes, outdated documents are detected and refreshed (BR-092), keeping their numbering stable (BR-090).

**4. A delivery team moves a card through the unattended flow.**

1. A planner asks, in the team chat, for a card to be planned. Every execution must report to the team chat (BR-112) and only one run of a card happens at a time (BR-113).
2. Planning (foundation, specification, optional plan) asks every real decision to a person in the chat thread (BR-100, BR-101).
3. A listed approver gives the OK; the approval is recorded with the approver's name and a reference to the message; the chat accepts it only from a listed approver, and any other message in the card's thread is taken as an answer (BR-102, BR-103, BR-114, BR-148).
4. Development starts only if the card is ready (BR-104). Tasks, building, validation, push, delivery documents and the pull request run with the same quality checks as the full flow (BR-105), retried up to a limit (BR-106), on the card's own branch (BR-117), reaching Jira only through its web interface (BR-118). The card's documents are fetched before and published after every command, because each command may run on a different machine (BR-149).
5. Whatever needs a person stops the card (BR-107, BR-109, BR-119); the card's state is always reported (BR-108). Assistant accounts are used in turn and a card stopped by usage limits is retried on a schedule (BR-115, BR-116, BR-120).
6. Review assistants review the pull request in rounds up to a limit (BR-110, BR-111). A person merges; the flow never does.

**5. An administrator installs and configures.** The installer completes the settings without changing existing values (BR-146) and sets safe defaults (BR-013). Releases keep one version number everywhere (BR-144), generated catalogues in sync (BR-145) and a test policy on Windows and Linux (BR-147).

**Supporting services used by all flows.** Requests are routed to specialist assistants within limits (BR-121 to BR-128). The decision service may help with routine choices but never blocks anything (BR-129 to BR-134). Executions are measured without getting in the way (BR-135 to BR-140). The code map and the output summariser help but never replace reading the code or the quality checks (BR-141 to BR-143).

## Rules explained

Every rule of the Business rules catalog is explained below, grouped by theme. The examples use illustrative values only.

### Choosing the company and organising the work

#### BR-001 - Where the settings are found

**What the rule says**: The company's settings are read from the first settings file that exists, in this order: a file path given explicitly when the work is started; the path held in an environment setting of the computer; the default settings file in the user's personal folder.

**Why it exists**: Inferred: so that each person or automation can point to its own settings while a sensible default works for everyone else.

**When it applies**: At the start of every flow and every script that needs a company.

**What happens when it is not met**: When no settings file exists in any of the three places, the work is refused with a configuration error: no company is available.

**Example**: Illustrative. Passes: no explicit path and no environment setting, but a settings file exists in the personal folder - it is used. Does not pass: none of the three places has a file - the work stops before choosing a company.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-002, BR-146.

#### BR-002 - Which company is suggested

**What the rule says**: The suggested company is, in this order: the company named in an environment setting; the only company configured, when there is just one; the company whose projects folder contains the repository; the company that matches the repository's group folder inside the projects folder. When none applies, there is no suggestion.

**Why it exists**: Inferred: to save the person a question when the answer is obvious, without guessing when it is not.

**When it applies**: At the first step of every flow, when the company is about to be chosen.

**What happens when it is not met**: No suggestion is shown, and the flow must ask the person (BR-003).

**Example**: Illustrative. Passes: two companies are configured and the repository sits inside the projects folder of the first one - that company is suggested. Does not pass: two companies, the repository is outside both projects folders and nothing is named - no suggestion is made.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-003.

#### BR-003 - The assistant never chooses the company alone

**What the rule says**: The company is asked with exactly the configured options, the suggested one first. A single configured company is announced and used. In automatic mode, a suggested company is announced and used. Without a suggestion, the assistant never chooses between two or more companies and never invents one.

**Why it exists**: Inferred: the company decides credentials, folders and policies, so a wrong choice would mix one client's work or access with another's.

**When it applies**: At the first step of the development and documentation flows.

**What happens when it is not met**: The assistant must stop and ask. Nothing in the system blocks a wrong choice.

**Example**: Illustrative. Passes: three companies, one suggested - the question lists all three with the suggested one first. Does not pass: two companies, no suggestion, and the assistant picks one on its own.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-002, BR-011.

#### BR-004 - A feature stays in its company

**What the rule says**: Switching company in the middle of a session starts again from the first step. A feature in progress stays in the company it started in. When work is resumed, the company recorded in the hand-over note must match the company chosen.

**Why it exists**: Inferred: to keep one feature's documents, credentials and history inside one company.

**When it applies**: When the person changes company during a session, and when a paused feature is resumed.

**What happens when it is not met**: The assistant must stop; no automatic check detects a feature moved to another company.

**Example**: Illustrative. Passes: a feature started for the first company is resumed with the first company chosen. Does not pass: the same feature is resumed while the second company is chosen, and the work continues.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-031.

#### BR-005 - The language of the documents

**What the rule says**: Documents are written in the company's language, otherwise in the general language of the settings, otherwise in English. A language code starting with "pt" selects the Portuguese structure (headings, labels and statuses); any other code selects the English structure. Only a request that expressly asks for another language overrides this. Headings, labels and statuses are never renamed.

**Why it exists**: Inferred: each client reads documents in its own language, while the quality checks need fixed headings to find the content.

**When it applies**: Whenever a document of a feature or of the system documentation is written.

**What happens when it is not met**: The language checks warn when text seems to be in the other language; a renamed heading makes the checks that look for it fail.

**Example**: Illustrative. Passes: a company set to Brazilian Portuguese gets documents with Portuguese headings. Does not pass: a heading is translated by hand to another wording - the check cannot find it and fails.

**Status**: In force; partly checked automatically (language warnings and heading checks), partly an instruction to the assistant.

**Related rules**: BR-126.

#### BR-006 - Where the feature documents are kept

**What the rule says**: The base folder for feature documents is, in this order: the folder given when the work is started; the company's document folder; a folder held in an environment setting; the general document folder of the settings. With none of these, the scripts refuse to run.

**Why it exists**: Inferred: feature documents live outside the code repository, so the system must know exactly where to put them.

**When it applies**: Whenever a feature document is read or written.

**What happens when it is not met**: The work is refused with the message that the base folder of the documents is not configured.

**Example**: Illustrative. Passes: nothing given when starting, but the company has a document folder - it is used. Does not pass: no folder anywhere - the work stops.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-086.

#### BR-007 - The name of the project

**What the rule says**: The project name is, in this order: the name given when the work is started; the name in an environment setting; the name of the top folder of the Git repository that contains the working folder; the name of the working folder itself.

**Why it exists**: Inferred: to group every document of a project under one predictable name without asking.

**When it applies**: Whenever a feature or documentation folder is located.

**What happens when it is not met**: Not applicable: a name is always found.

**Example**: Illustrative. Passes: nothing given, the working folder is inside a repository whose top folder is called "shop" - the project is "shop". Does not pass: there is no failing case; even outside a repository, the working folder's name is used.

**Status**: In force; checked automatically by the system.

#### BR-008 - How a feature and its files are named

**What the rule says**: A feature is identified by its Jira card key when it came from a card; otherwise by a short name made of lowercase words joined by hyphens. Every generated file name is in lowercase; the card key stays in capitals inside the documents.

**Why it exists**: Inferred: predictable names let people and scripts find a feature's documents on any operating system.

**When it applies**: When a feature starts and whenever its files are created.

**What happens when it is not met**: An invalid name is refused with a naming error and the work stops.

**Example**: Illustrative. Passes: a feature from card number 42 of the SHOP project has files named with "shop" and "42" in lowercase, while the documents show the key in capitals. Does not pass: a feature name with spaces and an exclamation mark is refused.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-049, BR-068.

#### BR-009 - Execution numbers are never reused

**What the rule says**: Each call of the assistant on a feature gets an execution number. A new execution gets a number greater than every recorded execution and greater than the highest document version already in the folder. The number is recorded while the folder is locked, so two executions started at once cannot take the same number.

**Why it exists**: Inferred: each execution writes its own version of the documents, so reusing a number would overwrite earlier work.

**When it applies**: At the opening of every execution.

**What happens when it is not met**: Not applicable: the number is computed, never typed.

**Example**: Illustrative. Passes: executions 1, 2 and 3 are recorded, and a version 4 of a document exists in the folder - the new execution is number 5. Does not pass: giving the new execution number 4 would be impossible, because 4 already exists on disk.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-010.

#### BR-010 - Each execution writes its own version of the documents

**What the rule says**: The feature documents (specification, clarification record, context, plan, tasks, verification report, final validation report, pull request text, QA tests, decisions and the card file) exist as numbered versions. Execution number N writes to a copy of the latest version. Earlier versions are never edited. A document without a version number counts as version 0.

**Why it exists**: Inferred: to keep the full history of how each document changed from one execution to the next.

**When it applies**: Whenever a feature document is written.

**What happens when it is not met**: The system always gives the right version to write to; but editing an earlier version by hand or by the assistant is not detected.

**Example**: Illustrative. Passes: execution 3 copies version 2 of the specification and edits the copy, version 3. Does not pass: execution 3 edits version 2 directly.

**Status**: In force; partly checked automatically (the system gives the right version), partly an instruction to the assistant (never edit an earlier version).

**Related rules**: BR-009.

#### BR-011 - Credentials belong to one company

**What the rule says**: A company's Jira token is the one stored in the company's own block of the settings whenever it is present; otherwise, the one kept in an environment setting of the computer named for that company. The decision service key comes from the company's block or from its own environment setting. Request routing uses the general block. A company's credential is never used in another company's work.

**Why it exists**: Inferred: each client's systems must only be reached with that client's own access.

**When it applies**: Whenever Jira, Confluence or the decision service is reached.

**What happens when it is not met**: Without a credential, the company's Jira setup is marked incomplete and Jira access is unavailable; the flow itself is not blocked.

**Example**: Illustrative. Passes: the first company's Jira is reached with the first company's token. Does not pass: the second company has no token and the first company's token is borrowed - not allowed.

**Status**: In force; checked automatically by the system.

**Exceptions**: The unattended flow may open a pull request with the build runner's generic token when the company has none (see BR-117).

**Related rules**: BR-095, BR-134.

#### BR-012 - Secrets are never shown

**What the rule says**: When companies are listed or resolved, only the origin of each token and key is shown (settings file, environment setting or missing), never its value. Private entries are removed from any copy that is shown. Credentials are never asked for in the chat and never written into a document.

**Why it exists**: Inferred: to keep access tokens out of screens, chat history and shared documents.

**When it applies**: Whenever settings are displayed and whenever the assistant talks to the person or writes a document.

**What happens when it is not met**: Displays are filtered by the system; asking for a token in the chat or writing it into a document is not detected.

**Example**: Illustrative. Passes: the listing shows "Jira token: from the settings file". Does not pass: the assistant asks the person to paste a token into the chat.

**Status**: In force; partly checked automatically (displays never show values), partly an instruction to the assistant (never ask for or write a credential).

**Related rules**: BR-084, BR-136.

#### BR-013 - Safe defaults

**What the rule says**: Jira is on unless it is set to off. The decision service is off until it is turned on explicitly, because text is sent to an external service. The unattended flow is off until it is turned on explicitly. An empty setting means "use the built-in default".

**Why it exists**: The decision service stays off because it sends text outside the company; inferred for the unattended flow: development with no one at the keyboard must be a deliberate choice.

**When it applies**: Whenever a setting is read.

**What happens when it is not met**: Not applicable: these are defaults.

**Example**: Illustrative. Passes: a new company with no decision service setting has the service off. Does not pass: there is no failing case; a company only gets the unattended flow by switching it on.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-104, BR-129.

### The stages of a feature and the person's approval

#### BR-014 - The fixed order of the stages

**What the rule says**: A feature goes through these stages, in this order: Company, Constitution, Specify, Plan (optional), Tasks, Execute, Validation, Delivery. Each stage has a check on entry and a check on exit. Every new feature starts with the Constitution, even when the request points to a later stage.

**Why it exists**: Inferred: each stage builds on the approved output of the previous one, so skipping ahead would build on nothing.

**When it applies**: Throughout the full development flow, from the first request.

**What happens when it is not met**: The assistant must follow the order; in addition, the entry checks of later stages fail when the earlier documents are missing.

**Example**: Illustrative. Passes: a request to "implement the discount screen" starts with the Constitution, then the specification. Does not pass: the assistant starts writing code straight away.

**Status**: In force; an instruction to the assistant, indirectly protected by the entry checks of later stages.

**Related rules**: BR-015, BR-058.

#### BR-015 - Stages that cannot be skipped

**What the rule says**: Constitution, Specify, Tasks, Execute, Validation and Delivery cannot be skipped, not even when the person asks; the leanest version of the stage is offered instead. Only Plan and Discuss (a product discussion inside Specify) can be skipped, and never silently: the reason is stated and the person confirms.

**Why it exists**: Inferred: these stages carry the requirements, the evidence and the review that make the delivery trustworthy.

**When it applies**: At every stage change, in every scope.

**What happens when it is not met**: The assistant must offer the lean version or ask for confirmation; nothing in the system counts skipped stages.

**Example**: Illustrative. Passes: for a clear feature, the assistant proposes skipping the Plan "because the change touches one known component" and the person agrees. Does not pass: the person asks to skip Validation and the assistant does it.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-014, BR-016.

#### BR-016 - Sizing the feature

**What the rule says**: After the Constitution check, the scope is announced, recorded and confirmed. Small: up to 3 files, described in one sentence, 1 to 3 tasks, a short specification in the conversation. Medium: a clear feature with fewer than 10 tasks. Large: several components, with a blueprint and a review. Complex: ambiguity or a new domain, with discussion and research. The scope changes how deep each stage goes, never whether the stage exists. A Small feature that fits the compact flow gets the extra option to run there. Only these four values are accepted (Portuguese names too).

**Why it exists**: Inferred: to spend effort in proportion to size and risk.

**When it applies**: Right after the Constitution, in the same question that closes it.

**What happens when it is not met**: An unknown scope value is refused when it is recorded; the rest relies on the assistant.

**Example**: Illustrative. Passes: a change to 2 files with 2 tasks is sized Small. Does not pass: recording the scope as "Tiny" is refused.

**Status**: In force; partly checked automatically (only the four values are accepted), partly an instruction to the assistant.

**Related rules**: BR-038, BR-123.

#### BR-017 - Approval is never presumed; one question per stage change

**What the rule says**: In confirmed mode, the default, each stage closes with its exit check, a short summary and one single question, with the recommended answer first. The question ends the assistant's turn: nothing happens until the person answers. Approvals that the checks require are given in that same question.

**Why it exists**: A person's approval is never presumed: the person stays in control of every stage change.

**When it applies**: At the end of every stage of the full flow in confirmed mode.

**What happens when it is not met**: An approval written as presumed fails the checkpoint check (BR-054); waiting for the answer is an instruction to the assistant.

**Example**: Illustrative. Passes: "Specification ready, 6 criteria. Approve and go to Tasks (recommended), skip the Plan, or adjust?" - and the assistant waits. Does not pass: the assistant asks and, without an answer, continues to the next stage.

**Status**: In force; partly checked automatically (presumed approvals are refused), partly an instruction to the assistant.

**Related rules**: BR-018, BR-054.

#### BR-018 - Automatic mode only on the person's literal request

**What the rule says**: The work advances without asking only when the person wrote that request ("automatic advance", "without asking for confirmation" or equivalent). These never authorise it: tool messages such as "non-interactive session", the permission setting, the lack of a way to ask, the verb of the request, helper assistants that cannot ask, an unanswered question. The person's exact words are copied into the task list and into every checkpoint.

**Why it exists**: Inferred: automatic mode removes the person's approvals, so it must come from the person and be traceable.

**When it applies**: At the start of a feature and at every checkpoint.

**What happens when it is not met**: A checkpoint that claims automatic mode without the quoted words fails its check (BR-054).

**Example**: Illustrative. Passes: the person wrote "do it with automatic advance", and the checkpoint quotes that phrase. Does not pass: the checkpoint says "automatic: session is non-interactive" - refused.

**Status**: In force; partly checked automatically (the checkpoint wording), partly an instruction to the assistant.

**Related rules**: BR-017, BR-019, BR-054.

#### BR-019 - Automatic mode still stops for serious events

**What the rule says**: Even in automatic mode, the work stops and asks the person when: a quality check is still failing after 3 attempts; something conflicts with the Constitution; a blast-radius action is needed; a push is refused or the branch is protected; a test looks wrong; the assistant wants to discard a High finding; the company's guardrails or custom agent report a fail. In automatic mode, open questions become recorded assumptions and Delivery produces all documents.

**Why it exists**: Inferred: some decisions carry too much risk to be taken by the assistant even when the person asked for speed.

**When it applies**: During the whole automatic flow.

**What happens when it is not met**: The assistant must stop and ask; no script counts the attempts in the interactive flow.

**Example**: Illustrative. Passes: a task's check fails three times and the assistant stops and asks. Does not pass: it keeps trying a fourth and a fifth time on its own.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-023, BR-036, BR-037, BR-106.

#### BR-020 - The Constitution comes first and is never edited by a stage

**What the rule says**: Each stage reads the extract of the Constitution made for it, never the three documents in full. No dependency may be used outside those allowed in the architecture document. No stage edits the Constitution: a change (an amendment) goes through the Constitution stage with the person's approval, after the current stage is stopped.

**Why it exists**: Inferred: the Constitution is the agreed foundation; a stage that changed it on the fly would move the goalposts.

**When it applies**: In every stage of the full flow.

**What happens when it is not met**: The rule relies on the assistant; the plan check refuses a dependency that is not allowed (BR-055).

**Example**: Illustrative. Passes: the plan needs a new component library, so the stage stops and an amendment is proposed. Does not pass: the assistant adds the library to the allowed list itself.

**Status**: In force; an instruction to the assistant, partly protected by the plan check.

**Related rules**: BR-033, BR-055, BR-098.

### Building, verifying and validating a feature

#### BR-021 - Tests come from the specification

**What the rule says**: Tests are derived from the acceptance criteria of the specification and check the results the specification defines, never how the code happens to be built. Tests are never weakened, skipped or deleted.

**Why it exists**: Inferred: tests that follow the specification prove the business outcome; tests written to fit the code would only prove that the code does what it does.

**When it applies**: In Execute, for every task, and in every fix.

**What happens when it is not met**: The rule relies on the assistant; a drop in the number of tests makes the quality check fail (BR-061).

**Example**: Illustrative. Passes: the criterion "a discount above 20% is refused" gets a test that tries 21% and expects a refusal. Does not pass: a failing test is deleted so that the check turns green.

**Status**: In force; an instruction to the assistant, partly protected by the test-count check.

**Related rules**: BR-025, BR-061.

#### BR-022 - One commit per task

**What the rule says**: Each task ends in exactly one commit following the standard commit message convention, never grouped with another task, with no code review per task. The commit is made first; then its identifier and the task's tick box are recorded in the task list, which is kept outside the repository.

**Why it exists**: Inferred: one commit per task keeps every change traceable and easy to undo on its own.

**When it applies**: At the end of every task in Execute.

**What happens when it is not met**: The rule relies on the assistant; the completion check fails a task whose commit identifier is missing or wrong (BR-070).

**Example**: Illustrative. Passes: task 3 ends with one commit, and its identifier is written next to task 3. Does not pass: tasks 3 and 4 are saved together in one commit.

**Status**: In force; an instruction to the assistant, partly protected by the completion check.

**Related rules**: BR-066, BR-067, BR-070.

#### BR-023 - Actions that reach beyond the local machine need their own authorisation

**What the rule says**: Approving a specification or tasks authorises only building the code and saving local commits. A push, a forced push, opening a pull request, a deployment or a production change each need an explicit authorisation for that action, even in automatic mode. The single permanent exception is the push of the feature's commits at the close of Validation, done by the dedicated push step. No other push happens: not by helper assistants, not during Execute.

**Why it exists**: Inferred: these actions affect other people and shared systems and cannot be undone locally.

**When it applies**: During the whole flow.

**What happens when it is not met**: The rule relies on the assistant; the dedicated push step enforces its own limits (BR-073).

**Example**: Illustrative. Passes: after Validation the commits are pushed automatically to the feature branch. Does not pass: a helper pushes during Execute "to save progress".

**Status**: In force; an instruction to the assistant, with the push step checked automatically.

**Exceptions**: The push at the close of Validation.

**Related rules**: BR-073, BR-127.

#### BR-024 - An independent Verifier always checks the work

**What the rule says**: After the last task, a new Verifier always runs; it is never asked for and never optional. The author is never the verifier: it is a fresh assistant without the author's knowledge. It never fixes code or tests, never commits or pushes, and leaves the working copy clean. A fail leads to fix tasks and a new verification, at most 3 times before the person is asked.

**Why it exists**: Inferred: an author tends to confirm their own work; a fresh reviewer catches what the author missed.

**When it applies**: At the end of Execute, after the last task.

**What happens when it is not met**: A missing or inconsistent verification report fails the completion check (BR-070). The limit of 3 iterations relies on the assistant.

**Example**: Illustrative. Passes: the Verifier fails one criterion, a fix task is added, the second verification passes. Does not pass: the author writes the verification report itself.

**Status**: In force; an instruction to the assistant, partly protected by the completion check.

**Related rules**: BR-025, BR-070.

#### BR-025 - Evidence or nothing, and the mutation check

**What the rule says**: Each acceptance criterion and edge case needs the exact place in the tests (file and line) plus a test assertion on the result the specification defines; without that citation it counts as not covered. The mutation check injects 1 to 3 small changes of behaviour (5 or more on critical paths), runs only the test that covers each one, and counts a change as caught only when a test assertion fails. A change the tests do not catch is a gap.

**Why it exists**: Inferred: a claim that something is tested is worth nothing without the test that proves it, and tests that never fail prove nothing.

**When it applies**: During the Verifier's work, at the end of Execute.

**What happens when it is not met**: The completion check refuses a pass without real evidence, without a recorded mutation, or with a change that was not caught.

**Example**: Illustrative. Passes: 5 criteria, each with a test citation, and 3 injected changes, all caught. Does not pass: 2 of 3 changes caught - one gap, so the verification cannot pass.

**Status**: In force; partly checked automatically (the completion check), partly an instruction to the assistant (how the Verifier works).

**Related rules**: BR-024, BR-063, BR-070.

#### BR-026 - Validation in rounds, at most 5

**What the rule says**: After the Verifier passes, each round sends two new read-only reviewers in parallel: a business validation and a code review of the whole feature. The assistant fixes every finding without listing it or asking, runs one quality check per round and makes one commit per fix. Rounds continue until one is clean, at most 5; then the person is asked. If anything was fixed, the Verifier runs once more, only on what changed. The only question of the stage is whether a High finding may be discarded.

**Why it exists**: Inferred: repeated fresh reviews catch problems that fixes introduce, while the limit stops endless loops.

**When it applies**: In the Validation stage of the full flow.

**What happens when it is not met**: The validation check refuses more than 5 rounds and a last round with a High or Medium finding (BR-072); each becomes only a warning when the report records the person's decision.

**Example**: Illustrative. Passes: round 1 has 2 findings, both fixed; round 2 is clean. Does not pass: round 5 still has a Medium finding and no decision of the person is recorded.

**Status**: In force; partly checked automatically (round count and last round), partly an instruction to the assistant.

**Related rules**: BR-042, BR-072.

#### BR-027 - Choosing the delivery documents

**What the rule says**: Delivery always asks: All, Select (any of the pull request text, the QA test document and the decisions document) or None (the flow ends with no document). In automatic mode, it announces and produces all three. Only the selected documents are produced, after Validation and the push. Each document stands alone: it never mentions the flow's documents, tools or internal numbers.

**Why it exists**: Inferred: the documents go to reviewers and testers who do not know the flow and only need the outcome.

**When it applies**: At the Delivery stage.

**What happens when it is not met**: The delivery check validates exactly the selected documents and refuses any mention of the flow.

**Example**: Illustrative. Passes: the person selects only the QA test document, which is produced and checked. Does not pass: the pull request text says "see task 4 of the task list" - refused.

**Status**: In force; partly checked automatically (the selection and the content), partly an instruction to the assistant (asking).

**Related rules**: BR-074 to BR-077.

#### BR-028 - Every question and assumption is recorded

**What the rule says**: Each answered question and each assumption taken without asking is written at once in the decisions log, with the stage, the kind (a gap in the story or card, or a question about how the flow runs), the context, the question, the options, the recommendation and the decision. Each decision bundled in one question gets its own entry. Questions asked before the feature has its identifier are recorded as soon as it has one. Never a secret or personal data.

**Why it exists**: Inferred: so that reviewers can later see why each choice was made and who made it.

**When it applies**: At every question and every assumption, in every stage.

**What happens when it is not met**: An unrecorded question is simply missing from the decisions document; the delivery check counts only what was recorded.

**Example**: Illustrative. Passes: the person chose "refuse duplicates" and the entry shows the options and the choice. Does not pass: the assistant assumes a default and records nothing.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-077, BR-084.

#### BR-029 - Long task lists run in batches

**What the rule says**: With more than about 8 tasks, the tasks approval question proposes batch helpers, each running about 7 tasks made of whole phases; the answer is recorded in the task list. Batches run one after another, and a helper never starts further helpers. With about 8 tasks or fewer, or when the person refuses, the tasks are done one by one by the main assistant.

**Why it exists**: Inferred: to keep each assistant's working memory small on long features.

**When it applies**: When the tasks are approved.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: 15 tasks in three phases are run as two batches of 7 and 8 tasks. Does not pass: two batches run at the same time.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-033.

### Several repositories, resuming and company checks

#### BR-030 - Several repositories: in sequence unless the person asks otherwise

**What the rule says**: When a request touches several repositories, by default there is one flow per repository, one after another, each with its own feature identifier. They run in parallel only when the person asks or accepts, by opening parallel lanes before the first helper starts; parallel lanes need at least two repositories.

**Why it exists**: Inferred: running in sequence is safer and easier to follow; parallel work is a deliberate choice for speed.

**When it applies**: When a request names more than one system or repository.

**What happens when it is not met**: Opening parallel lanes with fewer than two repositories is refused; the rest relies on the assistant.

**Example**: Illustrative. Passes: the person accepts parallel work for the web shop and the stock service - two lanes open. Does not pass: asking for parallel lanes with only one repository is refused.

**Status**: In force; partly checked automatically (at least two lanes), partly an instruction to the assistant.

#### BR-031 - Resuming paused work safely

**What the rule says**: Resuming a feature opens a new execution, checks that the company in the hand-over note is the chosen one, checks the Constitution in frozen mode (outdated or changed sources only produce warnings), reads the saved state, reconciles it with the project history (the history wins over the saved note) and proposes the next step, waiting for the person's confirmation.

**Why it exists**: Inferred: a session may have ended between a commit and its record, so the real history must be trusted over the note.

**When it applies**: When a person resumes a paused feature.

**What happens when it is not met**: The steps rely on the assistant; the reconciliation with the history is itself a quality check (BR-059).

**Example**: Illustrative. Passes: the note says task 5 is pending, but the history shows its commit - task 5 is marked done and task 6 is proposed. Does not pass: the assistant redoes task 5 because the note said so.

**Status**: In force; an instruction to the assistant, with the reconciliation checked automatically.

**Related rules**: BR-004, BR-059.

#### BR-032 - Only confirmed lessons guide the work

**What the rule says**: Only confirmed lessons are loaded, and only in Specify, Plan and Tasks. Candidate lessons are never used.

**Why it exists**: Inferred: a lesson seen once may be a one-off; only lessons confirmed by recurrence are trusted to shape new work.

**When it applies**: At the start of Specify, Plan and Tasks.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: a lesson confirmed by two features ("state the time zone of every date") is applied in Specify. Does not pass: a candidate lesson seen in one feature is applied.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-079.

#### BR-033 - Keeping each assistant's reading small

**What the rule says**: Helpers, reviewers, the Verifier and document writers receive only the Constitution extract for their stage, never the three documents in full. Several specifications or architecture documents are never loaded together. The target is under 40,000 tokens (units of text the assistant reads) of context.

**Why it exists**: Inferred: less reading means lower cost and more focused work.

**When it applies**: Whenever a helper assistant is started.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: a reviewer receives the Execute extract of the Constitution and the feature's specification. Does not pass: a writer receives all three Constitution documents and two other features' specifications.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-020.

#### BR-034 - A failing check is never hidden

**What the rule says**: When a quality check fails, the work stops and the problem is fixed. A check is never passed through a filter that shows only part of its output, because the filter's own result would hide the failure.

**Why it exists**: The filter's result would hide a failing check, so the work could move on with a red check.

**When it applies**: Every time a quality check is run, in development and in documentation.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the check is run as is, fails, and the assistant fixes the problem. Does not pass: only the last lines of the check are shown, the failure is lost and the work continues.

**Status**: In force; an instruction to the assistant, not checked automatically.

#### BR-035 - The execution and its dashboard come first

**What the rule says**: The first action of every execution opens it and shows the link of its dashboard. The first message after that starts with the dashboard line, and so does every progress message that does not come with a question.

**Why it exists**: Inferred: so that the person can follow time, cost and progress from the very start.

**When it applies**: At the start of every execution and in every progress message.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the first message is "Dashboard: link - starting the Constitution". Does not pass: the assistant starts the Constitution before opening the execution.

**Status**: In force; an instruction to the assistant, not checked automatically.

#### BR-036 - The company's custom agent

**What the rule says**: A company may configure one extra reviewer, only for Execute, Validation and Delivery. It runs once, after the stage's exit check is green, without changing anything, and its result (pass, warning, fail or missing) goes into the stage summary. A fail does not block: it goes into the stage question (fix, proceed anyway, adjust); in automatic mode the work stops and asks. A configured reviewer whose definition cannot be found is reported as missing, with a warning, and never blocks.

**Why it exists**: Inferred: to let each company add its own review without letting it stop the flow by itself.

**When it applies**: At the end of Execute, Validation and Delivery.

**What happens when it is not met**: The system reports that no reviewer exists for the stage or that its definition is missing; other stages are not accepted.

**Example**: Illustrative. Passes: the company's security reviewer reports a fail after Validation and the person chooses "fix". Does not pass: configuring the reviewer for the Plan stage is not accepted.

**Status**: In force; partly checked automatically (lookup and allowed stages), partly an instruction to the assistant (the question).

**Related rules**: BR-019, BR-037.

#### BR-037 - The company's guardrails

**What the rule says**: Each company may have one set of guardrails (its own rules) applied in every stage of the full and compact flows and of the unattended flow. The rules go to every helper that writes or reviews, and a read-only check runs at the end of each stage, after its exit check and before the custom agent. A fail does not block: it becomes a question. A missing definition is reported as missing, never a block. The result is recorded per stage in the statistics.

**Why it exists**: Inferred: to apply a company's own standards everywhere while leaving the final say to a person.

**When it applies**: At the end of every stage.

**What happens when it is not met**: Same mechanics as BR-036; the result is recorded for each stage.

**Example**: Illustrative. Passes: the guardrails say "no personal data in logs"; the Execute check finds a violation and asks the person. Does not pass: the guardrails definition was deleted - reported as missing, the work continues.

**Status**: In force; partly checked automatically (lookup and recording), partly an instruction to the assistant.

**Related rules**: BR-036, BR-109.

### Small changes through the compact flow

#### BR-038 - When a change qualifies for the compact flow

**What the rule says**: The compact flow applies only when all of these hold: the request changes code; it touches at most 3 files; it is one logical change described in one sentence; it needs 1 to 3 tasks; it adds no new component, service, family of interface entry points, integration, message queue, external call or data migration; it touches no sensitive area (sign-in, permissions, secrets, personal data, file upload, payments); the person did not ask for a specification, plan, tasks or delivery documents; it is not a Jira epic. In doubt, the full flow is used.

**Why it exists**: Inferred: to give small, low-risk changes a fast path without letting risky changes skip the full controls.

**When it applies**: When a code change is sorted into a lane, or the person asks for the compact flow.

**What happens when it is not met**: The change goes to the full flow; the decision relies on the assistant.

**Example**: Illustrative. Passes: correcting a label text in 1 file with 1 task. Does not pass: a 2-file change that adds a payment option - it touches payments, so the full flow is used.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-016, BR-043, BR-123.

#### BR-039 - The compact flow needs an existing Constitution

**What the rule says**: In the compact flow the Constitution is a precondition, never a stage: its check, in frozen mode, must pass. If the documents are missing, the work stops and offers the full flow or cancelling. The compact flow never creates, updates or amends the Constitution.

**Why it exists**: Inferred: a small change still has to obey the project's foundation, but writing that foundation is too big for a fast path.

**When it applies**: At the start of the compact flow.

**What happens when it is not met**: The assistant stops and offers the full flow or cancelling; it relies on reading the check's verdict.

**Example**: Illustrative. Passes: the project's three foundation documents exist and pass their check. Does not pass: the project has no architecture document - the full flow is offered.

**Status**: In force; an instruction to the assistant, based on the automatic Constitution check.

**Related rules**: BR-045.

#### BR-040 - One question approves the compact work

**What the rule says**: A single question approves, together, the short specification (the problem, 1 to 3 numbered acceptance criteria in structured wording, what is out of scope, the assumptions) and the 1 to 3 tasks. The question ends the assistant's turn. Approving the tasks here does not re-run the specification check.

**Why it exists**: Inferred: to keep the human control of the full flow at the cost of only one question.

**When it applies**: After the short specification and the tasks are written.

**What happens when it is not met**: The question relies on the assistant; the tasks approval check still applies (BR-058).

**Example**: Illustrative. Passes: "Problem, 2 criteria, 1 task. Approve and implement (recommended), use the full flow, or adjust?" Does not pass: the specification and the tasks are approved in two separate questions, or not asked at all.

**Status**: In force; an instruction to the assistant, with the tasks approval checked automatically.

**Related rules**: BR-058.

#### BR-041 - Completing compact work without a Verifier

**What the rule says**: When the task list is marked as compact, the completion check does not require a verification report. It checks instead: each task's commit within the range from the first task to the latest commit, a last passing quality check deeper than the quick check, the commit messages and a clean working copy.

**Why it exists**: Inferred: a change of 1 to 3 tasks does not justify a separate Verifier, but its commits and tests must still be sound.

**When it applies**: At the end of Execute in the compact flow.

**What happens when it is not met**: The completion check fails and the work cannot move to Validation.

**Example**: Illustrative. Passes: 2 tasks, 2 recorded commits, last check at the fast-tests level passed, nothing left uncommitted. Does not pass: the last check run was only the quick check.

**Status**: In force; partly checked automatically (the completion check), partly an instruction to the assistant (the compact flow's steps).

**Related rules**: BR-070.

#### BR-042 - Compact validation in at most 2 rounds

**What the rule says**: Validation in the compact flow allows at most 2 rounds (the full flow allows 5). If round 2 is not clean, the findings are fixed and the person is asked, even in automatic mode, to choose: an authorised third round, a manual adjustment, or the risk accepted on record.

**Why it exists**: Inferred: a small change that does not converge in two rounds is probably not small.

**When it applies**: In the Validation stage of the compact flow.

**What happens when it is not met**: The rule relies on the assistant; the validation check accepts up to 5 rounds for every kind of flow.

**Example**: Illustrative. Passes: round 1 has one finding, round 2 is clean. Does not pass: a third round runs without the person's authorisation - the system would not notice.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-026, BR-072.

#### BR-043 - A growing compact change moves to the full flow

**What the rule says**: A fourth file, a new component, integration or migration, a sensitive area, or a task that does not pass its quality check after 3 attempts stops the compact work with a clean working copy and offers the full flow; this is asked even in automatic mode. A feature never gets two compact runs.

**Why it exists**: Inferred: a change that outgrows the compact conditions needs the full controls, not a stretched fast path.

**When it applies**: At any moment of the compact flow.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: while building, a fourth file is needed; the work stops and the full flow is offered. Does not pass: the fourth file is changed and the compact flow continues.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-038.

### Checks on the project foundation, specification, plan and tasks

#### BR-044 - When the Constitution is created, updated or kept

**What the rule says**: For each of the three foundation documents: if it is missing, it is created; if its header has no valid update date, or the date is older than 45 days, it is updated; if the code it describes has changed, it is updated only after a grace period of 4 days (before that it is kept, without searching the code); otherwise it is kept. Whoever starts the check may change the 45 and the 4 days (0 turns the grace period off).

**Why it exists**: Inferred: to keep the foundation current without rewriting it on every small code change.

**When it applies**: At the Constitution stage of every new feature.

**What happens when it is not met**: Not a refusal: the result is a plan saying what to create, update or keep.

**Example**: Illustrative. Passes (kept): the architecture document was updated 2 days ago and the code has changed since - within the 4-day grace period, so it is kept. Does not pass: the document was updated 10 days ago and the code has changed since - 10 days is past the grace period, so it is updated; a document updated 46 days ago is also updated, whatever the code did.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-045.

#### BR-045 - The Constitution check

**What the rule says**: The check fails when: a document is missing; its header lacks valid creation and update dates, or the dates are inconsistent or in the future; the update date is older than 45 days (only a warning when resuming); the record of the code it describes is missing or differs (only a warning when resuming or within the 4-day grace period); a required section is missing or empty (write "N/A - reason" instead); the title is missing. Warnings: a document name that differs, template placeholders left in, text in the other language.

**Why it exists**: Inferred: every later stage relies on a complete and current foundation.

**When it applies**: At the end of the Constitution stage, at the start of the compact flow and when work is resumed.

**What happens when it is not met**: The check fails and the specification does not start.

**Example**: Illustrative. Passes: three documents, valid dates, updated 20 days ago, every section filled. Does not pass: the business document has an empty "Out of scope" section.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-044, BR-046 to BR-048.

#### BR-046 - What the guidelines must contain

**What the rule says**: The guidelines document must cover four security fronts (sign-in and permissions, input validation, secrets, sensitive data and the Brazilian data protection law), a minimum test coverage in percent, the checklist items of the Definition of Done, and three operating rules for the AI: read the Constitution before acting, use no dependency outside the approved ones, ask when in doubt. A missing section on versioning (branches, commits and pull requests) is a warning.

**Why it exists**: Inferred: these are the minimum standards every feature of the project must respect.

**When it applies**: In the Constitution check.

**What happens when it is not met**: The Constitution check fails.

**Example**: Illustrative. Passes: guidelines with the four security fronts, "minimum coverage 80%" and a Definition of Done. Does not pass: guidelines with no minimum coverage.

**Status**: In force; checked automatically by the system.

#### BR-047 - What the business document must contain

**What the rule says**: The project's business document must have at least one numbered business rule (the BR prefix and at least 3 digits), each well formed, unique and with text; at least one glossary term; and a scope with "In scope" and "Out of scope" parts, both filled. A rule without a normative verb (must, cannot, only and similar) gives a warning, unless the rule is revoked.

**Why it exists**: Inferred: features are specified and validated against these rules, so they must be clear and identifiable.

**When it applies**: In the Constitution check.

**What happens when it is not met**: The Constitution check fails.

**Example**: Illustrative. Passes: a first numbered rule saying "An order must have at least one item", a glossary and both scope parts. Does not pass: two rules with the same number.

**Status**: In force; checked automatically by the system.

#### BR-048 - What the architecture document must contain

**What the rule says**: The architecture document must have a technology table with layer, technology and version, each technology with a version (or "N/A - reason"), and filled lists of allowed and forbidden dependencies. Warnings: components without a diagram; non-functional requirements missing performance, availability, scalability or monitoring; and mismatches with the repository (a cited folder or file that does not exist, a folder with 3 or more code files not mentioned), at most 8 shown per kind. In strict mode the mismatches are errors.

**Why it exists**: Inferred: the architecture document is the yardstick for plans and dependencies, so it must match the real code.

**When it applies**: In the Constitution check.

**What happens when it is not met**: The Constitution check fails on errors; warnings are shown.

**Example**: Illustrative. Passes: a table listing the web framework with its version. Does not pass: a technology listed with no version and no reason.

**Status**: In force; checked automatically by the system.

#### BR-049 - The card file brought from Jira

**What the rule says**: When a feature comes from a Jira card, its card file must: be named after the card key in lowercase; have a title starting with the key; contain 8 sections (Metadata, Summary, Card description, Acceptance criteria, Prompt information, Enrichment from the code, Dependencies and links, Gaps and questions); have a key in the metadata matching the file; have an enrichment that cites a file of the code or declares there was no access to the code; have valid header dates. A card with no acceptance criterion gives a warning.

**Why it exists**: Inferred: the card is the source of the requirements, so it must be complete and tied to the code.

**When it applies**: At the Constitution stage, when the feature came from a card.

**What happens when it is not met**: The check fails (in strict mode, warnings fail too).

**Example**: Illustrative. Passes: a card file with all 8 sections and the matching key. Does not pass: the "Gaps and questions" section is missing.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-008.

#### BR-050 - The specification

**What the rule says**: The specification must have the sections problem statement, out of scope, assumptions and open questions, user stories and requirement traceability. Every acceptance criterion contains "SHALL". Every assumption has a chosen default and its rationale. Traceability numbers are well formed and unique. Warnings, which become errors in strict mode (used for Large and Complex features): a criterion without the keywords of the structured wording, vague terms, an "if ... then" without a concrete result.

**Why it exists**: Inferred: precise, testable criteria are what the tests, the Verifier and Validation check against.

**When it applies**: At the end of the Specify stage.

**What happens when it is not met**: The specification check fails.

**Example**: Illustrative. Passes: "When the cart total exceeds 500, the system SHALL offer free shipping." Does not pass: "The page should load fast" - no SHALL, and "fast" is vague.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-051, BR-052.

#### BR-051 - The clarification record is closed

**What the rule says**: Whenever a specification exists, the clarification record is required. Its header names the specification and a scope of Medium, Large or Complex. It has the sections edge cases, empty states and error handling, each with items or "N/A because". Each item has five columns and a unique number; its status is Resolved, Assumption or N/A (Open is refused). A Resolved item cites a requirement that exists in the specification; an Assumption also appears in the specification's assumptions; an N/A is justified.

**Why it exists**: Inferred: no open question may reach the building stage.

**When it applies**: At the end of the Specify stage.

**What happens when it is not met**: The specification check fails.

**Example**: Illustrative. Passes: "Empty cart - Resolved - see requirement 3". Does not pass: one item still marked Open.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-016, BR-053.

#### BR-052 - The nine hidden dimensions are swept

**What the rule says**: Nine dimensions often left implicit must be addressed: input validation and limits; failure states; safe repetition and retries; sign-in and rate limits; simultaneous use; the lifecycle of data; monitoring; failure of external dependencies; integrity of state changes. Large and Complex features must resolve all nine. Medium features must resolve all nine or write that the remaining dimensions do not apply to this scope. Each resolution cites an existing requirement or clarification item, or is a justified N/A.

**Why it exists**: Inferred: these are the areas where specifications most often stay silent and defects appear later.

**When it applies**: At the end of the Specify stage.

**What happens when it is not met**: The specification check fails.

**Example**: Illustrative. Passes: a Large feature with all nine dimensions answered or justified. Does not pass: a Large feature with "simultaneous use" left unanswered.

**Status**: In force; checked automatically by the system.

#### BR-053 - The person approves the specification

**What the rule says**: Closing Specify requires the developer's approval written in the clarification record: status Approved, the name of the person who checked it and the date, with a valid approval value (BR-054).

**Why it exists**: Inferred: building starts only on requirements a person has accepted.

**When it applies**: When the Specify stage closes.

**What happens when it is not met**: The closing check fails; before closing, a missing approval is only a warning.

**Example**: Illustrative. Passes: "Approved - Maria - 10 March". Does not pass: "Approved - recorded as an assumption" - refused.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-054, BR-058.

#### BR-054 - What counts as a valid approval

**What the rule says**: An approval holds either a person's name; or the automatic form, with an exact quote of the person's request (at least 3 characters) plus "authorized by the user" (the field that records the advance mode needs only the quote); or the unattended form, naming the approver and the reference of their OK message, both filled and with no placeholder. Any presumed justification is refused: "non-interactive session", "no one to ask", "recorded as an assumption", "presumed", "inferred", in Portuguese or English.

**Why it exists**: A person's approval is never presumed; every approval must point to a person or to the person's own words.

**When it applies**: In every approval check: specification, plan, tasks and the unattended flow.

**What happens when it is not met**: The approval check that uses it fails.

**Example**: Illustrative. Passes: an automatic approval quoting "go ahead without asking for confirmation" and stating it was authorised by the user. Does not pass: "approved (presumed, session without interlocutor)".

**Status**: In force; checked automatically by the system.

**Related rules**: BR-017, BR-018, BR-103.

#### BR-055 - The plan check

**What the rule says**: The plan must exist with the specification header and the required sections; architectural decisions (or "N/A because") each with a choice and a justification; data models, interface contracts and dependencies with content or N/A; each contract with its input, output and errors; each dependency allowed by the Constitution (yes, or an approved amendment); each risk with a mitigation; every requirement of the specification with a destination and no unknown requirement. Its approval needs every review item ticked, status Approved, the reviewer, the date and a valid approval value.

**Why it exists**: Inferred: the blueprint must cover every requirement and stay within the agreed architecture.

**When it applies**: At the end of the Plan stage, when it runs.

**What happens when it is not met**: The plan check fails.

**Example**: Illustrative. Passes: a plan where every requirement has a component and the new dependency is in the allowed list. Does not pass: a plan that uses a dependency the Constitution forbids.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-020, BR-054.

#### BR-056 - The tasks check

**What the rule says**: The task list exists in every scope, with at least one task, the required sections, a test coverage table with at least one real row, and the commands of the fast-tests, full-tests and full-build checks. Each task states its tests, its check level (quick check, fast tests, full tests or full build) and the requirement it covers. Every cited requirement exists and every requirement has a task. Dependencies only point to earlier tasks, and the diagram matches the stated dependencies within a phase.

**Why it exists**: Inferred: the task list is the contract of the building stage; every requirement must be built and tested.

**When it applies**: At the end of the Tasks stage.

**What happens when it is not met**: The tasks check fails; a missing task list is a usage error.

**Example**: Illustrative. Passes: 5 tasks covering requirements 1 to 4, each with tests and a level. Does not pass: requirement 4 has no task.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-057, BR-058.

#### BR-057 - Warnings on the task list

**What the rule says**: The tasks check warns about: no quick-check or mutation-check row; a fast-tests command that runs the whole test suite or turns off reuse of test results; a task location that names several files; a file marked as existing that does not exist or is ambiguous; a task with no tests; a diagram that cannot be read; no specification next to the task list.

**Why it exists**: Inferred: these are signs of a task list that will make the building stage slow or unreliable.

**When it applies**: At the end of the Tasks stage.

**What happens when it is not met**: A warning is shown; in strict mode it is an error.

**Example**: Illustrative. Passes: every task names one file and has tests. Does not pass (warning): a task states "no tests".

**Status**: In force; checked automatically by the system.

**Related rules**: BR-056.

#### BR-058 - Building starts only on approved tasks and approvals before them

**What the rule says**: Execute starts only when the task list is approved (status Approved, In Progress or Done, with the approver, the date and a valid approval value). The same check re-runs the specification approval and, when the Plan ran, the plan approval.

**Why it exists**: Inferred: building must rest on the whole chain of approvals, not only the last one.

**When it applies**: At the entry of Execute.

**What happens when it is not met**: The check fails and Execute does not start.

**Example**: Illustrative. Passes: tasks approved by Maria, specification approved, Plan skipped with confirmation. Does not pass: tasks approved but the specification approval missing.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-053 to BR-055.

#### BR-059 - Tasks are reconciled with the history when resuming

**What the rule says**: When resuming, the system lists each task, whether it is done, its commit identifier and whether that commit is in the branch's history, plus the commits since the task list was created (up to 500) that no task records. It fails on: a done task without a commit; a commit not in the history; a commit recorded on a task not done; an unrecorded commit touching files of a task still without a commit. Fix commits made during Validation count as recorded.

**Why it exists**: Inferred: a session may drop between a commit and its record; the real history must be matched before going on.

**When it applies**: When a feature is resumed.

**What happens when it is not met**: The check fails as out of sync; outside a Git repository or with no tasks it is a usage error.

**Example**: Illustrative. Passes: tasks 1 to 4 done, each commit in the history. Does not pass: task 3 marked done with no commit.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-031.

### Checks while building: tests, commits and completion

#### BR-060 - Check levels and their time limits

**What the rule says**: Quality checks run at five levels: quick check, fast tests, full tests, full build and mutation check. Their default time limits are 15, 15, 30, 45 and 15 minutes. The limit can be changed when the check is started or by an environment setting; 0 means no limit. A check that runs over its limit is stopped, together with everything it started, and fails as timed out.

**Why it exists**: Inferred: a hung test run must not freeze the whole flow.

**When it applies**: Every time a quality check runs.

**What happens when it is not met**: The check fails.

**Example**: Illustrative. Passes: a full-tests run that takes 22 minutes (limit 30). Does not pass: a full build still running at 46 minutes is stopped and fails.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-063, BR-064.

#### BR-061 - The number of tests never drops

**What the rule says**: The number of tests in a run is compared with the highest number previously recorded at the same level. A drop fails the check, even when all tests passed. Giving a reason for the drop records the reason and resets the reference number. This comparison does not apply to the quick check, to the mutation check, or to runs on a slice of the tests.

**Why it exists**: Inferred: deleting or skipping tests is the easiest way to make a red check green, so it must be visible and justified.

**When it applies**: At every fast-tests, full-tests and full-build run.

**What happens when it is not met**: The check fails, and the run is recorded anyway.

**Example**: Illustrative. Passes: the highest full-tests count was 120 and this run has 123. Does not pass: this run has 118 tests, all passing - it fails unless a reason is given.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-021, BR-070.

#### BR-062 - A passing check is not repeated on unchanged code

**What the rule says**: A pass already recorded for exactly the same state of the code (the latest commit plus any local changes), at the same level with the same command, is reused; so is a full-build pass for any lower level. A reused record is written and the check passes. This never applies to the mutation check, and a fresh run can be forced.

**Why it exists**: It avoids rework: running the same check on the same code again would give the same answer.

**When it applies**: Every time a quality check is started.

**What happens when it is not met**: Not applicable: the check simply runs.

**Example**: Illustrative. Passes: fast tests passed, nothing changed, the same check is asked again - the earlier pass is reused. Does not pass (not reused): one file changed since the pass, so the check runs again.

**Status**: In force; checked automatically by the system.

#### BR-063 - Where check commands come from

**What the rule says**: The command of each check level comes from the check table of the task list. Without a quick-check row, the quick check falls back to the full build and is recorded as a full build. A missing table or level is a usage error. The mutation check needs the list of tests when its command uses them; its outcome is that of the command and is not a pass or fail verdict of the flow.

**Why it exists**: Inferred: each project defines its own commands once, and every check uses them consistently.

**When it applies**: Every time a quality check is started.

**What happens when it is not met**: The check is refused as a usage error.

**Example**: Illustrative. Passes: the task list has rows for all levels and the fast tests run its command. Does not pass: the task list has no check table - usage error.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-025, BR-056.

#### BR-064 - How often each check level runs

**What the rule says**: Each task runs its own check (fast or full tests on the changed files, or the quick check). Each phase of tasks ends with the quick check. The full build runs once, in the Verifier.

**Why it exists**: Inferred: to keep each task fast while still building and testing everything once before the feature is closed.

**When it applies**: During Execute and the Verifier.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: 6 tasks in 2 phases: 6 task checks, 2 quick checks, 1 full build. Does not pass: a full build after every task.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-060.

#### BR-065 - Line endings

**What the rule says**: Each line of a text file ends with an invisible marker that differs between Windows and Linux. The expected marker of a changed file comes from the repository's own rules, otherwise from the file's version in the latest commit, otherwise from the project's editor settings or from what most files of the same kind use; with no reference at all, only a file that mixes both is wrong. Before a check, wrong markers in changed files are corrected; a file that cannot be corrected fails the check. When committing, a file with the wrong marker is refused.

**Why it exists**: Inferred: wrong line endings make every line look changed and hide the real change from reviewers.

**When it applies**: Before every quality check and at every commit.

**What happens when it is not met**: The check fails for line endings, or the commit is refused.

**Example**: Illustrative. Passes: a file written with Windows endings in a Linux-style repository is corrected before the check. Does not pass: a file with the wrong ending is staged for commit - refused.

**Status**: In force; checked automatically by the system.

#### BR-066 - The commit message format

**What the rule says**: The first line of a commit message has a type, optionally a scope in brackets, an optional exclamation mark for a breaking change, a colon and a description. The type is one of eleven (new feature, fix, refactoring, documentation, tests, style, performance, build, continuous integration, chore, revert), written with its short English name. The description is not empty, starts in lowercase and has no final full stop. An exclamation mark requires a closing note that explains the breaking change. A first line over 72 characters gives a warning.

**Why it exists**: Inferred: a standard format lets people and tools read the history and build release notes.

**When it applies**: At every commit.

**What happens when it is not met**: The commit is refused.

**Example**: Illustrative. Passes: "fix(cart): keep the discount after a refresh". Does not pass: "Fixed the cart." - no type, capital letter and final full stop.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-022, BR-067.

#### BR-067 - Commits mention neither tasks nor specifications

**What the rule says**: A commit message is refused when it contains: closing notes naming a task, specification or requirement (in English or Portuguese); a task number; a test scenario, clarification item or design decision number; the name of a flow document (such as the specification or the task list); or the marker of a deviation from the specification. Any other code-like identifier gives a warning, except common acronyms of standards and encodings.

**Why it exists**: Inferred: the project history must stand on its own, readable by people who never see the flow's documents.

**When it applies**: At every commit.

**What happens when it is not met**: The commit is refused (other identifiers only warn).

**Example**: Illustrative. Passes: "feat(orders): refuse duplicate orders". Does not pass: "feat(orders): refuse duplicates (task 3 of the spec)".

**Status**: In force; checked automatically by the system.

**Related rules**: BR-068, BR-071.

#### BR-068 - The card reference in the commit

**What the rule says**: When the feature came from a Jira card, each commit carries a closing reference line with that card's key. The card key is the only reference allowed.

**Why it exists**: Inferred: it links each change to its card in Jira without exposing internal flow numbers.

**When it applies**: At every commit of a feature that came from a card.

**What happens when it is not met**: The commit is refused when the reference is missing or names another key.

**Example**: Illustrative. Passes: a commit of card 42 of the SHOP project carries the reference to that card. Does not pass: the commit references card 43.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-008, BR-067.

#### BR-069 - Messages written by Git itself pass

**What the rule says**: When the commit check is installed inside Git, messages that Git writes itself (merges, reverts, fix-up and squash markers, amendments) pass without any check.

**Why it exists**: So that native Git operations are not blocked.

**When it applies**: At every commit, when the check is installed inside Git.

**What happens when it is not met**: Not applicable.

**Example**: Illustrative. Passes: a merge with Git's own "Merge branch ..." message. Does not pass: there is no failing case; a hand-written message starting with "Merged" is checked normally.

**Status**: In force; checked automatically by the system.

#### BR-070 - The completion check

**What the rule says**: Execute closes only when: every task is ticked; the verification report exists with a verdict of pass; there is no failure mark or gap; at least one mutation was tried and none survived; no test failed; every piece of evidence cites a real file and line whose line (or the two around it) holds a test assertion; the range of changes ends at the latest commit; every task's commit is in that range; the last recorded check passed with no unexplained drop in tests; nothing is left uncommitted.

**Why it exists**: Inferred: Validation and the push must only start on work that is complete, verified and saved.

**When it applies**: At the end of Execute, and again at the start of Validation.

**What happens when it is not met**: The check fails and Validation does not start.

**Example**: Illustrative. Passes: 6 tasks ticked, verdict pass, 3 mutations caught, clean working copy. Does not pass: one file changed after the last commit.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-024, BR-025, BR-041, BR-071.

#### BR-071 - Warnings at completion

**What the rule says**: The completion check warns about: a commit in the range that no task records; a commit message citing the task or the specification; a missing record of checks, or a last record that is not a full build; a Verifier signal with no lesson recorded for the feature; a working folder that is not a Git repository.

**Why it exists**: Inferred: these are signs of untracked work or of learning that was not captured.

**When it applies**: At the end of Execute.

**What happens when it is not met**: A warning is shown; the work may continue.

**Example**: Illustrative. Passes: every commit belongs to a task and the last check was a full build. Does not pass (warning): the Verifier found a gap and no lesson was recorded.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-070, BR-085.

### Checks at the end: validation, push and delivery documents

#### BR-072 - The validation check

**What the rule says**: The check first re-runs the completion check (a real Verifier pass at the latest commit). The final validation report then needs: valid dates; a verdict of Approved (Rejected or no verdict fails); a range of changes ending at the latest commit; its five sections; at least one business item; no item Not met or Partial; every Met item with evidence in a real file and line; at least one round and at most 5; a findings line per round; a last round with no High or Medium finding; every finding resolved - fixed with a commit, or, for a High one, discarded only as "approved by the user"; fix commits inside the range. More than 5 rounds, or a last round with High or Medium, only warn when the person's decision is recorded. Warnings: an out-of-scope item that does not say where it was agreed; findings without a lesson.

**Why it exists**: Inferred: only a feature that meets the business and passed review may leave the developer's machine.

**When it applies**: At the end of Validation, before the push.

**What happens when it is not met**: The check fails; neither the push nor Delivery starts.

**Example**: Illustrative. Passes: verdict Approved, 2 rounds, the last clean, 4 business items Met with evidence. Does not pass: one business item Partial.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-026, BR-070, BR-073.

#### BR-073 - The push happens only after Validation, and never forced

**What the rule says**: The push first re-runs the validation check; if it fails, the push is blocked. The work must be on a branch with nothing uncommitted. With no remote repository there is nothing to push (not an error). A protected branch - main, master, develop, development, any release or hotfix branch, or the remote's default branch - is not pushed unless authorised. With nothing new, the branch is reported up to date. Otherwise the commits go to the remote branch of the same name, never forced and never after pulling or rewriting history. A failure is reported as rejected. The push has a time limit of 3 minutes.

**Why it exists**: Inferred: the automatic push must never overwrite other people's work or reach a shared branch without consent.

**When it applies**: At the close of Validation, in the full and compact flows and the unattended flow.

**What happens when it is not met**: A protected branch or a rejected push stops the flow and asks the person.

**Example**: Illustrative. Passes: the feature branch for the discount screen is pushed. Does not pass: the work is on main - stopped as protected.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-023, BR-107.

#### BR-074 - The delivery check follows the selection

**What the rule says**: The delivery check accepts a selection of the pull request text, the QA test document, the decisions document, several of them, all (the default) or none. Only the selected documents are required. The validation check, and through it the completion check, always runs first, even when none is selected.

**Why it exists**: Inferred: the person chooses what to deliver, but nothing is delivered on top of an unvalidated feature.

**When it applies**: At the Delivery stage.

**What happens when it is not met**: The delivery check fails.

**Example**: Illustrative. Passes: selection "decisions only" and a valid decisions document. Does not pass: selection "all" with no QA test document.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-027, BR-072.

#### BR-075 - The pull request text

**What the rule says**: Every delivery document needs valid dates and its mandatory sections filled. The pull request text also needs: a title in the standard commit format; a table of changed files that matches the real changes (a missing file is an error, an extra one a warning); the range of commits; a title marked as a breaking change cannot say "breaking changes: none"; the sections that were dropped from the template ("How to review", "Checklist") are refused; no reference to flow documents, tools or internal numbers.

**Why it exists**: Inferred: reviewers on GitHub must get an accurate, self-contained description of the change.

**When it applies**: At Delivery, when the pull request text is selected.

**What happens when it is not met**: The delivery check fails.

**Example**: Illustrative. Passes: a title "feat(cart): free shipping above a threshold" and a table listing the 3 changed files. Does not pass: one changed file missing from the table.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-066.

#### BR-076 - The QA test document

**What the rule says**: The QA test document needs the sections business rules, changed interface entry points and execution guide; a header naming the interface; numbered, unique test scenarios, each with the expected behaviour, the steps and the expected result. For a web interface it also needs the base address and, per entry point, an example request and an example response written out in full, plus the method and address in each scenario. Its coverage table has at least as many rows as the specification has requirements and cites only existing scenarios. No references to the flow.

**Why it exists**: Inferred: testers must be able to run every scenario without asking the developer.

**When it applies**: At Delivery, when the QA test document is selected.

**What happens when it is not met**: The delivery check fails.

**Example**: Illustrative. Passes: 5 requirements and a coverage table of 5 rows pointing to 6 scenarios. Does not pass: a coverage table of 4 rows for 5 requirements.

**Status**: In force; checked automatically by the system.

#### BR-077 - The decisions document

**What the rule says**: The decisions document has two sections - decisions taken for lack of information, and questions about how the flow runs - each filled or marked "N/A because". Its tables give the context, question, options, recommendation and decision, all filled. Each section has at least as many rows as questions of that kind recorded in the decisions log. No references to the flow.

**Why it exists**: Inferred: reviewers must see every choice made during the feature, not a selection of them.

**When it applies**: At Delivery, when the decisions document is selected.

**What happens when it is not met**: The delivery check fails.

**Example**: Illustrative. Passes: 3 gap questions logged and 3 rows in the first section. Does not pass: 3 logged and 2 rows.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-028, BR-084.

### Lessons learned and the decisions log

#### BR-078 - A lesson must be grounded in evidence

**What the rule says**: A lesson needs: a signal from a closed list (an acceptance criterion without coverage, a mutation the tests missed, an imprecise specification, a deviation from the specification, a failed check, a review finding, a business gap); the feature it came from; a source (a file and line, a criterion or a mutation); and a text of at least 12 characters.

**Why it exists**: Without a signal and a source, it is "an opinion, not a lesson".

**When it applies**: Whenever a lesson is added.

**What happens when it is not met**: The lesson is refused.

**Example**: Illustrative. Passes: signal "failed check", feature "discount screen", source "criterion 3", text "State the rounding rule of every percentage". Does not pass: a lesson with the text "be careful" and no source.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-079, BR-085.

#### BR-079 - A lesson is confirmed when it recurs

**What the rule says**: The recurrence of a lesson is the number of different features that raised it. A new lesson starts as a candidate with recurrence 1. A candidate becomes confirmed when its recurrence reaches the promotion threshold (2 by default).

**Why it exists**: Inferred: a problem seen in two different features is a pattern; one seen once may be a one-off.

**When it applies**: Whenever a lesson is added or raised again.

**What happens when it is not met**: Not applicable: the lesson simply stays a candidate.

**Example**: Illustrative. Passes: the same lesson is raised by the discount feature and by the shipping feature - confirmed. Does not pass: raised twice by the same feature - recurrence stays 1, still a candidate.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-032, BR-080.

#### BR-080 - Unconfirmed candidates expire

**What the rule says**: A candidate below the promotion threshold whose last sighting is older than the window (45 days by default) is dropped. This happens automatically every time lessons are added or listed.

**Why it exists**: Inferred: a lesson that never recurs is not worth keeping as guidance.

**When it applies**: Every time lessons are added or listed.

**What happens when it is not met**: Not applicable: the clean-up is automatic.

**Example**: Illustrative. Passes (kept): a candidate last seen 30 days ago. Does not pass (dropped): a candidate last seen 50 days ago.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-079.

#### BR-081 - Harmful lessons are put in quarantine

**What the rule says**: Each time applying a lesson turns out to be wrong, its harmful count grows by one. When it reaches the quarantine threshold (2 by default), the lesson is quarantined: it is ignored as guidance but kept for review.

**Why it exists**: Inferred: a lesson that leads the work astray must stop influencing new features.

**When it applies**: Whenever a lesson is reported as harmful.

**What happens when it is not met**: Not applicable: the quarantine is automatic.

**Example**: Illustrative. Passes (still used): a lesson reported harmful once. Does not pass (quarantined): a lesson reported harmful twice.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-032.

#### BR-082 - Duplicate lessons are merged only on a strong answer

**What the rule says**: When a duplicate check is requested, the decision service may say that an existing lesson (not quarantined, the same signal preferred) says the same thing. The two are merged only when the service's answer is strong enough to follow (threshold 0.80 by default). With a weaker answer, or in record-only mode, the lesson is recorded as new with a warning. If the service is unavailable, the lesson is recorded as new.

**Why it exists**: Inferred: merging the wrong lessons would lose knowledge, so it happens only with high confidence.

**When it applies**: When a lesson is added with a duplicate check.

**What happens when it is not met**: Not applicable: the lesson is recorded as new instead.

**Example**: Illustrative. Passes: confidence 0.86 that the new lesson repeats an existing one - merged. Does not pass: confidence 0.62 - recorded as new, with a warning.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-130, BR-131.

#### BR-083 - Only the system edits the lessons

**What the rule says**: The lessons are kept in one master record, and the readable lessons page is produced from it. Both are changed only through the system; changes made by hand are overwritten at the next update.

**Why it exists**: Inferred: a single source keeps counts, states and dates consistent.

**When it applies**: Whenever lessons are written.

**What happens when it is not met**: Hand edits are lost.

**Example**: Illustrative. Passes: a lesson is added through the system and appears on the page. Does not pass: someone rewrites a lesson on the page by hand - the change disappears at the next update.

**Status**: In force; checked automatically by the system.

#### BR-084 - What a decisions log entry holds

**What the rule says**: An entry needs the context, the question and the decision; a kind (gap or flow); who decided (the user, which is the default, an assumption, or the automatic mode; Portuguese names accepted); and a sequential number. The same question in the same stage updates the existing entry instead of adding a copy. There is one log per feature, not versioned, spanning all sessions. It never holds a secret, token or personal data.

**Why it exists**: Inferred: the log is the trace of who decided what, and it feeds the decisions document.

**When it applies**: Whenever a question or assumption is recorded.

**What happens when it is not met**: An entry with a missing field is refused.

**Example**: Illustrative. Passes: context "duplicate orders", question "refuse or merge?", decision "refuse", kind gap, decided by the user. Does not pass: an entry with no decision.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-028, BR-077.

#### BR-085 - Verification problems become lessons

**What the rule says**: After each Verifier verdict, the assistant turns its signals into lessons. Each High or Medium Validation finding, and each partial or unmet business item, also becomes a lesson.

**Why it exists**: Inferred: so that the next features avoid the same problems.

**When it applies**: After every Verifier verdict and every Validation round.

**What happens when it is not met**: The rule relies on the assistant; the completion and validation checks only warn when the feature has no lesson.

**Example**: Illustrative. Passes: the Verifier found a mutation that survived; a lesson is added. Does not pass: a High finding is fixed and no lesson is recorded.

**Status**: In force; an instruction to the assistant, not checked automatically (only warnings).

**Related rules**: BR-071, BR-078.

### Documenting a whole system

#### BR-086 - Documentation lives outside the code repository

**What the rule says**: System documents are written in the documentation folder, never in the code repository. Writers write only the document they were given for the run and its images folder. An optional copy into the repository is made by the system and never committed.

**Why it exists**: Inferred: documentation has its own life cycle and approvals and must not mix with code changes.

**When it applies**: Whenever a system document is written or copied.

**What happens when it is not met**: The system always gives the right place; a writer that writes elsewhere is not detected.

**Example**: Illustrative. Passes: the domain document is written in the documentation folder of the project. Does not pass: a writer adds a document to the repository's own documentation folder.

**Status**: In force; partly checked automatically (the place is given by the system), partly an instruction to the assistant.

**Related rules**: BR-006.

#### BR-087 - One open documentation run per mode

**What the rule says**: Opening a documentation run resumes the run already open in that mode; a new run gets the highest number plus one. A run may be pinned to a given commit of the code, so that records, evidence and the check read the code as it was then. An open run pinned to one commit must be finished before a run is pinned to another.

**Why it exists**: Inferred: every document of a run must describe the same version of the code.

**When it applies**: When a documentation run is opened or pinned.

**What happens when it is not met**: The request is refused because the run is pinned to another commit.

**Example**: Illustrative. Passes: run 2 is open and pinned to last week's commit; the documenter resumes it. Does not pass: pinning run 2 to today's commit while it is still open on last week's.

**Status**: In force; checked automatically by the system.

#### BR-088 - Every fact about the current system cites the code

**What the rule says**: Every fact about the current system cites a file and line (or range of lines) of the repository. Each section that needs evidence has at least one citation or "N/A because". Every cited file and line must exist (in the pinned commit, when there is one). Inferences are marked as such; unknowns become open questions.

**Why it exists**: Inferred: documentation is only trustworthy when each statement can be checked against the code.

**When it applies**: In every technical document of the current system (this guide is the exception: it traces each fact to the rules catalog instead).

**What happens when it is not met**: The documentation check fails.

**Example**: Illustrative. Passes: "Orders over the limit are refused" with a citation to the line that refuses them. Does not pass: a citation to line 400 of a file that has 300 lines.

**Status**: In force; partly checked automatically (citations exist), partly an instruction to the assistant (mark inferences, list unknowns).

**Related rules**: BR-091.

#### BR-089 - The structure of every document

**What the rule says**: Each document needs a header with its package, mode, language and status; a title; every required section of the catalogue, in Portuguese or English (a suffix may be added); no fill-in placeholder and no empty section; diagram sections with an existing image or N/A; identifiers in the first column of tables made of a prefix of 2 to 4 letters and at least 3 digits, unique in the mode; links to local files that exist. A structure in the other language gives a warning.

**Why it exists**: Inferred: a fixed structure lets readers find content and lets the system trace identifiers across documents.

**When it applies**: Whenever a document is checked, before verification and approval.

**What happens when it is not met**: The documentation check fails.

**Example**: Illustrative. Passes: every section filled and every identifier unique. Does not pass: one section still holds its fill-in placeholder.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-090, BR-091.

#### BR-090 - Identifiers never change

**What the rule says**: Once published, an identifier (such as a rule number) is never renumbered or reused. A removed item keeps its row, marked as removed. The traceability between the current system and the target design is built from these identifiers.

**Why it exists**: Inferred: other documents, plans and people refer to these numbers; changing them would break every reference.

**When it applies**: Whenever a document is updated.

**What happens when it is not met**: The rule relies on the assistant; the check verifies that identifiers are unique, not that they stayed the same over time.

**Example**: Illustrative. Passes: rule 12 disappears from the code and its row stays, marked removed. Does not pass: the rules are renumbered after a deletion.

**Status**: In force; an instruction to the assistant, not checked automatically.

#### BR-091 - The plain-language guide

**What the rule says**: The business rules guide (this document) contains no code, file paths, file-and-line citations, field names, interface addresses or status codes. Each rule block carries every required label. Every rule of the Business rules catalog is explained, none is missing and none is added that the catalog does not define.

**Why it exists**: Inferred: business readers must understand every rule without technical knowledge, and nothing may be lost or invented in translation.

**When it applies**: Whenever this guide is checked.

**What happens when it is not met**: The documentation check fails.

**Example**: Illustrative. Passes: each of the 149 rules has one block with the six labels. Does not pass: a block that names a field of the code.

**Status**: In force; checked automatically by the system.

#### BR-092 - When a document is out of date

**What the rule says**: A document is out of date when: it was never stamped (recorded against the code); a file it cites changed or was removed; a category of code it covers changed since the stamp; a code file was added or removed (for the inventory); the code of a target service changed; or the document it builds on was affected or stamped after it.

**Why it exists**: Inferred: to refresh only the documents the code changes actually touched.

**When it applies**: When the documentation is synchronised after code changes.

**What happens when it is not met**: The document is listed in the update plan.

**Example**: Illustrative. Passes (current): no cited file changed since the stamp. Does not pass (out of date): a file cited by the data document was edited yesterday.

**Status**: In force; checked automatically by the system.

#### BR-093 - Only an existing document can be approved

**What the rule says**: Approving a documentation package requires its document to exist. Approval sets the status to approved and records the approver and the time.

**Why it exists**: Inferred: an approval must refer to something a person has read.

**When it applies**: At the approval stage of documentation.

**What happens when it is not met**: The approval is refused because the package has no document yet.

**Example**: Illustrative. Passes: the domain document exists and is approved by Ana at 10:30. Does not pass: approving the data document before it was written.

**Status**: In force; checked automatically by the system.

#### BR-094 - Only approved documents are published, and the destination is always asked

**What the rule says**: Only approved documents are published; drafts only on an explicit request. The destination (a local folder or Confluence, plus the base page for Confluence) is always asked, even in automatic mode.

**Why it exists**: Inferred: publishing makes documents visible to others, so it must be deliberate and go to the right place.

**When it applies**: At the publication stage.

**What happens when it is not met**: With nothing approved, the publication stops with "nothing to publish".

**Example**: Illustrative. Passes: 5 approved documents, the person chooses Confluence and its base page. Does not pass: all documents are still drafts and no explicit request was made.

**Status**: In force; partly checked automatically (approved only), partly an instruction to the assistant (asking the destination).

**Related rules**: BR-093, BR-095.

#### BR-095 - Reaching Jira and Confluence safely

**What the rule says**: Jira and Confluence are reached through the assistant tool's built-in Atlassian connector only when it answers and reaches the company's own site, compared at every run with the company's site address. Otherwise they are reached through Atlassian's web interface, with that company's e-mail and token. Never a connector on another site, never another company's credentials, never a token asked in the chat. With neither available, publishing to a local folder is offered.

**Why it exists**: Inferred: the built-in connector may be signed in to another client's site, so it is used only when it reaches the right one.

**When it applies**: Whenever Jira or Confluence is used by the development or documentation flows.

**What happens when it is not met**: The site check falls back to the web interface; publication through it uses only the company's own credentials.

**Example**: Illustrative. Passes: the connector reaches the company's site and is used. Does not pass: the connector is signed in to another client's site - it is not used.

**Status**: In force; partly checked automatically, partly an instruction to the assistant.

**Exceptions**: The unattended flow never uses the connector (BR-118).

**Related rules**: BR-011, BR-118.

#### BR-096 - Independent verification of the documentation

**What the rule says**: After the documentation check passes, an independent read-only verifier checks a sample of statements against the code. Fixes and re-checks are limited to 3 rounds, and the stage ends with no High finding.

**Why it exists**: Inferred: the structure check cannot tell whether a statement is true; a fresh reader can.

**When it applies**: At the verification stage of documentation.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: round 1 finds a wrong limit, it is fixed, round 2 is clean. Does not pass: a fourth round runs, or the stage ends with a High finding open.

**Status**: In force; an instruction to the assistant, not checked automatically.

#### BR-097 - Diagrams are images

**What the rule says**: Diagrams are image files kept in the package's images folder and shown from the document; a diagram drawn with text characters or written in a diagram language is never the only diagram.

**Why it exists**: Inferred: images display the same way in every reader, including Confluence.

**When it applies**: Whenever a document has a diagram section.

**What happens when it is not met**: The rule relies on the assistant; the check only verifies that a referenced image exists.

**Example**: Illustrative. Passes: the context map is an image in the images folder. Does not pass: the context map is drawn with dashes and arrows typed in the text.

**Status**: In force; an instruction to the assistant, not checked automatically.

#### BR-098 - Documentation and development stay independent

**What the rule says**: The documentation flow needs no development document, and the development flow needs no documentation. A divergence found while documenting becomes an offer to amend the Constitution through the development flow, never a direct edit.

**Why it exists**: Inferred: each flow can be used on its own, and the Constitution only changes with the developer's approval.

**When it applies**: During any documentation run.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the documenter finds that the architecture document lists an old version and offers an amendment. Does not pass: the documenter edits the architecture document directly.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-020.

#### BR-099 - Nothing in the code is left undocumented

**What the rule says**: When a coverage check is requested, the interface entry points, database tables and background jobs found in the code that no document of the current system mentions are reported. In strict mode they are errors.

**Why it exists**: Inferred: to make sure the documentation covers the whole system, not only the parts the writers noticed.

**When it applies**: At the verification stage of documentation.

**What happens when it is not met**: A warning is shown, or the check fails in strict mode.

**Example**: Illustrative. Passes: every background job of the code is named in some document. Does not pass: a nightly job is mentioned nowhere - reported.

**Status**: In force; checked automatically by the system.

### Unattended delivery of a card: planning and approval

#### BR-100 - Two segments: planning and development

**What the rule says**: The unattended flow has two segments. Planning: foundation (Constitution), specification and an optional plan. Development: approval, tasks, building, validation, push (done without the AI), delivery documents and the pull request (also without the AI). Each stage runs in a fresh session of the assistant tool.

**Why it exists**: Inferred: people take part where decisions are made (planning); development can then run on its own; a fresh session per stage keeps each stage focused.

**When it applies**: To every card in the unattended flow.

**What happens when it is not met**: Not applicable: the order is built into the flow.

**Example**: Illustrative. Passes: a card is planned on Monday, approved on Tuesday and developed on Tuesday night. Does not pass: there is no failing case; development cannot start before planning (BR-102).

**Status**: In force; checked automatically by the system.

**Related rules**: BR-101, BR-102.

#### BR-101 - People decide in planning; no one is asked during development

**What the rule says**: In planning, every doubt that is a real decision becomes a question to a person, never an assumption. In development, no stage change is asked; whatever would need a person stops the stage.

**Why it exists**: Inferred: all business decisions are taken by people before the unattended part, which then must not guess.

**When it applies**: In both segments of the unattended flow.

**What happens when it is not met**: The rule is given to the assistant tool; nothing checks it.

**Example**: Illustrative. Passes: during planning, "should cancelled orders be refunded automatically?" is asked in the chat thread. Does not pass: during development, the assistant assumes an answer to a product question and continues.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-119.

#### BR-102 - Stages must happen in order

**What the rule says**: A card can be approved or developed only when every planning stage is done. It can be reviewed only when every development stage is done. Resuming continues the segment that stopped.

**Why it exists**: Inferred: approval and development must rest on a complete plan; review must rest on a finished development.

**When it applies**: When a person or the automation asks to approve, develop, review or resume a card.

**What happens when it is not met**: The request is refused as a usage error.

**Example**: Illustrative. Passes: planning done, approval accepted. Does not pass: asking to approve while the specification stage is still waiting for an answer.

**Status**: In force; checked automatically by the system.

#### BR-103 - Who may approve a card

**What the rule says**: An approval records the approver and a reference to the OK message. The approver must be named and must be in the company's list of approvers (compared ignoring capitals and accents). An empty list approves nobody. The reference is required.

**Why it exists**: Inferred: unattended development must be authorised by a person the company trusts, with a trace of that authorisation.

**When it applies**: When a card is approved.

**What happens when it is not met**: The approval is refused.

**Example**: Illustrative. Passes: "Jose Lima" approves, the list has "José Lima", and the link to the chat message is given. Does not pass: a person not in the list approves, or no message reference is given.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-054, BR-104, BR-114.

#### BR-104 - When a card is ready to develop

**What the rule says**: Unattended development starts only when: the unattended flow is switched on for the company; a valid approval exists (BR-103); the card description has acceptance criteria (a section, a checklist or "given/when" scenarios); and the card is in the configured approved status in Jira, when one is configured. Once development has started, a later run re-checks only that the flow is still switched on for the company and that the approval is still valid; the acceptance criteria and the card's status are not checked again.

**Why it exists**: Inferred: unattended work must start only from an authorised card with testable criteria.

**When it applies**: At the start of the development segment.

**What happens when it is not met**: The card stays awaiting approval, with the stop reason "card not ready" and the list of missing conditions.

**Example**: Illustrative. Passes: approved by a listed approver, a checklist of 4 criteria, card in "Ready for development". Does not pass: approved, but the description has no acceptance criteria.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-013, BR-103.

### Unattended delivery of a card: running, stopping and reporting

#### BR-105 - The same quality checks as the interactive flow

**What the rule says**: After each stage, the unattended flow runs the same checks as the development flow: the Constitution check with the card, the specification and plan checks, the specification and plan approvals at the approval stage, the tasks approval, the completion check, the validation check, the push, the delivery check with all documents, and the opening of the pull request. The review stage has no check (its findings are checked for format instead); a fix stage runs the validation check.

**Why it exists**: Inferred: work done with no one watching must meet exactly the same bar as work done with a person.

**When it applies**: At the end of every stage of the unattended flow.

**What happens when it is not met**: A failed check makes the stage try again (BR-106).

**Example**: Illustrative. Passes: the tasks stage ends and the tasks check passes. Does not pass: the specification lacks a SHALL in one criterion - the check fails and the stage is retried.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-106, BR-111.

#### BR-106 - Each stage gets a limited number of attempts

**What the rule says**: A stage is retried until its check passes, up to the configured number of attempts (3 by default, at least 1). Each new attempt receives the output of the failed check as feedback. A mandatory stage that tries to skip itself is sent back.

**Why it exists**: Inferred: most failures are fixed with feedback, but endless retries would waste time and money.

**When it applies**: At every stage of the unattended flow.

**What happens when it is not met**: After the last attempt the card fails with the stop reason "check still failing".

**Example**: Illustrative. Passes: the building stage fails its check once and passes on the second attempt. Does not pass: three attempts, three failures - the card stops as failed.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-019, BR-105.

#### BR-107 - What happens when the push or the pull request fails

**What the rule says**: A refused push (protected branch or rejected) stops the card and waits for a person. A pull request that cannot be opened makes the card fail.

**Why it exists**: Inferred: a refused push usually needs a decision; a pull request that cannot be opened is a technical failure.

**When it applies**: At the push and pull request stages.

**What happens when it is not met**: The card waits for input with the reason "push protected", or fails with the reason "pull request not opened".

**Example**: Illustrative. Passes: the push to the card's branch is accepted and the pull request opens. Does not pass: the remote refuses the push - the card waits for a person.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-073, BR-117.

#### BR-108 - The states of a card

**What the rule says**: A card is in one of five states: running, waiting for an answer, awaiting approval, failed, or done. Each has its own outcome signal for the automation, plus separate signals for "no credential left" and for a usage or configuration error. Each stage reports back done, needs an answer (with its question) or failed. The last line of every run always states the card's state.

**Why it exists**: Inferred: the automation and the team chat must know exactly what to do next with each card.

**When it applies**: At the end of every run of a card.

**What happens when it is not met**: Not applicable: the states are fixed.

**Example**: Illustrative. Passes: a card stopped by a question ends in "waiting for an answer", and the question is posted. Does not pass: there is no failing case; a run that ends unexpectedly is reported as failed.

**Status**: In force; checked automatically by the system.

#### BR-109 - A guardrails fail is a question, never a block

**What the rule says**: After a stage's check passes, its result is reviewed against the company's guardrails (stages: foundation, specification, plan, tasks, building, validation, delivery and fix). A fail never blocks by itself: the card stops for a person. An answer starting with "proceed", "accept", "go on" or "continue" (or similar words such as "go ahead", and their Portuguese equivalents) accepts the result; any other answer is taken as the fix instruction.

**Why it exists**: Inferred: the company's rules may need a human judgement, so a person decides between accepting and fixing.

**When it applies**: At the end of every guarded stage.

**What happens when it is not met**: The card waits for an answer with the reason "guardrail fail".

**Example**: Illustrative. Passes: the answer "accept, the log line has no personal data" lets the card continue. Does not pass: the answer "remove the customer e-mail from the log" is taken as a fix and the stage runs again.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-037, BR-103.

#### BR-110 - Review rounds by agents

**What the rule says**: Review rounds run up to the configured maximum (3 by default, at least 1). The levels that block are, by default, High only (the possible levels are High, Medium and Low). A round with no blocking finding ends the review; otherwise the findings are fixed, pushed and reviewed again. At the limit, the card stops for a person, and each answer buys one more round. The flow never merges.

**Why it exists**: Inferred: automated review catches problems before the human reviewer, while the limit stops endless loops.

**When it applies**: After development, when the card's pull request is reviewed.

**What happens when it is not met**: The card waits for an answer with the reason "review rounds".

**Example**: Illustrative. Passes: round 1 has one High finding, it is fixed, round 2 has only Low findings - done. Does not pass: round 3 still has a High finding - a person is asked.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-111.

#### BR-111 - The format of review findings

**What the rule says**: A review returns a list of findings; an empty list is valid. Each finding has a level (High, Medium or Low), a file, a title and a detail; the line is a number or left empty.

**Why it exists**: Inferred: the fix stage and the people reading the chat need findings they can act on.

**When it applies**: At the end of every review round.

**What happens when it is not met**: The stage is sent back as invalid.

**Example**: Illustrative. Passes: one finding, level Medium, in the order screen, line 40, with a title and a detail. Does not pass: a finding with the level "Critical".

**Status**: In force; checked automatically by the system.

#### BR-112 - Every execution reports to the team chat

**What the rule says**: Planning, development, resuming, review and closing (and an answer that resumes a card) refuse to start when the company has no Slack configured. An offline option (no Slack, no Jira, no shared document storage) exists only for local tests.

**Why it exists**: Inferred: with no one at the keyboard, the team chat is where people see progress and answer questions.

**When it applies**: At the start of every unattended execution.

**What happens when it is not met**: The execution is refused as a usage error.

**Example**: Illustrative. Passes: the company has a Slack channel configured; the run posts its start and end. Does not pass: a company without Slack asks to plan a card.

**Status**: In force; partly checked automatically, partly an instruction to the assistant.

#### BR-113 - One run of a card at a time

**What the rule says**: A lock in the card's folder allows only one run of the card at a time.

**Why it exists**: Inferred: two runs on the same card would overwrite each other's documents and commits.

**When it applies**: At the start of every run of a card.

**What happens when it is not met**: The second run is refused: another run of this card is in progress.

**Example**: Illustrative. Passes: a card runs alone. Does not pass: a second run of the same card starts while the first is building.

**Status**: In force; checked automatically by the system.

#### BR-114 - Never act on a person's behalf

**What the rule says**: The assistant never records an approval and never answers a pending question for a person. The approver's name and reference are passed exactly as given. A refused approval is reported, never worked around.

**Why it exists**: Inferred: the value of an approval depends on it coming from the person.

**When it applies**: Whenever the assistant handles approvals or answers in the unattended flow.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: an approval is refused and the assistant reports it. Does not pass: the assistant retries the approval with another approver's name from the list.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-103.

#### BR-115 - The pool of assistant accounts

**What the rule says**: Each assistant tool has several accounts, used in order. An account serves one run at a time (the lock is visible to all runners). An account that reached its usage limit is set aside for a cooldown (1 hour by default). The pay-per-use key is the last option, used only when every account is at its limit; then the next tool in order is tried. A tool with no account configured runs with the machine's own login. A lock older than 6 hours is treated as abandoned. An account's credentials are never printed.

**Why it exists**: Inferred: to keep cards moving when one account hits its usage limit, using paid usage only as a last resort.

**When it applies**: At every stage that runs the assistant tool.

**What happens when it is not met**: With no account left, the card stops on the limit (BR-116).

**Example**: Illustrative. Passes: account 1 hit its limit at 14:00, so account 2 is used; account 1 is free again at 15:00. Does not pass: account 2 is already busy with another card, so it is not shared.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-116.

#### BR-116 - Usage limit and scheduled retry

**What the rule says**: When no account is left, the card fails with the reason "limit". A scheduled retry resumes the cards stopped by the limit, in order, and stops at the first one that still has no account available.

**Why it exists**: Inferred: usage limits are temporary, so cards are resumed later without anyone having to remember them.

**When it applies**: When every account is at its limit, and at each scheduled retry.

**What happens when it is not met**: The card stays failed on the limit; the retry stops.

**Example**: Illustrative. Passes: at the next retry an account is free and the card resumes where it stopped. Does not pass: at the retry all accounts are still at their limit - the retry stops at that card.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-115, BR-120.

#### BR-117 - The card's branch and its pull request

**What the rule says**: Development happens on the card's own branch (by default named after the card key with the "feature" prefix), created from the remote's default branch, never on a protected branch. The pull request is opened after Delivery with the pull request text, updated rather than duplicated, as a draft only when configured (not by default), and skipped when switched off. The flow never merges, approves or pushes there. The access token used is the company's, then the company's environment setting, then the build runner's generic token.

**Why it exists**: Inferred: each card's work stays isolated and the merge decision stays with people.

**When it applies**: At the start of development and after Delivery.

**What happens when it is not met**: The pull request cannot be opened when there are uncommitted changes, no token, an unsupported code host, no pull request text, or the branch was not pushed.

**Example**: Illustrative. Passes: the pull request of card 42 is opened; a later run updates the same pull request. Does not pass: the branch was never pushed - the pull request is not opened.

**Status**: In force; checked automatically by the system.

**Exceptions**: The fallback to the runner's generic token departs from the rule that credentials stay within a company (BR-011).

**Related rules**: BR-011, BR-107.

#### BR-118 - The unattended flow reaches Jira only through its web interface

**What the rule says**: The unattended flow reaches Jira with the company's token through Atlassian's web interface, never through the assistant tool's built-in connector, and the connector is never offered as a replacement for a missing token. The company must be named in every command.

**Why it exists**: Inferred: build runners have no signed-in connector, and the company's own token guarantees the right site.

**When it applies**: Whenever the unattended flow reads or updates a card.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the card is moved to "In progress" with the company's token. Does not pass: the token is missing and the assistant suggests using the connector instead.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-095.

#### BR-119 - The stop policy

**What the rule says**: Each reason to stop has a fixed outcome. A scope change, a product decision, an amendment or new dependency, or the absence of tests: wait for an answer. A secret needed: wait for an answer in planning, fail in development. Blast-radius and destructive actions are never done. An existing test that looks wrong is never edited. A High finding is never discarded. Delivery produces all documents. A card from another company fails. A root cause not found after 3 rounds of diagnosis fails.

**Why it exists**: Inferred: with no one watching, the outcome of every risky situation must be decided in advance.

**When it applies**: At every stage of the unattended flow.

**What happens when it is not met**: The rule is given to the assistant tool; nothing checks it.

**Example**: Illustrative. Passes: the building stage needs a new library, so the card stops and asks. Does not pass: the assistant adds the library and continues.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-101, BR-106.

#### BR-120 - Commands chained in the automation

**What the rule says**: In the GitHub automation job, an approval is followed by development and then review, and development is followed by review, each only when the previous step ended successfully.

**Why it exists**: Inferred: one approval in the chat can carry a card all the way to review without extra triggers.

**When it applies**: When the automation job runs an approval or a development.

**What happens when it is not met**: The chain stops at the first step that does not end successfully.

**Example**: Illustrative. Passes: approval accepted, development done, review starts. Does not pass: development stops waiting for an answer - review does not start.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-116.

#### BR-148 - Approvals and answers from the team chat

**What the rule says**: A message coming from the team chat is accepted only when it carries a valid signature of the chat service and is at most 5 minutes old. Only mentions of the bot in the configured channel, from a properly identified chat user, are handled. An "ok" or "approve" counts only when it comes from a chat user listed as an approver, and the link to that message becomes the reference of the approval. Any other mention in the card's thread is taken as an answer to the card's pending question.

**Why it exists**: Inferred: only genuine, recent messages from the right channel and the right people may approve or steer a card.

**When it applies**: Whenever someone writes to the bot in the team chat.

**What happens when it is not met**: A message with an invalid or old signature is rejected as unauthorised. A message from another channel, or from a user who cannot be identified, is ignored. A person who is not an approver gets a reply naming who can approve, and nothing is started.

**Example**: Illustrative. Passes: a listed approver writes "ok" in the card's thread; the approval is recorded with the link to that message. Does not pass: a planner who is not an approver writes "approve" - the reply names the approvers and the card is not approved.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-103, BR-109, BR-112.

#### BR-149 - The card's documents travel between build runners

**What the rule says**: When a shared store of feature documents is configured (and the run is not offline), the card's documents are fetched before every command and published after it. If another runner published first, the publication is merged on top of it and retried, up to 3 tries. The statistics folder, the card's run lock and the local account locks are never published.

**Why it exists**: Inferred: each command of a card may run on a different machine, so every machine must start from the latest documents without sharing machine-local files.

**When it applies**: Before and after every command of the unattended flow.

**What happens when it is not met**: A synchronisation failure (store unreachable, a conflict, or the 3 tries used up) stops the card as failed, with the reason "documents synchronisation".

**Example**: Illustrative. Passes: the first publication is refused because another runner published a second earlier; the second try succeeds. Does not pass: three tries are all refused - the card fails.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-113, BR-115.

### Sending a request to the right specialist

#### BR-121 - Limits when choosing specialists

**What the rule says**: The specialist named by the person always wins; if a needed specialist is missing, it is added, never swapped for the named one. Specialists outside the catalogue are never invented. The smallest number of specialists is used, and more than 4 needs the person's confirmation.

**Why it exists**: Inferred: the person's choice is respected, and fewer specialists mean less cost and less confusion.

**When it applies**: Whenever a request is sent to specialist assistants.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the person names the database specialist, and a security specialist is added alongside. Does not pass: 5 specialists are started without asking.

**Status**: In force; an instruction to the assistant, not checked automatically.

#### BR-122 - What goes to the development and documentation flows

**What the rule says**: The helpers used inside the flows cannot be chosen directly. Documenting a whole system goes to the documentation flow. A feature with specification, tasks and verification, or the delivery documents of a feature, go to the development flow. A technology specialist is never sent to change repository code without a quality check and a commit.

**Why it exists**: Inferred: code changes must always pass through the controls of a flow.

**When it applies**: Whenever a request is routed.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: "document the billing system" goes to the documentation flow. Does not pass: a specialist edits code directly with no check or commit.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-123.

#### BR-123 - Sorting a request into one of three lanes

**What the rule says**: A request takes one lane: Direct (the code does not change), Compact (every condition of BR-038 holds) or Full (everything else). The order is: does it change code (judged by the verb; a mixed request counts as changing code)? Then it is sized and the size confirmed with the code map; more than 3 files, or any compact condition failing, goes Full; in doubt, Full. An explicit command or a named specialist always wins.

**Why it exists**: Inferred: each request gets the lightest path that is still safe.

**When it applies**: When a request reaches the router without an explicit flow.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: "explain how invoices are numbered" goes Direct; "fix a typo in the invoice footer" (1 file) goes Compact. Does not pass: a change touching 5 files is sent to the compact flow.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-016, BR-038, BR-124.

#### BR-124 - The router consults the decision service first

**What the rule says**: Every request without a named specialist or command is first submitted to the decision service, before any file is read; one call per request. A "follow" answer sends the request as suggested; a "hint" breaks ties; "decide as usual", "record only" or an unavailable service mean the router continues as usual. A compact or full answer still has to pass the triage conditions.

**Why it exists**: Inferred: routine routing can be decided quickly and cheaply when the service is confident.

**When it applies**: At the start of every routed request, when the service is on.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the service suggests the full lane with confidence 0.80, and the request meets the full-lane conditions. Does not pass: the service suggests the compact lane for a change to a payment screen and the router follows it.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-123, BR-130, BR-131.

#### BR-125 - Jira comments in two steps

**What the rule says**: Specialists that write Jira comments return a draft and never publish in the same run. The complete comment is shown to the person and published only after an explicit "yes". A refusal ends without publishing.

**Why it exists**: Inferred: comments are visible to the whole team, so a person reviews them first.

**When it applies**: Whenever a specialist drafts a Jira comment.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the draft is shown, the person answers "yes", the comment is posted. Does not pass: the comment is posted before the person sees it.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-127.

#### BR-126 - The language of delegated work

**What the rule says**: Every request sent to a specialist carries the language: the company's, otherwise the general one, otherwise English. The person is never asked for a company just to know the language. Documents and comments follow that language; messages to the person follow the person's own language.

**Why it exists**: Inferred: documents must match the client's language, while the conversation follows the person.

**When it applies**: Whenever work is delegated.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: a Portuguese-language company gets a Jira comment in Portuguese while the person chats in English. Does not pass: the router asks the person to pick a company only to know the language.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-005.

#### BR-127 - Delegating does not authorise actions beyond the machine

**What the rule says**: Sending work to a specialist does not authorise a push, a deployment, a production change, rewriting history, or comments on a pull request or in Jira. Each needs the person's explicit authorisation, and the restriction is written into the specialist's instructions.

**Why it exists**: Inferred: delegating a task must not widen what the assistant is allowed to do.

**When it applies**: Whenever work is delegated.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: a specialist finishes a change and asks whether to push. Does not pass: the specialist pushes because "the task was delegated".

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-023, BR-125.

#### BR-128 - A summary always covers one company

**What the rule says**: The overall summary of features always covers one company, never all of them. With several companies configured, the person is asked which one. The summary starts no specialist and changes nothing.

**Why it exists**: Inferred: one client's figures must not be shown together with another's.

**When it applies**: When the person asks for the overall summary.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: with two companies, the person is asked and sees only the chosen company's features. Does not pass: a summary mixing both companies.

**Status**: In force; an instruction to the assistant, not checked automatically.

### The external decision service

#### BR-129 - The decision service never blocks the work

**What the rule says**: The decision service is available in a session only when the company has it switched on and has a key (the router uses the general settings). When it is off, has no key, has no network or returns an error, it is unavailable, and the flow decides exactly as it would without it. A switch in the environment turns it off.

**Why it exists**: Inferred: the service is an aid; the work must never depend on an outside service being reachable.

**When it applies**: Whenever the flow could consult the service.

**What happens when it is not met**: The service reports itself unavailable and the flow continues as usual.

**Example**: Illustrative. Passes: the network is down; the scope is decided by the usual questions. Does not pass: there is no failing case; an unavailable service never stops the work.

**Status**: In force; partly checked automatically (availability), partly an instruction to the assistant (continue as usual).

**Related rules**: BR-013, BR-130.

#### BR-130 - What to do with an answer of the service

**What the rule says**: In record-only mode the action is always "record only". Otherwise: a confidence at or above the "follow" threshold gives "follow"; at or above the "hint" threshold gives "hint"; below it gives "decide as usual". A decision with no thresholds gives "decide as usual". "Follow" means do what it says; "hint" is a suggestion the assistant may override; "decide as usual" ignores it; "record only" decides as usual and records whether the service agreed.

**Why it exists**: Inferred: the trust given to an answer must match its confidence, and new decisions are first observed before being trusted.

**When it applies**: Every time the service answers.

**What happens when it is not met**: Not applicable: the action is computed.

**Example**: Illustrative. With thresholds 0.60 and 0.35: confidence 0.72 gives "follow"; 0.50 gives "hint". Does not pass (not followed): 0.20 gives "decide as usual".

**Status**: In force; checked automatically by the system.

**Related rules**: BR-131.

#### BR-131 - The default confidence thresholds

**What the rule says**: Default "follow / hint" thresholds: sizing the scope 0.60 / 0.35; choosing a specialist 0.70 / 0.40; the hidden-dimension sweep, the sensitive-area check and the specification 0.60 / 0.35; skipping the plan and user acceptance testing 0.60 / 0.30; routing 0.70 / 0.45; merging duplicate lessons 0.80 / 0.50. Minimum confidence: lesson relevance 0.35, filtering items 0.20, specification criteria 0.50, task check 0.40. Each can be changed per decision in the settings.

**Why it exists**: Inferred: riskier decisions (routing, choosing a specialist, merging lessons) need more confidence before being followed.

**When it applies**: Every time an answer is turned into an action.

**What happens when it is not met**: Not applicable: these are defaults.

**Example**: Illustrative. Passes: a routing answer with confidence 0.71 is followed (threshold 0.70). Does not pass: a routing answer with confidence 0.65 is only a hint, although 0.65 would be followed for scope sizing.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-130.

#### BR-132 - The service's quality remarks are warnings

**What the rule says**: The service's remarks on the acceptance criteria and on the size of tasks are added as warnings to the specification and tasks checks. They become errors only in strict mode, never in record-only mode. When the service is unavailable, they are information only.

**Why it exists**: Inferred: an outside opinion may help, but must not block the work by default.

**When it applies**: In the specification and tasks checks, when the service is on.

**What happens when it is not met**: A warning is shown.

**Example**: Illustrative. Passes: the service says a criterion is vague; a warning appears and the check still passes. Does not pass: in strict mode, the same remark fails the check.

**Status**: In force; checked automatically by the system.

#### BR-133 - One call per decision; disagreements recorded

**What the rule says**: The service is consulted once per decision per stage (one combined call for the specification, one call for all the tasks). When the final choice differs from a "follow" or "hint" answer, the same question is sent again with the final choice and a one-line reason.

**Why it exists**: Inferred: to limit cost and to teach the service from the cases where people decided otherwise.

**When it applies**: Whenever the service is consulted in the development flow.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the service suggested Medium, the person chose Large, and the correction is sent with "touches three services". Does not pass: the service is asked three times about the same scope.

**Status**: In force; an instruction to the assistant, not checked automatically.

#### BR-134 - Only document text leaves the machine

**What the rule says**: Only text from the feature documents and the request is sent to the service; never source code, code changes, secrets or tokens. The service never writes anything. A company's key is never used in another company's work.

**Why it exists**: Inferred: the service is outside the company, so only the minimum, non-sensitive text may reach it.

**When it applies**: Every time the service is consulted.

**What happens when it is not met**: The key is chosen by the system; what text is sent relies on the assistant.

**Example**: Illustrative. Passes: the acceptance criteria are sent for review. Does not pass: a piece of source code is pasted into the request to the service.

**Status**: In force; partly checked automatically (the company's key), partly an instruction to the assistant (the content sent).

**Related rules**: BR-011, BR-013.

### Measuring executions

#### BR-135 - Statistics never get in the way

**What the rule says**: The statistics collector always ends successfully, shows nothing on screen and writes its own errors to an error log. It records numbers, stage names and the commands of the toolkit's own scripts; never the content of the conversation and never code. A switch in the environment turns collection off.

**Why it exists**: Inferred: measuring the work must never slow it down, break it or expose its content.

**When it applies**: At every event of the assistant tool while a flow runs.

**What happens when it is not met**: Not applicable: a failure in the collector is silently logged.

**Example**: Illustrative. Passes: the collector cannot write a file; the error goes to its log and the stage continues. Does not pass: there is no failing case; the collector never stops the work.

**Status**: In force; checked automatically by the system.

#### BR-136 - The typed request is stored with secrets masked

**What the rule says**: The request typed when a flow is called is stored with these replaced: private keys; login credentials sent in web requests; Atlassian, Anthropic, OpenAI, Stripe, GitHub, Slack, AWS and web session tokens; password-like assignments; passwords inside web addresses. The stored text is limited to 4,000 characters.

**Why it exists**: Inferred: the request is shown on the dashboard, so secrets typed by mistake must not be kept.

**When it applies**: When a flow is called.

**What happens when it is not met**: Not applicable: the masking is automatic.

**Example**: Illustrative. Passes: "deploy with password=abc123" is stored with the password masked. Does not pass (cut): a request of 5,000 characters is stored as its first 4,000.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-012.

#### BR-137 - How cost is computed

**What the rule says**: Cost is computed per AI model, in US dollars per million tokens, for four kinds of usage: input, output, writing to the re-used context store (at the 5-minute or the 1-hour price, according to the tokens reported as 1-hour) and reading from it. The price used is the most specific entry of the price table matching the model's name. A model with no price has an unknown cost. A local price file can override or add prices.

**Why it exists**: Inferred: to show the money cost of each stage, execution and feature.

**When it applies**: Whenever statistics are computed for a dashboard or summary.

**What happens when it is not met**: The cost of a model with no price is left empty.

**Example**: Illustrative. Passes: a priced model's usage gets a cost (see "Calculations explained"). Does not pass: a run made with a tool whose model has no price shows an empty cost.

**Status**: In force; checked automatically by the system.

#### BR-138 - Active time and waiting time

**What the rule says**: More than 20 minutes with no activity stops the active time. Waiting for the person for more than 30 minutes counts as a pause and is not counted. A background command with no end notice stops counting as work after 30 minutes. In each case the first 20 or 30 minutes of the gap still count; only the rest is left out.

**Why it exists**: Inferred: so that time figures reflect real work, not a forgotten session.

**When it applies**: Whenever the time of a stage or execution is computed.

**What happens when it is not met**: Not applicable: the time is computed.

**Example**: Illustrative. Passes: a question answered after 12 minutes counts 12 minutes of waiting. Does not pass (not counted in full): a question answered after 2 hours counts 30 minutes of waiting; the other 90 minutes are a pause.

**Status**: In force; checked automatically by the system.

#### BR-139 - Profiles of a flow

**What the rule says**: There are three profiles: full, compact and documentation. Compact marks the Constitution, Plan, Verifier and Delivery as not applicable and finishes at Validation. Documentation hides Specify and Plan. Full finishes at Delivery. The Verifier is shown inside Execute.

**Why it exists**: Inferred: the dashboard must show only the stages that exist for that kind of work.

**When it applies**: When an execution is shown on the dashboard.

**What happens when it is not met**: Not applicable.

**Example**: Illustrative. Passes: a compact execution is shown as finished right after Validation. Does not pass: there is no failing case; a compact execution never shows a Delivery stage as pending.

**Status**: In force; checked automatically by the system.

#### BR-140 - The history used for forecasts

**What the rule says**: Finished features are kept in a history of at most 200 entries, one per project and feature; finishing the same feature again replaces its entry.

**Why it exists**: Inferred: forecasts of how long the next stages will take are based on recent, de-duplicated history.

**When it applies**: When a feature finishes.

**What happens when it is not met**: Not applicable.

**Example**: Illustrative. Passes: the 150th finished feature is added. Does not pass (dropped): when the 201st feature is added, the oldest entry is dropped and 200 remain.

**Status**: In force; checked automatically by the system.

### Supporting tools: code map and output summariser

#### BR-141 - The code map locates, it never proves

**What the rule says**: Every answer of the code map states whether it is current or out of date, and whether it is exact or only a match by name. The real code is read before editing, before citing a file and line, when the answer is by name, out of date or empty (something missing from the map is not proof that it is missing from the code), and when the answer contradicts the Constitution. No quality check depends on the code map.

**Why it exists**: Absence from the map does not prove absence from the code; the map is a quick finder, not evidence.

**When it applies**: Whenever an assistant uses the code map.

**What happens when it is not met**: Each answer repeats the rule at its end; reading the real code relies on the assistant.

**Example**: Illustrative. Passes: the map says a screen is used in 3 places "by name", so the assistant opens the code to confirm. Does not pass: the map returns nothing and the assistant concludes the feature does not exist.

**Status**: In force; partly checked automatically (each answer carries its validity and confidence), partly an instruction to the assistant.

#### BR-142 - When the output summariser rewrites a command

**What the rule says**: The output summariser rewrites a command typed in the computer's command line (Bash or PowerShell) only when: it is switched on and installed; no part of the command starts with an excluded item (by default, the commands that show code differences or the content of a commit) or already uses the summariser; and the session's permission mode is not in the skip list (by default, the automatic permission mode). A switch in the environment turns it off. In every other case, and on any error, the command runs unchanged.

**Why it exists**: Inferred: to save assistant usage on long outputs without ever changing what the assistant must read in full.

**When it applies**: Before every command the assistant runs, when the summariser is switched on.

**What happens when it is not met**: Not applicable: the command simply runs without the summariser.

**Example**: Illustrative. Passes: a long listing of files is summarised. Does not pass (not rewritten): a command showing the differences of the code runs unchanged.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-143.

#### BR-143 - What never goes through the output summariser

**What the rule says**: The toolkit's own scripts, and any command whose output another script reads, never go through the output summariser. Its global installation, which would affect every session of the machine, is never used. No quality check depends on it.

**Why it exists**: Inferred: a summarised output could hide the exact text a check or script relies on.

**When it applies**: Whenever the summariser is switched on.

**What happens when it is not met**: The rule relies on the assistant.

**Example**: Illustrative. Passes: the completion check runs without the summariser. Does not pass: the summariser is installed globally for every session.

**Status**: In force; an instruction to the assistant, not checked automatically.

**Related rules**: BR-034, BR-142.

### Installing and releasing the toolkit

#### BR-144 - One version number everywhere

**What the rule says**: A single version record is the source of the toolkit's version. The plugin description (with a three-part number), the details and version lines of each skill, the read-me files and the change log sections are all written from it. A check fails when any of them differs, and the GitHub automation runs it on every push and pull request.

**Why it exists**: Inferred: users and installers must see the same version wherever they look.

**When it applies**: At every release, and on every push and pull request of the toolkit.

**What happens when it is not met**: The check fails and the automation reports a failure.

**Example**: Illustrative. Passes: the version record says 2.3.0 and every place shows 2.3.0. Does not pass: one read-me still shows 2.2.0.

**Status**: In force; checked automatically by the system.

#### BR-145 - Generated catalogues stay in sync

**What the rule says**: The catalogue and index of specialists are generated from each specialist's own description and are never edited by hand. The documentation index is generated too. The automation fails when either is out of date.

**Why it exists**: Inferred: a hand-edited catalogue drifts away from the real specialists.

**When it applies**: When a specialist or a document is added or changed, and on every push and pull request.

**What happens when it is not met**: The automation fails.

**Example**: Illustrative. Passes: a new specialist is added and the catalogue is regenerated. Does not pass: the catalogue is edited by hand and no longer matches.

**Status**: In force; partly checked automatically (the automation), partly an instruction to the assistant (never edit by hand).

#### BR-146 - Upgrading the settings never changes a value

**What the rule says**: The setup completes the settings with every property of the template that is missing, left empty, at every level and in every company. It never changes an existing value, keeps and lists unknown properties, and makes a backup of the file before its structure changes.

**Why it exists**: Inferred: an upgrade must never silently change how a company is configured.

**When it applies**: Whenever the setup runs on an existing settings file.

**What happens when it is not met**: Not applicable: the upgrade only adds.

**Example**: Illustrative. Passes: a new option for guardrails is added as empty to each company, and the old file is backed up. Does not pass: there is no failing case; a company's language set to Portuguese is never reset.

**Status**: In force; checked automatically by the system.

**Related rules**: BR-001, BR-013.

#### BR-147 - Test policy of the automation

**What the rule says**: The tests of the unattended flow must pass on Windows and on Linux. The whole test suite must pass on Windows; on Linux it runs without failing the job.

**Why it exists**: Inferred: the unattended flow must work on both systems where build runners may run, while the rest of the suite is not yet required to pass on Linux.

**When it applies**: On every automated test run of the toolkit.

**What happens when it is not met**: The automation fails on a required step.

**Example**: Illustrative. Passes: a Linux-only failure outside the unattended flow is reported but the job passes. Does not pass: an unattended-flow test fails on Linux - the job fails.

**Status**: In force; checked automatically by the system.

## Calculations explained

Jarvis computes no prices, interest or instalments for customers. It does compute sizes, ages, limits, confidence actions, time and cost. Each one is explained below, step by step, in the order the system computes it. All numbers are illustrative.

### Sizing a piece of work: lane and scope

Rules: BR-016, BR-038, BR-043, BR-123.

1. Does the request change code? This is judged from what the request asks; a request that mixes questions and changes counts as a change. If no, it takes the direct lane and no development flow starts.
2. If yes, the expected size is estimated and confirmed with the code map: number of files, number of logical changes, number of tasks.
3. The compact conditions are checked one by one: at most 3 files, one change in one sentence, 1 to 3 tasks, nothing new (component, service, interface family, integration, queue, external call, data migration), no sensitive area, no request for full documents, not an epic. All must hold for the compact lane; any failure, or any doubt, gives the full lane.
4. In the full lane, the scope is announced after the Constitution: Small (up to 3 files, 1 to 3 tasks), Medium (fewer than 10 tasks), Large (several components) or Complex (ambiguity or a new domain), and the person confirms.
5. During compact work, a fourth file, anything new or sensitive, or a task failing its check 3 times moves the work to the full flow.

Worked example: "show the delivery date on the order summary" touches 2 files, is one sentence, needs 2 tasks and adds nothing new or sensitive - compact lane. During building, a third file and then a fourth file are needed: at the fourth file the compact work stops and the full flow is offered. In the full flow the feature needs 5 tasks in one component, so it is sized Medium.

### Freshness of the foundation documents

Rules: BR-044, BR-045.

1. If a foundation document is missing, it is created.
2. Its age is the number of days since its last update date. Over 45 days, it is updated.
3. If the code it describes has changed since it was recorded, the system checks how long ago the document was last updated: within 4 days it is kept (grace period); after 4 days it is updated.
4. Otherwise it is kept.

Worked example (today is 20 March): the guidelines were updated on 1 February - 47 days, more than 45: update. The architecture document was updated on 18 March and the code changed since - 2 days, within the grace period: keep. The business document was updated on 10 March and the code changed since - 10 days, past the grace period: update. When resuming paused work, an old date or changed code only produces a warning.

### Execution numbers and document versions

Rules: BR-009, BR-010.

1. Take the highest execution number recorded for the feature.
2. Take the highest version number of any document of the feature in the folder (a document without a number counts as version 0).
3. The new execution number is one more than the larger of the two.
4. Each document written by this execution is a copy of its latest version, saved with the new number.

Worked example: recorded executions 1 to 3; the folder holds a specification version 4. The larger is 4, so the new execution is 5, and it writes specification version 5 as a copy of version 4.

### Time limits, test counts and reuse of quality checks

Rules: BR-060, BR-061, BR-062, BR-073, BR-115.

1. Each check level has a time limit: quick check 15 minutes, fast tests 15, full tests 30, full build 45, mutation check 15. A check still running at its limit is stopped and fails. The automatic push has a limit of 3 minutes.
2. Before running, the system looks for a pass already recorded for exactly the same code at the same level with the same command (or a full-build pass, which covers every lower level). If found, it is reused and no tests run.
3. After a fast-tests, full-tests or full-build run, the number of tests is compared with the highest number ever recorded at that level. Fewer tests fail the check, even if all passed, unless a reason is given, which becomes the new reference.

Worked example: full tests previously peaked at 120 tests. Today they run in 22 minutes (under the 30-minute limit), all pass, but there are 118 tests: the check fails. The developer restores the 2 deleted tests; 120 tests pass. Asked again without any change to the code, the check reuses that pass instantly.

### Limits on rounds and attempts

Rules: BR-019, BR-024, BR-026, BR-042, BR-043, BR-096, BR-106, BR-110, BR-119, BR-149.

| Where | Limit | What happens at the limit |
| --- | --- | --- |
| A failing quality check in the interactive flows | 3 attempts | The person is asked, even in automatic mode |
| The Verifier's fix-and-verify cycle | 3 iterations | The person is asked |
| Validation, full flow | 5 rounds | The person chooses: a sixth round, a manual adjustment, or the risk accepted on record |
| Validation, compact flow | 2 rounds | The person is asked, even in automatic mode |
| Documentation verification | 3 rounds | The stage must end with no High finding |
| A stage of the unattended flow | 3 attempts by default (at least 1) | The card fails |
| Diagnosis of a root cause, unattended flow | 3 iterations | The card fails |
| Agent review of a pull request | 3 rounds by default (at least 1) | A person is asked; each answer allows one more round |
| Publishing a card's documents between machines | 3 tries | The card fails |

Worked example (agent review, limit 3): round 1 finds 2 High problems, they are fixed and pushed; round 2 finds 1 High; round 3 still finds 1 High. The card stops for a person. The person answers "try once more", which allows round 4; round 4 has only Low findings, so the review ends.

### Lessons: promotion, expiry and quarantine

Rules: BR-079, BR-080, BR-081.

1. A new lesson is a candidate with recurrence 1.
2. Each time a different feature raises the same lesson, recurrence grows by 1. At 2 (the default threshold), the lesson is confirmed.
3. At every addition or listing, a candidate last seen more than 45 days ago is dropped.
4. Each time a lesson is reported harmful, its harmful count grows by 1. At 2, it is quarantined and no longer used.

Worked example: a lesson is raised by the discount feature on 1 March (candidate, recurrence 1). The shipping feature raises it on 20 March (recurrence 2): confirmed. It is later reported harmful on 5 May and again on 12 May: quarantined. A different candidate, last seen on 1 March, is dropped at the first listing after 15 April (more than 45 days later).

### What to do with an answer of the decision service

Rules: BR-082, BR-124, BR-130, BR-131.

1. If the service is in record-only mode, the action is "record only".
2. If the decision has no thresholds, the action is "decide as usual".
3. If the confidence is at or above the "follow" threshold, the action is "follow".
4. Otherwise, if it is at or above the "hint" threshold, the action is "hint".
5. Otherwise, the action is "decide as usual".

Worked example (routing, thresholds 0.70 and 0.45): confidence 0.70 gives "follow" (at the threshold counts); 0.69 gives "hint"; 0.44 gives "decide as usual". For merging duplicate lessons (0.80): confidence 0.79 does not merge; the lesson is recorded as new with a warning.

### The pool of assistant accounts and the scheduled retry

Rules: BR-115, BR-116, BR-120.

1. The accounts of the first tool are tried in order; an account busy with another run is skipped.
2. An account that hit its usage limit is set aside for 1 hour.
3. When every account is at its limit, the pay-per-use key is used; when that is exhausted too, the next tool is tried.
4. With nothing left, the card fails on "limit".
5. A scheduled retry runs twice an hour (at 17 and 47 minutes past the hour) and resumes cards stopped on the limit, in order, stopping at the first that still finds no account.
6. A lock held for more than 6 hours is treated as abandoned.

Worked example: account A hits its limit at 14:05 and is set aside until 15:05; account B is busy with another card; the pay-per-use key is exhausted; no second tool is configured. The card fails on "limit". The retry at 14:17 and at 14:47 still finds nothing and stops at this card. At 15:17, account A is available again and the card resumes.

### Active time and waiting time

Rule: BR-138.

1. The session is split into stretches between two signals of activity.
2. A stretch where the assistant is working counts as active time, but at most 20 minutes of it; a longer silence means the session stopped.
3. A stretch where the assistant waits for the person counts as waiting time, but at most 30 minutes of it; the rest is a pause and does not count.
4. A background command with no end notice counts as work for at most 30 minutes.

Worked example: the assistant works for 10 minutes, asks a question, the person answers after 12 minutes, the assistant works for 8 minutes, asks again, and the person answers after 2 hours. Active time: 10 + 8 = 18 minutes. Waiting time: 12 + 30 = 42 minutes. The remaining 90 minutes of the second wait are a pause.

### Cost of an execution

Rule: BR-137.

1. The model's name is matched to the most specific entry of the price table (an entry for a model version wins over an entry for the model family). With no match, the cost is unknown.
2. Each price is in US dollars per million tokens.
3. Input cost = input tokens × input price ÷ 1,000,000.
4. Output cost = output tokens × output price ÷ 1,000,000.
5. Context-store writing cost: the tokens reported as kept for 1 hour are charged at the 1-hour price; all other written tokens at the 5-minute price.
6. Context-store reading cost = read tokens × reading price ÷ 1,000,000.
7. The total is the sum of the four, rounded to the millionth of a dollar.

Worked example, with illustrative prices of 5 (input), 25 (output), 6.25 (5-minute writing), 10 (1-hour writing) and 0.50 (reading) dollars per million tokens, and a usage of 200,000 input tokens, 50,000 output tokens, 120,000 written tokens of which 20,000 are 1-hour, and 1,000,000 read tokens:

- Input: 200,000 × 5 ÷ 1,000,000 = US$ 1.00
- Output: 50,000 × 25 ÷ 1,000,000 = US$ 1.25
- Writing: 100,000 × 6.25 ÷ 1,000,000 = US$ 0.625, plus 20,000 × 10 ÷ 1,000,000 = US$ 0.20, together US$ 0.825
- Reading: 1,000,000 × 0.50 ÷ 1,000,000 = US$ 0.50
- Total: 1.00 + 1.25 + 0.825 + 0.50 = US$ 3.575

### Other fixed limits

- The typed request kept for the dashboard is cut at 4,000 characters, after masking secrets (BR-136).
- The history used for forecasts keeps the 200 most recent finished features, one per project and feature (BR-140).
- When resuming, up to 500 commits since the task list was created are compared with the tasks (BR-059).
- A message from the team chat older than 5 minutes is rejected (BR-148).
- Each helper assistant should work with less than 40,000 tokens of context (BR-033).

## Divergences and points of attention

There are no business documents separate from the system for these rules, so no rule is revoked or contradicted by one. The points below are what the business must know before relying on the rules: controls that exist only as instructions, limits that are stated but not enforced, gaps in who may decide, and behaviours that may surprise.

1. **Many controls are only instructions to the assistant.** 42 of the 149 rules have no automatic check, and 22 more are checked only in part. Among them: the company is never chosen alone (BR-003), a feature stays in its company (BR-004), the stage order and the mandatory stages (BR-014, BR-015), stopping for serious events in automatic mode (BR-019), tests come from the specification (BR-021), one commit per task (BR-022), no push or other remote action without authorisation (BR-023, BR-127), recording every question (BR-028), never acting on a person's behalf (BR-114), the stop policy of the unattended flow (BR-119) and all the routing rules (BR-121 to BR-128). Risk: an assistant that drifts from its instructions is caught only later, by an indirect check (for example the completion check), or not at all.

2. **"3 attempts" limits are not counted in the interactive flows.** The 3 attempts before stopping (BR-019), the Verifier's 3 iterations (BR-024), the documentation verifier's 3 rounds (BR-096) and the compact flow's 3 attempts per task (BR-043) rely on the assistant; only the unattended flow counts attempts (BR-106). Risk: extra rounds of cost and time, and a delayed escalation to the person.

3. **The compact flow's limit of 2 validation rounds is not enforced.** The compact flow allows 2 rounds (BR-042), but the validation check accepts up to 5 rounds for every kind of flow (BR-026, BR-072). Risk: a compact change may run 3 to 5 rounds without the person being asked, against the stated rule.

4. **Anyone in the thread can accept a guardrails fail in the unattended flow.** An answer starting with "proceed", "accept", "go on" or "continue" accepts a fail of the company's own rules (BR-109); nothing checks that the person is an approver, while approving a card requires one (BR-103, BR-148). Risk: a company rule can be waived by someone who is not entitled to.

5. **An approval is a name, not a verified identity.** In the development flow, an approval is a name typed into the document (BR-053, BR-054); in the unattended flow, a name compared with the approver list (BR-103). When approval arrives through the team chat, the chat user is checked against the approvers (BR-148), but an approval recorded by another route is only as trustworthy as whoever records it. Risk: an approval may be recorded in another person's name.

6. **The pull request may be opened with a token that is not the company's.** When the company has no token, the build runner's generic token is used (BR-117), an exception to the rule that credentials never cross companies (BR-011). Risk: on runners shared by several companies, one company's pull request may be opened with access that does not belong to it.

7. **Re-runs of a started card check less.** Once development has started, a new run re-checks only that the flow is still switched on and the approval still valid; it does not re-check the acceptance criteria or the card's status in Jira (BR-104). Risk: a card moved back out of "ready" in Jira, or whose criteria were removed, still continues.

8. **The unattended flow and the other flows reach Jira differently.** The development and documentation flows use the assistant tool's built-in Atlassian connector when it reaches the right site (BR-095); the unattended flow uses only the company's token (BR-118). Risk: a company with a working connector but no token can use the interactive flows and not the unattended one.

9. **Some rules are not checked over time.** Earlier document versions must never be edited (BR-010) and published identifiers must never change (BR-090), but no check compares versions over time. Risk: history or traceability can be broken without warning.

10. **Fails from the company's reviewers never block.** A fail from the company's guardrails or custom agent is a question, never a block, and a missing reviewer is only "missing" (BR-036, BR-037, BR-109). Risk: the person may accept a fail in a hurry; a reviewer definition that was deleted is only reported as "missing" with a warning, and the company's own review no longer takes place.

11. **Lower test counts can be accepted with a reason.** Giving a reason resets the reference number of tests (BR-061). Risk: a removed test is accepted for good; the reason is recorded but nobody is asked to approve it.

12. **Cost is unknown for some tools.** Only the models of the built-in price table (Claude models) get a cost; runs with other tools show an empty cost (BR-137). Risk: cost reports under-state the real spending when other tools are used.

13. **Quarantined lessons never leave quarantine.** A harmful lesson is kept "for review", but there is no way to review, restore or remove it (BR-081). Risk: the lessons store grows with dead entries, and a lesson wrongly quarantined is lost as guidance.

14. **Only listed kinds of secrets are masked.** The typed request is stored after masking a fixed list of secret kinds (BR-136). Risk: a secret of another kind typed into a request is kept and shown on the dashboard.

15. **Waiting time is capped, not discarded.** The rule says a wait over 30 minutes is a pause; in practice the first 30 minutes of that wait still count as waiting, and only the rest is a pause; similarly the first 20 minutes of a silence count as active time (BR-138). Risk: small over-statements of time when people step away.

16. **Small features and the clarification record.** The clarification record accepts only Medium, Large and Complex scopes (BR-051), while a Small feature has a short specification confirmed in the conversation (BR-016). Risk: it is unclear whether a Small feature in the full flow can pass the specification approval check (BR-053) at all.

17. **Only cards stopped by usage limits are retried on schedule.** Cards that failed for any other reason wait for a person with no reminder (BR-116). Risk: failed cards can stay unnoticed.

## Open questions

1. Should a Small feature in the full flow produce a clarification record, given that the record accepts only Medium, Large and Complex scopes, and does the specification approval apply to it (BR-016, BR-051, BR-053)?
2. Should the validation check enforce the compact flow's limit of 2 rounds instead of 5 (BR-042, BR-072)?
3. Should the "3 attempts", "3 iterations" and "3 rounds" limits of the interactive flows become automatic limits, as they already are in the unattended flow (BR-019, BR-024, BR-096, BR-106)?
4. Should only listed approvers be allowed to accept a fail of the company's guardrails in the unattended flow (BR-109)?
5. Is a typed approver name enough as proof of approval when it is not recorded through the team chat, or should the identity of whoever records it be checked (BR-054, BR-103)?
6. Is opening a pull request with the build runner's generic token intended when runners are shared by several companies (BR-011, BR-117)?
7. Should runs of tools other than Claude Code have a cost, or is an unknown cost the intended result (BR-137)?
8. Who reviews quarantined lessons, and when, given that no way to review or remove them exists (BR-081)?
9. Should a new run of a started card re-check the acceptance criteria and the card's Jira status (BR-104)?
10. The purpose of most rules is not written in any source. Who confirms the purposes marked "Inferred" in this guide?
