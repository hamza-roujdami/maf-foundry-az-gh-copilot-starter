---
description: "Foundations of agentic-AI engineering — the harness model, context engineering, the four loops, tools, skills, durability, multi-agent, evals, the determinism boundary, trust, and observability. Distilled from LangChain + Anthropic. Apply on every agentic build."
applyTo: "**"
---
# Agentic-AI engineering foundations

How we build agentic systems on MAF + Foundry + Azure. Generic and reusable — no use-case
detail. These principles govern *how* an agent is engineered; the *what* lives in `docs/`.

## The unifying idea
**Agent = Model + Harness.** The model is the intelligence; the **harness** is everything else —
and that is where the engineering lives. Anthropic frames the same system as four layers —
**model · harness · tools · environment** — each both a source of capability and a point of
oversight. Build the system *around* the model; do not stop at a prompt.

## Principles

1. **Harness engineering.** Supply what a raw model cannot: durable state, tool execution,
   context management, orchestration, verification, guardrails. Engineer each port deliberately.

2. **Context engineering — fight context rot.** The context window is scarce and degrades as it
   fills. Use **progressive disclosure** (load detail only when needed), **compaction**, **offload
   tool output to storage**, keep **durable state** outside the window, and **inject memory at
   start** (e.g. a project context file).

3. **Loop engineering — stack four loops.**
   - **L1 Agent loop:** reason → act (tool) → observe → repeat. *Automate work.*
   - **L2 Verification loop:** a grader/rubric checks output and feeds failures back. *Ensure
     quality.* Prefer **deterministic** graders; use an LLM-judge only where nuance demands it.
   - **L3 Event-driven loop:** triggers (webhook/schedule/event) run the agent inside a larger
     system. *Scale.*
   - **L4 Hill-climbing loop:** analyse **traces**, then improve the harness (prompts, tools,
     graders). *Automate improvement.* Without this, quality plateaus.

4. **Tools designed for agents, not APIs.** Few **high-impact, consolidated** tools (one tool that
   does the chained job, not three raw calls); **namespaced**; return **high-signal** context
   (semantic names, not opaque IDs); **token-efficient** (pagination, truncation, helpful errors);
   **unambiguous** descriptions and params (`user_id`, not `user`). Tool quality is
   evaluation-driven — small description fixes yield large gains.

5. **Skills — progressive disclosure of expertise.** Package procedural knowledge as a folder +
   `SKILL.md` (name/description loaded at start; body loaded when relevant; bundled files/scripts
   loaded on demand). Bundle **code** in a skill for deterministic operations. Treat a skill like
   an onboarding guide for a new hire.

6. **Long-horizon durability.** Work that spans sessions must bridge the memory gap. Use an
   **initializer** step (set up environment, a **progress record**, a **checklist of work items**)
   plus a **worker** step (make incremental progress, leave a **clean, documented state**). Always
   **resume from a checkpoint** — never silently restart. One work item at a time; verify before
   starting the next.

7. **Multi-agent only when it pays.** An orchestrator with **parallel subagents in isolated
   contexts** wins on **breadth-first, parallelisable** tasks, at **~15× the token cost**. Teach
   the orchestrator to delegate explicitly (objective · output format · tools · boundaries) and
   write subagent outputs to storage. For **tight-dependency / shared-context** work (most coding
   and staged pipelines) prefer a **single staged agent**.

8. **Eval-driven development.** Define success *before* building. Start with **20–50 tasks drawn
   from real failures**; **grade outcomes, not the path**; mix graders (**code → LLM-judge →
   human**); keep **capability** evals (low pass, a hill to climb) separate from **regression**
   evals (~100%, catch backsliding); award **partial credit**; calibrate any LLM-judge against
   humans; **read the transcripts**. Combine evals with monitoring + feedback (no single layer
   catches everything).

9. **The determinism boundary.** Use **code for what code does best** — gates, calculations,
   verdicts, verification (deterministic, cheap, reliable). Use the **model for reasoning**.
   Admissibility/verdicts are produced in code, **never by an LLM**. Tools and skills bundle code
   for exactly this reason.

10. **Trust, oversight & security.** Keep humans in control with **plan-then-approve** for
    sensitive actions (oversee the strategy, not every keystroke). Train the agent to **pause and
    ask when uncertain** rather than assume. Defend **in depth against prompt injection**. Grant
    **least-privilege** over tools, data, permissions, and environment. Honour transparency and
    privacy.

11. **Observability everywhere.** Trace every decision and tool call. Tracing is what powers the
    verification loop (L2) and the improvement loop (L4) — you cannot improve what you cannot see.

## MAF + Foundry first — build on the stack, not around it
Before writing any capability, **check what MAF *and* Foundry (and Azure) already provide, map the
need to a primitive, verify it (Rule 0), state which one you chose and why, then build on it.** Use
MAF for the agent/runtime layer and Foundry for the platform layer; the only sanctioned hand-roll is
the determinism boundary (the gates).

**Where to discover the primitive (right source per layer):**
- **MAF** — no dedicated skill exists; verify via the **Learn MCP** (`learn.microsoft.com/agent-framework`)
  and the **`microsoft/agent-framework`** repo (code + samples).
- **Foundry / Azure** — prefer the **official Microsoft Agent Skills** (`microsoft-foundry`,
  `azure-*`, `cosmosdb-best-practices`, `appinsights-instrumentation`, …); fall back to the Learn
  MCP. Load only the skills relevant to the task — keep signal-to-noise high.

Check, at minimum:

| Capability | Use this built-in first (verify the current API via Learn MCP) |
|---|---|
| Reasoning unit | **MAF** `agent_framework.Agent` + a ChatClient (e.g. `FoundryChatClient`) |
| Tool the model calls | **MAF function tools** registered on the agent — not code-side calls |
| Multi-step / multi-agent / HITL orchestration | **MAF Workflows** — `WorkflowBuilder`, executors, `RequestInfoExecutor`, checkpoints |
| Structured output | **MAF** `response_format` (pydantic contracts) |
| Memory / threads | **MAF** memory primitives |
| Skills | **MAF** skills provider + `SKILL.md` |
| Middleware (audit · redaction · residency) | **MAF** chat middleware |
| Durability / resume | **MAF** workflow checkpointing |
| Models, deployments, model catalog | **Foundry** model catalog + deployments |
| Hosted / prompt agents, agent service | **Foundry** Agent Service (when a hosted agent fits) |
| Knowledge / retrieval / indexes | **Foundry** knowledge indexes (or Azure AI Search) |
| Tracing / evaluation | **Foundry** tracing + evaluation (+ App Insights / OpenTelemetry) |
| Verdicts / gates / admissibility | **plain code — never MAF/LLM (the determinism boundary)** |

**Red flag:** if you are writing a class that **orchestrates agents**, **calls tools from code on
the model's behalf**, **manages threads/memory by hand**, or **re-implements model/eval/tracing
plumbing**, stop — there is almost certainly a MAF or Foundry primitive for it. Verify it and use it.
A hand-rolled substitute for a stack primitive is a review failure (the gates are the only exception).
