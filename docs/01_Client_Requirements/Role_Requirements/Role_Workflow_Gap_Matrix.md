# QMIS – Role Workflow Gap Matrix

**Date:** 13 November 2026 · **Baseline:** `main` @ `02589d4` · **Mode:** read-only source audit
Priorities refer to `docs/QMIS_REMAINING_WORK_MASTER_AUDIT.md` §4. No browser run in this pass.

---

## 1. Role × common module presence

Sources: `src/Common/CommonSidebar/Components/sidebarLinks.js`, `src/Routes/*Routes.jsx`.
Every role also has, in the header (not counted below): Notifications bell (`UserNotifications.jsx`), **Raise Ticket** and **My Tickets** (`UserDropdown.jsx`).

Legend: Y present · A Assign Tasks · M own list · R received inbox · V My Tasks only · ~ role-local page instead of shared module · – absent · **B** present but backend-blocked

| Role | Dash | Task | Leave | MyAtt | Annc | Comm | Cal | Notif | Escal | Dept tickets | L&F | Store req | Relieving | TC NOC |
|------|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PRM / Front Office | Y | A+M | M+R | Y | Y | Y | Y | Y | Y | – | **B** | – | – | – |
| Librarian | Y | V | – | Y | Y | Y | Y | Y | Y | – | – | – | – | Y |
| Stationery Store | Y | A+M | – | – | Y | – | – | – | – | Y | – | receiver | – | Y |
| Housekeeping | Y | A+M | – | – | Y | – | – | – | – | Y | Y | Y | – | – |
| Maintenance | Y | A+M | – | – | Y | – | – | – | – | Y | – | Y | – | – |
| Transport Manager | Y | A+M | R | – | **broken link** | – | – | – | – | Y | – | Y | – | Y |
| Driver | Y | – | M | – | – | – | – | – | – | – | – | – | – | – |
| IT Support | Y | – | – | – | Y | – | – | – | – | Y | – | Y | – | – |
| Canteen | Y | – | – | – | Y | – | – | – | – | Y | – | Y | – | – |
| GK Manager | **– (orphan)** | A+M | M+R | Y | Y | Y | Y | Y | Y | – | – | – | – | – |
| Gate Keeper | **– (orphan)** | V | M | Y | Y | Y | Y | Y | Y | – | – | – | – | – |
| HR | Y | – | R | – | Y | – | – | Y | – | – | – | – | R (apply form) | – |
| File Room | Y | – | – | – | – | – | – | – | – | – | – | – | – | – |
| CCTV | Y | – | – | – | – | – | – | – | – | – | – | – | – | – |
| PRO | Y | – | – | – | Y | Y | – | – | – | – | – | – | – | – |
| Account Head | Y | V | – | – | – | – | – | – | – | – | – | – | – | Y |
| Process Auditor | Y | A+M | – | – | – | Y | – | – | – (removed) | – | – | – | – | – |
| Quality Auditor | Y | A+M | – | – | – | Y | – | – | – (removed) | – | – | – | – | – |
| JD Audit | Y | V | – | – | Y | – | ~ | – | ~ (static data) | – | – | – | – | – |
| Admin | Y | A + "Assigned" | M+R | – | Y | Y | Y | Y | Y | – | Y | – | – | – |
| Super Admin | Y | A+M | R | – | Y | Y | Y | Y | Y | – | – | – | – | – |
| JD / JDA | Y | V | – | – | Y | – | ~ | – | ~ | – | – | – | – | – |
| Director | Y | A+M | M+R | Y | Y | Y | Y | Y | Y | – | – | read-only | – | – |
| Principal | Y | A+M | M+R | Y | Y | Y | Y | Y | Y | – | **B** (write) | – | – | – |
| Teacher | Y | V | M | Y | Y | Y | Y | Y | Y | – | – | – | **B** (page throws) | – |

### Consistency gaps (non-academic, audit, admin) — `P2-5`

1. **Leave filing** missing for Librarian, Store, HK, Maint, IT, Canteen, TM, HR, File Room, CCTV, PRO, Account Head, PA, QA, JD roles (backend accepts them).
2. **My Attendance / Communication / Calendar / Notifications page** missing for most ops managers (Store, HK, Maint, TM, IT, Canteen, Account Head, File Room, CCTV) while present for PRM, Librarian, GK roles.
3. **Apply for Relieving** only on Teacher; every staff role should have it once P1-7 lands.
4. **Dashboards**: GK/GKM home pages exist but have no sidebar link; `managing_director` has no home path.
5. **Task "My Tasks" inboxes nobody can fill** (JD, JDA, JD Audit, Account Head, HK, Maint, Store, TM, PA, QA) — decide per role whether to add an assigner or drop the entry.
6. **Report Issue / Escalation** missing for ops managers and auditors; JD/JD Audit use role-local static pages.

