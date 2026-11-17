# QMIS ERP — Documentation vs Codebase Cross-Check  
## Discrepancy & Implementation Verification Status Report

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Mode** | Read-only audit (Phases 1–7). **No application code, deploy YAML, production data, passwords, commit, push, or deploy.** |
| **Primary client sources** | `erp complete documentation/` PDFs (Master Overview + Docs 1–7); Overall Client User Manual (docx headings); Academic Workflow Manual; client-review Excels; prior `docs/` verification audits |
| **Code SoT** | `backend/app/permissions/matrix.py`, `admin_users.py`, `staff_designation_map.py`, `AuthContext.jsx`, `roles.js`, ops/admissions/documents services, existing portal tests |
| **Production verification this pass** | **Not claimed.** Live login UAT for ops staff temps remains unresolved outside this audit. |

### Classification legend

| Class | Meaning |
|---|---|
| **Matches documentation** | Doc expectation and code agree (code evidence cited). |
| **Implemented but not verified** | Code/UI/API present; no fresh E2E/browser/production proof in this pass. |
| **Partially implemented** | Some layers exist; missing steps, dual-path, or weaker than doc. |
| **Missing implementation** | Documented requirement not found in code as a working capability. |
| **Permission mismatch** | Role/permission matrix differs from documented rights. |
| **Documentation mismatch** | Code implements an approved/alternate model; docs need update (or vice versa). |
| **Requires client decision** | Conflict or `[Proposed]` item still open. |
| **External integration dependency** | Needs RFID / GPS / WhatsApp / Paytm / email / NVR, etc. |

Extracts used for PDF text: `docs/_audit_extracts/*.txt` (working extracts only; not client-facing manuals).

---

## 1. Executive summary

The seven department PDFs + Master Overview describe a **full school ERP** with immutable business records, MD-approved configuration, RFID attendance, Finance-driven approval limits, separate Housekeeping vs Maintenance, Security Supervisor vs Officer, Camera Room footage workflow, File Room per-file confidentiality, PRO government liaison, and **no separate parent login**.

The current codebase is a **substantial but incomplete** implementation: dedicated portals exist for Admin, Super Admin, PRM, PRO, File Room, CCTV, Transport, Housekeeping, Gate Keeper / Manager, academics, finance family, HR, and auditors. Many workflows are **partial** (UI + ops JSON collections + permissions) rather than full doc chains. Several Master Overview rules (**no parent login**, **immutable edit/delete**, **MD approval for config changes**, **Housekeeping ≠ Maintenance**, **Conductor role**, **Hostel Warden**) diverge from or are absent in code.

**Central accounts** (`adminerp@gmail.com` → `admin`, `superadminerp@gmail.com` → `superadmin`) are **wired in code** for create-missing provision only; **live create was not executed** in this audit.

---

## 2. Special role checks (Phase 3)

