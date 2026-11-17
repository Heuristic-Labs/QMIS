# QMIS – P0 Regression Test Evidence

**Date:** 13–14 November 2026 (IST) · **Baseline:** `main` @ `02589d4` + uncommitted P0 changes · Local only.

## 1. Full backend suite

```bash
cd backend
python -m pytest tests/ -q --tb=short -p no:cacheprovider
```

**Result: 844 passed, 35 skipped, 0 failed** (507 s). Artifact: `docs/_audit_extracts/_p0_full_pytest.txt`.
Previous baseline (12 Nov): 820 passed, 35 skipped.

## 2. Focused suites run during implementation

| Command (from `backend/`) | Result |
|---------------------------|--------|
| `pytest tests/test_finance_actions.py tests/test_attendance_audit.py tests/test_escalations_tasks.py tests/test_tc_noc_workflow.py tests/test_admin_remaining_modules.py tests/test_p1_security_isolation.py tests/test_stationery_gate_workflows.py tests/test_demo_integrations.py tests/test_integrations_ready.py` | **77 passed** |
| `pytest tests/test_finance_actions.py` (independently) | **10 passed** |
| `pytest tests/test_demo_integrations.py tests/test_integrations_ready.py` (independently) | **12 passed** |
| `pytest tests/test_stationery_request_security.py tests/test_stationery_gate_workflows.py tests/test_maintenance_housekeeping_isolation.py` | **27 passed** |
| `pytest tests/test_enroll_fee_gate.py tests/test_admissions.py tests/test_tc_noc_workflow.py` | **32 passed** |
| `pytest tests/test_ticket_access_control.py tests/test_it_tickets_self_service.py tests/test_maintenance_housekeeping_isolation.py` | **27 passed** |
| `pytest tests/test_frontend_auth_static.py tests/test_frontend_fixes_static.py tests/test_ops_role_login_portals_suite.py` | **71 passed** |

## 3. New and changed tests

| File | Test | Covers (authorized / unauthorized / empty / error / success) |
|------|------|-------------------------------------------------------------|
| `test_finance_actions.py` | `test_stub_provider_is_not_configured_outside_development` | production config → NOT_CONFIGURED |
| | `test_stub_provider_opens_an_intent_in_development` | dev → OPEN |
| `test_stationery_request_security.py` (new) | `test_server_assigns_numbers_department_and_identity` | client-supplied department/status/identity ignored |
| | `test_duplicate_submission_with_same_client_key_is_idempotent` | duplicate submit → same id, one record |
| | `test_number_allocation_retries_when_a_number_is_taken` | DB unique constraint + retry (simulated concurrent collision) |
| | `test_requestors_cannot_create_through_item_upsert` | 400 `use_create_endpoint` |
| | `test_requestor_cannot_approve_or_change_status` | upsert 403, decide 403, status unchanged |
| | `test_departments_are_isolated_for_read_edit_and_delete` | HK vs Maint read scope; edit 403; delete 403; record intact |
| | `test_owner_can_edit_and_cancel_only_while_pending` | owner edit 200, department immutable, locked 409 after approval, cancel 200 |
| | `test_store_cannot_change_status_through_upsert` | 409 `use_decision_endpoint` |
| | `test_store_cannot_issue_against_an_unapproved_request` | 409 `not_approved`, inventory unchanged → approve → issue 200, stock 10→7, status Issued |
| | `test_deletes_are_persisted_and_owner_scoped` | owner delete persisted; approved → 409 for owner; Store delete persisted |
| | `test_unrelated_roles_cannot_create_requests` | teacher 403 |
| `test_ticket_access_control.py` (new) | `test_departments_only_list_their_own_tickets_and_it_sees_all` | read scope |
| | `test_department_can_update_its_own_ticket_without_rewriting_identity_or_history` | requester/department immutable, history append-only |
| | `test_department_cannot_touch_another_departments_ticket` | 403, status unchanged |
| | `test_department_cannot_bulk_replace_or_delete_or_create_tickets` | 403 / 403 / 400, count unchanged |
| | `test_it_whole_list_save_still_works` | IT helpdesk preserved |
| | `test_owning_department_is_notified` | HK notified, Maint not, IT notified |
| `test_enroll_fee_gate.py` | `test_waived_token_on_the_admission_form_is_not_a_waiver` (**replaces** `test_enroll_allowed_when_fee_waived`, which encoded the loophole) | 409 |
| | `test_finance_waiver_allows_enrolment_and_only_finance_can_waive` | Admin 403, PRM 403, empty reason 422, queue lists → waive 200 → idempotent → queue empty → enrol 200 |
| | `test_textual_waived_fee_amount_is_not_zero` | "waived" / "Free" / "NA" → 409 |
| | `test_receipt_with_the_same_name_but_another_admission_is_rejected` | 409 |
| | `test_receipts_must_cover_the_registration_fee` | 1000 of 5000 → 409; +4000 → 200 |
| | `test_unsettled_receipt_statuses_do_not_count` | "Pending clearance", "Processing", "" → 409 |
| `test_attendance_audit.py` | `test_create_logs_initial_values` | exact `new` dict and `changed` list restored |
| `test_escalations_tasks.py` | director assignees | exact set |
| `test_tc_noc_workflow.py`, `test_admin_remaining_modules.py` | NOC helpers | all NOCs approved through the API (no DB patching); asserts none pending |
| `test_p1_security_isolation.py` | `test_teacher_cannot_delete_or_wipe_ops_library` | delete → **403** exactly; record still present |

