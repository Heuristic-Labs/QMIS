# QMIS ERP — Role-by-Role Browser and Permission UAT

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Workbook** | `erp complete documentation/Queen_Mira_Staff_Login_Credentials_CLIENT (5).xlsx` |
| **Environment** | Local only — Vite `http://127.0.0.1:5173` + API `http://127.0.0.1:8000` against local Postgres |
| **Prior API audit** | `docs/ROLE_BY_ROLE_LOGIN_AND_ACCESS_VERIFICATION.md` (122/122 API login PASS) |
| **Browser evidence** | `docs/_audit_extracts/browser_uat_results.json` (emails/status only; **no passwords**) |
| **Missing-role evidence** | `docs/_audit_extracts/missing_roles_and_perms.json` |
| **Method** | Playwright Chromium (headless) — one authorized CLIENT (5) account per distinct workbook role |
| **Mode** | Read-only verification — **no** password changes, account creation, role remaps, credential sync, application-code changes, production access, commit, push, or deploy |

### Status legend

| Status | Meaning |
|---|---|
| **PASS** | Check completed successfully with evidence |
| **FAIL** | Check completed and failed |
| **PARTIAL** | Mixed or incomplete depth |
| **NOT TESTED** | Not executed this pass |
| **BLOCKED** | Dependency / policy prevented the check |

---

## 1. Executive summary

| Metric | Result |
|---|---:|
| Distinct workbook roles | **22** |
| Browser samples tested | **22 / 22** |
| Browser login success | **22 / 22** |
| Browser login failure | **0** |
| Landed on `/change-password` (must-change-password gate) | **22 / 22** |
| Dashboard / sidebar / module UI opened after login | **0** — **BLOCKED** by mcp gate (password change forbidden in this audit) |
| Direct role-home URL while gated | **22 / 22** stayed on `/change-password` (**PASS** for gate enforcement) |
| Logout cleared session to `/signin` | **22 / 22** **PASS** |
| Cross-role session isolation (teacher → admin) | **PASS** at gate level (no leftover teacher session after logout) |
| Missing brief roles inspected (code inventory) | **11** labels |
| Roles with no backend code | **Conductor**, **separate Maintenance** |
| MD portal home configured | **No** (`managing_director` in matrix; **no** `ROLE_HOME_PATHS` / `App.jsx` branch) |

**Concise verdict:** Every CLIENT (5) role authenticates in the real frontend and is correctly forced through first-login password change. Full dashboard, sidebar, and module browser verification is **BLOCKED** until an approved password-change pass (out of scope here). Permission depth for this report combines prior non-mutating API probes, the backend permission matrix, and route/portal code inspection — not post-mcp UI CRUD.

---

## 2. Phase 1 — Browser UAT (22 workbook roles)

### 2.1 Sample accounts used (one per role)

| Role | Sample email | Configured home |
|---|---|---|
| `superadmin` | `superadminerp@gmail.com` | `/super-admin/dashboard` |
| `admin` | `adminerp@gmail.com` | `/admin/front-office/admission-list` |
| `director` | `director.academics@queenmira.com` | `/director/broadcast` |
| `principal` | `ciscoordinator@queenmira.com` | `/principal/task-management` |
| `coordinator` | `gowsalyadevi262@gmail.com` | `/coordinator/dashboard` |
| `teacher` | `jalameen.alameen@queenmira.com` | `/teacher/dashboard` |
| `prm` | `pearmorrish848930999@gmail.com` | `/front-office/dashboard` |
| `pro` | `vaiyapuri.gurusamy@queenmira.com` | `/pro/dashboard` |
| `librarian` | `kamusai94@gmail.com` | `/librarian/book-management/book-list` |
| `jointdirector` | `jointdirector.admin@queenmira.com` | `/joint-director/dashboard` |
| `jointdirectorassistant` | `shalini.murugapandian@queenmira.com` | `/joint-director-assistant/dashboard` |
| `jointdirectoraudit` | `ashrafasiddika.akbarali@queenmira.com` | `/joint-director-audit/dashboard` |
| `processauditor` | `jaison30072000@gmail.com` | `/process-auditor/dashboard` |
| `qualityauditor` | `christinalshanthi.theodoreluther@queenmira.com` | `/quality-auditor/dashboard` |
| `hr` | `karuppaiahsathishkumar@gmail.com` | `/hr/dashboard` |
| `financemanager` | `aadhil13@gmail.com` | `/account-head/dashboard` |
| `accountassistant` | `sivarajagopalan97@gmail.com` | `/account-head/dashboard` |
| `transportmanager` | `ecacoordinator@queenmira.com` | `/transport-manager/dashboard` |
| `housekeepingmanager` | `muthukumarmk061546@gmail.com` | `/housekeeping-manager/dashboard` |
| `itsupportmanager` | `alangaram2309@gmail.com` | `/it-support-manager/dashboard` |
| `fileroom` | `shanmugavalli1987@gmail.com` | `/file-room/dashboard` |
| `cctv` | `vengadeshwari1999@gmail.com` | `/cctv-room/dashboard` |

