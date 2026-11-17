# QMIS — Central and Department Role Portal UAT

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Environment** | Local only — Vite `http://127.0.0.1:5173` + API `http://127.0.0.1:8000` / local Postgres |
| **Evidence** | `docs/_audit_extracts/central_dept_portal_uat_results.json` (no passwords) |
| **Accounts** | CLIENT (5) / local UAT samples only |
| **Password changes** | **Not performed** — approval required |
| **Mode** | No production access, no credential sync, no account creation, no commit/push/deploy |

### Status legend

| Status | Meaning |
|---|---|
| **PASS** | Observed with evidence |
| **FAIL** | Observed failure |
| **PARTIAL** | Incomplete depth |
| **BLOCKED** | Stopped on dependency (here: must-change-password) |
| **NOT TESTED** | Not executed |

---

## 1. Executive summary

| Check | Result |
|---|---|
| Roles in scope | 7 (PRO, CCTV, File Room, Transport Manager, Housekeeping/Maintenance, Admin, Super Admin) |
| Backend role matches expected | **7 / 7 PASS** |
| `ROLE_HOME_PATHS` matches expected route | **7 / 7 PASS** (config) |
| Dedicated `App.jsx` layout | **7 / 7 PASS** (config) |
| Browser login | **7 / 7 PASS** |
| Actual portal landing (expected dashboard) | **7 / 7 BLOCKED** — all landed on `/change-password` |
| Dashboard title / sidebar / modules in browser | **BLOCKED** |
| Unauthorized foreign portal while gated | **7 / 7 PASS** — held on `/change-password` |
| Logout → `/signin` | **7 / 7 PASS** |
| Session isolation (PRO → Admin) | **PASS** at gate level |

**Stop point:** Every approved local UAT account has `must_change_password=true`. Per instructions, **no password was changed**. Post-mcp portal landing, dashboard title, live sidebar, and module opens require **explicit approval** to change passwords for these seven accounts (or provision non-mcp UAT passwords).

---

## 2. Configuration verification (code + DB)

| Role | Sample email | DB role | Expected home | `ROLE_HOME_PATHS` | Layout (`App.jsx`) | Config status |
|---|---|---|---|---|---|---|
| PRO | `vaiyapuri.gurusamy@queenmira.com` | `pro` | `/pro/dashboard` | Match | `ProLayout` | **PASS** |
| CCTV Room | `vengadeshwari1999@gmail.com` | `cctv` | `/cctv-room/dashboard` | Match | `CctvRoomLayout` | **PASS** |
| File Room | `shanmugavalli1987@gmail.com` | `fileroom` | `/file-room/dashboard` | Match | `FileRoomLayout` | **PASS** |
| Transport Manager | `ecacoordinator@queenmira.com` | `transportmanager` | `/transport-manager/dashboard` | Match | `TransportManagerLayout` | **PASS** |
| Housekeeping / Maintenance | `muthukumarmk061546@gmail.com` | `housekeepingmanager` | `/housekeeping-manager/dashboard` | Match | `HousekeepingManagerLayout` | **PASS** |
| Admin | `adminerp@gmail.com` | `admin` | `/admin/front-office/admission-list` | Match | `AdminLayout` | **PASS** |
| Super Admin | `superadminerp@gmail.com` | `superadmin` | `/super-admin/dashboard` | Match | `SuperAdminLayout` | **PASS** |

All seven local DB rows: `is_active=true`, `must_change_password=true`.

### 2.1 Configured sidebar (code inventory — not browser-verified)

Listed for expected portal content after an approved password change. **Not** observed live this pass.

| Role | Configured top-level sidebar titles (`sidebarLinks.js`) |
|---|---|
| PRO | Dashboard; Government Liaison Cases; Announcements & Circulars; Events & School Activities; Parent & Community Communication; Enquiries & Follow-ups; Communication Reports; Settings |
| CCTV | Dashboard; Camera Management; Daily Camera Status; Footage Requests; Live Monitoring; Recording & Playback; School Locations; Security Reports; Access Logs; Settings |
| File Room | Dashboard; File Register; File Management; Student Records; Staff Records; File Requests; Search & Retrieval; Archive & Disposal; Activity & Reports; Settings |
| Transport Manager | Dashboard; Driver Management; Vehicle Management; Route Management; Route Data; Student Transport; Assign Duty; Vehicle Maintenance; Service Centers; Request Approvals; Tickets; TC NOC Clearance; Transport Expenses; … |
| Housekeeping Manager | Dashboard; Task Management; Inventory; Requests & Approvals; Tickets; Reports; Announcement; Duty Allotment; Schedules; Star of the Month; RO Testing; Lost & Found; Inventory Requirement; Purchase Workflow |
| Admin | Dashboard; Admissions; User Database; Class Details; … (full admin shell) |
| Super Admin | Dashboard; Attendance; User Database; User Creation; Gate Pass; Transport Overview; Finance; … |

---

## 3. Browser results (actual)

Playwright against local frontend. **Actual landing URL for every role was `/change-password`**, heading **“Change temporary password”** (page title `QMIS School ERP - Demo`).

