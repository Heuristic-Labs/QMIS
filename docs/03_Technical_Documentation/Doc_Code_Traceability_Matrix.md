# QMIS ERP — Module & Workflow Traceability Matrix  
## Documentation → Code (Phase 1 + 4)

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Mode** | Read-only |
| **Sources** | Master Overview; Docs 1–7 PDFs; Overall Client User Manual headings; Academic Workflow Manual; client-review Excel themes; codebase |

**Requirement ID scheme:** `REQ-<Dept>-<nnn>` where Dept = MAS (Master), ACA, NON, HR, FIN, AUD, MD, ADM, CR (client review).

**Status** uses the discrepancy legend (Matches / Implemented-not-verified / Partial / Missing / Permission mismatch / Doc mismatch / Client decision / External).

---

## A. Master Overview / global

| Requirement ID | Source | Role / dept | Expected workflow | Expected permissions | Dependencies | Acceptance criteria | Code pointer | Status |
|---|---|---|---|---|---|---|---|---|
| REQ-MAS-001 | Master §1 | All | Role-based access; higher ranks see below; MD sees all | Role matrix | Roles seeded | User only sees allowed modules | `matrix.py` ROLE_PERMISSIONS; sidebars | **Partial** (MD portal thinner) |
| REQ-MAS-002 | Master §1 | All | Approval hierarchy; Finance sets limits | Approvals + finance limits | Finance config | Limit engine redirects above threshold | approvals + finance services | **Partial** |
| REQ-MAS-003 | Master §1 / §4.1 | All | No edit/delete after save; corrections add entries | Immutable business data | Forms | No silent overwrite of marks/fees/attendance | Marks correction additive in parts; many PUT/PATCH remain | **Partial** |
| REQ-MAS-004 | Master §4.7 | All | 24h auto-escalation | escalations.* | Notifications | Overdue escalates one level | `escalations.py` | **Implemented-not-verified** |
| REQ-MAS-005 | Master §4.10 | Parent | No separate parent login; via student profile | — | UIS | Parent has no portal | `parent` role + portal exists | **Doc mismatch / Client decision** |
| REQ-MAS-006 | Master §4.12 / Doc7 §8.1 | Admin/MD | Config changes need MD approval | Config gate | Audit | Role/workflow/integration changes blocked until MD | No MD config gate | **Missing** |
| REQ-MAS-007 | Master §6.1 | PRM/Finance | Enquiry→admission→payment→student user+temp mail | admissions + finance + user create | Email | Student login after payment | Enrol API creates users; payment-link auto-create **Partial**; email **External** | **Partial** |
| REQ-MAS-008 | Master §6.2 | Academics/HR | RFID→attendance→leave auto-mark | attendance | iClock | Punch sync | `rfid_import_enabled` | **External** |
| REQ-MAS-009 | Master §6.14 | CCTV/File | Footage + per-file confidentiality | ops + file ACL | MD for sensitive | Confidentiality list at upload | CCTV collections Partial; file ACL **Missing** | **Partial** |
| REQ-MAS-010 | Master §6.15 | Transport | Trip config + GPS + parent view | ops + protrack | GPS vendor | Live location | ProTrack config | **External / Partial** |

---

## B. Academics (Doc 1)

| Requirement ID | Source | Role / dept | Expected workflow | Expected permissions | Dependencies | Acceptance criteria | Code pointer | Status |
|---|---|---|---|---|---|---|---|---|
| REQ-ACA-001 | Doc1 §2 | DA/Principal/Coord/Teacher | Hierarchy MD→DA→Principal→Coord→Teacher | academic perms | — | Correct approve levels | `director`≈DA; lesson/exam approvals | **Partial** (naming DA vs director) |
| REQ-ACA-002 | Doc1 §4.3 | Principal→DA | Timetable create→DA approve | academics + approvals | — | Published TT | academics collections + approvals | **Partial** |
| REQ-ACA-003 | Doc1 §4.5 | Teacher→Coord→Principal→DA | Lesson plan chain | lessonplans.* | — | Final DA approve | lesson_plans service | **Partial** |
| REQ-ACA-004 | Doc1 §4.6 | Principal→DA; marks Coord→Principal→DA | Exam + marks publish | exams/marks/approvals | Notifications | Parent/student see published | exams/marks APIs | **Implemented-not-verified** |
| REQ-ACA-005 | Doc1 PRM | PRM | Enquiry, visitors, gate pass, admissions | admissions + FO | Security | PRM owns FO admission | `prm` + FO routes | **Matches** (depth Partial) |
| REQ-ACA-006 | Doc1 Librarian | Librarian | Library ops | ops library | Store purchase | Catalog/issue | librarian portal + ops | **Partial** |

---

## C. Non-Academics (Doc 2)

