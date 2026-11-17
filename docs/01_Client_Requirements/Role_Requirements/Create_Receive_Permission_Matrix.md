# QMIS – Create / Receive / Approve Permission Matrix

**Date:** 13 November 2026 · **Baseline:** `main` @ `02589d4` · **Mode:** read-only source audit

Backend access = role permission in `backend/app/permissions/matrix.py` (e.g. `ops.read`, `ops.write`, `frontoffice.write`) **and** the per-service role sets (`_writers_for`, `_readers_for`, `_WRITERS`, `_READERS`, deciders). A frontend button is only counted as working when both agree.

Legend: ✅ works FE+BE · ⚠️ FE offers it, BE denies (403) · ❌ nobody can do it / no screen · 🔓 BE allows more than intended

Browser evidence: none in this pass beyond prior page loads; test references are named where they exist.

---

## Summary matrix

| Workflow | Create | Receive (inbox) | Approve / decide | Update status | Confirm completion | Main gap | Pri |
|----------|--------|-----------------|------------------|---------------|--------------------|----------|-----|
| Store product request | HK, Maint, TM, IT, Canteen ✅ | Store ✅ | Store ✅; Principal/Director BE-only ❌ screen | 🔓 any requestor can set any status | ❌ requester cannot confirm receipt | Ownership/status guard; issue skips approval | **P0** |
| Stationery procurement | Store ✅ | Store ✅ | JD / Finance BE-only ❌ screen → stalls at DEPARTMENT_REVIEW | Store ✅ | Store (GRN) ✅ | No JD/Finance UI | P1 |
| HK / Maint / IT procurement | Dept manager ✅ | Dept manager | 🔓 self-approved (manager advances every stage) | Dept manager | Dept manager | No independent approver | P1 |
| HK `hk-*` records | HK ✅ | HK; Principal/Director/JD read | — | HK ✅ | — | `hk-requests` "sent to JD Operations" ❌ no JD inbox | P1 |
| Maint `maint-*` records | Maint ✅ | Maint; Principal/Director/JD read | — | Maint ✅ | — | Legacy MRQ hidden by new Store Requests page | P1 |
| Driver fuel / maintenance | Driver ✅ | TM ✅ | TM → Principal ✅ | — | ⚠️ Principal's final decision cannot sync to driver record (403) | Driver never sees final outcome | P1 |
| Tickets (`it-support-tickets`) | Any user ✅ (header modal) | IT ✅; HK/Facilities/Store/TM/Canteen via FE-only dept filter; Academics/General/FO/HR/Finance ❌ | — | 🔓 any dept role can replace whole list | Handler ticks `requesterConfirmed`; requester view read-only | Dept isolation; dead departments; notifications → IT only | **P0** |
| Canteen requests | Canteen ✅ | ❌ "Operations Head" has no inbox | ❌ | Canteen | — | Created, never received | P1 |
| IT requests | IT ✅ | ❌ "JD / Ops Assistant" no inbox | ❌ | IT | — | Created, never received | P1 |
| Student gate pass | PRM ✅ | Principal (read) | ⚠️ Principal decide → 403 | GK verify fields ✅ | GK ✅ | `front_office._WRITERS` lacks principal | P1 |
| Hostel gate pass / outing | PRM ✅ | Principal, Parent | ⚠️ Principal 403; Parent cannot list | GK ✅ | GK ✅ | Same; `decidedBy/At` dropped | P1 |
| Material gate pass | PRM, Store ✅ | GK ✅ | — | GK ✅ | GK ✅ | OK | — |
| Goods Received Pass | PRM ✅ | ⚠️ Store 403; GK cannot read | — | — | — | Created, never received | P1 |
| Visitors / registers | GK, GKM ✅ | PRM/PRO/Principal/Director read ✅ | — | GK ✅ | GK ✅ | OK | — |
| Audit observation | PA/QA ✅ | ❌ named recipient cannot read; no inbox; no notification | JD Audit (oversight read) | Auditor only | Auditor fills ATR on dept's behalf | **Audit receive missing** | P1 |
| Audit ATR / CAPA | Auditor ✅ (should be dept) | ❌ dept head / Super Admin have no screen | ❌ | Auditor | ❌ | Recipient chain absent | P1 |
| Audit escalation | PA/QA page orphaned | JD Audit page renders static `ESCALATIONS` | ❌ | — | — | Static data | P1 |
| Shared deviations | ❌ nothing writes | PA + QA read (both streams) | — | JD Audit BE only | — | Read-only shell | P2 |
| Leave | PRM, GKM, GK, Driver, Admin, Director, Principal, teaching ✅; Store/HK/Maint/IT/Canteen/TM/HR/FileRoom/CCTV/PRO/AccountHead/auditors/JD roles ❌ screen | DEPT_HEAD then HR (`leave.chain_for`) | `_LEAVE_DECIDERS` | — | — | Many roles cannot file; PRM inbox empty; non-academic routed to Director not JD | P2 |
| Tasks | `ASSIGNMENT_HIERARCHY` roles ✅ | Assignee "My Tasks" | — | Assignee (`TASK_FLOW`) | ❌ no assigner verification | TM→Driver tasks have no Driver page; many empty inboxes | P2 |
| TC request + NOCs | Student/Parent ✅ | PRM ✅ | NOCs: TM (if transport), Account Head, Librarian, Store ✅; final Admin ✅ | — | Admin final ✅ | No admin/MD override for missing NOC role; SA/MD/Principal/Director have rights but no screen | P1 |
| Staff relieving | Teacher only (route) ⚠️ page throws before HR hydrate; teacher lacks HR perms | HR via Exit Formalities | HR | HR | HR | No self-service API; HR "relieving" route shows apply form; on-behalf picker | P1 |
| Lost & Found | HK ✅; PRM ⚠️ 403; Principal ⚠️ write 403; Admin ✅ | Same | — | — | — | FE wider than BE (masked by RegisterPage fallback) | P1 |

