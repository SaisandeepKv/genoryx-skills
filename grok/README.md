# Using Genoryx Admin Skills with Grok

Grok has **two distinct surfaces** with different skill-loading capabilities:

1. **Grok Build CLI (`grok`)** — natively supports `skills/*/SKILL.md`, `AGENTS.md`, `.mcp.json`, and `npx skills add`.
2. **Grok Web & Mobile (`grok.com`, iOS, Android)** — does **not** currently have a native one-click GitHub `SKILL.md` repository installer. Use **Custom MCP Connectors + Grok Projects** (and optionally Grok's built-in **Skill Creator**) with the files in this folder.

---

## Option A: Grok Build CLI (`grok`) — Native `SKILL.md` + MCP

```bash
# 1. Install all 11 skills directly into Grok Build (.grok/skills)
npx skills add SaisandeepKv/genoryx-skills -a grok

# 2. Connect the Genoryx Admin MCP server (OAuth 2.1 + PKCE; no client secret)
grok mcp add --transport http genoryx-admin https://genoryx.com/api/mcp/admin
```

Grok Build CLI also reads the repository root `AGENTS.md` and `.mcp.json` automatically if you work inside a local clone.

---

## Option B: Grok Web & Mobile (`grok.com`) — Custom Connector + Grok Project

### Step 1: Connect the Genoryx Admin MCP Server (Once)

Requires a Grok plan with Custom Connectors, an active Genoryx admin login linked to a current StaffOps Staff member record, and `grok_connector_ready` enabled in Genoryx StaffOps → Team settings.

1. Open [grok.com/connectors](https://grok.com/connectors) → **New Connector** → **Custom** *(Grok Business/Enterprise: an org admin adds it first in `console.x.ai` → Grok Business → Connectors)*.
2. **Server URL:** `https://genoryx.com/api/mcp/admin` (or `https://genoryx.com/api/mcp/team` if `ADMIN_MCP_OPEN_CLIENTS` is off).
3. **Client ID:** `genoryx-team-grok`. Leave **Client Secret** empty (PKCE S256 only, token auth method: `none`).
4. Keep the discovered OAuth endpoints and requested scopes.
5. Sign in through Genoryx's admin sign-in (emailed code + TOTP authenticator for super admins) and tap **Allow**.

### Step 2: Create a "Genoryx Clinic Admin" Grok Project

1. Open `grok.com` → **Projects** → **New Project** (name it `Genoryx Clinic Admin`).
2. Copy the entire contents of [`PROJECT_INSTRUCTIONS.md`](PROJECT_INSTRUCTIONS.md) into **Project Instructions**.
3. Upload [`../reference/TOOLS.md`](../reference/TOOLS.md) (and optionally specific `skills/*/SKILL.md` files you use daily) as **Project Files**. Grok automatically searches uploaded Project files in every thread inside the Project.
4. Enable your `Genoryx` custom connector in the Project's chat threads.

### Step 3 (Optional): Save as a Reusable `grok.com` Skill via Skill Creator

If you also want the workflows available outside the Project:
1. Start a new chat on `grok.com`.
2. Paste [`SKILL_CREATOR_PROMPT.md`](SKILL_CREATOR_PROMPT.md) to register the workflows with Grok's built-in **Skill Creator**.
3. Enable the created skill under **Settings → Plugins → Yours**.

---

## Important Server-Enforced Grok Restriction (`noGrok`)

Genoryx's Admin MCP enforces a hard **`noGrok` rule**:
- `propose_patient_task` and `patient_task_detail` are **always refused on Grok** (*"Patient details never go through Grok. Use the Claude or ChatGPT connector, or StaffOps."*).
- Do not attempt to work around this using standard non-clinical `propose_task` — never paste patient names or clinical notes into non-clinical tools. Use Claude Code, Claude, ChatGPT, or Genoryx StaffOps for clinical patient tasks.
