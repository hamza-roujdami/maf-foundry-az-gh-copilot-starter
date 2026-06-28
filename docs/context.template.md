# <Use case name> — Project Context

> **Single source of truth for this use case.** Copy this file to `docs/context.md` (gitignored,
> local only) and keep it current — if it isn't in here, it isn't decided. The agent reads this
> first in every phase to know *what* we're building. This template is use-case-agnostic; fill it in.

## 1. Essence
One paragraph: what the agent is and the single job it does.

## 2. Problems it solves
1. …
2. …

## 3. The process / stages
| # | Stage | What happens |
|---|---|---|
| 1 | … | … |

## 4. Architecture (end to end)
Add a Mermaid diagram: users → channels → API → agent → model → tools/knowledge → state → governance.

## 5. Agent internals
Stages, gates, tools, skills, memory. Note the **determinism boundary**: the agent *proposes*
(evidence + confidence); deterministic code *decides* (gates/verdicts).

## 6. Stack mapping (MAF + Foundry + Azure)
| Harness component | What we use |
|---|---|
| Agents | MAF agents — … |
| Structured output | `response_format` = pydantic contracts |
| Orchestration | staged workflow / `WorkflowBuilder` + HITL |
| Determinism gates | code: … |
| Tools | … |
| Skills | … |
| Memory | Cosmos DB / … |
| Model (dev / prod) | Foundry … / … |
| Host | Azure Container Apps |
| Observability / eval | App Insights + Foundry tracing/eval |
| Identity | Entra SSO + RBAC |
| IaC | AVM Bicep |

## 7. Customer systems exposed (APIs / tools / MCP)
What the customer exposes, the auth model, and the mockable seam for each.

## 8. Open questions
- …

## Decisions Log
| Date | Decision | Rationale |
|---|---|---|
| YYYY-MM-DD | … | … |
