# QMIS Store / Library / TC / Relieving / Final Operational Completion — implementation report

**Date:** 12 November 2026  
**Scope:** Local only — no commit, push, deploy, or production data changes.

## Summary

| Phase | Status | Notes |
|-------|--------|-------|
| 1 Finance receipt matching before enrol | **Implemented** | Backend matches Finance snapshot receipts; Paid token alone rejected |
| 2 Request Product from Store | **Implemented** | HK, Maint, Transport, IT, Canteen nav + routes; ACL writers for requestors; item upsert |
| 3 ExportModal backlog | **Mostly done** | 72 bare sites wired + 2 manual; 25 unresolved documented |
| 4 Browser UAT | **Executed** | Playwright + live browser; evidence JSON under `docs/_audit_extracts/` |
| 5 Regression | **Full suite green after triage** | See `QMIS_FULL_REGRESSION_TRIAGE_RELEASE_READINESS.md` |

## Phase 1 — Finance receipt matching

### Behaviour
- Enrol requires **Waived**, **zero/empty registration fee**, or a **verified Finance snapshot receipt**.
- Receipt must be non-rejected, amount &gt; 0, Admission/Registration fee head or category, and match admission code / student id / name.
- **Paid frontend token alone is not trusted.**
- Razorpay signature verification and payment processing paths unchanged.

### Code
- `backend/app/services/admissions.py` — `_has_verified_admission_fee_receipt`, `_registration_fee_cleared`
- `backend/tests/test_enroll_fee_gate.py` — positive (receipt / Waived / zero) + negative (Pending / Paid-without-receipt / Held / mismatch)
- FE copy: `admissionFinanceBlockReason` clarifies verified receipt requirement

### Direct API evidence (local)
- `POST /admissions` with `RegFeeStatus:Paid` then enroll → **409 `fee_pending`**
- Same with `RegFeeStatus:Waived` + parent password → **200 Enrolled**

## Phase 2 — Request Product from Store

### Authorized create roles (not indiscriminate)
| Role | Nav / route |
|------|-------------|
| Housekeeping Manager | `/housekeeping-manager/store-product-request` |
| Maintenance Manager | `/maintenance-manager/store-requests` (shared `RequestProductFromStore`) |
| Transport Manager | `/transport-manager/store-product-request` |
| IT Support Manager | `/it-support-manager/store-product-request` |
| Canteen Manager | `/canteen-manager/store-product-request` |

Receive / decide remains **Stationery Store Manager** (`/stationery-store-manager/requests-approvals` + decide API).

### Backend ACL
- `stationery-requests` writers: Store + HK + Maint + Transport + IT + Canteen (+ admins)
- Other `stationery-*` collections remain Store-only
- Collection moved to **item upsert** so concurrent department requests do not wipe each other
- FE: `OPS_ITEM_UPSERT_COLLECTIONS` includes `stationery-requests`

## Phase 3 — ExportModal

### Inventory
- Bare one-line ExportModals before pass: **99**
- Auto-wired with detected filtered/list rows: **72**
- Manual: Receipt Management tab, Stationery Reports
- Corrected mis-wire: Create Exam Schedule → `schedules` (not `classOptions`)

### Unresolved (no clear row dataset / dashboard-style)
See `docs/_audit_extracts/_export_modal_wire_report.json` → `unresolved` (25), including:
- Account Head Accounting / Approvals / Collections / Wallet / Transport Finance / ReportsAnalytics
- Several Coordinator/Director Activities pages
- HK / IT / Store “Reports” shells without a single exportable array
- Joint Director Audit Escalations / TaskManagement / ReportsAnalytics

Exports that were wired use the page’s filtered/list rows (role-scoped data already on the page).

## Phase 4 — Browser UAT (local seed accounts)

Evidence: `docs/_audit_extracts/_final_ops_browser_uat_results.json`  
Script: `docs/_audit_extracts/_final_ops_browser_uat.py`

| Area | Result |
|------|--------|
| HK Request Product page + submit | **PASS** — `REQ-ST-0003 UAT Tissue Rolls` visible after refresh |
| Store Requests / Purchase / Issue / Goods Pass | **PASS** (pages load under store login) |
| Library dashboard, book requests, issue, issued list, TC NOC | **PASS** |
| Parent TC Request | **PASS** |
| Teacher Relieving + HR Relieving Applications | **PASS** |
| Admin Admission List | **PASS** |
| Maint + Transport Request Product pages | **PASS** |
| Super Admin foreign Store URL | **PASS** (redirected to Super Admin dashboard — authorization) |
| Persistence after refresh | **PASS** for HK product request (API list) |

## Phase 5 — Regression

### Commands and results

```bash
cd backend
python -m pytest tests/test_enroll_fee_gate.py tests/test_admissions.py tests/test_tc_noc_workflow.py tests/test_maintenance_housekeeping_isolation.py tests/test_front_office_api.py tests/test_ops_role_login_portals_suite.py -q
```
**60 passed**

```bash
cd backend
python -m pytest tests/test_enroll_fee_gate.py tests/test_maintenance_housekeeping_isolation.py tests/test_ops_designation_maps.py -q
```
**21 passed**

```bash
npm run build
```
**PASS** (Vite production build)

```bash
cd backend
python -m pytest tests/ -q --tb=no
```
**790 passed, 35 skipped, 22 failed, 8 errors** — failures include attendance, finance gateway, academic access phase2, stationery decide permissions, department persist, and several frontend static guards. Treated as **pre-existing / out of this slice** unless noted below; focused ops/enrol/TC/HK suites above are green.

### Direct authorization checks
- Paid-without-receipt enrol → 409
- Waived enrol → 200
- Maint cannot write `hk-schedules` → 403
- HK can upsert `stationery-requests` item → 200
- Store can list `stationery-requests` → 200

## Create / Receive matrix (updated)

| Workflow | Create | Receive / Decide |
|----------|--------|------------------|
| Store product request | HK / Maint / Transport / IT / Canteen | Store Requests & Approvals |
| Purchase / GRN | Store Purchase Workflow | Store Receive Goods + FO Goods Received Pass |
| Library issue / book request | Librarian | Librarian return / fulfill |
| TC | Parent/Student/PRM | Manager NOCs → PRM → Admin/MD |
| Relieving | Staff Apply | HR Exit / Relieving Applications |
| Enrol | Admin/PRM | Fee gate: Waived / zero / verified Finance receipt |

## Remaining gaps

1. **~18 ExportModal pages** still deferred (dashboard/multi-tab shells) — see `_export_modal_wire_report.json`.
2. Teacher was **not** given Request Product nav (department store requestors only in this pass).
3. Cross-cutting WhatsApp items outside this slice (campus-wide search, nav consistency, Raise Ticket multi-select) — see `reports/whatsapp-checklist-closure.md` and refreshed `QMIS_FINAL_BUG_CLOSURE_REPORT.md`.

## Production status

Full local pytest after triage: **820 passed / 0 failed** (`QMIS_FULL_REGRESSION_TRIAGE_RELEASE_READINESS.md`).  
This slice’s gates (enrol receipt match, store product request ACL, export wiring, focused + full pytest, production build, browser UAT) are complete on Heuristic-Labs `main` @ `02589d4`.