---

## B1. Store product requests (`stationery-requests`)

| Step | Frontend | Backend |
|------|----------|---------|
| Create | `src/Common/Store/RequestProductFromStore.jsx` (HK, Maint `/store-requests`, TM, IT, Canteen) | `ops_collections._STATIONERY_REQUESTORS`; `upsert_record` (item upsert, `_ITEM_UPSERT_COLLECTIONS`) |
| Receive | Store `requests-approvals` (`requestsData.js`); Director read-only "Stores Overview" | `_readers_for` = requestors + Store + Principal/Director/JD |
| Approve | Store `ViewRequest.jsx` → `decideStationeryRequest` | `stationery_workflow.decide_request`, `_REQUEST_DECIDERS` = Store + Principal + Director (no Principal/Director UI) |
| Issue | Store Issue/Returns, Stock Issue | `record_issue_return` (`_require_store`) — also transitions **Pending** → Issued |
| Confirm receipt | ❌ requester page is read-only | ❌ |

Gaps: (1) `upsert_record` checks only `_can_write` (role in writers) — no record owner or field allow-list → requestor can set `status: Approved` or overwrite another department's request. (2) Issue skips approval. (3) FE never stamps `requestedByEmail` → `decide_request` self-approval guard is inert. (4) IDs are client-generated `REQ-ST-*` from a cached list → cross-department collisions overwrite. (5) Store list saves are now per-item → deleting a row no longer deletes server-side.
Tests: `test_request_decide_approve_and_reject_permissions` (Store + Teacher only — no requestor-role tests).

## B2. Procurement / GRN