## 4. Frontend unit tests (pure modules, Node test runner)

```bash
node --test backend/scripts/_test_campus_load_guard.mjs backend/scripts/_test_fee_live_stats.mjs backend/scripts/_test_list_filtering.mjs
```

**19 passed, 0 failed.** Load guard covers cold open, slow load, failed first load, empty server list allowed after load, a loaded collection staying trusted when a refresh fails, and logout clearing. Fee stats cover empty data producing zero totals with no fallback, defaulter aging, outstanding by grade, receipts by month and payment mode, concession grouping, and the IST date-key fix.

## 5. Frontend production build

```bash
npm run build
```

**PASS** (built in ~1 min; existing chunk-size warnings only). Run after Phases 2–4, after Phase 5, and as the final build.

## 6. Browser UAT (real UI actions)

**Environment:** local API `127.0.0.1:8000` (database `localhost:5432/qmis_erp`, `ENVIRONMENT=development`, integrations forced to stub, CORS extended for this process only) and QMIS Vite on `127.0.0.1:5180`. Port 5173 is another project's dev server and was not used; an earlier run against it failed at login and touched nothing in QMIS.

### 6a. `docs/_audit_extracts/_p0_browser_uat.py` → `_p0_browser_uat_results.json` — **9 / 9 passed**

| # | Workflow (UI steps) | Evidence |
|---|---------------------|----------|
| 1 | HK fills **Request Product**, submits, **reloads** | UI row `REQ-ST-0004 · UAT P0 Mop … · 2 · Housekeeping · Pending`; server id `REQ-ST-0004`, department Housekeeping |
| 2 | Maintenance opens Store Requests | API rows visible to Maint: 0; HK item absent in UI; "Earlier Maintenance Store Requests" visible |
| 3 | Issue before approval (API), then Store clicks **Approve**, reloads | issue → 409 `not_approved`; server status Approved |
| 4 | PA cold-opens ATR page, reloads | server ATR ids identical before/after; UI "No action taken reports yet." |
| 5 | Account Head opens Defaulters / Receipt Management / Concessions, opens Export | no demo markers on any tab; "Showing 4 of 4 receipt(s)" = "4 record(s) ready to export" |
| 6 | Admission with `RegFeeStatus:Waived` + fee 5000; Account Head waives in **Registration Fee Waivers** with reason, reloads | token enrol 409; Admin waiver 403; row gone after waiver; enrol 200 |
| 7 | HK opens Tickets, opens own ticket, sets **In Progress**, **Update Status**, reloads | Facilities ticket not visible to HK; HK bulk replace 403; server status In Progress; history 2 entries |
| 8 | Front Office opens Lost & Found (no server access) | error state shown; **Add Entry disabled**; no localStorage copy |
| 9 | JD Audit Escalations → Export | sample-data message; Export button disabled |

### 6b. `docs/_audit_extracts/_p0_atr_browser_uat.py` → `_p0_atr_browser_uat_results.json` — **4 / 4 passed**

| Scenario | Method | Result |
|----------|--------|--------|
| Existing real ATR records | Seeded one ATR via API, open + reload | shown both times; 0 PUTs; server ids unchanged |
| Slow API | GET held by request interception | "Loading action taken reports…" shown; 0 PUTs while loading |
| Failed API | GET aborted | error message shown; no demo rows; 0 PUTs; server ids unchanged |
| Refresh after failure | reload without interception | real records displayed again |

### Not browser-verified

- ATR **save after successful load** through ExecuteAudit (covered by code path and guard unit tests).
- Downloaded Excel/PDF files opened in Excel or a PDF viewer.
- True multi-browser concurrent request submission (collision path covered by a deterministic backend test).

## 7. Direct API authorization checks (local)

Covered in 6a: HK→Maint request isolation, issue-before-approval 409, Admin waiver 403, HK ticket bulk replace 403, waived-token enrol 409, enrol after Finance waiver 200.
