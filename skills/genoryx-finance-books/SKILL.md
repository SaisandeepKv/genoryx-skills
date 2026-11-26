---
name: genoryx-finance-books
description: Manage RevenueIQ unpaid invoices, Razorpay payment links, payment/refund logging, clinic expenses, Day close, Books/bank reconciliation, GST/TDS/26AS, deferred revenue, and Memberships & Rewards renewals and points. Use when chasing unpaid invoices, creating payment links, logging expenses, reconciling bank lines, preparing GST, or reviewing loyalty renewals and points.
compatibility: Requires Genoryx Admin MCP with money scope (plus super_admin for GST filing records, loyalty erase/config, and above-limit points adjustments).
metadata:
  author: Genoryx
  version: "1.0.1"
---

# Finance, RevenueIQ Invoices, Books & Loyalty

Apply the clinic-wide rules in the `genoryx-admin` skill (Universal Safety Rules) to every step here: previews verbatim, names exact, branches from the server's list, times in IST, clinical decisions left to the doctor.

Audit invoices, expenses, Books, and Memberships & Rewards, and draft financial updates with strict money/statutory guardrails. **Payment links, link cancellations, invoice voids, loyalty points/prices/erasures, GST filing records, and paid Books AI runs never execute from MCP — they require a human tap inside Genoryx.**

## Workflows

### 1. Chase Unpaid Invoices & Record Payments
1. Call `invoices` with `{ "sort": "late" }` (or filter by `status: "open" | "draft" | "paid"`).
2. Inspect one invoice via `invoice` (`invoice` ID) or generate a shareable link via `invoice_pdf`.
3. Check Razorpay payment link status via `payment_link_status` (`invoice`, optional `refresh: true` to poll Razorpay and sync paid status).
4. **Create or issue invoice / record payment or refund (direct confirm after yes):**
   - Look up patient via `invoice_patient_search` if needed; check GST class via `invoice_gst_classify` (AI — ask first).
   - `propose_invoice`, `propose_invoice_issue`, `propose_invoice_payment` (payment or refund) → show preview verbatim → `confirm` only after explicit yes.
5. **Create or cancel a Razorpay payment link (Send-on-Web tap only):**
   - `propose_payment_link` (invoice must be issued first) or `propose_payment_link_cancel` → show preview and **`send_in_genoryx` link**.
6. **Void an invoice (Destructive 2-step + Send-on-Web tap — irreversible & cancels Razorpay link):**
   - Ask user for reason → `propose_invoice_void` → arm → user types `VOID <invoiceNumber>` → `confirm(confirm_id, typed)` → **`send_in_genoryx` link**.

### 2. Expenses, Day Close & RevenueIQ Books
1. **Daily totals & expenses:** `day_close`, `expenses`, `expense_entries`, `payments`, `eka_visits_summary` (admin only, counts-only).
2. **Add / edit expense (direct confirm):** `propose_expense` (valid categories: Rent, Salaries, Equipment, Consumables, Utilities, Marketing, Insurance, Maintenance, Software, Miscellaneous, Pharmacy purchases) → preview → `confirm` after yes.
   - Archive expense: `propose_expense_archive` (**destructive 2-step** `ARCHIVE ...`).
   - Upload receipt or bank CSV: `start_receipt_upload` / `start_bank_csv_upload` → 15-min upload link.
3. **Books & reconciliation:** Read `books_dashboard`, `books_bank`, `books_tax`, `books_deferred`, `books_settings`.
   - Ask user before AI tools (`books_ai_forecast`, `books_ai_report`, `books_ai_explain`, `books_ai_recon_suggest`).
   - Direct confirm after yes: `propose_expense_category`, `propose_bank_reconcile`, `propose_tds_26as`, `propose_deferred_action`, `propose_books_settings`, `propose_webhook_reprocess`.
   - **Send-on-Web tap only (paid AI / statutory):** `propose_books_pipeline`, `propose_gst_prepare`.
   - **Destructive 2-step + Send-on-Web tap:** `propose_expense_category_delete`, `propose_gst_filing_status` (**super_admin only** statutory GST filing record).

### 3. Memberships & Rewards (Loyalty)
1. **Renewals due:** Call `loyalty_memberships` with `{ "status": "renewal_due" }`, then `{ "status": "active" }` (pick expiring within 14 days). Also read `loyalty_summary`, `loyalty_member` / `loyalty_members`, `loyalty_patient_search`, `loyalty_codes`, `loyalty_referrals`, `loyalty_programme`.
2. **Optional reminder draft (AI — ask first, sends nothing):** `loyalty_ai_draft` (`kind`: `welcome | points_expiring | renewal_due | level_up | birthday`).
3. **Money/points actions (Send-on-Web tap only):** `propose_points_adjust` (pass `reverses` ID to reverse an earlier adjustment; above staff limit needs super_admin), `propose_loyalty_enrol`, `propose_redemption`, `propose_referral`, `propose_membership` (recording a renewal records payment only — nothing is charged).
4. **Internal status/config (direct confirm):** `propose_redemption_step`, `propose_loyalty_optout`, `propose_reward`, `propose_loyalty_config`.
5. **Destructive 2-step:**
   - Direct on step 2: `propose_membership_cancel`, `propose_loyalty_remove`.
   - **2-step + Send-on-Web tap (irreversible / returns points):** `propose_redemption_cancel`, `propose_loyalty_erase` (super_admin only).

## Money Is Role-Scoped

- Collections, payments and Day close need RevenueIQ on the login. When those tools are missing (a front-desk login), say the login has no RevenueIQ and name who to ask; other summaries are not a route to the same numbers.

## Never Do

- **Never claim a payment link was created/cancelled, an invoice voided, loyalty points adjusted, a GST filing recorded, or a patient charged** until the user taps `send_in_genoryx`.
- Never share bank account numbers, IFSC, UPI IDs, vendor PANs, or eka.care credentials (excluded by server).
- Never send payment links directly to patients from chat — give the link to staff to share.
- Never confirm a payment/refund recording without confirming the exact amount, method, and invoice with the user.

## Done When

Overdue balances, reconciliation state, or upcoming renewals are clear, internal entries stop for explicit confirmation, and every money/statutory/destructive-external draft ends with its preview and `send_in_genoryx` link.
