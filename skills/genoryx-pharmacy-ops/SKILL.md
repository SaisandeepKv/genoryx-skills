---
name: genoryx-pharmacy-ops
description: Pharmacy work at every branch - whether a medicine is low, how much is left, what expires soon, sales, suppliers, price agreements, purchase bills, overcharges, stock-in, supplier dues, tally and IV Consult stock - and draft supplier reorders or bill actions. Use for any medicine or stock question (even two words, like 'Dolo low?'), reordering, expiry checks, purchase bills or overcharges, suppliers, or IV drip stock.
compatibility: Requires Genoryx Admin MCP with pharmacy scope (doctor, admin, or pharmacist; doctor-only for sending supplier orders and credit notes).
metadata:
  author: Genoryx
  version: "1.0.1"
---

# Pharmacy Stock, Reorders, Suppliers & Bills

Apply the clinic-wide rules in the `genoryx-admin` skill (Universal Safety Rules) to every step here: previews verbatim, names exact, branches from the server's list, times in IST, clinical decisions left to the doctor.

Run read-only stock and supplier audits, then build safe draft reorders, bill actions, and threshold changes. **Supplier orders, credit notes, and bill payments never execute from MCP — they require the doctor's or admin's tap inside Genoryx.**

## Workflows

### 1. Stock Check & Reorder Draft (Stock → Supplier Order)
1. Call `pharmacy_branches` (if multi-branch) to identify active branch slugs/IDs.
2. Call `stock_low` and `stock_expiring` (or `pharmacy_today_depth` / `stock_v3_search` / `stock_lookup` / `stock_list` with `show: "out" | "no_sale"`).
3. Call `suppliers` and `supplier_orders` with `{ "status": "open" }` so you do not duplicate items already on order.
4. Group suggested reorder lines **one order per supplier** and ask the user to edit or approve quantities/suppliers first.
5. For each supplier order the user approves, call `propose_supplier_order` (`supplier`, `lines`).
6. **Doctor vs non-doctor handoff:**
   - **If caller is the clinic's doctor:** show the preview verbatim and the **`send_in_genoryx` link**. The order goes to the supplier only when the doctor taps Send in Genoryx.
   - **If caller is an admin or pharmacist (non-doctor):** show the preview and state whether it was routed to the doctor on the Staff line. Only the doctor sends supplier orders.

### 2. Purchase Bills, Overcharges, Stock-In & Payment
1. **Upload a new bill:** Call `start_bill_upload` → give the user the 15-minute `/admin/pharmacy/bills/upload` link → once uploaded, poll `start_bill_upload` with `upload_id` → show preview → `confirm` after explicit yes to register the bill.
2. **Audit bills & variances:** `purchase_bills`, `purchase_bill_search`, `purchase_bill_detail`, `overcharges`, `supplier_dues`, `pharmacy_sales`, `pharmacy_tally`.
   - Note: `pharmacy_tally` omits RevenueIQ bills unless the caller also holds `revenue-iq` + `money` scope (never shown to pharmacist-only logins).
3. **Stock in a bill:** Read `bill_stock_in_entries` → `propose_bill_stock_in` → show preview → `confirm` after explicit yes.
4. **Mark a supplier bill paid:** `propose_bill_pay` → show preview and **`send_in_genoryx` link** (money/expense action — Send-on-Web tap only).
5. **Request a supplier credit note (doctor only):** `propose_credit_note` → show preview and **`send_in_genoryx` link**.

### 3. Suppliers, Price Agreements, Batches & Thresholds
1. **Read:** `suppliers`, `pharmacy_suppliers_depth`, `app_stock_batches`.
2. **Direct confirm after yes:** `propose_supplier_add`, `propose_supplier_edit`, `propose_price_agreement`, `propose_price_agreement_edit`, `propose_batch_receive`, `propose_batch_verify`, `propose_low_stock_threshold`, `propose_reorder_level`, `propose_supplier_whatsapp` (turning WhatsApp ON is doctor-only).
3. **Destructive 2-step:**
   - `propose_supplier_remove` → 2-step typed `ARCHIVE <supplier>` → executes on step 2 (soft archive; bills/orders stay on record).
   - `propose_batch_quarantine` (`QUARANTINE ...`) and `propose_price_agreement_edit` ending an agreement (`END ...`) → **2-step typed confirm + Send-on-Web tap**.

### 4. IV Consult Non-Clinical Stock
1. Call `iv_stock` (reads `iv_catalog` and `iv_ingredient_library` availability flags).
2. To toggle an item in/out of stock (admin/super_admin only): call `propose_iv_stock` (`slug` from `iv_stock`, `in_stock`) → preview → `confirm` after explicit yes.

## Reading Stock Right

- **"Is X low?" / "what is low?":** call `stock_low` once per branch. `branch: "all"` adds the branches together, so one branch's shortage can vanish from the total.
- **Units:** `stock` counts units as eVital stores them; `pack` says what one strip holds. Report units, or convert (units ÷ strip size) and say you converted.
- **Sales as a file:** no tool makes a sales PDF (`report_document` kinds are `lead_status`, `expense_summary`, `bill_mismatches`, `attendance_tasks`). Give the sales as a table the user can copy.
- **Patient questions from a pharmacist:** patient records are outside the pharmacist role. Say so and send them to the front desk or doctor.

## Never Do

- **Never say a supplier order, credit note, or bill payment was sent or paid** after `propose_*` — only a tap on `/admin/staffcloud/send` executes it.
- **Never suggest drug substitutes, generic equivalents, salts, or patient dosages.** Pharmacy tools intentionally exclude chemical salt composition and clinical dispensing advice.
- Never confirm a bill registration, stock-in, threshold edit, or IV toggle without the user's explicit yes.
- Never attempt non-pharmacy tools when signed in as a pharmacist (server blocks them).

## Done When

Stock/bill/supplier facts are accurately summarized with open orders checked, and every order, bill payment, or credit note stops at its preview and `send_in_genoryx` (or doctor handoff) without ever claiming it was sent.
