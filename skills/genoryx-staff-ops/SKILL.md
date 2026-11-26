---
name: genoryx-staff-ops
description: Manage clinic staff attendance, flagged check-ins, shifts, week-offs, holidays, leave approvals/balances, Staff tasks, team announcements, staff directory changes, and reporting calendar submissions. Use when checking who is in, assigning or closing staff tasks, approving leave, fixing attendance, updating rosters, or adding/removing staff.
compatibility: Requires Genoryx Admin MCP with staff scope (plus write scope and linked Staff member record for proposals).
metadata:
  author: Genoryx
  version: "1.0.1"
---

# Staff Operations, Attendance, Leave & Tasks

Apply the clinic-wide rules in the `genoryx-admin` skill (Universal Safety Rules) to every step here: previews verbatim, names exact, branches from the server's list, times in IST, clinical decisions left to the doctor.

Handle daily StaffOps reads and safe draft-confirmed changes across attendance, leave, tasks, rosters, and reporting.

## Workflows

### 1. Attendance & Check-Ins
1. **Today's presence:** `who_is_in` or `team_today`.
2. **Person history / analytics:** `attendance_for` (`person`, `from`, `to` — max 62 days), `attendance_intelligence`, `flagged_checkins`.
3. **Disambiguate names first:** Call `staff_directory` (or read `genoryx://staff/directory`) if a name could match more than one person. **Known gotcha:** if two staff members share a word and one name contains a title word like `Doctor` or `Dr`, pass their exact staff UUID from `staff_directory` to avoid name-matcher ambiguity.
4. **Fix attendance or approve offsite check-in:**
   - `propose_offsite_decision` or `propose_attendance_fix` → show preview → `confirm` after explicit yes.
   - Note: Payroll-locked months are refused at both propose and confirm.

### 2. Staff Tasks & Announcements
1. **Inspect tasks:** `tasks` (filters: `open`, `overdue`, `done_by_staff`, `person`), `task_detail`, `task_attachments`, `task_report`, `task_templates`.
2. **Give a task:**
   - Verify assignee via `staff_directory` if unclear.
   - If attaching a file: call `start_task_upload` → give user the 15-min upload link → wait until they upload.
   - Call `propose_task` (`person`, `what`, optional `due_at` ISO 8601 with `+05:30`, `category`, `reminder_policy`).
   - Show preview verbatim → call `confirm` only after explicit yes.
3. **Nudge, close, reopen, or cancel:**
   - `propose_task_nudge` / `propose_task_close` → preview → `confirm` after yes.
   - `propose_task_cancel` → **destructive 2-step**: ask user for reason → propose → arm (`confirm` step 1) → user types exact `type_to_confirm` phrase → `confirm(confirm_id, typed)`.
4. **Team announcement:** Read `announcement_board`; send via `propose_announcement` (`audience`: `everyone | role | people`) → preview → `confirm` after yes.

### 3. Leave & Permissions
1. **Read:** `leave_requests`, `leave_plan`, `leave_for`, `leave_balance`, `leave_balances`, `leave_history`.
2. **Approve or decline pending ask:** `propose_leave_decision` (`id`, `kind`: `leave | permission`, `approve`, optional `reason`) → preview → `confirm` after yes. Nobody can decide their own request.
3. **Cancel approved leave:** `propose_leave_cancel` → **destructive 2-step** (typed `CANCEL LEAVE <name>`).
4. **Policy or balance setup:** `propose_leave_balances_setup`, `propose_leave_policy` → preview → `confirm` after yes.

### 4. Roster, Shifts, Holidays, People & Settings
1. **Read:** `staff_directory`, `shifts`, `week_offs`, `holidays`, `team_settings`, `staffops_settings`, `reporting_calendar`, `report_submissions`, `team_events_since`.
2. **Schedule & roster updates (direct confirm after yes):** `propose_duty_change`, `propose_duty_copy`, `propose_week_offs`, `propose_shift`, `propose_holiday`, `propose_national_holidays`, `propose_task_template`, `propose_team_settings`, `propose_staffops_settings`, `propose_branch_geofence`, `propose_report_submit`.
3. **Add / update / import staff:** `propose_staff_add` (role must match active `staff_roles` label/code), `propose_staff_update`, `propose_staff_import` (at confirm, `rows` can pick specific rows).
4. **Destructive removals:**
   - `propose_shift_remove`, `propose_holiday_remove`, `propose_template_remove`: **2-step typed confirm** → executes on step 2.
   - `propose_staff_remove`: **2-step typed confirm (`REMOVE <name>`) + Send-on-Web tap**. Requires `exit_date` and `reason`. If the person holds an active admin login, disable their admin login first via `genoryx-exports-admin`.

## Never Do

- Never confirm a task, announcement, leave decision, roster change, or staff edit without the user's explicit yes to the preview.
- Never put patient names, diagnoses, lab values, or PHI into standard `propose_task` or `propose_announcement` (use `genoryx-patient-lookup` for opaque clinical tasks).
- Never ask for or expect salary/CTC, bank details, PAN, Aadhaar, or UAN (excluded from all MCP tools).
- Never self-type a destructive `type_to_confirm` phrase on the user's behalf.
- Never run StaffOps tools on a pharmacist login (server refuses all non-pharmacy tools).

## Done When

Attendance/task/leave/roster state is reported cleanly or the requested draft preview (or 2-step / `send_in_genoryx` prompt) is handed to the human.
