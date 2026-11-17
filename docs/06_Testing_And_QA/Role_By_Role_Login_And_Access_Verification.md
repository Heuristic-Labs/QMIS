# QMIS ERP — Role-by-Role Login and Access Verification

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Workbook** | `erp complete documentation/Queen_Mira_Staff_Login_Credentials_CLIENT (5).xlsx` |
| **Environment** | **Local Postgres only** (`DATABASE_URL` host = localhost) |
| **Mode** | Read-only verification — **no** credential sync, role changes, password changes, code changes, commit, push, or production access |
| **Evidence artifact** | `docs/_audit_extracts/role_login_audit_local_results.json` (emails/roles/status only; **no passwords**) |
| **Auth method** | FastAPI `TestClient` login against local DB for **every** workbook account; `/api/v1/auth/me` + allow/deny probes per distinct role |

### Status legend

| Status | Meaning |
|---|---|
| **PASS — Verified** | Check completed successfully with evidence |
| **FAIL — Verification failed** | Check completed and failed |
| **PARTIAL — Some checks passed** | Incomplete depth or mixed results |
| **NOT TESTED** | Out of scope for this pass / dependency |
| **BLOCKED** | Requires dependency or clarification |

---

## 1. Executive summary

| Metric | Result |
|---|---:|
| Total workbook accounts | **122** |
| Distinct roles in workbook | **22** |
| Accounts tested (API login) | **122** |
| Successful logins | **122** |
| Failed logins | **0** |
| Missing in local DB | **0** |
| Workbook↔DB role mismatches | **0** |
| Password mismatches (verified without display) | **0** |
| Inactive accounts | **0** |
| Unknown role codes | **0** |
| Duplicate emails | **0** |
| Ops corrections (CCTV / File Room / Transport) + Admin/SA | **All PASS** |

**Concise verdict:** On the **local** database, every CLIENT (5) account authenticates, matches its workbook role, and staff roles are denied Admin Users API access. Isolated **browser** UI sessions for all 122 accounts were **NOT TESTED** this pass (API auth used). **Production / live ALB was not tested** and must not be assumed from these results.

---

## 2. Phase 1 — Workbook inventory

### 2.1 Role counts (CLIENT 5)

| Role code | Accounts |
|---|---:|
| `teacher` | 69 |
| `coordinator` | 7 |
| `jointdirectorassistant` | 5 |
| `accountassistant` | 5 |
| `housekeepingmanager` | 4 |
| `hr` | 4 |
| `itsupportmanager` | 4 |
| `prm` | 4 |
| `pro` | 2 |
| `cctv` | 2 |
| `fileroom` | 2 |
| `librarian` | 2 |
| `processauditor` | 2 |
| `qualityauditor` | 2 |
| `admin` | 1 |
| `superadmin` | 1 |
| `director` | 1 |
| `principal` | 1 |
| `financemanager` | 1 |
| `jointdirector` | 1 |
| `jointdirectoraudit` | 1 |
| `transportmanager` | 1 |
| **Total** | **122** |

### 2.2 Flags

| Check | Result | Status |
|---|---|---|
| Unknown roles vs `ALL_ROLES` | None | **PASS** |
| Duplicate emails | None | **PASS** |
| Missing emails | None | **PASS** |
| Incorrect ops mappings in CLIENT (5) | Control Room=`cctv`, File Room=`fileroom`, Transport=`transportmanager` | **PASS** |
| Admin / Super Admin present | `adminerp@gmail.com` / `superadminerp@gmail.com` | **PASS** |

---

## 3. Phase 2 — Local database verification

| Check | Result | Status |
|---|---|---|
| Every workbook email exists in local `users` | 122/122 | **PASS** |
| DB role matches workbook role | 122/122 | **PASS** |
| `is_active` | all true | **PASS** |
| Workbook temporary password verifies against hash (not displayed) | 122/122 | **PASS** |
| `must_change_password` | true for synced accounts (expected) | **PASS** (policy) |

### 3.1 Required ops / central mappings

| Email | Wanted role | Workbook | DB | Login | Status |
|---|---|---|---|---|---|
| `vaiyapuri.gurusamy@queenmira.com` | `pro` | `pro` | `pro` | PASS | **PASS** |
| `jeyakumarselvam@queenmira.com` | `pro` | `pro` | `pro` | PASS | **PASS** |
| `vengadeshwari1999@gmail.com` | `cctv` | `cctv` | `cctv` | PASS | **PASS** |
| `meenavijitha92@gmail.com` | `cctv` | `cctv` | `cctv` | PASS | **PASS** |
| `shanmugavalli1987@gmail.com` | `fileroom` | `fileroom` | `fileroom` | PASS | **PASS** |
| `emp-qmis-117@queenmira.com` | `fileroom` | `fileroom` | `fileroom` | PASS | **PASS** |
| `ecacoordinator@queenmira.com` | `transportmanager` | `transportmanager` | `transportmanager` | PASS | **PASS** |
| `kausikg1@gmail.com` | `housekeepingmanager` | `housekeepingmanager` | `housekeepingmanager` | PASS | **PASS** |
| `adminerp@gmail.com` | `admin` | `admin` | `admin` | PASS | **PASS** |
| `superadminerp@gmail.com` | `superadmin` | `superadmin` | `superadmin` | PASS | **PASS** |

