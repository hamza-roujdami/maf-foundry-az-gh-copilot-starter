# Azure Skills plugin (vendored pointer)

> **Why this folder exists:** this repo relies on the official **[Azure Skills plugin](https://github.com/microsoft/azure-skills)**
> (`microsoft/azure-skills`) for Azure + Foundry expertise and live tooling. On the maintainers'
> machines it's installed **globally** (via the VS Code Azure MCP extension). This folder makes that
> dependency **explicit and reproducible in-repo** so **any user without the global setup knows what
> the agent expects and how to activate it** — no guessing.

## What the plugin gives the agent

| Layer | What it is |
|---|---|
| **Skills (the brain)** | Curated Azure workflows + guardrails — `azure-prepare`, `azure-validate`, `azure-deploy`, `azure-upgrade`, `azure-diagnostics`, `azure-cost`, `azure-rbac`, `azure-quotas`, `azure-resource-lookup`, `appinsights-instrumentation`, `microsoft-foundry`, and more. |
| **Azure MCP Server (the hands)** | 200+ structured tools across 40+ Azure services — list resources, check prices, query logs, diagnose, deploy. Wired by [`.mcp.json`](.mcp.json). |
| **Foundry MCP (the AI specialist)** | Microsoft Foundry model discovery, deployment, and agent workflows (provided by the host/extension). |

These complement this repo's own [`../../copilot-instructions.md`](../../copilot-instructions.md) and
[`../../instructions/`](../../instructions): our instructions say *how to work on this use case*; the
Azure Skills give the agent the Azure/Foundry *workflows and live tools* to prepare, validate, and deploy.

## What's vendored here vs pulled on install

This folder is a **pinned pointer**, not a full copy — it keeps the repo lean while making the
dependency discoverable:

- [`.mcp.json`](.mcp.json) — the **Azure MCP Server** wiring (works with **zero global setup**; any
  host that reads project MCP config gets it).
- [`plugin.json`](plugin.json) — plugin identity/version (mirrors upstream).
- [`apm.yml`](apm.yml) — descriptor for the `apm install` path.

The **full skills payload** (the `skills/` definitions) is installed by the host / installer below —
it auto-syncs upstream, so we don't fork ~30 skill folders into this repo.

## Activate it (pick your host)

**Prerequisites:** Node.js 18+ (`npx`), Azure CLI (`az login`), and `azd auth login` for deploys.

| Host | Command |
|---|---|
| **VS Code (GitHub Copilot)** | Install the **[Azure MCP extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azure-mcp-server)** — it adds the Azure MCP Server, Foundry MCP, and the full skills layer automatically. |
| **Any harness (APM)** | `apm install microsoft/azure-skills` — installs across Copilot, Claude Code, Cursor, OpenCode, Codex, Gemini from one command. |
| **Copilot CLI** | `/plugin marketplace add microsoft/azure-skills` then `/plugin install azure@azure-skills` |
| **Claude Code** | `/plugin install azure@claude-plugins-official` |
| **Gemini CLI** | `gemini extensions install https://github.com/microsoft/azure-skills` |
| **Codex CLI** | `codex plugin marketplace add microsoft/azure-skills` then install `azure` |

**MCP-only fallback (no host plugin support):** point your agent at [`.mcp.json`](.mcp.json) to get
the Azure MCP Server on its own.

## Verify it's working

- *"What Azure services would I need to deploy this project?"* → structured Azure guidance (skills).
- *"List my Azure resource groups."* → real tool-backed response (Azure MCP).
- *"What AI models are available in Microsoft Foundry?"* → Foundry-backed response (Foundry MCP).

## Notes

- **Sovereign cloud:** add `--cloud AzureChinaCloud` / `--cloud AzureUSGovernment` to the Azure MCP
  args and authenticate against that cloud first. See
  [Connect to sovereign clouds](https://learn.microsoft.com/azure/developer/azure-mcp-server/how-to/connect-sovereign-clouds).
- **Telemetry:** `export AZURE_MCP_COLLECT_TELEMETRY=false` to disable.
- **Upstream is auto-synced** from `microsoft/GitHub-Copilot-for-Azure`; pinned version here:
  **v1.1.73**. Bump by re-vendoring `plugin.json` / `.mcp.json` from upstream.
