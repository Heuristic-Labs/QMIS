# QMIS — Full Regression Failure Triage and Release Readiness

**Date:** 12 November 2026  
**Scope:** Local development and testing only. No production data, deploy, commit, push, or merge.

---

## Executive verdict

| Gate | Result |
|------|--------|
| Full backend pytest | **820 passed**, 35 skipped, **0 failed**, **0 errors** |
| Focused ops/enrol/TC/finance/academics | **45 passed** |
| Frontend production build | **PASS** (`npm run build`) |
| Deeper browser + API UAT | **8/8 API**, **28/28 flows** |
| Production blockers from this triage | **None remaining in the pytest suite** |

Original reported baseline for this triage: **790 passed / 35 skipped / 22 failed / 8 errors**.

---

## Phase 1 — Original failures (classified)

Source: `docs/_audit_extracts/_full_pytest_triage_out.txt` (first full reproduce).

### Authentication and authorization
| Test | Error | Expected |
|------|-------|----------|
| `test_admin_remaining_modules.py::test_admin_dashboard_counts_live_rows_and_other_roles_are_refused` | count assert `0 == 1` | Live dashboard row after seed |
| `test_remaining_workflows.py::test_department_roles_persist_their_own_records` | gatekeeper whole-list PUT → 400 `not_supported` | Persist via item upsert |

### Attendance
| Test | Error | Expected |
|------|-------|----------|
| `test_attendance.py::test_teacher_can_mark_attendance_only_for_assigned_class` | got 200, wanted 403 (cross-class) | Isolation after schema reset |
| `test_attendance_audit.py::test_create_logs_initial_values` | audit payload shape drift | Stable create audit dict |

### Finance / payment gateway
| Test | Error | Expected |
|------|-------|----------|
| `test_finance_actions.py::test_gateway_intent_and_approval` (+2 related) | Razorpay `503 not_configured` / missing `intent` | Stub provider in test env without module leak |

### Academic access
| Test | Error | Expected |
|------|-------|----------|
| `test_academics_collections.py::test_class_timetables_replace_and_list` | Unknown class `Grade 9` | Ensure class masters |
| `test_academics_collections.py::test_unit_tests_and_deliverables_collections` | 403 outside allocated classes | Seed allocation / masters |
| `test_coordinator_portal_apis.py::…` / `test_principal_portal_apis.py::…` | Unknown/inactive class / no active classes | Ensure masters before write |
| `test_academic_access_phase2.py` (8 **errors** at setup) | Student section mismatch (`Chirag Scope` B vs A) | Align batch seed sections |

### Stationery / Store permissions
| Test | Error | Expected |
|------|-------|----------|
| Covered under remaining workflows + TC admin modules | Gate/stationery whole-list vs item upsert; TC status string | Item upsert + Manager NOCs lifecycle |

### Department persistence
| Test | Error | Expected |
|------|-------|----------|
| `test_remaining_workflows.py::test_department_roles_persist_their_own_records` | See auth/ops above | Per-role collections with upsert |

### Frontend static guards
| Test | Error | Expected |
|------|-------|----------|
| `test_frontend_auth_static.py` | `DEMO_TEST_LOGINS` string missing | Align guard to current SignIn |
| `test_frontend_class_details_static.py` (2) | subjects route / mirror save condition | Align to current class catalog |
| `test_frontend_fixes_static.py` (2) | demo teacher roster substring | Align to API/catalog mode |
| `test_frontend_superadmin_approvals_static.py` | `includeDemoApprovalSeeds` missing | Align to current ApprovalsList |

### Environment / fixture
| Test | Error | Expected |
|------|-------|----------|
| Finance gateway without stub | env / provider | `PAYMENT_PROVIDER=stub` fixture |
| SQLite StaticPool cross-test pollution | flaky allocation / attendance | `reset_sqlite_memory_schema` in fixtures |

### Other
| Test | Error | Expected |
|------|-------|----------|
| `test_admin_remaining_modules.py` calendar / TC lifecycle / reject codes | seed holiday; status `Pending Manager NOCs`; 409 vs 422 | Product TC + calendar defaults |
| `test_parent_tc_requests.py` | status string mismatch | Manager NOCs first |
| `test_staff_reconciliation.py` | `107 == 100` | Updated roster counts (107/13/120) |

All listed failures were **reproducible** on the triage run. Ownership: mix of **recent product changes** (TC Manager NOCs, stationery item upsert, enrol fee gate, class masters) and **fixture/env drift** — not dismissed as pre-existing without the reproduce evidence above.

---

## Phase 2 — Regression ownership (evidence)

Recent product areas inspected against failures:

| Area | Relationship |
|------|----------------|
| `stationery-requests` item upsert + ACL | Tests still using whole-list PUT needed upsert; ACL writers preserved (no permission weaken) |
| Finance receipt matching / enrol gate | Enrol tests updated to receipt/Waived semantics; gateway tests need stub env |
| Maintenance / Housekeeping isolation | Focused suite green; cross-write remains 403 |
| Create / Receive role permissions | Store decide/receive; dept request create — UAT + ACL pass |
| TC NOC permissions | Status lifecycle is Manager NOCs → PRM → final; tests aligned to product |
| Relieving workflow | FE Exit Formalities path; browser pages OK |
| Export integrations | Separate backlog; not a pytest failure class |

