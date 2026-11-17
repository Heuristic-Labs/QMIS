# QMIS ERP — Super Admin and Admin Workflow Audit

| Field | Value |
|---|---|
| **Date** | 29 October 2026 |
| **Mode** | Evidence-based audit + **ASA-01–04** + browser UAT **ASA-02 / ASA-04** |
| **Branch** | `feature/class-section-catalog-consistency` @ `48a77ce` (+ local uncommitted FA-01 / ASA-01–04) |
| **Remotes** | `qmis` → Karan19022004/QMIS; `origin` → karan4533/ERP-dev |
| **Local `main`** | Untouched |
| **Environment** | Browser UAT on Vite `:5173` → API `:8000` (local Postgres). Isolated `:5181`→`:8001` **blocked by CORS** (origins list only `:5173`). **No** production writes |
| **Working tree** | Prior untracked manuals/logs/scripts **preserved**; FA-01 / ASA-01–04 + UAT list crashfix uncommitted |

Evidence labels: **IMPLEMENTED**, **PARTIAL**, **MISSING**, **UNVERIFIED**, **BY DESIGN**.

---

## 1. Executive verdict

Super Admin (`superadmin`) and Admin (`admin`) share the **same full permission code set** in `backend/app/permissions/matrix.py` (`_ADMIN = ALL_PERMISSION_CODES`). Real differences are **portal UX**, **who may create whom** (`creatable_roles_for`), **announcement / leave visibility helpers**, **activity approval terminal role**, and **escalation chain end**.

Neither role has a multi-campus / cross-tenant API. All mounted Admin/Super Admin paths inspected remain scoped to `actor.campus_id`.

**Fix batches:**  
- **ASA-01** — HR staffing could mint privileged portal logins; gated by `creatable_roles_for`.  
- **ASA-02** — Super Admin User Creation edit/deactivate persists status via `PATCH /admin/users/{id}` before success UI.  
- **ASA-03** — Module checkboxes quarantined as **preview only**; no fake persistence; no schema.  
- **ASA-04** (this pass) — Activity Approvals decided via live API; demo finance/HR/etc. seeds quarantined under API auth.

---

## 2. Role codes and permission differences

| Layer | Super Admin | Admin |
|---|---|---|
| Backend role code | `superadmin` | `admin` |
| FE `ROLES` (`src/constants/roles.js`) | `superadmin` | `admin` |
| Matrix display name | Super Admin | Admin |
| Permission codes (matrix seed) | **Full `_ADMIN` set** | **Identical full `_ADMIN` set** |
| Home path (`AuthContext`) | `/super-admin/dashboard` | `/admin/front-office/admission-list` |
| Route prefix | `/super-admin/*` | `/admin/*` (+ `/dashboard`) |
| May create `admin` via `/admin/users` | **Yes** | **No** |
| May create `superadmin` | **No** | **No** |
| May create STAFF_ROLES (teacher, principal, …) | Yes | Yes |
| Cross-campus data | **No** (same `campus_id` scope) | **No** |

**Authority:** `matrix.py` + `admin_users.creatable_roles_for` + mounted FastAPI routers in `main.py`.  
**Not authority for live API authz:** unmounted legacy `app/api/v1/endpoints/rbac.py` (not included in `main.py`).

---

## 3. Role-to-module matrix (evidence)

Status reflects live mounted APIs + FE portals as of this audit.

