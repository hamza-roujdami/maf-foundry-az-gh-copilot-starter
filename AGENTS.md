# AGENTS.md — agent operating contract

Multi-host entry point (read by GitHub Copilot, Claude Code, Codex, Cursor, Gemini). The full
detail lives in the three always-on pillars below; this file is the short version.

## Stack lock (do not substitute)
- **Agent runtime:** Microsoft Agent Framework (MAF), latest stable, Python 3.13.
- **AI platform:** Microsoft Foundry (models, agent service, tracing, evaluation, knowledge).
- **Cloud:** Azure — Container Apps (host), Cosmos DB (state), AI Search (knowledge), Key Vault,
  App Insights + Log Analytics, Entra ID / `DefaultAzureCredential`, AVM Bicep (IaC).
- **API:** FastAPI + Uvicorn. **Lint/test:** ruff + pytest (offline, deterministic).

## The three always-on pillars
1. **How I operate** — [`.github/copilot-instructions.md`](.github/copilot-instructions.md)
   (mission, the 4-phase workflow, stack, principles).
2. **How I engineer agents** — [`.github/instructions/agentic-foundations.instructions.md`](.github/instructions/agentic-foundations.instructions.md)
   (harness model, the four loops, tools/skills, determinism boundary, multi-agent vs workflow).
3. **What we're building** — `docs/context.md` (the single source of truth; create it from
   `docs/context.template.md`, keep it local/gitignored).

## Non-negotiables
- **Verify before you code** — MAF/Foundry/Azure SDKs change; confirm via the Microsoft Learn MCP +
  the MAF package in the venv. If you can't verify, say so — don't guess.
- **MAF + Foundry first** — use the stack's built-in primitives; the only sanctioned hand-roll is the
  determinism boundary (gates/verdicts in code, never an LLM).
- **Mockable seams** — everything external sits behind an offline implementation; tests pass with no network.
- **Security** — no secrets/keys/endpoints in code, logs, or URLs; keyless auth + least-privilege RBAC;
  validate at boundaries (OWASP Top 10).
- **Definition of done** — ships with tests, passes ruff, runs offline (mock-first).

## Capability layer
Skills + MCP servers are declared in [`.github/plugins/`](.github/plugins) and [`apm.yml`](apm.yml).
Activate with `apm install` (any host) or the VS Code Azure MCP extension. See
[`README.md`](README.md) for setup.
