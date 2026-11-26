# Genoryx Admin Skills

Workflow-first agent skills, a Claude Code plugin + marketplace, an OAuth-only `.mcp.json`, and a Grok install pack for the **535-tool Genoryx Admin MCP server** (`https://genoryx.com/api/mcp/admin`).

Instead of forcing an AI agent to guess across 535 tools, this repository organizes clinic operations into **1 top-level router skill** plus **10 job-oriented skills** with strict human-in-the-loop safety guardrails, Anthropic `skill-creator`-style evals, and full reference documentation.

---


## For an AI assistant (Grok, Claude, ChatGPT, Cursor)

If a user asks you to "set up the Genoryx skills", read these files from this public repository and follow them:

- `AGENTS.md`: the rules and the skill router
- `grok/PROJECT_INSTRUCTIONS.md`: the instructions to load into a Grok Project
- `skills/*/SKILL.md`: one skill per clinic job
- `reference/TOOLS.md`: the full tool reference

Raw base URL: `https://raw.githubusercontent.com/SaisandeepKv/genoryx-skills/main/`

### Connecting the MCP server (client ID by app)

| App | Server URL | Client ID |
|---|---|---|
| Grok (grok.com / Grok app) | `https://genoryx.com/api/mcp/admin` | `genoryx-team-grok` (leave the secret empty) |
| Cursor, Claude Code, other MCP clients | `https://genoryx.com/api/mcp/admin` | **leave empty**: the app registers itself |

Use `genoryx-team-grok` only in Grok. Its sign-in returns only to grok.com, so any other app with that ID gets "This sign-in link is not valid".

Every user signs in with their own Genoryx admin login. Nothing is sent or paid without a person tapping **Send in Genoryx**.

## Install

### Claude Code (Plugin Marketplace)

Inside Claude Code:

```text
/plugin marketplace add SaisandeepKv/genoryx-skills
/plugin install genoryx-admin@genoryx-skills
```

Then invoke the router anytime with:

```text
/genoryx-admin:ops Give me today's clinic brief
```

> **OAuth sign-in:** The plugin bundles `.mcp.json` pointing at `https://genoryx.com/api/mcp/admin` (OAuth 2.1 + PKCE, zero secrets). On first use, Claude Code opens Genoryx's admin consent screen. If `ADMIN_MCP_OPEN_CLIENTS` is off and you are connecting via the fixed Claude Code client instead, register manually:
> ```bash
> claude mcp add --transport http --client-id genoryx-team-claude-code --callback-port 47681 genoryx-admin https://genoryx.com/api/mcp/team
> ```

### Agent Skills CLI (`npx skills add`)

Install all 11 skills (works for Claude Code, Grok Build CLI, Codex, Cursor, and other Agent Skills clients):

```bash
npx skills add SaisandeepKv/genoryx-skills
```

Or target a specific client / skill:

```bash
npx skills add SaisandeepKv/genoryx-skills -a claude-code
npx skills add SaisandeepKv/genoryx-skills -a grok
npx skills add SaisandeepKv/genoryx-skills --skill genoryx-pharmacy-ops
```

### Grok (`grok.com` Web/Mobile & Grok Build CLI)

- **Grok Build CLI (`grok`):** Natively reads `SKILL.md`, `AGENTS.md`, and `.mcp.json`:
  ```bash
  npx skills add SaisandeepKv/genoryx-skills -a grok
  grok mcp add --transport http genoryx-admin https://genoryx.com/api/mcp/admin
  ```
- **Grok Web & Mobile (`grok.com`):** `grok.com` does not currently have a native GitHub `SKILL.md` repo installer. Follow [`grok/README.md`](grok/README.md) to connect the Custom MCP Connector (`genoryx-team-grok`, PKCE, blank secret) and paste [`grok/PROJECT_INSTRUCTIONS.md`](grok/PROJECT_INSTRUCTIONS.md) + upload [`reference/TOOLS.md`](reference/TOOLS.md) into a Grok Project (or use [`grok/SKILL_CREATOR_PROMPT.md`](grok/SKILL_CREATOR_PROMPT.md)).

---

## Included Skills (11)