| Module area | Super Admin UI | Admin UI | Backend SoT | Authz | Status |
|---|---|---|---|---|---|
| Login / session | Auth | Auth | `/api/v1/auth/*` | JWT + role | **IMPLEMENTED** |
| Campus / tenant CRUD | — | — | Seeded campus only | N/A | **MISSING** (single-campus product) |
| Create Admin accounts | User Creation | — | `POST /admin/users` role=`admin` | `users.write` + creatable | **IMPLEMENTED** |
| Create staff logins | — | RBAC User Creation | `POST /admin/users` | `users.write` + creatable | **IMPLEMENTED** |
| Roles permission editor (matrix codes) | — | Roles page read-only | `GET /admin/roles` | `rbac.read`; PATCH 405 | **BY DESIGN** (read-only) |
| Class / section / year masters | Limited | Class Details | `/masters/*` | `masters.*` | **IMPLEMENTED** (catalog work on branch) |
| Admissions / enroll | — | Front Office | `/admissions/*` | `admissions.*` | **IMPLEMENTED** |
| Student placement | — | Via academic roles | `/students/{id}/place` | placement perms | **IMPLEMENTED** (Principal/Coord primary) |
| Finance snapshot | Finance nav | No AH portal | `/finance/*` | `finance.*` (full grant) | **PARTIAL** — SA UI exists; AH is primary ops |
| Fee demand on enroll | — | — | None | — | **MISSING** (see Finance audit FA-02; not implemented) |
| HR employees / payroll collections | — | Employee DB (read) | `/hr/*` | `hr.*` | **PARTIAL** — Admin reads; HR writes |
| Leave / tasks / escalations | Shared patterns | Shared | `/leave-requests`, `/tasks`, `/escalations` | role helpers | **IMPLEMENTED** (campus-scoped) |
| Activity approval | Approvals / Activities | Create/edit activities | `/activities` approve | `activities.approve` (SA/MD) | **PARTIAL** — SA Approvals UI often sessionStorage |
| TC decide | Comment mismatch | TC Request Approval | `/tc-requests` | `tc.decide` (admin in matrix set) | **IMPLEMENTED** on Admin portal |
| Audit reports / activity logs (SA) | Sidebar pages | — | Mostly demo/static FE data | N/A | **PARTIAL** / demo |
| Transport overview (SA) | Sidebar | Transport ops under Admin | Static vs `/ops` | — | **PARTIAL** / demo |
| Integration / system health | Module health routes | — | Limited | — | **UNVERIFIED** / partial |
| Account recovery | Password reset via user APIs | Same | `POST /admin/users/{id}/reset-password` | `users.write` | **IMPLEMENTED** for creatable roles |

---

## 4. Documented workflow sequences

### 4.1 User / permission lifecycle

```text
Actor (superadmin|admin) → POST /api/v1/admin/users
  → creatable_roles_for(actor) gate
  → User + UserProfile + temp password + must_change_password
  → login → /auth/change-password → authorized modules via permission codes
```

**Verified:** `test_admin_users.py` (create, privilege denials, superadmin→admin).

### 4.2 Academic setup (Admin-led masters)

```text
Academic year (masters) → classes/sections (Class Details)
  → enquiry → admission → enroll → Student
  → place (Principal/Coord) → academic screens
```

**Verified:** prior academic / catalog audits; Admin Class Details is catalog SoT.

### 4.3 Finance (no auto demand)

```text
Enroll → canonical Student UUID merged into Finance snapshot (FA-01 year/section)
  → Account Head defines structures → installments → pay → receipt
```

**Do not auto-generate demands** until partner confirms FA-02.

### 4.4 HR ↔ login mapping (post ASA-01)

```text
HR/Admin with hr.write → POST /hr/staff or PUT /hr/portal/employees
  → may provision login only if role ∈ creatable_roles_for(actor)
  → cannot mint admin/superadmin/hr/finance/parent/director/…
```

**Verified:** new tests in `test_admin_employee_directory.py` (this pass).

### 4.5 Governance

Privileged Admin user mutations write audit events via `write_audit` in `admin_users` / HR services. Campus checks on `actor.campus_id`.

---

## 5. Super Admin responsibility checklist

