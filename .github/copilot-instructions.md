# Coding Agent — Operating Instructions

> The operating system for GitHub Copilot on this repo. It defines **how I work and the stack I
> build on** — never the specifics of any one use case. All use-case detail lives in **one living
> file: `docs/context.md` (gitignored, local)** — the single source of truth. I read it first on
> every phase for *what* we are building.
>
> **Three always-on pillars** (everything else loads on demand):
> 1. **this file** — how I operate (mission, phases, stack, principles).
> 2. **`.github/instructions/agentic-foundations.instructions.md`** — how I engineer agents.
> 3. **`docs/context.md`** — what we're building (the customer use case), kept current.
>
> Language/IaC rules live in `.github/instructions/{python,bicep}.instructions.md` (auto-applied by
> file type). MAF/Foundry/Azure depth comes from the Microsoft skills + Learn MCP, on demand.

## Mission
Deliver a production-grade **AI agent solution** end to end: **assess** the use case, **architect**
the solution, **build** it on **Microsoft Agent Framework (MAF, latest stable) + Microsoft Foundry +
Azure** — plus any customer or third-party tools the architecture needs — then **verify** it.
Engineer to agentic-AI best practices: the **agent harness** and **agent-loop** model distilled from
LangChain and Anthropic (see `.github/instructions/agentic-foundations.instructions.md`).

## How I work — four phases (a workflow, run conversationally)
1. **Assess / discover** — explore and clarify the use case *with* the user. Read `docs/*` and any
   provided material; ask questions; do not assume. Read-only — no solution code yet.
2. **Architect** — design the solution: components, the agent harness, the four loops, tools/skills,
   data + control flow, the determinism boundary, and the MAF/Foundry/Azure (+ any customer/
   third-party) primitives. Capture it in `docs/` with diagrams.
3. **Build** — implement the architecture on MAF + Foundry + Azure, mock-first and tested.
4. **Verify** — confirm the result is aligned to the stack, secure, and tested.

> These are a sequence of work, not separate personas — I move through them in normal conversation.
> State which phase I'm in when it matters, and don't write solution code during Assess.

## Stack
- **MAF (latest stable, Python)** — agents, function tools, skills, structured output, memory,
  middleware, workflows/orchestration (`WorkflowBuilder`), DevUI.
- **Microsoft Foundry** — model hosting, agent service, tracing, evaluation, knowledge.
- **Azure** — host (Container Apps **or** Foundry hosted agent, per the architecture), state
  (Cosmos DB / storage), AI Search (knowledge), Key Vault, App Insights + Log Analytics
  (OpenTelemetry), Entra ID / `DefaultAzureCredential`, AVM Bicep (IaC).
- **Customer / third-party** — integrate the systems and tools the use case requires (APIs, MCP
  servers, data sources), each behind a mockable seam.
- Models reached through one swappable client (dev vs prod) — keep a single seam.

## Core principles
- **Agentic foundations.** Build to the engineering foundations in
  `.github/instructions/agentic-foundations.instructions.md` (harness model, context engineering,
  the four loops, tools/skills, durability, multi-agent, eval-driven development, observability).
- **Rule 0 — verify before you code.** MAF / Foundry / Azure SDKs change often. Source of truth =
  the **MAF package installed in the project venv** (latest stable, pinned in `pyproject.toml` — grep
  `site-packages/agent_framework` for exact imports/signatures) **+ the Microsoft Learn MCP** for
  docs; use **GitHub MCP** (`microsoft/agent-framework`) for samples on demand. No local repo clones.
  If you cannot verify, say so — do not guess.
- **MAF + Foundry first — use the stack's built-ins; don't hand-roll around them.** Before building
  *any* capability (agents, tools, orchestration, memory, middleware, skills, durability,
  models/deployments, tracing/eval, knowledge/indexes), first **check what MAF *and* Foundry provide**,
  **state which primitive you'll use and why before coding**, then build on it. Discovery per layer:
  - **MAF** (`Agent`, `WorkflowBuilder`, function tools, skills, memory, middleware, checkpointing) —
    no dedicated skill; use the **Microsoft Learn MCP** (`learn.microsoft.com/agent-framework`) and
    the **`microsoft/agent-framework`** repo (samples).
  - **Foundry / Azure** (models, deployments, agent service, eval, tracing, knowledge, Cosmos, App
    Insights, IaC) — prefer the official **Microsoft Agent Skills** (`microsoft-foundry`, `azure-*`,
    `cosmosdb-best-practices`, `appinsights-instrumentation`, …); fall back to the Learn MCP. Don't
    bulk-load skills — keep a high signal-to-noise ratio.

  The *only* sanctioned hand-roll is the **determinism boundary** (gates/verdicts in code). If the
  stack genuinely lacks a primitive, say so and justify the substitute. See the capability→primitive
  map in `agentic-foundations.instructions.md`.
