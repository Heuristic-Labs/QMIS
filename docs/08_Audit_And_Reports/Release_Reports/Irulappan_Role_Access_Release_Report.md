# QMIS ERP — Irulappan Role Access & Housekeeping Reset — Release Report

**Date:** 2026-11-04 (audit refresh)  
**Branch:** `main` @ `1bfdc23` (tracks `qmis/main`)  
**Commit/push/deploy for this pass:** **Not done** (explicitly forbidden by task)  
**Production Admin / Super Admin API:** **BLOCKED** — seed logins return **401** `invalid_credentials` on live ALB  
**Working tree:** Unrelated FO/Store WIP already pushed earlier; only local untracked scripts/PDF remain (not touched)

---

## 0. Audit method (read-only)

| Check | Result |
|---|---|
| Git branch / tree | `main` clean of product WIP; untracked local scripts/PDF only |
| Role matrix + `creatable_roles_for` | See §1 |
| Provision script | `backend/scripts/provision_irulappan_role_accounts.py` (dry-run default; no Super Admin create) |
| Live ALB login probe | `admin@qmis.edu` → **401**; `superadmin@qmis.edu` → **401** (status/code only; no tokens printed) |
| Local Admin dry-run | **13** campus staff roles **PLANNED**; **0** existing Irulappan emails |
| Local Super Admin dry-run (`admin,fileroom,cctv,pro,hr,director,superadmin`) | **3 PLANNED** (`admin`,`fileroom`,`cctv`); **4 UNSUPPORTED/pending** (`pro`,`hr`,`director`,`superadmin`) |
| Production account create / apply | **Not run** — no authorized production Admin session |

---

## 1. Supported-role inventory

| Role code | Label | Landing (FE) | Admin API creatable | Irulappan email pattern | Live status |
|-----------|-------|--------------|---------------------|-------------------------|-------------|
| `principal` | Principal | `/principal/task-management` | Campus Admin | `irulappan.principal@queenmira.com` | **PLANNED** (local dry-run; live **NOT VERIFIED**) |
| `prm` | PRM | `/front-office/admission-enquiry` | Campus Admin | `irulappan.prm@queenmira.com` | **PLANNED** |
| `teacher` | Teacher | `/teacher/dashboard` | Campus Admin | `irulappan.teacher@queenmira.com` | **PLANNED** |
| `coordinator` | Coordinator | `/coordinator/dashboard` | Campus Admin | `irulappan.coordinator@queenmira.com` | **PLANNED** |
| `librarian` | Librarian | `/librarian/...` | Campus Admin | `irulappan.librarian@queenmira.com` | **PLANNED** |
| `gatekeepermanager` | Gate Keeper Manager | `/gatekeeper-manager/...` | Campus Admin | `irulappan.gatekeepermanager@queenmira.com` | **PLANNED** |
| `gatekeeper` | Gate Keeper | `/gate-keeper/...` | Campus Admin | `irulappan.gatekeeper@queenmira.com` | **PLANNED** |
| `transportmanager` | Transport Manager | `/transport-manager/...` | Campus Admin | `irulappan.transportmanager@queenmira.com` | **PLANNED** |
| `driver` | Driver | `/driver/...` | Campus Admin | `irulappan.driver@queenmira.com` | **PLANNED** |
| `canteenmanager` | Canteen Manager | `/canteen-manager/...` | Campus Admin | `irulappan.canteenmanager@queenmira.com` | **PLANNED** |
| `itsupportmanager` | IT Support Manager | `/it-support-manager/...` | Campus Admin | `irulappan.itsupportmanager@queenmira.com` | **PLANNED** |
| `stationerystoremanager` | Stationery Store Manager | `/stationery-store-manager/...` | Campus Admin | `irulappan.stationerystoremanager@queenmira.com` | **PLANNED** |
| `housekeepingmanager` | Housekeeping Manager | `/housekeeping-manager/...` | Campus Admin | `irulappan.housekeepingmanager@queenmira.com` | **PLANNED** |
| `admin` | Administrator | `/admin/...` | **Super Admin only** | `irulappan.admin@queenmira.com` | **PLANNED** (needs Super Admin actor) |
| `fileroom` | File Room | `/file-room/dashboard` | **Super Admin only** | `irulappan.fileroom@queenmira.com` | **PLANNED** |
| `cctv` | CCTV Room | `/cctv-room/dashboard` | **Super Admin only** | `irulappan.cctv@queenmira.com` | **PLANNED** |
| `pro` | PRO | `/pro/dashboard` | **No** (Admin API) | — | **UNSUPPORTED** via User Creation API |
| `director` | Director | `/director/...` | **No** | — | **UNSUPPORTED** via User Creation API |
| `jointdirector` / `jointdirectorassistant` / `jointdirectoraudit` | JD family | JD portals | **No** | — | **UNSUPPORTED** via User Creation API |
| `processauditor` / `qualityauditor` | Auditors | auditor portals | **No** | — | **UNSUPPORTED** via User Creation API |
| `hr` | HR | `/hr/dashboard` | **No** | — | **UNSUPPORTED** via User Creation API |
| `accounthead` / `financemanager` / `accountassistant` / `finance_assistant` | Finance family | Account Head shell | **No** | — | **UNSUPPORTED** via User Creation API |
| `student` / `parent` | Student / Parent | student/parent portals | **No** | — | **UNSUPPORTED** (not staff User Creation) |
| `superadmin` | Super Admin | `/super-admin/...` | **No** (tool blocked) | — | **UNSUPPORTED** / never via Irulappan tool |
| `managing_director` | Managing Director | matrix | **No** | — | **UNSUPPORTED** via User Creation API |