| # | Responsibility | Status | Evidence |
|---|---|---|---|
| 1 | Secure login / privileged access | **IMPLEMENTED** | Auth + full permission grant |
| 2 | Institution / campus management | **MISSING** | No multi-campus API; seed campus |
| 3 | Admin account create / activate / deactivate | **IMPLEMENTED** (ASA-02) | Create/list/edit status via `/admin/users`; module preview still local (ASA-03) |
| 4 | Role / permission configuration | **BY DESIGN** read-only matrix; legacy `/rbac` unmounted | Admin Roles page + `GET /admin/roles` |
| 5 | Global / master data | **PARTIAL** | Admin owns Class Details; SA not primary |
| 6 | Academic year / institution setup | **PARTIAL** | Masters under Admin |
| 7 | Module access / system config | **PARTIAL** (ASA-03 quarantined) | Preview labeled; sidebar filter disabled under API auth; no per-user grant API |
| 8 | Audit logs / security monitoring | **PARTIAL** | Backend audit exists; SA Audit Reports largely demo |
| 9 | Cross-campus reporting | **BY DESIGN denied** | Campus-scoped only |
| 10 | Integrations / health | **UNVERIFIED** / partial | Module health routes; not UAT’d |
| 11 | Account recovery / privileged security | **PARTIAL** | Reset API for creatable users; seed accounts locked from HR reset |

---

## 6. Admin responsibility checklist

| # | Responsibility | Status | Evidence |
|---|---|---|---|
| 1 | User / staff account management | **IMPLEMENTED** | `/admin/rbac/*` → `/admin/users` |
| 2 | Admission / onboarding | **IMPLEMENTED** | Admissions APIs + FO UI |
| 3 | Academic year / class / section | **IMPLEMENTED** | Class Details / masters |
| 4 | Placement / academic setup | **PARTIAL** | Placement APIs used mainly by Principal/Coord |
| 5 | Fee / Finance | **PARTIAL** | Full `finance.*` grant; operational UI is Account Head |
| 6 | HR / staff admin | **PARTIAL** | Directory read; HR portal writes; now gated (ASA-01) |
| 7 | Operational modules | **IMPLEMENTED** / **PARTIAL** | Per ADMINISTRATOR_MODULE_AUDIT (Oct 14) |
| 8 | Reports / notifications / audit | **PARTIAL** | Notifications/comms live; some reports demo |
| 9 | Role-specific restrictions | **IMPLEMENTED** on `/admin/users`; **was bypassed via HR** until ASA-01 |

---

## 7. Defect register

| ID | Pri | Finding | Status |
|---|---|---|---|
| **ASA-01** | **P0** | HR `POST /hr/staff` / `PUT /hr/portal/employees` could provision privileged roles (`admin`, `superadmin`, …), bypassing `creatable_roles_for` | **Fixed this pass** |
| **ASA-02** | **P1 → Done** | Super Admin User Creation edit/deactivate uses sessionStorage; create/list use API | **Fixed this pass** — see §8b |
| **ASA-03** | **P1 → Quarantined** | SA “module permissions” are FE-only; backend Admin still has full `_ADMIN` | **Preview quarantined** — see §8c; persistence deferred pending product decision |
| **ASA-04** | **P1 → Done (scoped)** | Super Admin Approvals approve/reject mostly sessionStorage (non-activity seeds) | **Fixed per §13** — see §8d; other categories still need product confirmation |
| **ASA-05** | **P2** | `GET /admin/users` lists privileged campus users Admin cannot manage | Open |
| **ASA-06** | **P2** | Biometric ops writers include teacher/coordinator (integrity risk for Admin views) | Open |
| **ASA-07** | **P2** | Local SA admin-create fallback can store passwords in sessionStorage when API flag off | Open |
| **ASA-08** | **P3** | Legacy `rbac.py` PATCH lacks guards — **not mounted** in `main.py` | Document only; harden if remounted |
| **ASA-09** | **P3** | Missing parent/student negative matrix on `/admin/*` | Open |
| **ASA-10** | **P3** | TC route comment says Super Admin; route is Admin | Doc/comment |

---

## 8. Implementation batch 1 — ASA-01

### Why this batch alone

Highest confirmed **security** defect: privilege escalation via a mounted write path. Not tightly coupled to ASA-02 UI wiring; shipped as a single focused change.

### Change