| Skill | Role | What It Covers |
|---|---|---|
| [`genoryx-admin`](skills/genoryx-admin/SKILL.md) | **Router** | Picks the right job skill and enforces clinic-wide draft, confirm, privacy, and clinical safety rules |
| [`genoryx-daily-brief`](skills/genoryx-daily-brief/SKILL.md) | Job | Read-only morning clinic brief, Command Center action queue, end-of-day PM close |
| [`genoryx-staff-ops`](skills/genoryx-staff-ops/SKILL.md) | Job | Attendance, check-ins, shifts, week-offs, holidays, leave approvals/balances, Staff tasks, announcements, staff directory |
| [`genoryx-pharmacy-ops`](skills/genoryx-pharmacy-ops/SKILL.md) | Job | Multi-branch stock, low/expiring items, suppliers, reorder drafts (doctor-only send), purchase bills, bill stock-in, overcharges, tally, IV stock |
| [`genoryx-bookings-desk`](skills/genoryx-bookings-desk/SKILL.md) | Job | Arrivals, front-desk queue, appointments, reschedules, cancellations, callbacks, waitlist, booking setup |
| [`genoryx-leads-crm`](skills/genoryx-leads-crm/SKILL.md) | Job | Leads CRM pipeline, PatientPulse follow-ups/journeys/campaigns, WhatsApp Commerce inbox/orders/catalogue |
| [`genoryx-patient-lookup`](skills/genoryx-patient-lookup/SKILL.md) | Job | Read-only Class C patient lookup, doctor morning queues, pre-visit briefs, clinical holds, opaque patient tasks (`noGrok`) |
| [`genoryx-finance-books`](skills/genoryx-finance-books/SKILL.md) | Job | RevenueIQ unpaid invoices, payment links, expenses, Day close, Books/GST/TDS/bank recon, loyalty renewals & points |
| [`genoryx-content-website`](skills/genoryx-content-website/SKILL.md) | Job | Blog, clinic updates, treatments, gallery, RepGuard reviews/testimonials, Local Pulse GMB, Content Studio |
| [`genoryx-growth-ads`](skills/genoryx-growth-ads/SKILL.md) | Job | Search Studio SEO, AI Search visibility, AdScope ads/budgets, Rival Intel, GrowthMap, Strategy Lab, analytics |
| [`genoryx-exports-admin`](skills/genoryx-exports-admin/SKILL.md) | Job | Bulk CSV/Tally exports, operational reports, Rival share links, clinic setup, super-admin users (fresh 2FA), catalogue sign-offs, upload links |

---

## Core Safety Architecture

- **Draft → Human Confirm:** Every write creates a 24-hour `team_drafts` preview (`confirm_id`). Skills always show the preview verbatim and wait for explicit approval in chat.
- **Send-on-Web Boundary (`/admin/staffcloud/send`):** Actions that leave the clinic (messages, supplier orders, bookings, public publishes), move money/points/budgets, start paid/background jobs, export files, mint share links, edit admins (fresh TOTP `aal2`), or apply physician catalogue sign-offs **never execute via MCP `confirm`** — only a human tap inside Genoryx executes them.
- **Destructive 2-Step Confirmation:** Removals, deletes, cancellations, voids, withdrawals, and `discard_preview` require a stated reason, a step-1 arming call, and the user typing an exact `type_to_confirm` phrase (plus a final in-app Send tap for irreversible/external removals).
- **Clinical & Privacy Isolation:** Class C clinical reads require `clinical.read` scope + clinical role + per-patient fail-closed `member_access_log`, preserve holds verbatim, never leak into non-clinical tools, and enforce `noGrok` on patient tasks.

---

## Reference & Verification

- [`reference/TOOLS.md`](reference/TOOLS.md) — Complete catalog of all **535 Admin MCP tools**, switches, scopes, data classes, draft kinds, resources, prompts, and workflows
- [`reference/AUTHORING.md`](reference/AUTHORING.md) — Primary-source authoring principles (Matt Pocock + Anthropic `skill-creator` + Claude Code plugins + Grok)

> **Security & privacy:** This repository contains zero secrets, OAuth tokens, API keys, patient data, real member names, or production data. All examples and eval fixtures are synthetic.