No duplicate modules found within a role. "Activities" and "Activity Logs" are different modules (see §6a).

---

## 2. Communication — `P2-8`

Files: `src/Common/Communication/CommunicationPage.jsx`, `Components/ChatPanel.jsx`, `Components/InboxPanel.jsx`, `NewMessageModal`; `communicationRoleConfig.js`; backend `services/communication.py`, `models/communication.py`.

| Check | Status | Evidence |
|-------|--------|----------|
| Clicking a person opens profile/conversation | **PA** | Inbox row → `openConversation(id)` → `${routeBase}/inbox/:id` ✅. Chat header name/ID is plain text; **no profile link anywhere**. Earlier "redirects to my account" no longer reproduced in code. `getCommunicationRoleConfig` falls back to the **student** config for unknown role keys |
| Multi-select | **PA** | `NewMessageModal` keeps `selected[]` → `onSelectMany` → `createOrOpenMany` loops `createOrOpenConversation` → **N separate 1:1 chats**. BE cannot do groups (`Conversation.pair_key` unique per pair; `start_conversation` takes one `userId`) |
| Selected recipients preserved | **NI** | `sendMessage` posts only to the open conversation; user lands on the last one. Demo mode: stale `conversations` closure → `persist([new, ...conversations])` keeps only the **last** new chat. One toast per iteration |
| Permissions | **PA** | `get_conversation`, `send`, `set_flags` require membership (`_mine()`) + campus ✅; file download checks participant ✅. But `communication.read/write` granted to every role and `directory()` lists all active campus users → students/parents can message any staff incl. Director. No who-may-message-whom policy |
| Robustness | Bug | `InboxPanel` reads `conv.participant.name` without guard; `_conversation_out` can return `participant: None` → crash. `_open`/`send` un-delete only for the sender → recipient who deleted the thread never sees new messages |

Tests: communication endpoints are exercised in portal suites; no multi-select / null-participant / recipient-undelete tests.

---

## 3. Raise Ticket — `P0-6`, `P2-9`

Files: `src/Common/RaiseItTicket/RaiseItTicketModal.jsx`; `ITSupportManager/SupportTickets/*`; `DepartmentTicketsPage`; backend `ops_collections.raise_ticket`, `_DEPARTMENT_QUEUES`, `_TICKET_DEPT_ROLES`, `_keep_raised_tickets`, `my_tickets`, `_notify`.

| Check | Status |
|-------|--------|
| Multi-member assignment / recipient multi-select | **NI** — single `department` → single `assignedTo` string |
| Persistence | ✅ `OpsRecord` rows in `it-support-tickets`; server IDs `TKT-YYYY-NNNN` with collision retry |
| Requester visibility | ✅ `my_tickets` returns own tickets only |
| Department visibility | 🔓 `list_records` returns every department's tickets to every `_TICKET_DEPT_ROLES` role; department filter is a client dropdown |
| Authorization of updates | 🔓 any department role can `replace_records` the whole list; `_keep_raised_tickets` protects requester fields/self-raised tickets only → seeded tickets deletable, other departments' statuses editable |
| Notification | ❌ always `itsupportmanager`, regardless of department |
| Attachments | ❌ file chooser added in `02589d4`, but only the filename is stored |
| Dead departments | Academics, General, Front Office, HR, Finance have no receiving screen (see Create/Receive matrix B5) |

---

## 4. Shared deviations, Components & Rubrics — `P2-10`, `P2-11`

| Item | Status | Evidence |
|------|--------|----------|
| Shared deviations escalate-to-recipient | **NI** | `WorkflowScreens.SharedDeviationsPage` reads `AUDIT_DEVIATIONS_KEY` via `ensureSeed`; nothing in `src` writes `audit-shared-deviations`; `owner` not rendered; BE writers = JD Audit + admins (`audit-` prefix rule) |
| Ownership / stream isolation | **Gap** | PA and QA both read both streams — contradicts process/quality isolation in `campus_audit_collections` |
| Components persistence | ✅ / PA | `AuditComponentsPage` = `RegisterPage` on `audit-components`; PA/QA added as writers in `02589d4` (justified). Saves can silently fall back to localStorage (regression R1) |
| Schedule ↔ component ↔ rubrics | PA | `auditScheduleData.addAuditSchedule` stores `componentId`, `componentName`, `rubric1..4` ✅. Rubrics never used in `ExecuteAudit` scoring or observation |
| Observation component list | Bug | `ObservationForm.jsx` builds list once with `useMemo([])` (empty before hydrate); merges components + schedule names + `CATEGORIES`; no stream filter |
| Recipient | PA | `RESPONSIBLE_PERSONS` hardcoded names; no user/role link; no notification |
| RCA after sidebar removal | Gap | Observation form has no RCA field; old RCA/escalation pages orphaned |

---

## 5. Gate pass visibility (Principal, Parent, DA) — `P1-1`