| Role | Browser login | Actual landing URL | Expected portal URL | Dashboard title | Sidebar (live) | Modules opened | Direct expected home | Unauthorized probe | Logout |
|---|---|---|---|---|---|---|---|---|---|
| PRO | **PASS** | `/change-password` | `/pro/dashboard` | **BLOCKED** | **BLOCKED** | **BLOCKED** | stayed `/change-password` **PASS** | `/super-admin/dashboard` → mcp **PASS** | **PASS** → `/signin` |
| CCTV Room | **PASS** | `/change-password` | `/cctv-room/dashboard` | **BLOCKED** | **BLOCKED** | **BLOCKED** | stayed mcp **PASS** | `/pro/dashboard` → mcp **PASS** | **PASS** |
| File Room | **PASS** | `/change-password` | `/file-room/dashboard` | **BLOCKED** | **BLOCKED** | **BLOCKED** | stayed mcp **PASS** | `/cctv-room/dashboard` → mcp **PASS** | **PASS** |
| Transport Manager | **PASS** | `/change-password` | `/transport-manager/dashboard` | **BLOCKED** | **BLOCKED** | **BLOCKED** | stayed mcp **PASS** | `/housekeeping-manager/dashboard` → mcp **PASS** | **PASS** |
| Housekeeping / Maintenance | **PASS** | `/change-password` | `/housekeeping-manager/dashboard` | **BLOCKED** | **BLOCKED** | **BLOCKED** | stayed mcp **PASS** | `/transport-manager/dashboard` → mcp **PASS** | **PASS** |
| Admin | **PASS** | `/change-password` | `/admin/front-office/admission-list` | **BLOCKED** | **BLOCKED** | **BLOCKED** | stayed mcp **PASS** | `/super-admin/dashboard` → mcp **PASS** | **PASS** |
| Super Admin | **PASS** | `/change-password` | `/super-admin/dashboard` | **BLOCKED** | **BLOCKED** | **BLOCKED** | stayed mcp **PASS** | `/admin/front-office/admission-list` → mcp **PASS** | **PASS** |

**Portal landing vs expected route:** **BLOCKED** for all seven — expected dashboards were **not** opened; therefore they are **not** marked browser-verified.

### 3.1 Logout and session isolation

| Check | Evidence | Status |
|---|---|---|
| Clear session to `/signin` after each role | Observed for all 7 | **PASS** |
| Isolation: PRO login → clear → Admin login | Both mcp; after each clear → `/signin` | **PASS** (gate-level) |
| Portal-data isolation after full login | Dashboards unreachable | **BLOCKED** |
| mcp page control | Page shows **Sign out** (not “Logout”); session still cleared | **PASS** (session cleared) |

---

## 4. Mapping check vs expected table

| Role | Expected route | Configured home | Actual browser landing | Verdict |
|---|---|---|---|---|
| PRO | `/pro/dashboard` | `/pro/dashboard` | `/change-password` | Config **PASS**; browser portal **BLOCKED** |
| CCTV | `/cctv-room/dashboard` | `/cctv-room/dashboard` | `/change-password` | Config **PASS**; browser portal **BLOCKED** |
| File Room | `/file-room/dashboard` | `/file-room/dashboard` | `/change-password` | Config **PASS**; browser portal **BLOCKED** |
| Transport Manager | `/transport-manager/dashboard` | `/transport-manager/dashboard` | `/change-password` | Config **PASS**; browser portal **BLOCKED** |
| Housekeeping Manager | `/housekeeping-manager/dashboard` | `/housekeeping-manager/dashboard` | `/change-password` | Config **PASS**; browser portal **BLOCKED** |
| Admin | `/admin/front-office/admission-list` | `/admin/front-office/admission-list` | `/change-password` | Config **PASS**; browser portal **BLOCKED** |
| Super Admin | `/super-admin/dashboard` | `/super-admin/dashboard` | `/change-password` | Config **PASS**; browser portal **BLOCKED** |

---

## 5. Approval request (required to continue)

To complete steps 6–8 (actual landing URL after mcp, dashboard title, live sidebar, main modules, post-mcp unauthorized-route behaviour), **explicit approval is required** to change the temporary password for these local UAT accounts only:

1. `vaiyapuri.gurusamy@queenmira.com` (PRO)  
2. `vengadeshwari1999@gmail.com` (CCTV)  
3. `shanmugavalli1987@gmail.com` (File Room)  
4. `ecacoordinator@queenmira.com` (Transport Manager)  
5. `muthukumarmk061546@gmail.com` (Housekeeping Manager)  
6. `adminerp@gmail.com` (Admin)  
7. `superadminerp@gmail.com` (Super Admin)  

Scope if approved: **local DB only**, UAT password change for the seven accounts above, then re-login and record real portal evidence. No production, no credential sync, no commit/push/deploy unless separately requested.

---

## 6. Safety confirmation

- Local environment only.  
- No production DB access.  
- No credential sync.  
- No account creation.  
- **No password changes** (awaiting approval).  
- No application-code changes for this verification.  
- No commit / push / deploy.  
- No passwords written in this report.

---

## 7. Concise wrap-up

Backend roles and configured homes/layouts for all seven central/department roles **match the expected mapping**. Browser login works, but every account is stopped at **Change temporary password**, so the real portal dashboards were **not** opened and are **not** browser-verified. Unauthorized foreign URLs while gated stay on mcp (**PASS**). Logout clears to `/signin` (**PASS**).

**Next step:** Approve local password change for the seven UAT accounts listed above, then re-run portal landing / sidebar / module / unauthorized-route checks.