### 2.2 Role-by-role browser results

All checks below were executed in Playwright against the live local frontend. Dashboards/sidebars/modules were **not** marked verified because they were not opened past the mcp gate.

| Role | Browser login | Dashboard | Sidebar | Modules opened | Direct home URL | Logout | Notes |
|---|---|---|---|---|---|---|---|
| `superadmin` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `admin` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `director` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `principal` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `coordinator` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `teacher` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `prm` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `pro` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `librarian` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `jointdirector` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `jointdirectorassistant` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `jointdirectoraudit` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `processauditor` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `qualityauditor` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `hr` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `financemanager` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `accountassistant` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `transportmanager` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `housekeepingmanager` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `itsupportmanager` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `fileroom` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |
| `cctv` | **PASS** | **BLOCKED** | **BLOCKED** | **BLOCKED** | **PASS** (stayed mcp) | **PASS** | Landed `/change-password` |

### 2.3 Logout and session isolation

| Check | Evidence | Status |
|---|---|---|
| Logout control visible on mcp page | Playwright clicked `Logout` for every sample | **PASS** |
| After logout → `/signin` | All 22 samples | **PASS** |
| Isolation: login teacher → logout → login admin | Both landed `/change-password`; after each logout URL `/signin`; no residual teacher identity observed at sign-in | **PASS** (gate-level) |
| Isolation of dashboard data between roles | Could not open dashboards | **BLOCKED** |
| Unauthorized cross-role module URL after full session | Not reachable past mcp without password change | **BLOCKED** |

### 2.4 Direct unauthorized route authorization (browser)

| Check | Status | Notes |
|---|---|---|
| Navigating configured role home while mcp required | **PASS** | Browser redirected/stayed on `/change-password` for all 22 |
| Navigating another role’s portal after completed password change | **NOT TESTED** | Password change forbidden |
| Configured home paths exist in `AuthContext.jsx` for all 22 | **PASS** (config) | See Phase 1 API audit §4.2 — **not** the same as browser dashboard PASS |

---

## 3. Phase 2 — Missing / incomplete role portals

Inspected without creating accounts or inventing role codes.

| Brief label | Backend code | In `ROLE_PERMISSIONS` | FE home (`ROLE_HOME_PATHS`) | Dedicated `App.jsx` portal branch | Permissions configured | CLIENT (5) test account | Verdict |
|---|---|---|---|---|---|---|---|
| MD | `managing_director` | Yes (73 perms, incl. `users.write`) | **No** | **No** | Yes (matrix) | **No** | **PARTIAL** code / **BLOCKED** browser — FE home **GAP** |
| Driver | `driver` | Yes (18) | Yes `/driver/vehicle-management/vehicle-details` | Yes | Yes | **No** | Portal configured; **NOT TESTED** (no workbook account) |
| Gate Keeper / Security Officer | `gatekeeper` | Yes (20) | Yes `/gate-keeper/dashboard` | Yes | Yes | **No** | Portal configured; **NOT TESTED** |
| Security Supervisor / Gate Keeper Manager | `gatekeepermanager` | Yes (22) | Yes `/gatekeeper-manager/assign-duty-list` | Yes | Yes | **No** | Portal configured; **NOT TESTED** |
| Store Officer | `stationerystoremanager` | Yes (23) | Yes `/stationery-store-manager/dashboard` | Yes | Yes | **No** | Portal configured; **NOT TESTED** (removed from CLIENT 5 after File Room fix) |
| Conductor | *(none)* | No | No | No | No | No | **BLOCKED** — no role code |
| Student | `student` | Yes (20) | Yes `/student/class/online-class` | Yes | Yes | **No** (not staff workbook) | Portal configured; **NOT TESTED** |
| Parent | `parent` | Yes (16) | Yes `/parent/select-child` | Yes | Yes | **No** (not staff workbook) | Portal configured; **NOT TESTED** |
| Finance Assistant | `finance_assistant` | Yes (18) | Yes `/account-head/dashboard` | Yes (account-head family) | Yes | **No** as this code | Closest workbook role: `accountassistant` (5) — **PARTIAL** naming |
| Account Head | `accounthead` | Yes (22) | Yes `/account-head/dashboard` | Yes (shared with finance family) | Yes | **No** as this code | Closest workbook role: `financemanager` (1) — **PARTIAL** naming |
| Separate Maintenance | *(none)* | No | No | No | No | No | **BLOCKED** — designation maps to `housekeepingmanager`; no separate role |