| Actor | Can see | Can decide | Evidence |
|-------|---------|-----------|----------|
| PRM | ✅ | creates | `front_office._WRITERS` |
| Principal | ✅ read (`_READERS`) | ⚠️ **403** | `StudentGatePassApprovals.jsx`, new `Principal/GatePass/HostelGatePassApprovals.jsx` → `updateFrontOfficeItem` requires `frontoffice.write` |
| Parent | ❌ cannot list | ⚠️ **403** | new `Parent/Hostel/HostelOutingApprovals.jsx`; Parent has no `frontoffice.*` |
| DA (JD Assistant) | ❌ | ❌ | no route; not in `_READERS` |
| GK / GKM | ✅ | verify fields only (`_GATE_VERIFY_FIELDS`) | ✅ |

Also: `gatePassData.buildRecord` drops `decidedBy`/`decidedAt`, so the approver is never recorded. Warden: data model now Parent/Principal only (`hostelGatePassData.js` strips `wardenApproval`), but the replacement approvals cannot execute against the API.

---

## 6. Other workflows

### 6a. Activity module — no action required (`P3-3`)
Super Admin has **Activities** (cultural/sports/competitions) and **Activity Logs** (audit trail). Admin and Director have Activities. These are distinct modules; no duplicate to merge. Document for the client.

### 6b. Teacher consolidated student / parent / fee view — `P2-12`
- `ViewStudent` (API): profile, attendance, results — **no parent, no fees**.
- `ViewStudentFullDetails`: parent fields + registration-fee/fee-timeline strings from local demo data (`studentFullProfileData`) — no Pending/Paid status.
- `ParentsList`: separate page.
- **Status: NI.** Needs a read-only Finance summary endpoint scoped to the teacher's allocated classes (must not expose other classes).

### 6c. Lost & Found — `P1-9`
| Role | Sidebar + route | Backend (`hk-lost-found`) |
|------|-----------------|---------------------------|
| Housekeeping Manager | ✅ | read + write |
| Admin | ✅ (new) | read + write (admins) |
| Front Office (PRM) | ✅ (new) | **no `ops.read`** → read + write 403 |
| Principal | ✅ (new) | read only → write 403 |
| Director, JD | – | read |
Component `src/Common/demoDomain/LostFoundRegister.jsx` (`LOST_KEY`). Failures are hidden by the RegisterPage fallback (R1).

### 6d. Task creation by role — `P2-7`
FE `ASSIGNMENT_HIERARCHY` and BE `escalations.TASK_HIERARCHY` agree except Director → PRO (BE only). FE view-only: coordinator, teacher, librarian, gatekeeper, account head, JD, JDA, JD Audit, driver — also absent from BE hierarchy (consistent). Missing: assigner verify-completion; Driver task page for TM assignments; client confirmation of HK/Maint→GK, Store→PRM, PA/QA→Teacher.

### 6e. Staff Relieving — `P1-7`
Teacher route only; page calls `hrStore.getExits()` which throws until `hydrateHrStore()` (only HR layout calls it) → render failure (browser snippet empty). Teacher has no HR permission → 403 even when hydrated. HR's `/hr/relieving-application` renders the apply form, not a queue. Employee dropdown permits on-behalf applications (authorization gap).

---

## 7. Per-role gap summary (top items)

| Role | Top gaps | Pri |
|------|----------|-----|
| Principal | Gate pass + hostel decisions 403; L&F write 403; no screen for Store request / TC / transport-director rights it holds | P1 |
| Parent | Hostel outing approval cannot list or decide | P1 |
| PRM | L&F 403; received-leave inbox always empty; FO tickets have no receiver | P1/P2 |
| Store | Goods Received Pass 403; product-request integrity; JD/Finance procurement stages have no UI | P0/P1 |
| HK / Maint | Requests to "JD Operations" unreceived; self-approved procurement; Maint legacy MRQ hidden | P1 |
| TM / Driver | Broken Announcement link; driver never sees Principal decision; TM→Driver tasks unreceivable | P1/P2 |
| IT / Canteen | Requests to JD/Ops Head unreceived; ticket ACL too broad | P0/P1 |
| Account Head | Fee tabs show/export demo registers; Finance tickets unreceived; no procurement Finance screen | P0/P1 |
| PA / QA | ATR seed overwrite; evidence upload 403; no recipient model; compliance hardcoded; orphan pages | P0/P1 |
| JD Audit | Escalations page static; no ATR/observation review screen | P1 |
| JD / JDA | Approvals inbox nothing submits to; DA cannot see gate passes | P1 |
| Super Admin / MD | MD has no home path; SA/MD lack TC final screen; delete-request path absent | P2 |
| Teacher | Relieving page broken; no consolidated student/parent/fee view | P1/P2 |
| GK / GKM | No dashboard link; GRP unreadable by GK | P2 |