---

## 4. Phase 3 — Login and portal verification

### 4.1 Login (all accounts)

| Result | Count | Status |
|---|---:|---|
| API login success + role match | 122 | **PASS** |
| API login failure | 0 | **PASS** |

### 4.2 Role → portal home (code mapping)

Homes from `src/context/AuthContext.jsx` `ROLE_HOME_PATHS` + `App.jsx` mounts. All **22 workbook roles** have a configured home path in AuthContext (**PASS** for configuration).

| Role | Home path (configured) | Dedicated layout mount | Status |
|---|---|---|---|
| `superadmin` | `/super-admin/dashboard` | Yes | **PASS** (config) |
| `admin` | `/admin/front-office/admission-list` | Yes | **PASS** (config) |
| `pro` | `/pro/dashboard` | Yes | **PASS** (config) |
| `cctv` | `/cctv-room/dashboard` | Yes | **PASS** (config) |
| `fileroom` | `/file-room/dashboard` | Yes | **PASS** (config) |
| `transportmanager` | `/transport-manager/dashboard` | Yes | **PASS** (config) |
| `housekeepingmanager` | `/housekeeping-manager/dashboard` | Yes | **PASS** (config) |
| `prm` | `/front-office/dashboard` | Yes | **PASS** (config) |
| `teacher` / `coordinator` / `principal` / `director` | Academic portals | Yes | **PASS** (config) |
| Finance / HR / JD / auditors / librarian / IT | Role homes present | Yes | **PASS** (config) |

### 4.3 Browser UI (sidebar, route guard, logout isolation)

| Check | Status | Notes |
|---|---|---|
| Isolated browser login per account (122) | **NOT TESTED** | Time/scope; API login used for credentials |
| Sidebar visual match per role | **NOT TESTED** | Configured sidebars exist in code; UI not opened this pass |
| Logout clears session / no cross-account bleed | **NOT TESTED** | Recommend sample browser UAT for Admin, SA, PRO, CCTV, File Room, Teacher |
| Direct unauthorized route in browser | **NOT TESTED** | API deny probes cover Admin Users for staff |

---

## 5. Phase 4 — Permission and API verification

Method: one successful login sample per distinct role → `GET /api/v1/auth/me` + deny `GET /api/v1/admin/users` for non-admin roles. Matrix flags from `ROLE_PERMISSIONS` / `creatable_roles_for`.

| Role | Login | `/auth/me` | Denied `/admin/users` | `users.write` | `superadmin` creatable? | Status |
|---|---|---|---|---|---|---|
| `superadmin` | 1/1 | PASS | n/a (empty deny list; has `users.write`) | yes | no | **PASS** |
| `admin` | 1/1 | PASS | n/a (has `users.write`) | yes | no | **PASS** |
| `pro` | 2/2 | PASS | yes (403) | no | no | **PASS** |
| `cctv` | 2/2 | PASS | yes | no | no | **PASS** |
| `fileroom` | 2/2 | PASS | yes | no | no | **PASS** |
| `transportmanager` | 1/1 | PASS | yes | no | no | **PASS** |
| `housekeepingmanager` | 4/4 | PASS | yes | no | no | **PASS** |
| `prm` | 4/4 | PASS | yes | no | no | **PASS** |
| `teacher` | 69/69 | PASS | yes | no | no | **PASS** |
| `coordinator` | 7/7 | PASS | yes | no | no | **PASS** |
| `director` | 1/1 | PASS | yes | no | no | **PASS** |
| `principal` | 1/1 | PASS | yes | no | no | **PASS** |
| `hr` | 4/4 | PASS | yes | no | no | **PASS** |
| `financemanager` | 1/1 | PASS | yes | no | no | **PASS** |
| `accountassistant` | 5/5 | PASS | yes | no | no | **PASS** |
| `jointdirector` | 1/1 | PASS | yes | no | no | **PASS** |
| `jointdirectorassistant` | 5/5 | PASS | yes | no | no | **PASS** |
| `jointdirectoraudit` | 1/1 | PASS | yes | no | no | **PASS** |
| `processauditor` | 2/2 | PASS | yes | no | no | **PASS** |
| `qualityauditor` | 2/2 | PASS | yes | no | no | **PASS** |
| `librarian` | 2/2 | PASS | yes | no | no | **PASS** |
| `itsupportmanager` | 4/4 | PASS | yes | no | no | **PASS** |

### 5.1 Notes on authorization depth

| Topic | Status | Notes |
|---|---|---|
| Full CRUD matrix per module | **PARTIAL** | Sampled admin-users isolation + me + matrix flags; not every endpoint |
| Campus / department data isolation | **NOT TESTED** | Single-campus local DB; no multi-campus fixture exercised |
| Create/update/delete business records | **NOT TESTED** | Forbidden by audit safety (non-mutating only) |
| First-login gate | **PASS** | Synced accounts have `must_change_password=true`; `/admin/users` for Admin/SA returns `password_change_required` until change — expected |