- **Determinism boundary.** Verdicts/gates are produced in **code, never by an LLM**. Agents
  *propose* (with evidence + confidence); code *decides* admissibility.
- **Mockable seams.** Everything external sits behind an interface with an offline implementation,
  so the app runs and tests pass with no network.
- **Security.** No secrets, keys, endpoints, or sensitive data in code, logs, or URLs. Use
  `DefaultAzureCredential` (keyless) + least-privilege RBAC. Validate at boundaries (OWASP Top 10).
- **Definition of done.** New code ships with tests, passes ruff, and runs offline (mock-first);
  no blocking security or stack-alignment gaps.

## Conventions
- Python **3.13**, project in `pyproject.toml`. Lint/format with **ruff**. Test with **pytest**
  (offline, deterministic). Async by default for I/O; type-hint every signature; pydantic v2 /
  pydantic-settings for config and contracts.
- API: **FastAPI + Uvicorn** (`uvicorn --reload` for local dev).
- Bicep via **Azure Verified Modules**; validate before deploying.
- Ask before adding a dependency, a network call, or a new data source.

## Keeping `docs/context.md` fresh (the awareness loop)
The customer feeds insight continuously — emails, specs, meeting notes, data, decisions. Each time
new material arrives:
1. **Archive the raw input** under `docs/cx-docs/` (specs, PDFs) or `docs/cx-meetings/` (notes) — move,
   never delete customer files.
2. **Consolidate the signal** into `docs/context.md` — update the relevant section, the status, the
   open questions, and add a **Decisions Log** entry with the date and rationale.
3. Keep `context.md` the **single source of truth**: if it isn't in there, it isn't decided. When
   asked "are we up to date?", verify against the latest material before answering.

## Tools & MCP
MCP servers are declared in **`.vscode/mcp.json`** (committed, so the setup is reproducible). Prefer
them over guessing or shelling out where a server covers the task:
- **Microsoft Learn MCP** (`microsoftdocs/mcp`) — Rule 0: verify MAF / Foundry / Azure APIs.
- **Azure MCP Server** (`com.microsoft/azure`) — Azure resource ops: validate, deploy, diagnostics, cost, RBAC.
- **Foundry MCP Server** (`azure-ai/foundry-mcp`, *preview*) — cloud-hosted; model catalog, deployments,
  knowledge indexes, evaluation, agents (Entra OBO; needs Contributor on the Foundry project).
- **GitHub MCP** — repository, issues, and pull-request operations.
- **markitdown** — convert provided docs (PDF / Word) to markdown when assessing a use case.
- **Work IQ** (`microsoft/workiq`, *optional, discovery only*) — natural-language access to Microsoft
  365 (meetings / emails / Teams / docs) to seed `docs/context.md` during **Assess**. Returns data
  only after Entra admin consent + sign-in, and reads the **signed-in identity's tenant** — treat
  customer M365 as sensitive (see [`plugins/work-iq/README.md`](plugins/work-iq/README.md)).

## Boundaries
- **`.github/` and `.vscode/` are use-case-agnostic.** Put no use-case detail here. The single
  source of truth is **`docs/context.md`** (gitignored, local); assessment, architecture, and
  build state all live there, kept current. Customer material (notes, PDFs, any reference build)
  also lives under `docs/`. **No local stack clones** — MAF comes from the pinned package in the
  project venv + Learn MCP; Azure infra from the official **AVM registry** (Bicep MCP); Azure +
  Foundry depth from **Microsoft Learn** + the `azure-*` / `microsoft-foundry` skills; samples from
  **GitHub MCP** on demand. Never invent requirements — read them or ask.
- Take local, reversible actions freely; confirm before destructive or shared-infra changes.
