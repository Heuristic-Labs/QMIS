# QMIS – Role Permission Verification

**Date:** 14 November 2026. Every row below is enforced on the **server**. "Denied" means the test or browser run got 403 (or 404 for another campus) and the record did not change.

## 1. Permission matrix changes (`backend/app/permissions/matrix.py`)

| Change | Roles | Why |
|---|---|---|
| `frontoffice.read` | + `jointdirectorassistant` | DA gate-pass visibility (read-only; the service limits it to gate-pass collections) |
| New `campus_audit.respond` | the 14 audit recipient roles (`AUDIT_RECIPIENT_ROLES`) | Gates the department inbox and corrective-action endpoints; a test asserts it matches the service's `RECIPIENT_ROLES` |

Admin, Super Admin and the Managing Director still hold every permission code. Sensitive actions are additionally checked by **role code** in the services:
- desk fee collection
- fee waivers
- TC override
- hostel/gate-pass decisions
- Store approvals
- library desk

No existing permission was removed or widened beyond the two rows above.

## 2. Allowed and denied, verified

| Area | Allowed | Denied (verified) | Evidence |
|---|---|---|---|
| Timetables (#55, #4) | Teacher: own classes, allocations, owner rows. Coordinator: grade band. Principal/Admin/Director: campus. | Teacher sees other classes or others' change requests; Coordinator delete or approve; another campus (404) | `test_timetable_allocation_extended.py` |
| Teacher allocation (#5) | Principal, Super Admin, MD | Admin, Director, Coordinator, Teacher; duplicates (409) | same |
| Extended class (#56) | Creator teacher, Coordinator in band, Principal/Admin | Other teachers; moving a class out of scope | same |
| Exams (#59, #6a) | Coordinator within band (own exams), Principal; Director decides | Teacher/Parent/Student/Account Head create, edit or submit; non-Director approve | `test_exams_reportcards_analytics.py` |
| Report cards / analytics (#6b, #60) | Leadership; teacher/coordinator for own classes; parent for own child; student for self | Other children; parent/student class analytics | same |
| CA/RCT (#58a) | Teacher for own sections; coordinator band | Other sections; Account Head | same |
| Attendance sync (#1) | Admin, Super Admin, MD, HR | Teacher, Principal, Parent | `test_attendance_sync.py` |
| Audit streams (#31) | Process Auditor ↔ process collections, Quality Auditor ↔ quality collections | Cross-stream read or write; evidence download across streams | `test_audit_module_workflows.py` |
| Audit recipients | Named department head for observations assigned to it | Other departments (403); non-recipients (403) | same + browser (Store doesn't see Housekeeping's observation; Teacher 403) |
| Gate passes (#45, #47a) | Principal decides student and hostel passes; Parent decides own child's hostel pass | Admin, PRM, PRO, Teacher deciding; Parent on another child; generic PUT by the Principal | `test_gate_pass_approvals.py` + browser (Teacher decision 403) |
| DA gate passes | Joint Director Assistant read | DA create, edit, delete; other front-office collections | same |
| Goods Received Pass | Store read/create/update; Gate Keeper verify fields | Store deleting others' passes; other roles | same |
| TC override (#46) | Admin, Super Admin, MD with reason | Everyone else (403); no reason (422); cleared NOC (409) | `test_tc_clearance_override.py` |
| Tickets (#8b) | IT/admins all; department roles their own queue; assignees status | Other departments; bulk replace or delete by non-IT; assigning non-members (422) | `test_ticket_contract_routing.py` + browser |
| Store requests | Department managers own department; Store decides; JD/Finance procurement | Requester approve/issue; self-approval; issue before approval; list-save bypass | `test_stationery_*`, `test_ops_lostfound_transport_receive.py` |
| Stock ledger (#49) | Store via the issue/return action | Any generic PUT, item upsert or delete (403) | `test_stock_receiving_reconciliation.py` |
| Library (#62a) | Librarian, Admin desk | Teacher issuing; direct loan edits (403) | `test_library_issue_limits.py` + browser |
| Lost & Found (#54) | HK manager, PRM, admins record/claim/hand over; Principal/Director decide disposal; JD read | Teacher create (403); self-approved disposal | `test_ops_lostfound_transport_receive.py` + browser |
| Transport decisions | TM first, Principal/Director final | Same person both steps; driver editing decision fields | same |
| Department requests | JD decides; JD Assistant reads | Self-approval; department overwriting a JD decision | same |
| Staff relieving | Any staff for their own employee record | Applying for another employee (client id ignored); no linked record (404); second open application (409) | `test_staff_relieving_selfservice.py` + browser |
| Communication (#22) | Members of a conversation; staff ↔ campus; parents/students → staff | Non-members (403); other campus (404); parent → student | `test_communication_groups.py` |
| Attachments (#42) | Task creator/assignee; ticket requester/assignees/department head/IT | HR and coordinators on others' tasks and tickets; `.exe` or disguised files (415); >10 MB (413) | `test_file_fields_uploads.py` |
| Finance receipts (P0) | Desk roles collect; gateway-verified payments | Admin/Super Admin collect; forged receipts through saves | `test_receipt_integrity.py` + browser |

## 3. Navigation versus permission

- `backend/scripts/_check_sidebar_routes.mjs`: all 29 role menus resolve to declared routes (0 broken, 0 duplicates).
- The header search only lists the signed-in role's own menu destinations (`_test_global_search.mjs`), so it can't expose routes the role doesn't have.
- New menu entries were added only where the backend already allows the role:
  - Communication, Calendar, Notifications and Leave (granted to all staff in the matrix)
  - DA gate passes
  - Audit Observations (`campus_audit.respond`)
  - Super Admin TC approval
  - Lost & Found for the Director and JD (service read rule)
  - Driver and PRO tasks (backend task hierarchy)