| File | Change |
|---|---|
| `backend/app/services/hr.py` | `_portal_role_allowed_for_actor` / `_assert_actor_may_assign_portal_role` reuse `creatable_roles_for`; block **new** privileged login minting; block **escalation** on role sync; allow no-op re-save of existing privileged seed titles on bulk PUT |
| `backend/tests/test_admin_employee_directory.py` | Parametrized Admin HR-staff denial; HR portal PUT denial for Admin; Teacher provision regression |

### Unchanged

Finance FA-01 work left as-is; no schema/migrations; no fee-demand automation; no commit/push.

---

## 8b. Implementation batch 2 — ASA-02

### Scope

Super Admin **activate / deactivate** (account status) and view reload must use the same authorized `/api/v1/admin/users` APIs as Admin RBAC. Module permission checkboxes remain a **local preview** (ASA-03) — no schema change in this batch.

### Change

| File | Change |
|---|---|
| `src/Pages/SuperAdmin/UserCreation/adminUsersData.js` | `fetchAdminUserViaApi`, `updateAdminUserViaApi` (PATCH status; success only after API), `resetAdminUserPasswordViaApi`; local `updateAdminUser` kept as offline fallback |
| `src/Pages/SuperAdmin/UserCreation/ViewAdminUser.jsx` | Load via API; async save; success message only after backend (or explicit local fallback); UI notes module preview is not server-enforced |
| `backend/tests/test_admin_users.py` | Super Admin deactivate/reactivate + GET persistence; campus Admin/teacher 403; other-campus Super Admin 404 |
| `backend/tests/test_frontend_admin_users_static.py` | Static guard that View save path uses `updateAdminUserViaApi` |

### Preserved

ASA-01 HR creatable-role gates; Admin RBAC account-management behavior; campus isolation on `_load_managed`.

### Not in this batch

Per-admin backend module grants (ASA-03); Approvals wiring (ASA-04).

---

## 8c. Implementation batch 3 — ASA-03 (quarantine, no schema)

### Phase 1 evidence (before coding)

| Layer | Finding |
|---|---|
| Super Admin UI | Checkboxes in `AdminPermissionsPanel` / `ViewAdminUser`; keys in `ADMIN_PERMISSION_MODULES` (sidebar module ids) |
| FE state | sessionStorage `schoolerp-super-admin-admin-users` + `schoolerp_active_admin_user`; `getFilteredAdminSidebarLinks` hid Admin nav items |
| Auth | `AuthContext` called `setActiveAdminSession` for non-system Admins on login |
| Live API | `PATCH /admin/users/{id}` accepts profile/status/role — **no module-grant body** |
| Live authz | `require_permission` uses **role → permission codes** from `matrix.py`; `admin` = full `_ADMIN` |
| DB | Live `role_permissions` joins roles↔permission **codes**; **no per-user module grant table** |
| Legacy | Unmounted `rbac.py` + old `permission.RolePermission(module_key)` — **not** live SoT |

**Can complete real persistence without migration?** **No.** Per-user (or per-admin) module grants need a new model + mapping from sidebar keys → permission codes, which is undefined in product docs.

**Product decision still required before persistence:**  
Should Super Admin be able to grant a **subset** of Admin portal modules to an individual Administrator? If yes, which sidebar modules map to which `PERMISSIONS` codes, and does API authz enforce that subset (not only FE nav)? Options remain: remove preview entirely; keep labeled preview (done); or approve schema + semantics for real grants.

### What we implemented (safe path)

| File | Change |
|---|---|
| `adminUsersData.js` | `MODULE_PERMISSIONS_PREVIEW_ONLY` + notice; ignore permission payloads on API update; API-mode sidebar returns **full** Admin links; list label `Full Admin role (server)` |
| `ViewAdminUser.jsx` | Edit **status only**; module panel disabled + warning banner |
| `AdminPermissionsPanel.jsx` | `previewOnly` locks checkboxes |
| `AdminUsersList.jsx` | Permissions column → Server access label |
| `AuthContext.jsx` | API auth login **clears** local Admin module session (no FE authz filter) |
| `test_frontend_admin_users_static.py` | ASA-03 quarantine guards |

### Explicitly not done

- No module-grant API, table, or migration  
- No invented permission semantics  