Baseline comparison: triage start file `_full_pytest_triage_out.txt` (790/22/8) → intermediate after-triage runs → final `_full_pytest_final.txt` (**820/0/0**).

---

## Phase 3 — Fixes implemented (summary)

Without weakening role/department isolation or mocking success:

1. **TC / parent / admin remaining** — expect `Pending Manager NOCs`; reject conflict codes aligned to API.
2. **Stationery / gate / remaining workflows** — item upsert seeds and writers; preserve Store decide ACL.
3. **Enrol fee gate** — verified Finance receipt / Waived / zero; Paid token alone → `fee_pending`.
4. **Finance gateway tests** — stub provider via env fixture; no module-level payment provider leak.
5. **Academics / phase2 / coordinator / principal** — ensure class/subject masters; section alignment in batch seed.
6. **Attendance** — SQLite memory schema reset for isolation.
7. **Frontend static guards** — expectations updated to current SignIn / class catalog / roster / approvals source (product not reverted).
8. **Staff reconciliation** — counts 107 eligible / 13 directory-only / 120 HR seed.
9. **Flaky `test_teacher_allocation_syncs_section_class_teacher`** — `reset_sqlite_memory_schema()` in `test_academics_collections` client fixture (full-suite isolation).

After each cluster: focused re-run; final full suite green.

---

## Phase 4 — Deeper browser UAT

Evidence: `docs/_audit_extracts/_deeper_ops_browser_uat_results.json`  
Script: `docs/_audit_extracts/_deeper_ops_browser_uat.py`  
Also prior: `_final_ops_browser_uat_results.json`

| Workflow | Result |
|----------|--------|
| 1 Store GRN quantity + inventory after receive | API **pass** (qty 4→10) |
| 2 Stock issue + balance persistence | API **pass** (qty 10→8) |
| 3 Product requests (HK) visible to Store | API **pass**; browser persist reload |
| 4 Library book request / issue / return pages | API book request **pass**; browser paths OK |
| 5 TC NOC pages (Store, Librarian, Parent TC) | Browser OK |
| 6 Staff relieving (Teacher apply + HR) | Browser OK (campus exit store; no REST) |
| 7 Finance enrol fee gate | API Paid→409 `fee_pending` |
| 8 Maint / HK isolation + own writes | Maint→HK schedules **403**; own writes **200** |
| 9 Create (dept request) / Receive (Store approvals) | Browser OK |

**Summary:** `api_pass 8/8`, `flows_okish 28/28`.

---

## Phase 5 — Export backlog

Report: `docs/_audit_extracts/_export_modal_wire_report.json`

| Metric | Value |
|--------|-------|
| Originally unresolved (approx.) | 25–27 |
| Wired this pass with real datasets | Defaulters, Concessions, Receipts, Director tasks, JD Audit escalations/tasks, HK reports, IT reports |
| Remaining deferred | **19** multi-tab / shell / no row candidate |

Deferred pages document the **required dataset** and are intentionally not exported with empty/misleading rows (Accounting, Approvals, Collections, ReportsAnalytics, Wallet, TransportFinance, activity shells, attendance day grid, etc.).

---

## Phase 6 — Final verification

| Check | Command / artifact | Result |
|-------|-------------------|--------|
| Full pytest | `python -m pytest tests/ -q --tb=line` → `_full_pytest_final.txt` | **820 passed**, 35 skipped |
| Focused regression | enrol, admissions, TC, HK/Maint, stationery, allocation, finance gateway | **45 passed** |
| Frontend build | `npm run build` | **PASS** |
| Browser UAT | `_deeper_ops_browser_uat_results.json` | **8/8 + 28/28** |
| Direct API ACL | HK stationery upsert; Maint cannot write HK schedules | **pass** |

### Before / after

| | Passed | Failed | Errors | Skipped |
|--|--------|--------|--------|---------|
| Before (reported / triage reproduce) | 790 | 22 | 8 | 35 |
| After | **820** | **0** | **0** | 35 |

---

## Remaining failures

**None** in the full backend pytest suite after triage.

Non-blocking follow-ups (not suite failures):

- 19 deferred ExportModal shells (documented datasets).
- Relieving remains campus/FE exit formalities (no dedicated REST) — UI verified.
- Chunk-size / dynamic-import warnings on frontend build (pre-existing bundler noise).

---

## Production blockers

From this triage and local verification: **no open pytest failures or ACL regressions identified as release blockers**.

Still outside this local gate (explicitly not done here): production deploy, production account changes, commit/push/merge.

---

## Key source files touched during triage (non-exhaustive)

- `backend/app/services/admissions.py`, `ops_collections.py`, `stationery_workflow.py`, `tc_requests.py`
- `backend/tests/*` (fee gate, TC, finance stub, academics masters, attendance reset, static guards, staff recon)
- `backend/tests/test_academics_collections.py` — schema reset fixture
- FE ExportModal wirings under AccountHead fees tabs, Director/JD Audit, HK/IT reports
- Evidence under `docs/_audit_extracts/`
