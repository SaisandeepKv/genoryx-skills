# Authoring Guide: How These Skills Were Designed

This plugin wraps the **535-tool** Genoryx Admin MCP server into **10 focused job skills** plus **1 top-level router skill** (`genoryx-admin`). The design combines **Matt Pocock's workflow-first agent writing discipline** with **Anthropic's Agent Skills specification, progressive disclosure, eval harness, and Claude Code plugin/marketplace architecture**, plus dual-surface support for **Grok Build CLI** and **`grok.com`**.

---

## 1. What We Took from Matt Pocock (`mattpocock/skills`)

Primary sources: `github.com/mattpocock/skills` (`writing-for-agents`, `SKILL-MECHANICS.md`, `grilling`, `tdd`), `github.com/vercel-labs/skills` (`npx skills add`).

- **Manage the two loads explicitly:**
  - *Context load* (always-loaded `description` frontmatter across skills): kept ruthlessly tight, one trigger per distinct operational branch, zero synonym bloat, so the agent does not drown in 535 tool schemas or verbose descriptions.
  - *Cognitive load* (human burden of remembering which skill to invoke): solved with one top-level router skill (`genoryx-admin`) and one slash command (`/genoryx-admin:ops` / `commands/ops.md`) that routes any clinic admin request to the right job skill.
- **Information hierarchy & progressive disclosure:**
  1. *In-file steps* first: exact ordered MCP tool calls for each workflow branch.
  2. *In-file reference* second: co-located safety rules, confirm path, and stop conditions directly beside the steps that need them.
  3. *Disclosed reference* third: the full 535-tool table, switch matrix live outside `SKILL.md` in `reference/TOOLS.md`, loaded only when a branch needs an uncommon tool or switch check.
- **Workflow-first, job-scoped boundaries:** One skill per real clinic job (e.g., *pharmacy stock & reorders*, *front desk arrivals & bookings*, *clinical patient lookup*) rather than one skill per API module or tool.
- **Positive targets paired with hard guardrails:** Lead with exact positive steps (*"Show the preview verbatim and give the `send_in_genoryx` link"*) and reserve explicit prohibitions for non-negotiable clinical, privacy, and money/send boundaries (*"Never confirm a send or payment on the user's behalf; never copy patient data into non-clinical tools"*).
- **Checkable completion criteria & zero no-ops:** Every skill states what "done" looks like (e.g., preview displayed, draft ref returned, or read-only brief formatted) and cuts filler explanation frontier models already know.

---

## 2. What We Took from Anthropic (`anthropics/skills` & Agent Skills Spec)

Primary sources: `github.com/anthropics/skills` (`skills/skill-creator/SKILL.md`, `references/schemas.md`), `https://agentskills.io/specification`, `https://code.claude.com/docs/en/skills`.

- **Portable Open Agent Skills layout:** Each skill lives in `skills/<skill-name>/SKILL.md` with strict spec-compliant YAML frontmatter (`name` matching parent directory, lowercase hyphenated ≤ 64 chars; `description` ≤ 1,024 chars covering what + when to trigger; `compatibility` and `metadata` where useful). No root `SKILL.md` (which would short-circuit `npx skills add` subdirectory scanning) and no `README.md` inside individual skill folders.
- **3-tier progressive disclosure:**
  - *Tier 1 (always loaded):* concise `name` + `description` with clear trigger intents.
  - *Tier 2 (loaded on activation):* tight `SKILL.md` (every skill here is ~70–130 lines, well under the 500-line ceiling).
  - *Tier 3 (on-demand):* shared `reference/TOOLS.md`, plus per-skill `evals/evals.json`.
- **Eval-Driven Development (`evals/evals.json`):** Every skill ships deterministic eval cases in Anthropic `skill-creator` JSON format (`skill_name`, `evals[]` with `id`, `name`, `prompt`, `expected_output`, `expected_tools`, `forbidden_tools`, `expectations[]`), verified against the live local `patients-v2-test` Admin MCP endpoint where safe (read-only and draft-propose paths).

---

## 3. Claude Code Plugin, Marketplace & `npx skills add` Coexistence

Primary sources: `https://code.claude.com/docs/en/plugins`, `https://code.claude.com/docs/en/plugin-marketplaces`, `https://code.claude.com/docs/en/plugins-reference`, `https://code.claude.com/docs/en/mcp`, `https://github.com/vercel-labs/skills`.

One repository root cleanly serves **both** Claude Code's native plugin marketplace and `npx skills add`:
- `.claude-plugin/plugin.json` — plugin manifest (`name`, `version`, `description`, `author`, `repository`, `license`, `keywords`); lets Claude Code auto-discover root `skills/`, `commands/`, and `.mcp.json` without duplicate component declarations.
- `.claude-plugin/marketplace.json` — single-repo marketplace catalog with `"source": "./"` so users install with:
  - `/plugin marketplace add SaisandeepKv/genoryx-skills`
  - `/plugin install genoryx-admin@genoryx-skills`
- `.mcp.json` — remote Streamable HTTP MCP server (`"type": "http"`, `"url": "https://genoryx.com/api/mcp/admin"`) using OAuth 2.1 + PKCE discovery/DCR with **zero secrets or tokens**.
- `commands/ops.md` — slash command entrypoint (`/genoryx-admin:ops`) that invokes the `genoryx-admin` router with `$ARGUMENTS`.
- `skills/<name>/SKILL.md` — auto-discovered by Claude Code plugins, `npx skills add SaisandeepKv/genoryx-skills`, and Grok Build CLI.

---

## 4. Grok Support (Two Distinct Surfaces)

Primary sources: `https://docs.x.ai` (Grok Build CLI, Skills, Rules/`AGENTS.md`, MCP, Connectors), `https://grok.com/connectors`, `https://console.x.ai`, plus Genoryx's `docs/team/grok-connector.md`.

1. **Grok Build CLI (`grok`):** Natively reads `skills/*/SKILL.md` (including `.grok/skills/`, `.claude/skills/`, `~/.agents/skills/`), root `AGENTS.md`, and `.mcp.json`, and supports `npx skills add SaisandeepKv/genoryx-skills -a grok` plus `grok mcp add --transport http genoryx-admin https://genoryx.com/api/mcp/admin`.
2. **Grok Web & Mobile (`grok.com`, iOS, Android):** Does **not** have a native one-click GitHub `SKILL.md` repository installer today. Instead, it supports:
   - **Custom MCP Connectors** (`grok.com/connectors` → New Connector → Custom; public HTTPS URL `https://genoryx.com/api/mcp/admin` or `/api/mcp/team`, Client ID `genoryx-team-grok`, PKCE with blank Client Secret);
   - **Grok Projects** (persistent Project Instructions + uploaded reference files with automatic agentic search);
   - **Grok Skill Creator** (conversational skill creation stored under Settings → Plugins → Yours).
   - Therefore, this repo ships a dedicated `grok/` install pack (`grok/README.md`, `grok/PROJECT_INSTRUCTIONS.md`, `grok/SKILL_CREATOR_PROMPT.md`) alongside root `AGENTS.md`, and explicitly documents Genoryx's server-enforced **`noGrok` rule** (`propose_patient_task` and `patient_task_detail` are hard-refused on Grok connectors).
