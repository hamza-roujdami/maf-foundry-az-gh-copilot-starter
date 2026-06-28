# Work IQ plugin (vendored pointer — optional, discovery only)

> **Why this folder exists:** during **Assess / discovery** the agent often needs the *customer
> context that lives in Microsoft 365* — meeting notes, emails, Teams threads, documents. The
> official **[Work IQ](https://github.com/microsoft/work-iq)** MCP server gives natural-language
> access to M365 so the agent can pull that context directly instead of you copy-pasting it. This
> folder makes the dependency **explicit and reproducible in-repo** so **any user without the
> global setup knows it exists and how to activate it** — exactly like [`../azure-skills`](../azure-skills).

> ⚠️ **Optional and off by the data it can reach, not by config.** The MCP server is wired in
> [`../../../.vscode/mcp.json`](../../../.vscode/mcp.json), but it returns **nothing** until an
> identity authenticates **and** an Entra admin has consented (see below). Adding the entry is safe.

## What it gives the agent

Natural-language queries over Microsoft 365 (Work IQ v2.0):

| Entity | Example prompt |
|---|---|
| Emails | "What did the architect say about the project scope?" |
| Meetings | "Summarise my design meetings about the project this month." |
| Documents | "Find the requirements spec I reviewed last week." |
| Teams | "Summarise the Engineering channel discussion on the capability map." |
| People | "Who is working on the platform integration?" |

Use it to **seed `docs/context.md`** during Assess — pair it with the `agent-project-intake` skill.

## Activate it

**Prerequisites:** Node.js 18+ (`npx`), and **Entra admin consent** on the target tenant.

| Host | How |
|---|---|
| **VS Code (GitHub Copilot)** | Already wired via [`../../../.vscode/mcp.json`](../../../.vscode/mcp.json) (`workiq`). Or one-click: [Install in VS Code](https://vscode.dev/redirect/mcp/install?name=workiq&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40microsoft%2Fworkiq%22%2C%22mcp%22%5D%7D). |
| **Copilot CLI / any host** | `/plugin marketplace add microsoft/work-iq` then `/plugin install workiq@work-iq` |
| **Standalone MCP** | `npx -y @microsoft/workiq@latest mcp` (this folder's [`.mcp.json`](.mcp.json)) |

**First run:** `npx -y @microsoft/workiq@latest accept-eula`, then authenticate. If you are not a
tenant admin, send the [Tenant Administrator Enablement Guide](https://github.com/microsoft/work-iq/blob/main/ADMIN-INSTRUCTIONS.md)
to your admin for the one-click consent URL.

## Read this before using it on a G42 engagement

- **It reads the *signed-in* identity's tenant** — by default that surfaces **your own**
  organisation's M365 (your meetings/emails about the engagement), **not the customer's**. To reach
  the customer's M365 you must be consented **in the customer tenant**.
- **Tenant- and data-sensitive.** For regulated or healthcare customers treat M365 content as
  sensitive — use it for *your* discovery, keep it **off** for customer-tenant data unless there is
  explicit consent and a data-handling agreement. Never paste retrieved sensitive data into `docs/` or code.
- **Public preview** — APIs may change. Pinned via `@latest` (npx auto-fetches; no manual update).
- **Least privilege** — prefer the read-only `workiq` / `workiq-productivity` plugins over the
  read+write `workiq-preview` unless writes are genuinely needed.

## Plugins available upstream

`workiq` (read M365) · `workiq-preview` (read+write entity tools) · `workiq-productivity`
(read-only insights) · `microsoft-365-agents-toolkit` (build/eval M365 declarative agents). This
pointer wires the base **`workiq`** server; see [PLUGINS.md](https://github.com/microsoft/work-iq/blob/main/PLUGINS.md).
