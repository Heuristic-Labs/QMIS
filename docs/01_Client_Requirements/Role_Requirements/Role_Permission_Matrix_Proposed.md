# QMIS ERP — Complete Role and Permission Matrix (Proposed Update)

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Purpose** | Align client terminology with **implemented** role codes for documentation refresh |
| **Code SoT** | `backend/app/permissions/matrix.py`, `admin_users.py`, `staff_designation_map.py`, `AuthContext.jsx` |
| **Caveat** | Permission lists are summarized. Full code lists are authoritative. **Not** a production UAT certificate. |

---

## 1. Terminology bridge (client doc → code)

| Client document term | Implemented role code | Notes |
|---|---|---|
| ERP Super Admin | `superadmin` | Doc 7 “Admin (ERP Super Admin)” |
| Assistant Admin | `admin` | Doc 7 confirmed assistant; campus Admin portal |
| MD / Managing Director | `managing_director` (also designation→`superadmin` for MD title) | Dual path: MD designation may provision as `superadmin` |
| Director of Academics (DA) | `director` | Code name “Director” |
| Principal | `principal` | |
| Coordinator | `coordinator` | |
| Teacher | `teacher` | |
| PRM (Front Office) | `prm` | Owns admission FO workflow |
| PRO / Government Liaison | `pro` | Dedicated `/pro` portal |
| Librarian | `librarian` | |
| Joint Director | `jointdirector` | |
| JD Assistant | `jointdirectorassistant` | |
| JD Audit / DA Audit | `jointdirectoraudit` | |
| SPQA / Senior Principal Audit | `qualityauditor` | Naming approximate |
| Process / Audit Executive | `processauditor` | |
| HR | `hr` | |
| Finance Head | `accounthead` / `financemanager` | Two codes; shared FE portal family |
| Finance Assistant | `finance_assistant` / `accountassistant` | |
| Transport Manager | `transportmanager` | |
| Driver | `driver` | |
| Conductor | *(none)* | **Missing** |
| Housekeeping Head | `housekeepingmanager` | |
| Maintenance Head | *(none separate)* | Designation maps to `housekeepingmanager` today |
| System Admin (IT) | `itsupportmanager` | Not ERP Super Admin |
| Camera Room / Control Room | `cctv` | |
| File Room | `fileroom` | |
| Security Supervisor | `gatekeepermanager` | Doc name differs; **designation map does not auto-map** “Security Supervisor” |
| Security Officer | `gatekeeper` | Doc name differs; **designation map does not auto-map** “Security Officer” / “Gate Keeper” |
| Store Officer | `stationerystoremanager` | |
| Canteen | `canteenmanager` | |
| Parent | `parent` | Conflicts with Master “no parent login” |
| Student | `student` | |
| Hostel Warden | *(none)* | Remain missing unless approved |

---

## 2. Portal homes (implemented)

| Role code | Home path |
|---|---|
| `superadmin` | `/super-admin/dashboard` |
| `admin` | `/admin/front-office/admission-list` |
| `prm` | `/front-office/dashboard` (FO) |
| `pro` | `/pro/dashboard` |
| `fileroom` | `/file-room/dashboard` |
| `cctv` | `/cctv-room/dashboard` |
| `transportmanager` | `/transport-manager/dashboard` |
| `housekeepingmanager` | `/housekeeping-manager/dashboard` |
| `gatekeeper` / `gatekeepermanager` | Gate portals |
| `teacher` / `coordinator` / `principal` / `director` | Academic portals |
| Finance family | `/account-head/dashboard` |

---

## 3. User-creation authority (implemented)

| Actor | May create (summary) | Must not create |
|---|---|---|
| `admin` | Staff roles in `STAFF_ROLES` (incl. PRO, Transport, HK, Teacher, Finance family, PRM, …) | `superadmin`, `admin`, `fileroom`, `cctv`, `managing_director`, `student`, `parent` |
| `superadmin` | All Admin creatable **plus** `admin`, `fileroom`, `cctv`, `managing_director` | `superadmin`, `student`, `parent` |
| `hr` | Subset via HR staffing (elevated roles blocked) | Elevated leadership / FO / File Room / CCTV per `_HR_STAFFING_BLOCKED` |
| Ordinary staff | None | All |

**Doc 7 conflict:** documentation says Admin does not create staff (HR does). **Implemented product** allows Admin/SA User Management. Mark as **Requires client decision** whether to tighten code or update Doc 7.

---

## 4. Permission summary (high level)

| Role | Notable grants | Notable denials |
|---|---|---|
| `superadmin` / `admin` / `managing_director` | Full `_ADMIN` (users, rbac, masters, docs, finance, ops, …) | — |
| `prm` | admissions, FO, emp directory read | ops write (no); announcements write per product rules |
| `pro` | admissions, FO, ops (gov cases) | Announcements/activities write restricted in portal design |
| `fileroom` | student/employee/library documents + ops fileroom | Broad admin |
| `cctv` | ops read/write (cameras/footage collections) | documents.* not granted |
| `transportmanager` | ops + students.read + leave.decide | Admin users |
| `driver` | scoped ops | TM full config |
| `housekeepingmanager` | ops HK | Separate maintenance role N/A |
| `teacher` | academic staff; marks write; no exams.write | place/promote |
| `coordinator`/`principal`/`director` | academic + exams write / configure as coded | users.write |
| `parent`/`student` | results, attendance read, finance.pay | staff admin |

Exact lists: `ROLE_PERMISSIONS` in `matrix.py`.

---

## 5. Central operator accounts (documentation)

| Email | Role | Purpose |
|---|---|---|
| `adminerp@gmail.com` | `admin` | Campus / Assistant Admin operations |
| `superadminerp@gmail.com` | `superadmin` | Full privileged system administration |

Provisioning: create-missing-only; temporary password at create; forced first-login change; **no passwords in docs/source**. Live create requires separate approval.

---

## 6. Escalation ladder (implemented)

`gatekeeper` → `gatekeepermanager` → `prm` → `director` → `admin` → `superadmin`  
Academic: `student` → `teacher` → `coordinator` → `principal` → `director` → `admin` → `superadmin`  
(`escalations.py` `ESCALATES_TO`)

---

## 7. Proposed doc edits for this matrix

1. Publish this bridge table inside the Overall Client User Manual §4.
2. Replace “Security Supervisor/Officer” labels with “Gate Keeper Manager / Gate Keeper” **or** rename code (client decision).
3. Explicitly state Housekeeping portal currently covers Maintenance Officer designation **or** approve a new `maintenancemanager` role.
4. Mark Conductor and Hostel Warden as out-of-scope until approved.
5. Resolve Parent login vs Master Overview rule.