| Step | Stationery | HK / Maint / IT / shared |
|------|-----------|--------------------------|
| Create → advance → GRN → complete | Store: `decide_procurement(advance)` → `receive_goods` → `complete` ✅ (`test_grn_idempotent_inventory_update`, `test_procurement_jd_and_finance_gates`) | Department manager drives every status incl. `MINOR_APPROVED`, `PO_APPROVED` (`advanceHkProcurement` etc.) |
| JD decision | BE `_JD` allowed; **no FE caller** (UI shows "Waiting for JD / Finance decision") | JD not a writer of `hk-*`/`maint-*`/`it-*` |
| Finance decision | BE `_FINANCE` allowed; no FE | none |

## B3. Housekeeping / Maintenance

- Writers: HK manager (`_HK`) / Maint manager (`_MAINT`) + admins. Readers add Principal, Director, JD. Isolation verified by `tests/test_maintenance_housekeeping_isolation.py` (cross-write 403).
- `hk-requests` stamped `sentTo: "JD Operations"` — no JD screen reads `hk-requests`; JD not a writer.
- Maintenance Store Requests page now reads `stationery-requests`; legacy `maint-requests` (MRQ) no longer shown; `MaintenanceManager/Dashboard/dashboardData.js` still counts MRQ.

## B4. Transport (driver → TM → Principal)

| Step | Where |
|------|-------|
| Create | Driver `/driver/fuel-request`, `/maintenance-request` → `transport-driver-fuel`, `transport-driver-maintenance` (driver scoped to own rows) |
| First decision | TM `/request-approvals` → `requestApprovalsData.decideTransportApproval` → "Awaiting Principal" |
| Final | Principal `/transport-approvals` → same fn (`actor:'principal'`); BE `_TRANSPORT_PRINCIPAL_WRITE` |
| Expense | `transportApprovalFinanceBridge` → `transport-expenses` |

Gap: after Principal decides, `syncLinkedDriverRequestStatus` writes the driver's collection; Principal is not a writer → 403 + warning toast; driver never sees outcome. No notifications for `transport-driver-*`; `transport-approval-requests` notifies TM only. Director is a BE writer with no screen.

## B5. Tickets

| Step | Detail |
|------|--------|
| Create | Header `RaiseItTicketModal` → `ops_collections.raise_ticket` (11 departments, single `department`, server ID `TKT-YYYY-NNNN`) |
| Receive | IT `SupportTicketsList` (all departments); HK/Facilities/Store/TM/Canteen `DepartmentTicketsPage` filters **in browser only** — `list_records` returns every ticket |
| Update | `ViewSupportTicket` → whole-list save; `_keep_raised_tickets` protects requester fields only |
| Complete | Handler sets `requesterConfirmed`; requester "My Tickets" is read-only (`my_tickets` correctly own-only) |

Departments with no receiver: **Academics, General** (no inbox), **Front Office** (PRM has no `ops.*`), **HR** (no tickets page), **Finance** (Account Head `ops.read` only, no page). `_notify` always targets `itsupportmanager`.
No multi-member assignment (single `assignedTo`). Attachment = filename only.

## B6. Gate

