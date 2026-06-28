---
description: "Bicep / IaC conventions — Azure Verified Modules, keyless identity, no secrets, parameterised, private networking for prod, validate before deploy."
applyTo: "**/*.bicep"
---
# Bicep / IaC conventions

- **Azure Verified Modules (AVM) are mandatory.** Source from the **official AVM registry**
  (`br/public:avm/...`); verify the module + version via **Bicep MCP / AVM index** before use. No
  local clones — the registry + Bicep MCP + **Microsoft Learn** are the source of truth for Azure IaC.
- Azure only. Keyless: managed identity + least-privilege RBAC. Secrets in Key Vault, never in templates.
- Parameterise; no hard-coded names, locations, or SKUs. Tag resources for cost attribution.
- Dev may use public + IP-firewalled access; **production uses private endpoints + private DNS** and
  disables public network access.
- `main.bicep` orchestrates `modules/`. Validate with `az bicep build` before considering it done.