---

## 8d. Implementation batch 4 — ASA-04 (Approvals)

### Procedure followed (audit §13)

1. Trace Super Admin Approvals UI → data layer → APIs.  
2. Wire **only** types with a live API (**Activity Approval** → `POST /activities/{id}/approval`).  
3. Quarantine demo seeds (finance/HR/procurement/budget/policy/data-change) under API auth — no false “approved” without backend.  
4. Do **not** invent new approval domain APIs for unconfirmed categories (§10 Q5).

### Evidence

| Kind | Status |
|---|---|
| Activity Approval | **Live** — `activities.approve`; FE `decideApprovalRequestViaApi` → `approveActivityViaApi` |
| Finance / HR / Procurement / Budget / Policy / Data Change | **Demo seeds only** — hidden when `isApiAuthEnabled()` and demo logins off; decide refused in API mode |

### Files

| File | Change |
|---|---|
| `approvalsData.js` | `includeDemoApprovalSeeds`, `decideApprovalRequestViaApi`, live-only list under API auth |
| `ViewApproval.jsx` | Async decide; success after API; demo banner / blocked decide |
| `ApprovalsList.jsx` | Live categories; demo notice; Demo badge |
| `test_frontend_superadmin_approvals_static.py` | ASA-04 static guards |

### Unchanged

ASA-01–03; no schema; no commit/push; ASA-05+ deferred.

---

## 9. Verification

### Commands (ASA-04)

```text
cd backend
python -m pytest tests/test_frontend_superadmin_approvals_static.py tests/test_frontend_admin_users_static.py -q --import-mode=importlib
python -m pytest tests/test_admin_remaining_modules.py::test_activity_create_list_update_approve_and_calendar_overlay -q --import-mode=importlib

cd ..
npm run build
```

### Results

| Suite | Result |
|---|---|
| ASA-04 FE static (+ ASA-03 static) | **14 passed** |
| Activity create/approve API | **1 passed** |
| `npm run build` | **PASS** (exit 0) |
| Browser UAT ASA-02 + ASA-04 | **Performed** — see **§14** |
| Production writes | **Not run** |

---

## 10. Open questions (business)

1. Should Super Admin ever manage **multiple campuses**, or remain single-tenant like today?
2. Should FE “module permissions” on created Admins become **real backend grants**, or be removed / labeled preview-only? (**gates ASA-03**)
3. Should Account Head / Finance Manager creation stay **seed-only**, or join `creatable_roles_for` for Super Admin?
4. Confirm FA-02: auto fee demand on enroll/place — still blocked pending Finance audit answers.
5. Which Super Admin Approval types are **real** workflows vs **demo seeds**? (**gates ASA-04**)

---

## 11. Recommended next steps

1. ~~**ASA-02**~~ **Done**.  
2. ~~**ASA-03 quarantine**~~ **Done** — persistence still blocked on product decision (§8c / §10 Q2).  
3. ~~**ASA-04 scoped**~~ **Done** — Activity Approvals live; demo seeds quarantined (§8d). Broader inbox categories still gated by §10 Q5.  
4. **ASA-05–07** — List filtering, biometric writers, fail-closed local password fallback.  
5. ~~Browser UAT ASA-02 + ASA-04~~ **Done** (§14). Optional: add `:5181` to `CORS_ORIGINS` if isolated SQLite browser UAT is required again.

---

## 12. Stop point

**ASA-01–04 (scoped) implemented; ASA-02 + ASA-04 browser UAT completed (§14).** Remaining: ASA-03 real grants (§10 Q2), additional Approvals domains (§10 Q5), ASA-05+. No commit, push, merge, or deploy.

---

## 13. Follow-ups (blocked on product)

### ASA-03 persistence follow-up (blocked)

Await answer to §10 Q2. If **real grants** approved: propose schema mapping sidebar keys → `PERMISSIONS` codes, migration, and API — **do not implement without explicit approval**. If **remove preview**: delete panel + leftover session keys.

### ASA-04 additional domains (blocked)

