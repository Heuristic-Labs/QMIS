# QMIS – Remaining Work Master Audit

**Date:** 13 November 2026 (IST)
**Baseline:** `main` @ `02589d4` (parent `c1b7e18`), Heuristic-Labs remote
**Scope:** Source-code + test audit only. No application code, database, commit, push or deploy changes.
**Companion reports:**
- `docs/QMIS_ROLE_WORKFLOW_GAP_MATRIX.md`
- `docs/QMIS_SEARCH_EXPORT_NAVIGATION_AUDIT.md`
- `docs/QMIS_CREATE_RECEIVE_PERMISSION_MATRIX.md`

---

## 0. Method and limits

| Layer | What was done |
|-------|---------------|
| Code | Read services, permission sets (`_writers_for`, `_readers_for`, `matrix.py`), FE data modules, sidebar/routes, components |
| Tests | Mapped each claim to named pytest tests; last recorded full run `docs/_audit_extracts/_full_pytest_final.txt` = 820 passed / 35 skipped (not re-run in this pass) |
| Browser | **No new browser run in this pass.** Prior evidence (`_final_ops_browser_uat_results.json`, `_deeper_ops_browser_uat_results.json`) records **page loads + sidebar text** and 8 direct API calls. A page load is not treated as workflow verification. |
| Git | `git show 02589d4` diff review of permission, service, seed, test and FE files |

Working tree preserved: modified docs/reports, untracked `_tmp_*` scripts, `docs/_audit_extracts/`, `local/client_data_audit/`, and `stash@{0}` (`wip-before-heuristic-main-ff`, 25 FE/test files not on `main`).

### Correction to earlier closure reports