### 3.1 MD gap detail

| Check | Result | Status |
|---|---|---|
| `ROLES.MANAGING_DIRECTOR` in `src/constants/roles.js` | Present (`managing_director`) | **PASS** (constant) |
| Backend `ALL_ROLES` / `ROLE_PERMISSIONS` | Present; same broad admin-class set | **PASS** (matrix) |
| `ROLE_HOME_PATHS[ROLES.MANAGING_DIRECTOR]` | Absent | **FAIL** (config gap) |
| `App.jsx` role branch | Absent | **FAIL** (config gap) |
| CLIENT (5) account | Absent | **BLOCKED** browser |

---

## 4. Phase 3 — Functional permissions

### 4.1 Method and limits

| Layer | What was done | Status |
|---|---|---|
| Browser CRUD (create/update/delete/approve/reject UI) | Not opened — mcp gate | **BLOCKED** |
| Mutating business records | Forbidden by audit rules | **NOT TESTED** (by design) |
| Prior API probes (local) | `/auth/me` + deny `/admin/users` per workbook role | **PASS** (see prior audit); Admin/SA `/admin/users` returns mcp/`password_change_required` until change |
| Permission matrix (code) | `ROLE_PERMISSIONS` + `creatable_roles_for` | **PASS** (inventory) |
| Department isolation | No multi-dept fixture exercised in browser | **NOT TESTED** |
| Campus isolation | Single-campus local DB; no multi-campus browser probe | **NOT TESTED** |

### 4.2 Permission matrix — 22 workbook roles

Flags are from `backend/app/permissions/matrix.py` (code truth). UI enforcement of each flag past mcp was **not** browser-verified.

| Role | Perm count | Read capability (matrix) | Create/Update/Delete (write flags) | Approve / decide | Reject | Dept isolation | Campus isolation | Browser functional | Overall |
|---|---:|---|---|---|---|---|---|---|---|
| `superadmin` | 73 | Configured | `users/admissions/ops/finance` write | `approvals.decide`, `leave.decide` | Via decide APIs (config) | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `admin` | 73 | Configured | Same broad write set | Same | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `director` | 43 | Configured | `ops.write` | `approvals.decide`, `leave.decide` | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `principal` | 43 | Configured | `ops.write` | `approvals.decide`, `leave.decide` | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `coordinator` | 38 | Configured | `ops.write` | `approvals.decide`, `leave.decide` | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `teacher` | 32 | Configured | `ops.write` | `approvals.decide` (no `leave.decide`) | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `prm` | 23 | Configured | `admissions.write` | No decide flags | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `pro` | 25 | Configured | `admissions.write`, `ops.write` | No decide flags | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `librarian` | 18 | Configured | `ops.write` | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `jointdirector` | 34 | Configured | `ops.write` | `approvals.decide`, `leave.decide` | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `jointdirectorassistant` | 18 | Configured | `ops.write` | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `jointdirectoraudit` | 18 | Configured | No ops/finance write | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `processauditor` | 18 | Configured | No ops/finance write | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `qualityauditor` | 18 | Configured | No ops/finance write | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `hr` | 28 | Configured | `ops.write`; creatable roles 25 | `leave.decide` | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `financemanager` | 22 | Configured | `finance.write` | No approvals.decide | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `accountassistant` | 18 | Configured | Limited finance family writes | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `transportmanager` | 22 | Configured | `ops.write` | `leave.decide` | Config | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `housekeepingmanager` | 19 | Configured | `ops.write` | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `itsupportmanager` | 19 | Configured | `ops.write` | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `fileroom` | 26 | Configured | `ops.write`, `documents.students.write` | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |
| `cctv` | 18 | Configured | `ops.write` | No | — | **NOT TESTED** | **NOT TESTED** | **BLOCKED** | **PARTIAL** |

### 4.3 Non-mutating API isolation (carried from local API audit)