Await §10 Q5: which non-activity Super Admin Approval types should become live workflows (and which APIs). Until then, demo seeds stay quarantined under API auth.

---

## 14. Browser UAT — ASA-02 and ASA-04 (29 Oct 2026 evening)

**Stack:** `http://127.0.0.1:5173` → `http://127.0.0.1:8000/api/v1` (`.env.local`). Actor: `superadmin@qmis.edu`. Disposable admin `uat.asa02.admin@qmis.edu` (`841367b2-…`) and cultural activity `ACT-CUL-006` created for this UAT only.  
**Not used:** `:5181`→`:8001` — login failed with `Failed to fetch` because API `CORS_ORIGINS` allows only `:5173` (no code change to CORS).  
**UAT-only FE fix (not a feature):** `AdminUsersList` export mapped `getPermissionCount` without import → React crash on User Creation; export now uses `getAdminAccessLabel()` (ASA-03 label). No ASA-03/05+ behavior changes.

### ASA-02 — User activation / deactivation

| # | Scenario | Status | Evidence |
|---|---|---|---|
| 1 | Sign in Super Admin | **PASS** | Dashboard `/super-admin/dashboard` after login |
| 2 | Open Administrator details | **PASS** | `/super-admin/user-creation/view/841367b2-…` — UAT AdminASA02, status Active |
| 3 | Deactivate; success only after API | **PASS** | UI “Saving…” then message after `PATCH …/admin/users/{id}` **200** with `"status":"Inactive"`; success text “Administrator account status saved on the server.” |
| 4 | Reload → persisted Inactive | **PASS** | Hard navigate same view → “Current status: Inactive” |
| 5 | Reactivate + reload | **PASS** | `PATCH` **200** `"status":"Active"`; success message; reload → “Current status: Active” |
| 6 | API failure does not corrupt status | **PASS** | Browser `fetch` forced fail on PATCH; UI error `Failed to fetch (UAT simulated)`; header badge stayed **Inactive**; no success banner |
| 7 | Campus Admin / teacher restrictions | **PASS** (API in same env) | `admin@qmis.edu` PATCH → **403** “cannot manage users with this role”; `teacher@qmis.edu` → **403** no permission |
| 7b | Cross-campus isolation | **PASS** (pytest SoT) / **N/A browser** | Live DB is single-campus; `test_other_campus_superadmin_cannot_manage_this_campus_admin` asserts foreign SA **404** on GET/PATCH |

**ASA-02 browser UAT:** **PASS** (cross-campus covered by existing automated test, not re-driven in browser).

### ASA-04 — Activity Approvals

| # | Scenario | Status | Evidence |
|---|---|---|---|
| 1 | Eligible test activity | **PASS** | `ACT-CUL-006` “UAT ASA-04 Activity Approval”, Pending |
| 2 | Approve invokes `POST /activities/{id}/approval` | **PASS** | Instrumented fetch: `POST http://127.0.0.1:8000/api/v1/activities/ACT-CUL-006/approval` |
| 3 | UI changes only after API success | **PASS** | Success banner “Activity approved on the server.” only after POST **200** |
| 4 | Reload persisted approval | **PASS** | GET API `mdApprovalStatus=Approved`; view reload shows **Approved** |
| 5 | API failure → no false success | **PASS** | Forced fail on approval POST; UI error; status remained **Pending** |
| 6 | API-mode pending counts = live only | **PASS** | Before: Total/Pending **1**; after approve: Total/Pending **0** (inbox is pending live activities only) |
| 7 | Demo finance/HR/procurement hidden or labeled | **PASS** | Copy: “Live Activity Approvals only… Demo finance/HR/procurement samples are hidden under API auth”; category chips only **Activity Approval**; no demo rows |
| 8 | No additional approval domains | **PASS** | Filters/list show Activity Approval only; no new domain APIs implemented this UAT |

**ASA-04 browser UAT:** **PASS**.

### UAT completeness