| Item | Create | Receive / verify | Evidence |
|------|--------|------------------|----------|
| Student / hostel gate pass | PRM (`front_office._WRITERS = {prm, pro, admin, superadmin, managing_director}`) | GK/GKM may patch only `_GATE_VERIFY_FIELDS` | Principal decision via `gatePassData.decideStudentGatePassStatus` → `updateFrontOfficeItem` needs `frontoffice.write` → **403**. `buildRecord` drops `decidedBy/decidedAt`. Parent has no `frontoffice.*`. JDA not a reader |
| Material gate pass | PRM + Store (`_MATERIAL_GATE_WRITERS`) | GK | ✅ |
| Goods received pass | PRM | Store sidebar link exists but `_can_read` gives Store material passes only → **403**; GK cannot read (name doesn't end in `gate-passes`) | created, never received |
| Visitors / registers | GK, GKM (`gate-*`, item upsert) | PRM, PRO, Principal, Director read | ✅ |

## B7. Audit — who receives what (special attention)

| Step | Frontend | Backend |
|------|----------|---------|
| Plan / assign | JD Audit (`audit-plans`, `audit-assignments`) | `campus_audit_collections._JD_AUDIT`; `events.notify_saved_audit` notifies auditor role |
| Schedule / execute | PA (`process-*`), QA (`quality-*`) | `_PROCESS` / `_QUALITY` + JD Audit; process/quality streams isolated (`test_p1_security_isolation`) |
| Observation + recipient | `ObservationForm` "Recipient (escalate to)" = `RESPONSIBLE_PERSONS` (8 hardcoded names) | Readers = `_OVERSIGHT` (JD Audit, JD, Principal, Director) + stream auditor. **No department head can read.** No notification |
| ATR / CAPA | Auditor creates (`atrData.upsertCapaRecord`, `submittedBy = assignedTo`) | Writers: auditors + JD Audit |
| Dept head review → Super Admin decision | Timeline labels exist; **no page outside auditors reads `process-atr`, `quality-atr`, `*-observations`**. Super Admin "Audit Reports" (`liveAuditReports.js`) reads only `audit-findings` | Super Admin has permission, no screen |
| Escalation | PA escalation page orphaned; JD Audit "Escalations" renders static `escalationData.ESCALATIONS`; `process-escalations` has no reader | — |

**Verdict:** Audit has Create but no Receive. The department named as recipient never sees the observation or ATR, cannot submit its own corrective action, and is not notified. Required model (P1-5): recipient = role/user id; recipient read + inbox; notification; recipient submits ATR; auditor verifies and closes; JD Audit oversees.

## B8. Leave

`src/Common/LeaveRequest/leaveRequestConfigs.js` (FE) · `leave.chain_for` (BE: `DEPT_HEAD` then HR).
- File in UI: PRM, GKM, GK, Driver, Admin, Director, Principal, teaching roles. BE accepts every staff role (unlisted → Director).
- No filing screen: Librarian, Store, HK, Maint, IT, Canteen, TM, HR, File Room, CCTV, PRO, Account Head, PA, QA, JD, JDA, JD Audit.
- PRM has "Received Leave" page but is not in `_LEAVE_DECIDERS` and nobody reports to PRM. JD can decide but has no received page.
- Non-academic managers report to JD organisationally, but BE routes to Director.

## B9. Tasks

FE `taskManagementConfig.js` `ASSIGNMENT_HIERARCHY` / `VIEW_ONLY_ROLES`; BE `escalations.TASK_HIERARCHY`, enforced in `create_task`/`assignees` (403, students/parents blocked). Assignee advances via `TASK_FLOW`; **no assigner verification step**.
- Assigned but unreceivable: TM → Driver (Driver has no task route); Director → PRO in BE only (PRO has no task page; FE lacks PRO).
- Inboxes nobody fills: JD, JDA, JD Audit, Account Head, HK, Maint, Store, TM, PA, QA show "My Tasks" but no role assigns to them.
- Additions in `02589d4` needing client confirmation: HK/Maint → Gate Keeper, Store → PRM, PA/QA → Teacher.

## B10. TC

| Step | Who | Code |
|------|-----|------|
| File | Student, Parent (`_TC_FILERS`) | PRM/PRO/Admin have no add screen |
| Forward / reject | PRM `/front-office/tc-request` | `tc_requests.forward`, `reject_at_prm` |
| NOC | TM (if transport), Account Head, Librarian, Store — all have `/tc-noc` | `TC_NOC_AUTHORITIES`, `decide_noc` (role must match; no override) |
| Final | Admin `/admin/tc-request-approval` | `_TC_FINAL_DECIDERS = {admin, superadmin, managing_director}`; SA/MD have no screen |

## B11. Latent permission mismatches (no page currently broken)

`_readers_for('jd-*')` includes `jointdirectoraudit`; `it-support-tickets` writers include PRM and Account Head — none of these has `ops.read` + `ops.write` in `matrix.py`, so the nominal access is unreachable. Align when touching P0-6.