| Requirement ID | Source | Role / dept | Expected workflow | Expected permissions | Dependencies | Acceptance criteria | Code pointer | Status |
|---|---|---|---|---|---|---|---|---|
| REQ-NON-001 | Doc2 §8.10 | HK + Maintenance | Separate departments/heads | Separate roles | Tickets | Two portals | Single `housekeepingmanager` | **Doc mismatch** |
| REQ-NON-002 | Doc2 §9.1 | Security Supervisor/Officer | Supervisor allotment; Officer gate logs | Distinct rights | Gate passes | Two security roles + designation map | Portals: `gatekeepermanager` / `gatekeeper`; designation titles **unmapped** | **Doc mismatch** + **Missing** (map GAP) |
| REQ-NON-003 | Doc2 §9.2 | PRO | Government liaison cases | PRO portal + cases | FO optional | Dedicated gov module | `/pro/government-cases`, `pro-gov-cases` | **Implemented-not-verified** |
| REQ-NON-004 | Doc2 §4.14 | Camera Room | Status, footage request, JD/MD approve | cctv + ops | NVR | Footage released+logged | `/cctv-room/*`, ops cctv-* | **Partial** |
| REQ-NON-005 | Doc2 §4.15 | File Room | Custody, issue/return, MD for sensitive | fileroom + docs | Approvals | Confidentiality + issue trail | fileroom portal + documents + fileroom-* | **Partial** |
| REQ-NON-006 | Doc2 §4.8 | Transport Manager | Vehicles, routes, duties, GPS | transportmanager | GPS/Finance sync | Trip + fee status | TM portal + ops + protrack | **Partial** |
| REQ-NON-007 | Doc2 §8.4 | Driver/Conductor | Onboard/offboard by trip | driver (+ conductor) | TM config | Separate driver screen | Driver portal; Conductor **Missing** | **Partial** |
| REQ-NON-008 | Doc2 §4.5 | All | Tickets Raised→…→Confirmed | tickets | Escalation | Status FSM | tickets / department inboxes | **Partial** |
| REQ-NON-009 | Doc2 Store | Store Officer | Request→approve→issue; returnable flag | stationery/store | Finance limits | Stock + PO | stationery workflow + ops | **Partial** |
| REQ-NON-010 | — | Hostel Warden | (Not in Doc2 role list as portal) | — | Client approval | Remain missing unless approved | No role | **Missing** (documented gap) |

---

## D. HR / Finance / Audit / MD / Admin

| Requirement ID | Source | Role / dept | Expected workflow | Expected permissions | Dependencies | Acceptance criteria | Code pointer | Status |
|---|---|---|---|---|---|---|---|---|
| REQ-HR-001 | Master / Doc3 | HR | Staff create → auto user + temp email | hr.* | Email | Login works; first change pwd | HR + admin users + provision scripts | **Partial** (email External; Admin also creates users) |
| REQ-HR-002 | Master | HR | Exit: deactivate never delete | users active flag | No-dues | Soft deactivate | Admin deactivate pattern | **Partial** |
| REQ-FIN-001 | Doc4 | Finance Head / Assistant | Fees, receipts, approvals | finance.* | Gateway/WhatsApp | Head vs assistant split | accounthead/financemanager vs assistants | **Partial** |
| REQ-AUD-001 | Doc5 | JD Audit / SPQA / PQA / Exec | Plans, checklists, CAPA | campus_audit | — | Auditor portals | jointdirectoraudit / quality / process | **Partial** |
| REQ-MD-001 | Doc6 | MD | See all; approve config; message access logged | managing_director ≈ admin perms | Audit | Full visibility | `managing_director` in matrix; FE portal thin | **Partial** |
| REQ-ADM-001 | Doc7 §8.1 | Super Admin + Assistant Admin | SA full config; Assistant delegated masters | Separate roles | MD approval | Two admin identities | `superadmin` + `admin` | **Matches** (rights broader than Doc7) |
| REQ-ADM-002 | Doc7 | Admin | Password reset without seeing password; force change | users.write | Audit | Temp issued once | `reset_password` returns temp to actor UI only | **Matches** pattern |
| REQ-ADM-003 | Central accounts plan | Admin / SA | `adminerp@` / `superadminerp@` | admin / superadmin | Handoff | Create-missing + first login | `central_admin_provision.py` | **Implemented-not-verified** (live create pending approval) |

---

## E. Client-review Excel themes (sample IDs)

| Requirement ID | Source | Role / dept | Expected | Status |
|---|---|---|---|---|
| REQ-CR-001 | Review 2 MD Points | File Room | File Room Management visible to MD/client | Portal in code; **live verify pending** |
| REQ-CR-002 | Review 2 Transport | Transport Manager | Vehicle types list (Crysta, Innova, …) | **Partial / Missing** catalog detail |
| REQ-CR-003 | Finance ERP 16.09 | Finance Head | Fee YoY % comparison / auto increase | **Missing / Partial** |

---

## F. Dependencies register

| Dependency | Required by | Status in product |
|---|---|---|
| Email (SMTP) | Temp passwords, MD daily mail | Configurable; production must be set |
| WhatsApp API | Bills/reminders | Configurable |
| Razorpay / Paytm | Fee pay | Razorpay webhook path; Paytm POS as doc | **Partial / External** |
| RFID iClock | Attendance | Flag off by default |
| ProTrack365 | Bus GPS | Config fields present |
| NVR/VMS | CCTV live/playback | ERP opens/registers streams; does not replace NVR |