| Item | Result |
|---|---|
| Scenarios executed | All ASA-02 #1–7 (+7b via pytest); all ASA-04 #1–8 |
| Browser UAT complete for ASA-02 / ASA-04? | **Yes** on `:5173`/`:8000` |
| Remaining defects | List crash fixed during UAT; CORS blocks `:5181` isolated stack (env/config, not product defect in ASA-02/04) |
| Commit / push / branch switch | **Not done** (per instructions) |

---

## 15. User Creation crash-fix verification (29 Oct 2026)

**Scope only:** confirm `getPermissionCount` → `getAdminAccessLabel` in Super Admin User Creation list/export. No ASA-03 persistence, CORS, or approval-domain changes.

### Code inspection

| Item | Finding |
|---|---|
| Fix site | `AdminUsersList.jsx` imports `getAdminAccessLabel`; table column and Export `rows` use it (`permissions: getAdminAccessLabel(row)` — extra arg ignored; helper takes none) |
| Remaining `getPermissionCount` | (1) `adminUsersData.js` still **exports** a helper — **unused** by list (dead export, not broken). (2) `rolePermissionsData.js` defines a **different** RBAC helper — also currently unused by imports; not the crash path |
| Bound call sites in list | **None** for `getPermissionCount(` in `AdminUsersList.jsx` (static guard added) |

### Commands run

```text
cd backend
python -m pytest tests/test_admin_users.py tests/test_admin_employee_directory.py tests/test_frontend_admin_users_static.py tests/test_frontend_superadmin_approvals_static.py -q --import-mode=importlib
# → 69 passed

python -m pytest tests/test_frontend_admin_users_static.py -q --import-mode=importlib
# → 12 passed (includes new test_super_admin_admin_users_list_export_uses_server_access_label)

cd ..
npm run build
# → BUILD_EXIT=0
```

### Automated results

| Suite | Result |
|---|---|
| Admin users + employee directory + FE static + ASA-04 static | **69 passed** |
| FE admin-users static (with crash-fix guard) | **12 passed** |
| `npm run build` | **PASS** |
| Cross-campus SA isolation | Covered in `test_admin_users.py` within the 69 (not re-asserted separately here) |

### Browser evidence (`:5173` → `:8000`)

| Step | Status | Evidence |
|---|---|---|
| Open User Creation list | **PASS** | No `ReferenceError`; column **Server access** = `Full Admin role (server)` |
| Open Export modal | **PASS** | Modal opened (“You are exporting N record(s)”) without crash |
| Create form role/permission labels | **PASS** | Role readonly **Administrator**; description says role fixed for SA |
| Create disposable admin | **PASS** (after API restart) | First submit hit mid-outage `Failed to fetch` when `:8000` was briefly down; retry after restart → `POST /admin/users` **201**, navigate `/view/ADM-0004` |
| Resulting record | **PASS** | View: UAT CrashFix / `uat.crashfix.admin@qmis.edu` / Server access Full Admin / Active; list row `ADM-0004 … Full Admin role (server) Active`; Total Admin Users **4** |

### Regression checks (same env; not claiming unexecuted browser paths)

| Check | Status | Evidence |
|---|---|---|
| Role-creation: campus Admin cannot create `admin` | **PASS** (API) | `POST` → **403** `role_not_allowed`; creatable roles omit `admin` |
| ASA-02 manage restriction | **PASS** (API) | Admin/teacher `PATCH` on new admin → **403** |
| Campus isolation | **PASS** (pytest in suite above) | Existing other-campus **404** test; browser still single-campus |
| ASA-01 HR privileged mint | **PASS** (pytest in suite) | `test_admin_cannot_mint_privileged_logins_via_hr_staff` et al. in employee-directory suite |
| ASA-04 activity state | **PASS** (API smoke) | `ACT-CUL-006` still `mdApprovalStatus=Approved`; no new approval domains touched |

**Not claimed:** full browser re-run of ASA-02 deactivate or ASA-04 approve flows in this pass (already in §14).

**Worktree:** preserved; no commit/push/merge/reset/branch switch. Disposable account `uat.crashfix.admin@qmis.edu` left Active for local UAT.
