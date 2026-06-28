# Agentic Coding Harness — build MAF + Foundry + Azure agents with GitHub Copilot

> A **reusable coding-agent setup** (the "AI layer" of a repo) that turns GitHub Copilot — or any
> compatible agent host — into an **expert at building production AI agents** on **Microsoft Agent
> Framework (MAF) + Microsoft Foundry + Azure**. Drop it into a new repo and your agent already
> knows the stack, the engineering principles, the Azure/Foundry workflows, and the live tooling.
>
> This is the **harness, not a use case** — no customer or business logic. You bring the use case;
> the harness brings the discipline and the tools.

---

## What you get

Every codebase now has **two layers**: the code, and the **AI layer** — the context that tells your
coding agent how to work. This repo is a ready-made AI layer, version-controlled so improvements flow
through pull requests like code.

| Layer | File(s) | Role |
|---|---|---|
| **How the agent operates** | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Mission, the 4-phase workflow (Assess → Architect → Build → Verify), stack, principles |
| **How the agent engineers** | [`.github/instructions/agentic-foundations.instructions.md`](.github/instructions/agentic-foundations.instructions.md) | Harness model, the four loops, tools/skills, determinism boundary, multi-agent vs workflow |
| **Language rules (auto-applied)** | [`.github/instructions/python.instructions.md`](.github/instructions/python.instructions.md) · [`.github/instructions/bicep.instructions.md`](.github/instructions/bicep.instructions.md) | ruff, async, type hints, pydantic contracts · AVM Bicep, keyless identity |
| **Multi-host entry** | [`AGENTS.md`](AGENTS.md) | Stack lock + pillars, read by Copilot, Claude, Codex, Cursor, Gemini |
| **What we're building** | `docs/context.md` *(you create, gitignored)* | The single source of truth for your use case |

Plus the **capability layer** — skills (the brain) + MCP servers (the hands):

| Plugin | Provides |
|---|---|
| [`.github/plugins/azure-skills/`](.github/plugins/azure-skills) | Azure + Foundry skills + Azure MCP Server (200+ tools across 40+ services) |
| [`.github/plugins/foundry-mcp/`](.github/plugins/foundry-mcp) | Cloud-hosted Foundry MCP Server — model catalog, deployments, knowledge, evaluation, agents |
| [`.github/plugins/work-iq/`](.github/plugins/work-iq) *(optional)* | Natural-language Microsoft 365 access for discovery (meetings · emails · Teams · docs) |

MCP servers are committed in [`.vscode/mcp.json`](.vscode/mcp.json) (Learn · Azure · Foundry · GitHub ·
markitdown · Work IQ), and declared portably in [`apm.yml`](apm.yml).

## The stack it builds on

- **MAF (latest stable, Python)** — agents, function tools, skills, structured output, memory,
  middleware, workflows (`WorkflowBuilder`), DevUI.
- **Microsoft Foundry** — model hosting, agent service, tracing, evaluation, knowledge.
- **Azure** — Container Apps (host), Cosmos DB (state), AI Search (knowledge), Key Vault,
  App Insights + Log Analytics (OpenTelemetry), Entra ID / `DefaultAzureCredential`, AVM Bicep (IaC).

## Quick start

### Option A — one command (any host, recommended)

Reproduces the **skills + plugins + MCP servers** across Copilot, Claude Code, Cursor, Codex,
OpenCode, and Gemini — no global setup required:

```bash
curl -sSL https://aka.ms/apm-unix | sh    # install APM once (Windows: irm https://aka.ms/apm-windows | iex)
apm install                               # reproduce the agent setup from apm.yml
```

### Option B — VS Code + GitHub Copilot

1. Open the repo in **VS Code** with the **GitHub Copilot** + **Copilot Chat** extensions (agent mode).
2. The committed [`.vscode/mcp.json`](.vscode/mcp.json) registers the MCP servers — start them from the MCP list.
3. For the Azure/Foundry skills layer, install the
   [Azure MCP extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azure-mcp-server)
   (or use Option A).
4. `az login` so the Azure/Foundry servers can act on your subscription.

### Then start building

1. **Create the source of truth:** `docs/context.md` (copy from [`docs/context.template.md`](docs/context.template.md)).
2. **Create the Python env** and install MAF:
   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install "agent-framework"          # latest stable; pin the version in pyproject.toml
   ```
3. **Talk to Copilot in default agent mode** — it begins in the **Assess** phase and moves through
   Architect → Build → Verify conversationally.

## Prerequisites (one-time, on your machine)

- **VS Code** + **GitHub Copilot** / **Copilot Chat** (agent mode) — or any APM-supported host.
- **Node.js 18+** (`npx`) — runs several MCP servers.
- **Python 3.13**, **Azure CLI** (`az login`), **Azure Developer CLI** (`azd`), **Bicep** (`az bicep install`).
- For Foundry MCP: a **Foundry project** + **Contributor** role on it.

## How it works — the four phases

1. **Assess** — understand the use case (read `docs/`, ask, don't assume). Read-only.
2. **Architect** — design on MAF + Foundry + Azure; capture in `docs/` with diagrams.
3. **Build** — implement, mock-first and tested (offline by default).
4. **Verify** — confirm it's stack-aligned, secure, and tested.

Core principles baked in: **verify-before-you-code** (MAF/Foundry/Azure APIs change — confirm via the
Learn MCP), **MAF + Foundry first** (use the stack's primitives, don't hand-roll), the **determinism
boundary** (verdicts/gates in code, never an LLM), **mockable seams** (runs offline), and
**keyless security** (`DefaultAzureCredential`, least-privilege RBAC, no secrets in code).

## Make it yours

- `.github/` and `.vscode/` are **use-case-agnostic** — reuse as-is.
- Put **all** use-case detail in `docs/context.md` (gitignored, local).
- Rename `apm.yml`'s `name:` to your project.
- Add a `LICENSE` before publishing.

## Credits

Built on open standards — [AGENTS.md](https://agents.md/) · [Agent Skills](https://agentskills.io/) ·
[MCP](https://modelcontextprotocol.io/) — and the agentic-engineering principles from
[Anthropic](https://www.anthropic.com/engineering/building-effective-agents) and
[Microsoft MAF](https://github.com/microsoft/agent-framework).
