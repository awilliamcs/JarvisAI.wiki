# Jarvis IA - As-Is documentation

Jarvis IA is a toolkit of skills, specialist agents and Python scripts for LLM coding tools (Claude Code first, then Codex and Copilot). These pages document what exists in the repository today, reverse-engineered from the code. Every fact in the technical pages cites the file and line it comes from; the Business rules guide explains the same rules in plain language.

| Package | Page | What it covers | Updated | Source commit |
| --- | --- | --- | --- | --- |
| D1 | [Architecture](Architecture) | System overview, C4 context, containers and components, technology stack, deployment | 2026-12-12 | `8ee521c` |
| D2 | [Codebase and dependencies](Codebase-and-dependencies) | Inventory of skills, agents, scripts and setups; dependency map; technical debt | 2026-12-12 | `8ee521c` |
| D3 | [Domain](Domain) | Business capabilities, bounded contexts, domain model, context map, glossary | 2026-12-12 | `8ee521c` |
| D4 | [Business rules catalog](Business-rules-catalog) | Every rule the gates, scripts and skills enforce, with evidence | 2026-12-12 | `8ee521c` |
| D5 | [Functional catalog](Functional-catalog) | Features, use cases and functional specifications | 2026-12-12 | `8ee521c` |
| D6 | [Flows and states](Flows-and-states) | User journeys, workflows, sequence diagrams and state machines | 2026-12-12 | `8ee521c` |
| D7 | [Data](Data) | Persisted files, entity-relationship model, data dictionary, data access and flow | 2026-12-12 | `8ee521c` |
| D8 | [APIs and integrations](APIs-and-integrations) | HTTP endpoints and contracts, integration map, events and background jobs | 2026-12-12 | `8ee521c` |
| D9 | [Security](Security) | Authentication, authorization and sensitive data | 2026-12-12 | `8ee521c` |
| D10 | [Non-functional assessment](Non-functional-assessment) | Performance, observability and resilience | 2026-12-12 | `8ee521c` |
| D11 | [As-Is quality](As-Is-quality) | Testing inventory and regression scenarios | 2026-12-12 | `8ee521c` |
| D12 | [Business rules guide](Business-rules-guide) | Every business rule explained in plain language for non-technical readers | 2026-12-12 | `8ee521c` |

Where to start: [Architecture](Architecture) for the big picture, [Functional catalog](Functional-catalog) for what the toolkit does, and [Business rules guide](Business-rules-guide) for the rules without code.

IDs are stable across pages: `BR` business rules, `BC` capabilities, `CTX` bounded contexts, `FT` features, `UC` use cases, `EV` events, `JOB` background jobs, `RS` regression scenarios, `TD` technical debt.