| Check | Doc source | Code evidence | Class |
|---|---|---|---|
| `admin` and `superadmin` are separate identities | Doc 7 §2 / §8.1: Super Admin + Assistant Admin | Distinct role codes in `matrix.py`; separate homes `/admin/...` vs `/super-admin/dashboard`; creatable rules differ (`admin_users.py`) | **Matches documentation** (terminology: code `admin` ≈ Assistant Admin / campus Admin; `superadmin` ≈ ERP Super Admin) |
| Admin / Super Admin restrictions | Doc 7: SA configures system; staff creation by HR; business data read-only for Admin; MD approves config | Both `admin` and `superadmin` get full `_ADMIN` permission set including `users.write` — **SA and Admin can create staff logins**. Config changes do **not** require MD approval gate in code. Business data is **not** globally read-only for Admin. | **Permission mismatch** + **Documentation mismatch** |
| PRO handles Government Liaison | Non-Academics §9.2; PRO Build Guide | `/pro/government-cases` + ops `pro-gov-cases`; `pro` has FO + admissions + ops | **Implemented but not verified** (portal + collection; live gov-case UAT not in this pass) |
| CCTV Camera Room permissions | Non-Academics §4.14 / §8.6 | Role `cctv`; portal `/cctv-room/*`; ops `cctv-*`, `security-cameras`; perms `ops.read/write` only | **Partially implemented** — register/status/footage-request collections exist; live NVR playback / full incident chain **External integration dependency** / **UNVERIFIED** |
| File Room file-level confidentiality | Master §6.14; Non-Academics §4.15 | Role `fileroom` with document + library + ops register/issues. **No** `confidential` / ACL-list field found in `documents.py` / fileroom ops | **Partially implemented** — custody modules exist; **per-file confidentiality list Missing** |
| Security Supervisor vs Officer | Non-Academics §9.1 | Portals/roles exist as `gatekeepermanager` vs `gatekeeper`. **Designation map does not** map “Security Supervisor”, “Security Officer”, or “Gate Keeper” strings → roster import leaves them directory-only unless role is set explicitly (`docs/_audit_extracts/codebase_role_route_api_inventory.md` §10) | **Documentation mismatch** + **Missing implementation** (designation→role GAP) |
| Housekeeping vs Maintenance separate | Non-Academics §8.10; Master roles list | Designation map: Maintenance Officer → `housekeepingmanager`; **no** `maintenancemanager` role. Single HK portal | **Documentation mismatch** / **Requires client decision** if separate Maintenance portal still required |
| Transport Manager vs Driver | Non-Academics §4.8–4.9 | Distinct `transportmanager` / `driver` roles, homes, creatable | **Matches documentation** (Conductor still **Missing**) |
| PRM owns admission workflow | Academics §2 PRM; Master §6.1 | `prm` admissions + FO; home front-office; PRO also has admissions perms but dedicated PRO portal | **Partially implemented** — PRM owns FO admissions UI; Master “payment creates student user” / WhatsApp temp mail **External / Partial** |
| Hostel Warden missing unless approved | Prior full-role audit; Master does not define Warden role | No `hostelwarden` in `ALL_ROLES`; hostel UI + `wardenApproval` field without warden login | **Matches documentation** as **still missing** (remain documented gap) |

---

## 3. Cross-cutting discrepancies (high impact)

| ID | Topic | Doc | Code | Class |
|---|---|---|---|---|
| D-001 | Parent login | Master §4.10: no separate parent login | Role `parent` + parent portal | **Documentation mismatch** / **Requires client decision** |
| D-002 | Immutable records | Master §1 / §4.1: no edit/delete | Many resources support update/deactivate; marks correction is additive in parts | **Partially implemented** |
| D-003 | Staff creation channel | Master / Doc 7: HR creates staff; Admin does not | Admin Users API: `admin`/`superadmin`/`hr` creatable roles; HR blocked from elevated roles | **Permission mismatch** vs Doc 7; closer to product Admin Users UI |
| D-004 | Config needs MD approval | Doc 7 §8.1.3 | No MD approval gate on role/permission/workflow config APIs | **Missing implementation** |
| D-005 | RFID / iClock attendance | Master §6.2 | Flag `rfid_import_enabled`; manual attendance primary | **External integration dependency** |
| D-006 | GPS / ProTrack | Non-Academics §8.3 | ProTrack config + APIs; live feed config-dependent | **External integration dependency** |
| D-007 | WhatsApp / email temps | Master integrations | Providers optional; demo mode blocked in production | **External integration dependency** |
| D-008 | Finance approval limits | Master §4.6; Non-Academics §8.1 | Finance modules exist; hard-coded limit engine not confirmed as Finance-configurable per role | **Partially implemented** / **UNVERIFIED** |
| D-009 | Dual-path localStorage | N/A (quality) | Many FE modules fallback to demo/`liveArray` | **Partially implemented** (P1 risk) |
| D-010 | Conductor role | Master / Non-Academics | No `conductor` role | **Missing implementation** |
| D-011 | Control Room Auditor (Audit doc) | Audit Department PDF | Not a separate portal role; Control Room mapped to `cctv` for ops staff | **Requires client decision** |
| D-012 | Live ops staff passwords | Credential prep / client | Create-missing provision does not reset existing hashes; sheet temps may 401 on live | **Implemented but not verified** (recovery path = SA reset); production remap **out of scope** |
| D-013 | Security designation mapping | Non-Academics §9.1 | `staff_designation_map.py` has no Security/Gate Keeper title → `gatekeeper*` | Roster staff with those designations stay directory-only | **Missing implementation** |
| D-014 | MD frontend home | Doc 6 MD | `managing_director` not in `ROLE_HOME_PATHS`; App has no dedicated MD branch (falls toward Admin) | Inventory §4–§5 | **Partially implemented** / **GAP** |
| D-015 | Prior audit DRIFT | Nov-2 File/CCTV audit | Claimed CCTV ops.read-only / File Room without ops | Current matrix: `fileroom` + `cctv` both `ops.read`+`ops.write`; JDA now in `_OPS_ROLES` | **Documentation mismatch** (update old audits) |
| D-016 | Control Room Auditor | Audit Doc 5 (Proposed expanded role) | Daily CCTV/PA/GPS checks as auditor role | No `controlroomauditor` code; ops Control Room staff map to `cctv` | **Requires client decision** (auditor vs Camera Room operator) |
| D-017 | Hostel in Audit SOP | Audit Doc 5 weekly “hostel checking” | Wednesday hostel check in audit plan | No Warden role; hostel data/UI only | **Missing** (warden) / checklist may use auditor portals **UNVERIFIED** |
| D-018 | Client manual portal gaps | Overall Client User Manual headings | Has Parent, Gate/Security; **no** PRO / CCTV / File Room portal sections | App has dedicated `/pro`, `/cctv-room`, `/file-room` | **Documentation mismatch** (manual needs new sections) |