There is **no** separate `maintenancemanager` role → use `housekeepingmanager`.

**Existing Irulappan accounts on live:** **NOT VERIFIED** — listing requires a working production Admin/Super Admin session (`GET /admin/users`). No `local/credentials/irulappan-role-accounts.json` handoff present from a prior apply.

---

## 2. Dry-run planned changes (no writes)

### 2.1 Local Campus Admin actor (`admin`)

| Count | Status |
|------:|--------|
| 13 | **PLANNED** create (idempotent skip if email already exists with matching role) |
| 0 | **ALREADY EXISTS** (local) |
| 0 | **CREATED** (apply not run) |

Emails: `irulappan.<role>@queenmira.com` for each of the 13 campus staff roles above.

### 2.2 Local Super Admin actor (subset)

| Role | Status |
|------|--------|
| `admin`, `fileroom`, `cctv` | **PLANNED** |
| `pro`, `hr`, `director`, `superadmin` | **UNSUPPORTED** / pending by actor+policy |

### 2.3 Production apply

| Item | Status |
|------|--------|
| Production dry-run with authorized Admin | **BLOCKED** — seed Admin/Super Admin **401** on ALB |
| `--apply` / `--i-understand-production` | **Not executed** |

---

## 3. Minimal implementation assessment

| Change considered | Decision |
|---|---|
| Expand Admin API creatable roles (PRO, HR, JD, finance…) | **Not done** — would weaken security boundaries; needs product approval |
| Create Super Admin via Irulappan script | **Forbidden** by script + policy |
| Direct production DB insert | **Forbidden** |
| Matrix / auth refactor | **Not required** for campus staff + SA-only roles; existing User Creation API is sufficient once Admin session works |
| Code edits this pass | **None** — reuse existing provisioner |

**Blocker:** Without a working **production Admin or Super Admin** session (`users.write`), no live Irulappan accounts can be created safely.

---

## 4. Files changed (this pass)

| File | Reason |
|------|--------|
| `docs/QMIS_Irulappan_Role_Access_Release_Report.md` | Audit refresh + statuses |

**Not modified:** permission matrix, auth, User Creation service, Store/Gatekeeper, Parent Management, Admission, attendance, sidebars (already on `main`).

**Not committed / not pushed** (per task).

---

## 5. Regression tests (local evidence)

| Suite / check | Result |
|---|---|
| `pytest tests/test_ops_designation_maps.py tests/test_admin_users.py tests/test_stationery_gate_workflows.py tests/test_front_office_api.py -q` | **59 passed** |
| `npm run build` | **PASS** |
| Live Irulappan login / portal VERIFIED | **NOT VERIFIED** (accounts not created on live) |
| Existing live staff login regression | **NOT VERIFIED** this pass (no production writes; seed Admin still 401 as before) |

Unrelated pre-existing failures: not re-run full `tests/` suite; earlier processauditor hire failure remains out of scope.

---

## 6. Role-by-role verification (live)

All Irulappan role rows: **NOT VERIFIED** on live (no create, no login test).

Local dry-run only proves **planning / idempotent lookup path** against local Admin API.

---

## 7. Blocked privileged roles — authorized procedure

| Need | Required actor / procedure |
|------|----------------------------|
| Create 13 campus staff Irulappan accounts on **live** | Production **Admin** (or Super Admin) → run provisioner with `QMIS_API_BASE_URL=<live>/api/v1`, env provision credentials, `--i-understand-production`, dry-run first, then explicit approve `--apply` |
| Create `admin` / `fileroom` / `cctv` Irulappan | Production **Super Admin** same flow |
| `pro`, JD, auditors, HR, finance, director, MD, student, parent | **UNSUPPORTED** via Admin User Creation — separate privileged/HR/product workflow (not this script) |
| Super Admin Irulappan | **Never** via this tool — bootstrap/seed only |

Credentials handoff (when apply is approved): `local/credentials/irulappan-role-accounts.json` only (gitignored). **Never** paste into chat/git.

---

## 8. Kausik / Aarthy / protected accounts (unchanged)

| Account | Action this pass |
|---------|------------------|
| Kausik / Aarthy HK resets | **Not run** (same production Admin blocker) |
| Muthukumar / Pradeep | **Unchanged** |

---

## 9. Risks & rollback

| Risk | Mitigation |
|------|------------|
| Live apply without Admin | Stopped — **BLOCKED** |
| Duplicate emails | Script skips matching email+role; errors on wrong role |
| Credential leakage | Handoff under `local/credentials/` only; no passwords in this report |
| Broadening creatable roles | Rejected this pass |

---

## 10. Next actions (require human authorization)

1. Provide a **working production Admin or Super Admin** login (not seed `*.qmis.edu` — those 401 on ALB).  
2. Re-run dry-run against live with `--i-understand-production` (no `--apply`).  
3. Explicit approval to run `--apply` and write handoff under `local/credentials/`.  
4. After create: first-login password change, then mark each role **VERIFIED** only after actual portal open.  
5. Separate product decision for **UNSUPPORTED** roles (PRO, HR, JD, finance, etc.).  
6. Explicit approval before any git commit of this report (currently local only).

---

## Success criteria status

| Criterion | Status |
|-----------|--------|
| Irulappan can access every supported authorized role on live | **BLOCKED** (no production Admin session) |
| Existing users/modules unchanged | **PASS** (no production writes; no code/auth changes) |
| Security boundaries enforced | **PASS** (no creatable-role expansion; no Super Admin via tool) |
| Evidence-backed | Local dry-run + pytest 59 + build PASS; live create **NOT VERIFIED** |