| Check | Result | Status |
|---|---|---|
| Staff roles denied `GET /api/v1/admin/users` | 403 for all non–users.write samples | **PASS** |
| Admin / Super Admin with mcp still set | Admin Users blocked until password change (`password_change_required`) | **PASS** (policy) |
| `/auth/me` after login | OK for sampled roles | **PASS** |
| Create / update / delete / approve / reject API mutation | Not executed | **NOT TESTED** |

### 4.4 Missing roles — permission posture (code only)

| Role code | Read | Write / CRUD | Approve | CLIENT account | Browser |
|---|---|---|---|---|---|
| `managing_director` | Full admin-class set | Yes (`users.write` etc.) | Yes | No | **BLOCKED** + FE home **FAIL** |
| `driver` | Limited ops | Limited ops write | No | No | **NOT TESTED** |
| `gatekeeper` | Limited ops | Limited ops write | No | No | **NOT TESTED** |
| `gatekeepermanager` | Ops + decide-capable set (matrix) | Ops write | Matrix includes manager-class flags | No | **NOT TESTED** |
| `stationerystoremanager` | Ops | Ops write | No | No | **NOT TESTED** |
| `student` / `parent` | Portal-scoped | Restricted | No | No | **NOT TESTED** |
| `finance_assistant` | Finance family | Limited | No | No | **NOT TESTED** |
| `accounthead` | Finance head set | `finance.write` | Limited | No | **NOT TESTED** |

---

## 5. Failed checks and evidence

| Item | Status | Evidence |
|---|---|---|
| Browser dashboard verification for 22 roles | **BLOCKED** | All samples redirected to `/change-password`; modules list empty in `browser_uat_results.json` |
| Sidebar menu verification | **BLOCKED** | `sidebar_link_count` = 0 for every role (mcp page, not portal shell) |
| Module open / deep link UAT | **BLOCKED** | Password change forbidden by audit scope |
| MD dedicated portal | **FAIL** (config) | No `ROLE_HOME_PATHS` entry; no `App.jsx` branch |
| Conductor role | **BLOCKED** | No backend role code |
| Separate Maintenance role | **BLOCKED** | No separate code; HK designation mapping only |
| Campus / department isolation in browser | **NOT TESTED** | No multi-tenant fixture exercised |
| Production / live ALB browser UAT | **NOT TESTED** | Local only |

No browser **FAIL** on login credentials for the 22 CLIENT (5) samples.

---

## 6. Blocked items requiring client clarification

1. **Approve temporary password change** for a controlled UAT subset (or issue non-mcp test passwords) so dashboard / sidebar / module / CRUD browser checks can complete without violating the no-password-change rule of this audit.
2. Confirm whether **CLIENT credential packs** should include: MD, Driver, Gate Keeper, Gate Keeper Manager, Store Officer, Student, Parent, `accounthead`, `finance_assistant`.
3. Confirm product intent for **MD**: should `managing_director` share Admin/Director UI, or get a dedicated home + `App.jsx` mount?
4. Confirm **Security Officer / Supervisor** naming vs `gatekeeper` / `gatekeepermanager` (Control Room rows in CLIENT 5 correctly use `cctv`).
5. Confirm **Maintenance**: keep as Housekeeping Manager only, or introduce a separate role code later.
6. Confirm **Conductor**: out of product scope, or future role.
7. Confirm **Finance Head** naming: workbook `financemanager` vs code `accounthead` sharing `/account-head/dashboard`.

---

## 7. Safety confirmation

- Local frontend + local API + local Postgres only.
- No production database access.
- No credential sync, password changes, or role remaps during this UAT.
- No account creation; no invented role codes.
- No application source modifications for the verification itself (audit helper scripts under `docs/_audit_extracts/` only).
- No passwords, hashes, or tokens in this report.
- No commit, push, merge, or deployment.

---

## 8. Concise wrap-up

| Area | Result |
|---|---|
| Browser login (22 roles) | **22 / 22 PASS** |
| Dashboard / sidebar / modules | **22 / 22 BLOCKED** (mcp) |
| Direct home while mcp | **22 / 22 PASS** (gate held) |
| Logout | **22 / 22 PASS** |
| Session isolation (teacher → admin) | **PASS** (gate-level) |
| Permission matrix inventory | **PASS** (code); functional UI **BLOCKED** |
| API staff isolation (prior) | **PASS** |
| Missing portals | MD FE home **FAIL**; Conductor / separate Maintenance **BLOCKED**; several product roles **NOT TESTED** (absent from CLIENT 5) |
| Next approved step | Controlled password-change UAT pass, then re-run dashboard/module/permission browser checks |