---

## 4. Workflow cross-check summary (Phase 4)

Evidence layers: FE = frontend route/UI, BE = API, DB = persistence, P = permissions, A = approvals, N = notifications, L = audit log.  
Statuses are **code-based**, not production UAT.

| Workflow | FE | BE | DB | P | A | N | L | Class |
|---|---|---|---|---|---|---|---|---|
| Auth login / change password / OTP | Y | Y | users | Y | — | — | login audit | **Matches** (OTP delivery **External**) |
| Admin / SA user management | Y | Y | users/profiles | users.* | — | — | admin.user.* | **Implemented but not verified** live |
| Central Admin provision | script | service | users | roles | — | handoff file | CENTRAL_ADMIN_PROVISIONED | **Implemented but not verified** (live create not run) |
| Admission enquiry → enrol (PRM) | Y | Y | admissions/students | admissions.write | weak/no admit FSM | partial | partial | **Partially implemented** vs Master 6.1 |
| Exam timetable → marks publish | Y | Y | exams/marks/approvals | exams/marks | Director chain | in-app | partial | **Implemented but not verified** (prior academic UAT cited elsewhere; not re-run) |
| Leave + 24h escalation | Y | Y | leave/escalations | leave.* | chain | notify | audit | **Partially implemented** |
| Store / purchase / returnable | partial | ops collections | ops JSON | ops.* | partial | — | — | **Partially implemented** |
| Tickets (IT/HK/Maint) | Y | tickets/ops | tables/collections | ops / tickets | status FSM | partial | partial | **Partially implemented** |
| Gate / hostel / material passes | Y | FO APIs | FO | FO/ops | requester-chosen partial | — | — | **Partially implemented**; Security verify **Partial** |
| CCTV footage request | Y | ops cctv-* | ops JSON | ops | MD sensitive **not full** | — | — | **Partially implemented** |
| File Room issue/return | Y | ops fileroom-* + documents | ops + docs | documents.* | dept head **partial** | — | — | **Partially implemented** |
| PRO gov liaison | Y | pro-gov-cases | ops JSON | ops | — | — | — | **Implemented but not verified** |
| Transport trip + GPS | Y | ops + protrack | ops | ops | — | — | — | **External** + **Partial** |
| TC with NOCs + MD final | Y | tc APIs | tc | tc.* | multi-step | — | — | **Partially implemented** |
| Payroll / payslip | Y | HR | HR | hr.* | — | — | — | **Partially implemented** |
| Campus audit (JD/PA/QA) | Y | campus-audit | collections | campus_audit | — | — | — | **Implemented but not verified** |
| Hostel Warden ops | hostel UI only | hostel collections | ops | no warden role | field only | — | — | **Missing** (warden) |

