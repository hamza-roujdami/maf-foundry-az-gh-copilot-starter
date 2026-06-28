---
description: "Python conventions for MAF + Foundry + Azure agent solutions — ruff, async, type hints, pydantic contracts, mock-first tests, determinism boundary, Rule 0."
applyTo: "**/*.py"
---
# Python conventions

- Python **3.13**, project defined in `pyproject.toml`. Ask before adding a dependency, network
  call, or data source.
- **Rule 0:** install MAF **latest stable** into the project venv (pinned in `pyproject.toml`), and
  verify imports/signatures against the **installed package** (`site-packages/agent_framework`) +
  the **Microsoft Learn MCP**; use **GitHub MCP** (`microsoft/agent-framework`) for samples. No local
  repo clones — source of truth is the pinned package + official docs. If you cannot verify, say so —
  do not guess.
- **MAF primitives (latest stable):** agents are `agent_framework.Agent`; models via a ChatClient
  (e.g. `FoundryChatClient`); tools are MAF function tools the model calls; orchestration via MAF
  Workflows (`WorkflowBuilder`). Use built-ins; never hand-roll a stack primitive (gates excepted).
- **Contracts:** pydantic v2 models (`pydantic-settings` for config). Strict, versioned,
  field-validated. They double as MAF structured-output (`response_format`) schemas.
- **Async by default** for I/O (model calls, stores, providers). Type-hint every signature.
- **Mock-first:** every external dependency sits behind an interface with an offline implementation.
  The app + tests must run with no network. Read config from env; never hard-code keys or endpoints.
- **Determinism boundary:** gates/verdicts are plain code — never an LLM. Reasoning code only
  proposes (evidence + confidence).
- **Models** are reached through a single swappable client (dev vs prod) — keep one seam.
- **Lint/format with ruff.** Small functions; no dead code or speculative abstractions.
- **Tests:** pytest, offline, deterministic. New code ships with tests (definition of done).
- Auth via `DefaultAzureCredential` (keyless). No secrets or sensitive data in code or logs.