`docs/QMIS_FINAL_BUG_CLOSURE_REPORT.md` (12 Nov refresh) and `reports/whatsapp-checklist-closure.md` marked several items **VERIFIED FIXED / CLOSED** that this source audit does not support: Staff Relieving, Principal Gate Pass approval (#47a), Hostel warden removal (#45 — data model yes, approvals blocked by API), Compliance report (#24), schedule→component (#12), component save (#19/#21), PNG/attachments (#43), Goods Received Pass for Store. The "28/28 browser flows" figure in `QMIS_FULL_REGRESSION_TRIAGE_RELEASE_READINESS.md` means 28 pages loaded, not 28 workflows passed. The statuses below supersede those reports.

---

## 1. Step 1 – Verification of "completed" modules

Classification legend: **CB** = Complete and browser verified · **CT** = Complete and automated-test verified · **IV** = Implemented but not verified · **PA** = Partial · **NI** = Not implemented · **BD** = Blocked by a dependency

| # | Item | Status | Key code | Test evidence | Browser evidence | Gap / missing work | Pri |
|---|------|--------|----------|---------------|------------------|--------------------|-----|
| 1 | PRM admission → Finance enrol gate | **CT** (with weaknesses) | `backend/app/services/admissions.py` `_has_verified_admission_fee_receipt`, `_registration_fee_cleared`, `enroll_admission` | `tests/test_enroll_fee_gate.py` (6) | API only: Paid→409, Waived→200 | Receipt match accepts substring name match (`full_name in receipt_name`); `RegFeeStatus:Waived` token lives in user-editable `fees_group` → anyone with `admissions.write` can bypass | **P0** |
| 2 | TC manager-level NOCs | **CT** (stuck-state risk) | `tc_requests.py` `TC_NOC_AUTHORITIES`, `_applicable_noc_authorities`, `decide_noc`; `matrix.py` `_TC_NOC_ROLES`; `src/Common/TcRequest/managerNocConfig.js` | `tests/test_tc_noc_workflow.py` (3) — Accounts NOC is patched directly in DB, not via API | NOC pages load (Librarian, Store) | `decide_noc` only lets the matching role decide; no admin override; applicability checks role catalogue, not an active user → a campus missing a Store/Librarian/Accounts user can never clear TC | **P1** |
| 3 | Store GRN + Goods Received Pass | **PA** | `stationery_workflow.py` `receive_goods`; `PurchaseWorkflow.jsx` `receiveGoods`; Store route reuses FO `GoodsReceivedPassList` | `test_grn_idempotent_inventory_update` | API GRN qty 4→10 | GRN complete. Goods Received Pass: `front_office._can_read` gives Store only `material-gate-passes` → **403** on `goods-received-passes`; links hardcoded to `/front-office/...`; delete ungated | **P1** |
| 4 | Library dashboard / Request Book / limits | **PA** | `src/Pages/Librarian/libraryData.js` `borrowLimitForRole`, `issueLibraryBook`; `BookRequests.jsx`; `Dashboard.jsx` | None | API book-request persist | Staff 5 / Student 1 limit **FE only**; backend `library-issues` accepts any list; no self-service request page; silent localStorage fallback on save failure | **P1** |
| 5 | Staff Relieving application | **PA – likely broken** | `src/Common/HR/StaffRelievingApply.jsx` → `Pages/HR/domain/hrStore.js` `getExits`/`saveExits` | None | Teacher page snippet **empty** in both runs | `hrStore.read()` throws until `hydrateHrStore()` runs (only HR layout hydrates) → teacher page fails to render; teacher lacks HR permissions → 403 even if hydrated; HR route renders the same *apply* form, not a review queue; employee dropdown allows applying on someone else's behalf | **P1** (on-behalf = authz) |
| 6 | Request Product (HK/Maint/TM/IT/Canteen) | **PA – authz gap** | `src/Common/Store/RequestProductFromStore.jsx`; `ops_collections.py` `_STATIONERY_REQUESTORS`, `upsert_record`; `stationery_workflow.py` `decide_request`, `record_issue_return` | `test_request_decide_approve_and_reject_permissions` (Store + Teacher only) | HK persist via API; HK/Maint/TM pages load; IT/Canteen none | `upsert_record` has no owner/field guard → requestor can set `status: Approved` or overwrite another dept's row; IDs generated client-side (`nextSerial('REQ-ST-')`) can collide; `requestedByEmail` not stamped → self-approval check inert; `record_issue_return` can issue a **Pending** request; Store deletes no longer delete server-side | **P0** |
| 7 | Audit schedule search + persistence | **IV** | `ProcessAuditor/.../AuditSchedule.jsx` `applySearch`, `createSchedule`; `auditScheduleData.js` `addAuditSchedule` (PA + QA) | None | None | Fire-and-forget whole-list save, no error surfaced | P2 |
| 8 | NA field handling | **IV** | `ObservationForm.jsx` (PA/QA) — Grade/Section/Subject optional free text | None | None | No master-backed selects; no validation | P3 |
| 9 | Attachments / PNG | **PA – BD** | `ObservationForm.jsx` stores `file.name` only; `ExecuteAudit/Components/EvidenceUploader.jsx` → `POST /files` (`audit-evidence`); `backend/app/api/v1/endpoints/files.py` `_can_upload_resource` | None | None | Auditors lack `hr.write`/`admissions.write` → evidence upload **403**; observation attachments never uploaded. Blocked on upload ACL for `audit-*` resource types | **P1** |
| 10 | Recipient escalation | **PA** | `ObservationForm.jsx` `RESPONSIBLE_PERSONS` (8 hardcoded names); `campus_audit_collections.py` `_readers_for` | None | None | Recipient is a name string, not a user/role; no notification; dept heads cannot read observations; no recipient inbox | **P1** |
| 11 | Rubrics + component persistence | **PA** | `WorkflowScreens.jsx` `AuditComponentsPage` → `RegisterPage`; `campus_audit_collections._writers_for('audit-components')` (PA/QA added in 02589d4) | None | None | Rubric-1..4 copied onto schedule but never used in execution/observation scoring; observation component list built with `useMemo([])` (empty before hydrate); no stream filter | P2 |
| 12 | Compliance reports | **PA** | `Reports/ComplianceReports/ComplianceReports.jsx`, `complianceReportsData.js` (PA/QA) | None | None | Numbers are hardcoded `DEFAULT_COMPLIANCE_DATA` seeds; never computed from audits/observations | **P1** |
| 13 | ATR search | **PA – data-loss risk** | `CorrectiveActions/ActionTakenReports/ActionTakenReports.jsx`; `atrData.js` `getAtrRecords` (PA **and** QA) | None | None | Search works. Neither ATR page calls `hydrateFromApi`; `getAtrRecords` then calls `saveAtrRecords(DEFAULT_ATR_RECORDS)` (whole-list save). `ExecuteAudit` → `upsertCapaRecord` uses the same path. Cold open can replace real ATRs with demo rows | **P0** |
| 14 | Escalation / RCA workflow | **PA** | Sidebar entries removed in `sidebarLinks.js`; routes remain in `ProcessAuditorRoutes.jsx`/`QualityAuditorRoutes.jsx` | None | None | Removed from menu but the observation has no RCA field; old pages reachable by URL; PA dashboard still counts old escalations | P2 |
| 15 | Report Issue / Escalation rename | **PA** | `sidebarLinks.js` (12 entries); `adminUsersData.js` | None | None | Page titles in `TitleMappings.jsx` still "Escalation List"/"Add Escalation" | P3 |
| 16 | SOM Browse button | **IV** | `src/Common/StudentStarRatings/SomMatrixPage.jsx` `MatrixDocuments.onUpload` → `POST /files` (`som-matrix-doc`) | String check only (`test_frontend_fixes_static.py`) | None | Real upload; needs a browser check | P3 |
| 17 | Timetable / CA-RCA / exam create restrictions | **CT** | `academics_collections.py` allocation + grade-band scoping; `matrix.py` (no teacher `exams.write`) | `test_p1_security_isolation.py`, `test_teacher_portal_apis.py` (exam create 403) | Prior teacher checks | None material | — |
| 18 | Delete authorization | **PA** | `approvalGates.js` `canShowDeleteOption`; `CommonComponents/DeleteRequestModal.jsx`; per-service `_can_write` | `test_teacher_cannot_delete_or_wipe_ops_library` (accepts 400 **or** 403 — 400 fires before authz, so it doesn't prove authz) | None | ~39 `.jsx` files render Delete without the gate (e.g. `GoodsReceivedPassList.jsx`, `BuildingMaintenance.jsx`); "send delete request to Super Admin" path never shows and has no backend | **P1** |

**Summary:** 3 items **CT** (1, 2, 17 — two with weaknesses), 4 **IV**, 11 **PA** (one blocked by a dependency). **None** reaches CB.

---

## 2. Step 2 – Cross-cutting findings (summary)

Full detail lives in the companion reports.

| Area | Headline | Report |
|------|----------|--------|
| A. Search / filters | 389 list pages: search working 111, **inert 119**, absent 159. ~189 pages have ≥1 inert filter. Real pagination on **9** pages only. 233 pages lack an empty-state row. | Search/Export/Nav |
| B. Export | 221 `ExportModal` sites: filtered 91, unfiltered 67, **demo/hardcoded 37**, **bare 21**, partly filtered 4, legacy 1. Shared bugs: "Excel" is CSV text saved as `.xls`; PDF uses `window.open(..., 'noopener')` which returns `null` → PDF likely fails everywhere (`src/Common/exportDownload.js` L54–97). | Search/Export/Nav |
| C. Navigation | 1 broken link (TM Announcement `/transport-manager/broadcast` has no `<Route>`); no duplicates; no cross-portal links; `managing_director` has no home path / App branch; GK/GKM have no Dashboard link; PA/QA orphan pages (escalations, RCA, execute-audit, pending/closed actions) | Search/Export/Nav + Role matrix |
| D. Create vs Receive | Multiple "created but never received" flows; several FE approve buttons that the backend rejects (403); Audit recipients never receive anything | Create/Receive |
| E. Communication | No profile link anywhere; multi-select opens N separate 1:1 chats (no group); demo-mode loop keeps only last chat; `InboxPanel` reads `conv.participant.name` unguarded while backend can return `participant: None`; recipient-deleted threads stay hidden; no who-may-message-whom policy | Role matrix |
| F. Raise Ticket | Single `department` → single `assignedTo`; **no multi-member**; any `_TICKET_DEPT_ROLES` role can `replace_records` the whole ticket list and read all departments; notifications always go to `itsupportmanager`; attachment is a filename only | Role matrix + Create/Receive |
| G. Shared deviations / components | `SharedDeviationsPage` is read-only; nothing in `src` writes `audit-shared-deviations`; owner not shown; PA and QA both read both streams (contradicts stream isolation); rubrics unused | Role matrix |
| H. Other | Activities vs Activity Logs are **different modules** (no merge needed); no consolidated teacher student+parent+fee view; DA cannot see gate passes; Lost & Found FE on PRM/Principal but backend denies; task hierarchy has inboxes nobody can fill and no assigner-verify step | Role matrix |

---

## 3. Regressions / risks introduced by `02589d4`

| # | Severity | Change | Effect | File / function |
|---|----------|--------|--------|-----------------|
| R1 | **High** | `RegisterPage.save` now falls back to localStorage on **any** API failure, incl. 403, and returns success with a warning toast | ACL denials look like saves; `hydrateCampusKey` deletes that key on next load → silent data loss. Affects every `RegisterPage`/`SimpleRegister` (Lost & Found, components, CCTV/File Room registers…) | `src/Common/demoDomain/RegisterPage.jsx` L107–120 |
| R2 | **High** | New `HostelGatePassApprovals` (Principal) and `HostelOutingApprovals` (Parent) pages | Backend `front_office._WRITERS` excludes principal/parent → decisions 403; Parent cannot even list. Principal student approvals (from `858291a`) also 403 | `front_office.py` `_WRITERS`, `_can_write`; `gatePassData.decideStudentGatePassStatus` |
| R3 | **High** | Lost & Found added to Front Office, Principal, Admin | `hk-lost-found` writers = HK + admins; PRM has no `ops.read` → read+write 403; Principal write 403 (masked by R1) | `sidebarLinks.js`; `ops_collections._writers_for` |
| R4 | **High** | TC NOCs mandatory for Accounts/Librarian/Store with no override | TC can stall permanently at "Pending Manager NOCs" | `tc_requests._applicable_noc_authorities`, `decide_noc` |
| R5 | Medium | `stationery-requests` moved to item upsert | No owner/status guard; client IDs collide; Store deletes no longer reach server | `ops_collections.upsert_record`; `RequestProductFromStore.jsx`; `requestsData.saveRequests` |
| R6 | Medium | Maintenance `StoreRequests.jsx` rewritten onto `stationery-requests` | Existing `maint-requests` (MRQ) rows no longer shown; Maint dashboard still counts them | `src/Pages/MaintenanceManager/StoreRequests/StoreRequests.jsx`; `MaintenanceManager/Dashboard/dashboardData.js` |
| R7 | Medium | Enrol fee gate | Existing fee-bearing admissions without matching receipt now blocked (intended) but gate is bypassable (fuzzy name, editable Waived token) | `admissions._registration_fee_cleared` |
| R8 | Medium | Export wiring in this pass exported demo constants | Director `ASSIGNED_TASKS`, JD Audit `ESCALATIONS`/`TASKS`, fee tabs `DEFAULTERS_REGISTER`/`RECEIPTS_REGISTER`/`CONCESSIONS_REGISTER` merged with live rows — finance tables and exports show fake rows | `FeesManagement/Components/*Tab.jsx`, `Director/TaskManagement`, `JointDirectorAudit/{Escalations,TaskManagement}` |
| R9 | Medium | Task hierarchy additions | HK/Maint→Gate Keeper, Store→PRM, PA/QA→Teacher; Director→PRO in BE only. Widening without stated business rule | `taskManagementConfig.js` `ASSIGNMENT_HIERARCHY`; `escalations.TASK_HIERARCHY` |
| R10 | Medium | Test hygiene | `test_finance_actions.py` sets `os.environ["ENVIRONMENT"]="development"` **at module import** (process-wide leak; can mask env-dependent failures in the green 820 run). `test_attendance_audit` exact-dict asserts loosened to field checks; TC tests patch NOC status in DB; delete test accepts 400 | `backend/tests/test_finance_actions.py`, `test_attendance_audit.py`, `test_tc_noc_workflow.py` |
| R11 | Low | PA/QA Escalation + RCA sidebar removed | Functionality hidden; observation has no RCA field | `sidebarLinks.js` |
| R12 | Low | `payments.create_payment_intent` reads `PAYMENT_PROVIDER` env first | Default still `razorpay`; stub in prod cannot mark paid (`confirm_gateway_payment` 503 outside dev/demo) — acceptable but no startup guard | `integrations/payments.py` |
| R13 | Low | Throwaway script committed (`c1b7e18`) | `backend/scripts/_tmp_test_execute_audit_draft_store.mjs` | — |

Confirmed safe: `ExportModal` format restricted to pdf/excel; `matrix._TC_NOC_ROLES` widening (still scoped by `list_requests`/`_find`); `audit-components` writer addition; stationery "Receiving"/"Given" activity types; `seed.py` calendar defaults (dev-only).

---

## 4. Implementation plan (dependency-aware)

Complexity: S ≈ ≤0.5 day · M ≈ 1–2 days · L ≈ 3–5 days. "Roles" = roles whose behaviour changes.

### P0 — authorization, data loss, incorrect workflow, financial correctness

| ID | Work | Depends on | Cx | Roles |
|----|------|-----------|----|-------|
| P0-1 | ATR: hydrate before read; never write seed when API store is active (PA + QA `atrData.getAtrRecords`, `ActionTakenReports`, `ViewAtr`, `ExecuteAudit.upsertCapaRecord`) | — | S | PA, QA |
| P0-2 | `RegisterPage`: surface 403/validation errors; keep local fallback only for true offline/demo mode | — | S | All RegisterPage users |
| P0-3 | `stationery-requests`: server-generated IDs; owner + allowed-field guard in `upsert_record` (requestor may create/cancel own Pending only; status changes only via `decide_request`); stamp `requestedByEmail` server-side; `record_issue_return` requires Approved | — | M | HK, Maint, TM, IT, Canteen, Store |
| P0-4 | Enrol gate: exact identity match (admission code / student id) instead of substring; move Waived to a Finance-authorised field/action | Finance owner confirmation | M | PRM, Admin, Account Head |
| P0-5 | Remove demo registers from live fee tables + exports; revert demo-constant exports added in this pass (Director tasks, JD Audit escalations/tasks) to bare-with-message or live data | — | S | Account Head, Director, JD Audit |
| P0-6 | Ticket ACL: department roles read/update only their department; block `replace_records` for non-IT; protect seeded tickets | — | M | IT, HK, Maint, Store, TM, Canteen |
| P0-7 | Test integrity: remove module-level `ENVIRONMENT` leak; restore exact attendance-audit assertions (update expected dict instead); TC tests use API for NOCs; make delete-authz test hit a deletable collection | — | S | — |

### P1 — essential operational workflow gaps

| ID | Work | Depends on | Cx | Roles |
|----|------|-----------|----|-------|
| P1-1 | Gate pass decisions: decision-only patch path for Principal (student/hostel) and Parent (own child hostel outing), mirroring `_GATE_VERIFY_FIELDS`; persist `decidedBy/decidedAt`; DA read access | — | M | Principal, Parent, JDA, PRM, GK |
| P1-2 | Goods Received Pass: Store + GK read; role-relative links; gate delete | P1-1 pattern | S | Store, GK, PRM |
| P1-3 | TC NOC: admin/MD override with remark; applicability by active user | — | S | Admin, SA, MD, NOC roles |
| P1-4 | Upload ACL for `audit-*` resource types (auditors) + real observation attachment upload | — | S | PA, QA |
| P1-5 | Audit recipient model: recipient = role/user id, read access + inbox for recipient dept head, notification, dept submits ATR, auditor verifies | P0-1, P1-4 | L | PA, QA, JD Audit, dept heads |
| P1-6 | Compliance reports computed from audits/observations | P1-5 data | M | PA, QA, JD Audit |
| P1-7 | Staff Relieving: self-service API (own record only) + HR review queue; drop employee picker for non-HR | — | M | All staff, HR |
| P1-8 | Transport: Principal final decision syncs driver request (server-side sync, not driver-collection write) | — | S | Principal, TM, Driver |
| P1-9 | Lost & Found: either grant PRM/Principal scoped write or remove their links | P0-2 | S | PRM, Principal, Admin, HK |
| P1-10 | Created-but-not-received: route `hk/it/canteen-requests` to a JD/Ops inbox; ticket departments without inboxes (Academics, General, FO, HR, Finance) → add inbox or remove option; TM→Driver tasks need Driver task page | — | M | JD, JDA, HR, Account Head, Driver |
| P1-11 | Procurement: JD/Finance decision screens for stationery; HK/Maint/IT procurement must not be self-approved | — | L | JD, Account Head, HK, Maint, IT, Store |
| P1-12 | Export core: real `.xlsx` via installed `xlsx` package; fix PDF (`noopener` → open then null opener); require explicit `columns` on high-traffic pages | — | S | All |
| P1-13 | Library limit enforced in backend `library-issues` | — | S | Librarian |
| P1-14 | Maintenance store requests: show legacy MRQ or migrate; fix dashboard count | P0-3 | S | Maint |
| P1-15 | Delete UI gating on the ~39 ungated files that delete records | — | M | Various |

### P2 — cross-module usability and consistency

| ID | Work | Cx |
|----|------|----|
| P2-1 | Batch-wire inert search (119 pages) via `filterListRows`; wire Clear Filters; remove `new Date()` defaults on inert DatePickers before wiring | L |
| P2-2 | Export: wire 21 bare pages where a dataset exists; replace 26 one-row `EXPORT_ROWS` pages; fix 2 visible-vs-exported mismatches (HK TaskManagement, IT RequestsApprovals); delete 26 dead legacy per-folder ExportModal copies; fix live legacy modal in `Admin/FrontOffice/AdmissionEnquiry` | L |
| P2-3 | Pagination component + empty-state row on list pages (replace fake "Showing 1 to N") | M |
| P2-4 | Navigation: add TM `/broadcast` route; GK/GKM Dashboard links; `managing_director` home + App branch; PA/QA decide on escalations/RCA pages (link or remove routes) | S |
| P2-5 | Common-module normalization per role matrix (Leave filing, Communication, Calendar, Notifications for ops roles; Relieving for all staff) | M |
| P2-6 | Leave routing: non-academic managers → JD (BE `leave.chain_for`), PRM received inbox | M |
| P2-7 | Tasks: assigner verify-completion step; review R9 hierarchy additions with client; FE/BE Director→PRO parity | M |
| P2-8 | Communication: profile link from chat header; guard null participant; un-hide on recipient side; optional group conversations | M |
| P2-9 | Raise Ticket: multi-member assignees, per-department notifications, real attachment upload | M |
| P2-10 | Shared deviations: owner + escalate-to-recipient action; stream isolation | M |
| P2-11 | Observation form: hydrate components before building list; stream filter; rubric scoring in execute-audit | M |
| P2-12 | Teacher consolidated student view (profile + parent + fee status via read-only Finance summary) | M |

### P3 — non-critical

| ID | Work | Cx |
|----|------|----|
| P3-1 | `TitleMappings.jsx` rename to "Report Issue / Escalation" | S |
| P3-2 | Remove `_tmp_test_execute_audit_draft_store.mjs`; clean `backend/scripts/_tmp_*` | S |
| P3-3 | Document Activities vs Activity Logs as distinct (no merge) | S |
| P3-4 | NA handling via master-backed selects | S |
| P3-5 | Browser checks for SOM upload, audit schedule persistence | S |

### Dependency order

```
P0-7 (test integrity) ─┐
P0-1, P0-2, P0-5 ──────┼─► P0-3, P0-6 ─► P1-2, P1-9, P1-14
                       │
P0-4 (needs Finance sign-off on Waived rule)
P1-1 ─► P1-2
P1-4 ─► P1-5 ─► P1-6
P1-12 ─► P2-2
P2-1 ─► P2-3
```

---

## 5. Recommended first implementation slice

**"P0 data integrity" (~2–3 days, low dependency, high safety value):**

1. **P0-7** first, so the suite becomes trustworthy again before changing behaviour.
2. **P0-1** ATR seed overwrite (PA + QA).
3. **P0-2** RegisterPage silent fallback.
4. **P0-5** remove demo rows from live finance tables/exports (and the demo exports added in this pass).
5. **P0-3** `stationery-requests` ownership/status guard + server IDs.

Acceptance for the slice: new pytest cases for P0-3 (requestor cannot set Approved, cannot overwrite other dept, issue requires Approved); FE check that ATR cold-open does not call a whole-list save; full suite green **without** the module-level env leak; browser check of HK request → Store approve → issue with refresh.

**Second slice:** P1-1 + P1-2 + P1-3 + P1-4 (gate pass approvals, GRP read, TC override, auditor uploads) — each S/M and unblock visible client workflows.