---

## 5. Central accounts (Phase 5) — documentation only

| Email | Role code | Portal home |
|---|---|---|
| `adminerp@gmail.com` | `admin` | Admin portal (`/admin/front-office/admission-list` home) |
| `superadminerp@gmail.com` | `superadmin` | `/super-admin/dashboard` |

**Provisioning procedure (approved path; not executed live in this audit):**

1. Code path: `backend/app/services/central_admin_provision.py` + `scripts/provision_central_admins.py`.
2. Config emails only (`central_admin_email` / `central_superadmin_email`) — **no passwords in source**.
3. Dry-run first; live write requires `--from-env --skip-seed --i-understand-live --write-credentials local/credentials/...`.
4. Create-missing-only; existing users preserved (no password/role reset).
5. New accounts receive generated temporary password + `must_change_password=true`.
6. First login → `/change-password` required before Admin Users APIs.
7. Role restrictions remain: Admin cannot create `fileroom` / `cctv` / `admin` / `superadmin`; Super Admin cannot create another `superadmin`.

**Passwords / hashes:** deliberately omitted from this report.

---

## 6. Client-review Excel themes (sample)

From `erp complete documentation/client rivew/` index (`docs/_audit_extracts/client_review_excel_index.md`):

- Transport Manager vehicle types (Crysta, Innova, etc.) — **Missing / Partial** feature requests.
- MD Points: “File Room Management Yet to see” — File Room portal now exists in code; **live client verification still required**.
- Finance fee YoY % comparison — **Missing / Partial**.
- Quality Audit workbooks are operational audit plans (JD Audit), not ERP defect sheets.

Full row-by-row Excel reconciliation was **not** completed in this pass (multiple near-duplicate Review 2/3 files). Recommend a dedicated Excel→REQ mapping sprint.

---

## 7. Prior verification reports (reuse)

| Report | Still useful for |
|---|---|
| `docs/QMIS_Full_Role_Module_Workflow_Audit.md` (29 Oct) | Baseline role/module inventory; update needed for fileroom/cctv/PRO portals now present |
| `docs/QMIS_FileRoom_CCTV_PRO_Portal_Audit.md` (2 Nov) | Historical “not ready” snapshot — **superseded in code** for portals; keep for decision history |
| `docs/QMIS_PRO_Portal_Build_Guide.md` | PRO menu contract |
| `docs/QMIS_Academic_Workflow_*` | Exam/marks/admission academic depth |
| `docs/QMIS_Staff_Live_Provision_*` | Live create-missing provision history; EMP-117 email history |
| `docs/_audit_extracts/codebase_role_route_api_inventory.md` | Fresh 10 Nov inventory: 32 roles, creatable rules, designation GAPs, FE mounts, auth/central emails, escalation |

---

## 8. What this audit does **not** claim

- Production login success for PRO / CCTV / File Room / Transport / Maintenance staff.
- Live creation of `adminerp@gmail.com` / `superadminerp@gmail.com`.
- Fresh full pytest suite or browser UAT for every module.
- That a screen existing equals an end-to-end workflow matching the PDF.

---

## 9. Recommended next actions (for approval)

1. Approve documentation updates in `QMIS_Documentation_Update_Proposal.md` (terminology Admin/SA, parent login, HK/Maintenance, Security naming, Hostel Warden gap).
2. Client decisions on D-001, D-003, D-004, Housekeeping vs Maintenance, Conductor.
3. Separate approval to run **live** central-admin provision dry-run then write (password handoff).
4. Dedicated Excel Review 2/3 → REQ ID closure pass.
5. Targeted E2E verification after central Admin/SA available (reset staff temps via SA).
