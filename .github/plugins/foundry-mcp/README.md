# Foundry MCP Server (vendored pointer)

> **Why this folder exists:** the agent designs and builds on **Microsoft Foundry** (models,
> deployments, knowledge indexes, evaluation, agents). The official **Foundry MCP Server (preview)**
> gives the agent secure, natural-language tool access to those Foundry services. This folder makes
> the dependency **explicit and reproducible in-repo** so **any user without the global setup knows
> it exists and how to activate it** — like [`../azure-skills`](../azure-skills) and [`../work-iq`](../work-iq).

> ℹ️ **It's cloud-hosted, not a local process.** Foundry MCP Server is a managed remote endpoint at
> **`https://mcp.ai.azure.com`** with built-in **Microsoft Entra ID** auth (On-Behalf-Of). You don't
> deploy any infrastructure. The older local/experimental `mcp-foundry` (uvx) is **deprecated** —
> use the hosted server.

## What it gives the agent

| Area | Tools (examples) |
|---|---|
| **Models** | Explore the Foundry model catalog, model details + code samples, quotas |
| **Deployments** | List / create deployments, create a Foundry project |
| **Knowledge** | List/create/query AI Search indexes, indexers, data sources, skillsets |
| **Evaluation** | Text + agent evaluators, run evals, format reports |
| **Agents** | List / connect / query Foundry agents |

It's the **AI specialist** half of the Azure capability layer — pairs with [`../azure-skills`](../azure-skills)
(the Azure resource hands) during **Architect** and **Build**.

## Activate it (VS Code / GitHub Copilot)

**Prerequisites:** an Azure subscription, a **Foundry project**, **Contributor or higher** on that
project, VS Code 1.99+, the GitHub Copilot extension, and `az login`.

Already wired in [`../../../.vscode/mcp.json`](../../../.vscode/mcp.json) as `azure-ai/foundry-mcp`.
To add it manually instead:

1. **Command Palette** → **MCP: Add Server** → **HTTP**.
2. URL: `https://mcp.ai.azure.com` · name: `foundry-mcp-remote`. VS Code writes:
   ```json
   { "servers": { "foundry-mcp-remote": { "type": "http", "url": "https://mcp.ai.azure.com" } } }
   ```
3. **MCP: List Servers** → **Start Server** → sign in to Azure when prompted.
4. Copilot **Agent Mode** → tools icon → search *Foundry* to confirm it's available.

**Verify:** *"Tell me about the latest models on Foundry"* or *"What tools can I use from Foundry MCP Server?"*

## Notes

- **Public preview** — no SLA; not for production-critical paths. APIs may change.
- **Auth is On-Behalf-Of** — every operation runs within **your** Entra permissions. "Access denied"
  usually means you lack Contributor on the target Foundry project.
- **Least privilege / residency** — for G42 work, the server acts on *your* Foundry project; keep the
  project in the agreed in-region (UAE) tenant and respect the same residency rules as the workload.
- Standalone config mirrored in [`.mcp.json`](.mcp.json); official docs:
  [Get started with Foundry MCP Server](https://learn.microsoft.com/azure/ai-foundry/mcp/get-started).
