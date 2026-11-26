---
name: genoryx-exports-admin
description: Generate bulk CSV/Tally exports, zero-PHI operational reports, Rival Intel share links, one-time upload links, clinic setup/locations/doctors/jobs/messaging settings, super-admin user access changes, and physician-super-admin clinical catalogue sign-offs. Use when exporting clinic data, inviting/disabling admins, updating clinic settings or background jobs, generating upload links, or signing catalogue molecules/sets/tiers.
compatibility: Requires Genoryx Admin MCP with settings, business.read, messages, money, or leads scopes (super_admin required for admins tools and loyalty export; physician super_admin required for catalogue sign-offs).
metadata:
  author: Genoryx
  version: "1.0.1"
---

# Exports, Reports, Clinic Setup, Admins & Catalogue

Apply the clinic-wide rules in the `genoryx-admin` skill (Universal Safety Rules) to every step here: previews verbatim, names exact, branches from the server's list, times in IST, clinical decisions left to the doctor.

Handle high-trust administrative operations where **file exports, share links, admin access changes, public clinic setup changes, and physician catalogue sign-offs never execute from MCP — they require a human tap on `/admin/staffcloud/send` (and fresh 2FA for admin user changes).**

## Workflows

### 1. Bulk Exports & Operational Reports
1. **Zero-PHI deterministic PDF/CSV operational reports (read-only):**
   - Call `report_document` (`report`: `lead_status | expense_summary | bill_mismatches | attendance_tasks`, `from`, `to`, `format`: `pdf | csv`).
2. **Bulk Exports (Send-on-Web ONLY across ALL faces — file never enters chat):**
   - Pick the exact export tool:
     - `propose_export_leads` (Leads CSV)
     - `propose_export_wa_orders` (WhatsApp orders)
     - `propose_export_loyalty` (Loyalty data — **super_admin only**)
     - `propose_export_invoices` (Invoices CSV)
     - `propose_export_expenses` (Expenses CSV)
     - `propose_export_tally` (Tally accounting file)
     - `propose_export_ads_csv` (AdScope Google Ads Editor CSV)
     - `propose_export_strategy_report` (Strategy Lab report)
   - Show the preview verbatim and give the **`send_in_genoryx` link**. The human's tap builds the file and yields a **15-minute single-use session-bound download link** inside Genoryx (logged to `audit_log`).
3. **Rival Intel Share Link (Send-on-Web ONLY across ALL faces):**
   - Call `propose_rival_share_link` (`tab`: `today | landscape | tracked | changes | claims | ask`, optional `ttl_seconds`).
   - Show preview and **`send_in_genoryx` link**. Warn the user the link is an unrevocable bearer snapshot until expiry and appears only inside Genoryx.

### 2. Super-Admin User Management (`admins` — `super_admin` + `settings` scope)
1. Call `admins` to inspect current admin logins, roles, physician marks, and module grants.
2. **Non-destructive admin changes (Send-on-Web + Fresh TOTP `aal2` ≤ 5 min):**
   - `propose_admin_invite`, `propose_admin_invite_resend`, `propose_admin_role`, `propose_admin_access`, `propose_admin_disable` (restore), `propose_admin_alerts`.
   - Show preview and **`send_in_genoryx` link**. Tell the user they will verify a fresh authenticator code inside Genoryx.
3. **Disable or remove an admin (Destructive 2-step + Send-on-Web + Fresh TOTP `aal2`):**
   - Ask for reason → `propose_admin_disable` (disable) or `propose_admin_remove` → arm → user types `DISABLE <email>` or `REMOVE <email>` → `confirm(confirm_id, typed)` → **`send_in_genoryx` link** (fresh 2FA inside Genoryx).

### 3. Clinic Setup, Locations, Doctors, Messaging & Background Jobs (`settings` / `messages`)
1. **Read:** `clinic_setup`, `locations`, `doctors`, `social_links`, `site_settings`, `jobs`, `messaging_channels` (zero secrets), `messaging_overview`, `wa_templates`.
2. **Ask before AI helpers:** `location_ai`, `doctor_ai`, `wa_template_ai_check`.
3. **Internal edits (direct confirm after yes):** `propose_signer_email`, `propose_my_alerts` (requires verified WhatsApp number in Settings), `propose_job_schedule`, `propose_email_reports`.
4. **Public website / external API / job runs (Send-on-Web tap only):** `propose_setup` (super_admin), `propose_location` (save), `propose_doctor` (save), `propose_social_link`, `propose_site_settings`, `propose_job_run`, `propose_wa_template_sync`, `propose_wa_template_add`.
5. **Destructive removals (2-step typed + Send-on-Web tap):** `propose_location` (remove), `propose_doctor` (remove), `propose_job_run` (health-retention delete — permanently deletes health data!).

### 4. Clinical Catalogue & Services (`catalogue_*`)
1. **Read:** `catalogue_molecules`, `catalogue_products`, `catalogue_sets`, `catalogue_tiers`, `catalogue_services`.
2. **Draft edits (direct confirm):** `propose_catalogue_molecule`, `propose_catalogue_product` (raising `drugSchedule` to `h|h1|x|ndps` holds open pharmacy orders!), `propose_catalogue_set`, `propose_catalogue_tier`, `propose_catalogue_service`.
3. **Physician Super-Admin Sign-Offs (Send-on-Web tap only — `isPhysicianSuperAdmin`):**
   - `propose_catalogue_molecule_sign`, `propose_catalogue_set_sign`, `propose_catalogue_tier_sign`, `propose_catalogue_product_verify`, `propose_catalogue_product_match`.
   - Withdraw signed set: `propose_catalogue_set_withdraw` (**2-step typed `WITHDRAW ...` + Send-on-Web tap**).

### 5. One-Time Upload Links (`ADMIN_MCP_UPLOADS=on`)
Call `start_media_upload`, `start_receipt_upload`, `start_bank_csv_upload`, `start_wa_catalogue_upload`, or `start_patients_upload`. Give the user the 15-minute `/admin/uploads` link, then poll the same tool with `upload_id` after they upload.

## Export Ranges

- `propose_export_leads` exports every lead; it takes no date range. Say so when asked for a month, and offer `report_document` `lead_status` over that month (counts, zero PHI) or the full export to filter in a spreadsheet.

## Never Do

- **Never ask the user for a 2FA / TOTP / authenticator code in chat.**
- Never claim an export file was generated, a share link minted, an admin invited/disabled, or a catalogue decision signed from MCP — only `/admin/staffcloud/send` completes them.
- Never expect or request API keys, webhook secrets, or credentials from `messaging_channels` or `site_settings`.
- Never run health-retention deletes (`propose_job_run` delete) without explicit user reason, 2-step typed confirmation, and in-app Send tap.

## Done When

The requested read completes or the exact draft preview and `send_in_genoryx` link (or upload link) is delivered to the human with zero secret or file-row leakage.