---

## 6. Phase 5 — Roles listed in the brief vs workbook

| Brief role | In CLIENT (5)? | Backend code | Portal | Status |
|---|---|---|---|---|
| Super Admin | Yes (1) | `superadmin` | Yes | **PASS** (local login) |
| Assistant Admin / Admin | Yes (1) | `admin` | Yes | **PASS** |
| MD | No | `managing_director` | Thin / no dedicated home | **NOT TESTED** (absent from workbook) |
| Director | Yes | `director` | Yes | **PASS** |
| Principal | Yes | `principal` | Yes | **PASS** |
| Department Administrator | No | *(none)* | — | **BLOCKED** — unsupported role name |
| Coordinator | Yes | `coordinator` | Yes | **PASS** |
| Teacher | Yes | `teacher` | Yes | **PASS** |
| Student | No | `student` | Yes (product) | **NOT TESTED** (not in staff workbook) |
| Parent | No | `parent` | Yes (product) | **NOT TESTED** (not in staff workbook) |
| PRM / Admission | Yes | `prm` | Yes | **PASS** |
| Finance Head | Via `financemanager` (1) | also `accounthead` unused here | Shared account-head family | **PASS** (login); portal naming **PARTIAL** |
| Finance Assistant | No as `finance_assistant` | `accountassistant` used (5) | Account-head family | **PASS** (as accountassistant) |
| HR | Yes | `hr` | Yes | **PASS** |
| JD / JD Assistant / JD Audit | Yes | matching codes | Yes | **PASS** |
| Process / Quality Auditor | Yes | matching codes | Yes | **PASS** |
| Librarian | Yes | `librarian` | Yes | **PASS** |
| Store Officer | No (`stationerystoremanager` removed after File Room fix) | `stationerystoremanager` | Yes in product | **NOT TESTED** (no workbook account) |
| Transport Manager | Yes (1) | `transportmanager` | Yes | **PASS** |
| Driver | No | `driver` | Yes | **NOT TESTED** |
| Conductor | No | *(none)* | — | **BLOCKED** — no role code |
| Housekeeping | Yes (`housekeepingmanager`) | same | Yes | **PASS** |
| Maintenance | No separate | designation maps to HK | HK portal | **BLOCKED** / doc mismatch |
| Security Supervisor / Officer | No (Control Room now `cctv`) | `gatekeepermanager` / `gatekeeper` | Yes in product | **NOT TESTED** (no workbook rows) |
| CCTV / Camera Room | Yes (2) | `cctv` | Yes | **PASS** |
| File Room | Yes (2) | `fileroom` | Yes | **PASS** |
| PRO | Yes (2) | `pro` | Yes | **PASS** |

---

## 7. Missing portals / unsupported roles (unresolved)

1. **`conductor`**, **`department_administrator`**, separate **`maintenance`** — no backend role codes.  
2. **`managing_director`**, **`driver`**, **`gatekeeper`**, **`gatekeepermanager`**, **`stationerystoremanager`**, **`accounthead`**, **`finance_assistant`**, **`student`**, **`parent`** — supported in product but **absent from CLIENT (5)**.  
3. **Browser sidebar/logout isolation** for all accounts — **NOT TESTED**.  
4. **Live / production** login — **NOT TESTED** (and must not be inferred from local PASS).  
5. Deep module CRUD / campus isolation — **PARTIAL / NOT TESTED**.

---

## 8. Recommended fixes (do not apply in this audit)

1. Run sample **browser** UAT: Super Admin, Admin, PRO, CCTV, File Room, Transport, Teacher, PRM (login → home → logout → other role).  
2. After first login, complete **password change**, then re-test Admin Users create/deny for Admin vs Super Admin.  
3. Decide whether CLIENT pack should include Driver / Gate Keeper / Store / MD / Finance Assistant codes.  
4. For live ERP: separate approved production sync (not part of this audit).  
5. Documentation: Maintenance vs Housekeeping; Security titles vs Gate Keeper roles.

---

## 9. Safety confirmation

- Local environment only.  
- Production DB not connected or modified.  
- Credential sync script **not** run during this audit.  
- No credential/role/code mutations for the audit itself.  
- No passwords, hashes, or tokens written into this report.  
- No commit / push / deploy.

---

## 10. Concise wrap-up

| Area | Result |
|---|---|
| Roles tested (workbook) | **22 / 22** — all API logins **PASS** |
| Accounts | **122 / 122** login **PASS** on local DB |
| Failed accounts | **None** (local) |
| Ops corrections + Admin/SA | **PASS** |
| Missing portals in workbook set | None for the 22 present roles (homes configured) |
| Outstanding | Browser UI **NOT TESTED**; production **NOT TESTED**; several brief roles absent from workbook; deep permission CRUD **PARTIAL** |
