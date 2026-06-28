# `.github/plugins/` — agent plugins this repo expects

Plugins are the **external capability packs** the coding agent relies on (skills + MCP servers).
The maintainers install these **globally** on their machines; vendoring a pinned pointer here makes
each dependency **explicit and reproducible**, so **any user without the global setup knows exactly
what to activate** to get the same agent experience.

| Plugin | Provides | Activate |
|---|---|---|
| [`azure-skills/`](azure-skills) | Azure + Foundry skills (the brain), Azure MCP Server (200+ tools — the hands), Foundry MCP (the AI specialist) | See [`azure-skills/README.md`](azure-skills/README.md) — VS Code Azure MCP extension or `apm install microsoft/azure-skills` |
| [`foundry-mcp/`](foundry-mcp) | Cloud-hosted **Foundry MCP Server** (preview) — model catalog, deployments, knowledge indexes, evaluation, agents (Entra OBO) | See [`foundry-mcp/README.md`](foundry-mcp/README.md) — wired in `.vscode/mcp.json` (`https://mcp.ai.azure.com`); needs Contributor on the Foundry project |
| [`work-iq/`](work-iq) *(optional, discovery)* | Natural-language access to Microsoft 365 (meetings · emails · Teams · docs) to seed `docs/context.md` during Assess | See [`work-iq/README.md`](work-iq/README.md) — wired in `.vscode/mcp.json`; needs Entra admin consent |

**Install everything at once (any host):** [`../../apm.yml`](../../apm.yml) declares these as
dependencies — `apm install` reproduces the skills + plugins across Copilot, Claude, Cursor, Codex,
OpenCode, and Gemini, so a user without our global setup gets the identical agent in one command.

> These pair with the repo's own agent config — [`../copilot-instructions.md`](../copilot-instructions.md)
> (how I operate) and [`../instructions/`](../instructions) (how I engineer + language rules). The
> plugins add the Azure/Foundry *workflows and live tooling*; the instructions add the *use-case
> discipline*.
