# Coding Agent Setup

How GitHub Copilot is configured for this repo. The goal: an agent that **stays aware of the
customer**, brings **modern agentic-AI engineering expertise**, and builds on the **Microsoft stack**
(MAF + Foundry + Azure) — with nothing you don't use.

> These folders are the reusable **brain + wiring**. To *execute* the build, pair them with the
> one-time machine setup in **[Start a new project](#start-a-new-project-reuse-this-setup)** below
> (model, tooling, MCP runtimes, skills) — that's what makes the knowledge runnable.

## Three always-on pillars

| Pillar | File | Role |
|---|---|---|
| **How I operate** | [`copilot-instructions.md`](copilot-instructions.md) | Mission, the 4-phase workflow, stack, principles |
| **How I engineer agents** | [`instructions/agentic-foundations.instructions.md`](instructions/agentic-foundations.instructions.md) | Harness model, the 4 loops, tools/skills, determinism boundary, multi-agent vs workflow |
| **What we're building** | `docs/context.md` *(gitignored, local)* | The single source of truth for the use case |

Language rules auto-apply by file type:
[`python.instructions.md`](instructions/python.instructions.md) (`**/*.py`) ·
[`bicep.instructions.md`](instructions/bicep.instructions.md) (`**/*.bicep`).

## How to use it
Just talk to Copilot in **default agent mode** — no custom agents or slash commands. The work moves
through four phases conversationally:

1. **Assess** — understand the customer (read `docs/`, ask, don't assume).
2. **Architect** — design on MAF + Foundry + Azure; capture in `docs/` with diagrams.
3. **Build** — implement, mock-first and tested.
4. **Verify** — aligned to the stack, secure, tested.

## Keeping context fresh
When the customer sends new material (emails, specs, notes, data): **archive the raw file** under
`docs/cx-docs/` or `docs/cx-meetings/`, then **consolidate the signal into `docs/context.md`** (update
status, open questions, and the Decisions Log). If it isn't in `context.md`, it isn't decided.

## Sourcing — no local clones
A new project needs **zero clones**:

- **MAF** → the package installed in the project **venv** (`pip install` latest stable, pinned in
  `pyproject.toml`) is the source of truth; **Learn MCP** for docs; **GitHub MCP** for samples.
- **Azure IaC** → official **AVM registry** (`br/public:avm/...`) + **Bicep MCP**.
- **Azure / Foundry** → **Microsoft Learn** + the `azure-*` / `microsoft-foundry` skills + **Azure MCP**.

MCP servers are declared in [`../.vscode/mcp.json`](../.vscode/mcp.json) (Learn · Azure · Foundry · GitHub ·
markitdown · Work IQ *optional, discovery*). See [`plugins/`](plugins) for the vendored plugin pointers, and
[`../apm.yml`](../apm.yml) to reproduce skills + plugins on any host with one `apm install`.

## Start a new project (reuse this setup)

**One-time, on your machine** — what to install so you get the same experience

*Editor & agent*
- **VS Code** (latest) + **GitHub Copilot** & **Copilot Chat** extensions → enable **agent mode** and pick a capable model.

*Language & cloud tooling*
- **Python 3.13** (used with a per-project `venv`).
- **Azure CLI** (`az`) — then run `az login`.
- **Azure Developer CLI** (`azd`).
- **Bicep** — `az bicep install`.

*MCP runtimes (so the servers in `.vscode/mcp.json` actually start)*
- **.NET SDK** (provides `dnx`) — runs the **Azure MCP** server (`com.microsoft/azure`).
- **uv** (provides `uvx`) — runs the **markitdown** MCP server.
- **Learn MCP** and **GitHub MCP** are HTTP — no local runtime; GitHub MCP uses your Copilot/GitHub sign-in.
- After install: **`az login`** (Azure MCP) and **sign in to GitHub** in VS Code.

*Microsoft skills (domain knowledge Copilot loads on demand)*
- Install the extensions / agent skills that provide **`azure-*`** (Azure skills), **`microsoft-foundry`**
  (Foundry / AI Toolkit), **`cosmosdb-best-practices`** (Azure Databases), and **`appinsights-instrumentation`**.
- The Azure skills + Azure/Foundry MCP come from the **Azure Skills plugin** — vendored as a pinned
  pointer in [`plugins/`](plugins) so it's reproducible even without the global setup. Activate via
  the VS Code Azure MCP extension or `apm install microsoft/azure-skills` (see
  [`plugins/azure-skills/README.md`](plugins/azure-skills/README.md)).

> Quick check you're ready: `python --version` (3.13) · `az --version` · `azd version` · `az bicep version`
> · `dnx --version` · `uv --version` · MCP servers green in VS Code · signed in to Azure + GitHub.

**Per new project**
1. **Copy the harness** into the new repo: `.github/` (this folder) + `.vscode/mcp.json`. Nothing in
   here is use-case-specific, so it's reusable as-is.
2. **Create the source of truth:** `docs/context.md` (seed from the customer intake) plus
   `docs/cx-docs/` (raw specs/PDFs) and `docs/cx-meetings/` (notes). Gitignore `docs/` (local only).
3. **Python:** create the venv and install MAF latest stable, pinned in `pyproject.toml`:
   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install "agent-framework"          # latest stable; pin the version in pyproject.toml
   ```
4. **Start the conversation** — talk to Copilot in default mode; it begins in the **Assess** phase.

> No clones, no scaffolding scripts — the three pillars + the venv are all you need.

## Boundary
`.github/` and `.vscode/` are **use-case-agnostic** — no customer detail here. All use-case detail
lives in `docs/context.md`.
