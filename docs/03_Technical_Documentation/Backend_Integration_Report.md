# QMIS – Backend Integration Report

**Date:** 14 November 2026. This lists every frontend action that now goes through a server endpoint, with persistence and failure handling. All paths are under `/api/v1`.

## 1. New or changed endpoints

| Endpoint | Purpose | Service | Frontend client |
|---|---|---|---|
| `DELETE /academics/class-timetables/{id}` | Authorised, audited timetable delete | `academics_collections.delete_record` | `deleteClassTimetable` |
| `PATCH /academics/extra-classes/{id}`, `DELETE …/{id}` | Extended class save and delete | `academics_collections` | extended-class store |
| `POST /attendance/sync`, `GET /attendance/sync/status` | Biometric → attendance sync | `attendance_sync`, `attendance_scheduler` | `attendanceApi` |
| `GET /report-cards/students/{id}` | Term report card | `report_cards` | `ReportCardsPage.jsx` |
| `GET /results/analytics` | Class analytics | `exams` | `PerformanceAnalytics.jsx` |
| `POST /front-office/{collection}/{id}/decision` | Gate/hostel pass decision | `front_office.decide_record` | `frontOfficeApi` |
| `GET /front-office/parent/hostel-gate-passes` | Parent's children only | `front_office.list_parent_hostel_passes` | `hostelGatePassData` |
| `POST /tc-requests/{ref}/noc/{role}/override` | Admin NOC override | `tc_requests.override_noc` | `tcApi` |
| `GET /ops/it-support-tickets/assigned`, `GET …/{id}/assignable`, `POST …/{id}/assign`, `POST …/{id}/status` | Ticket assignment and status | `ops_collections` ticket helpers | `opsApi` |
| `POST /ops/stationery/issue-return` (changed) | Reconciliation against the Given entry | `stationery_workflow.record_issue_return` | `stationeryIssueReturnApi` |
| `POST /ops/stationery/requests` (changed) | Locked counter, double-submit safe | `stationery_workflow.create_request` | `createStationeryRequestApi` |
| `POST /library/issues`, `POST /library/issues/{id}/return` | Atomic loan with limits | `library_workflow` | `issueLibraryBookApi`, `returnLibraryBookApi` |
| `GET/POST /ops/lost-found`, `POST …/{id}/claim`, `/handover`, `/disposal-request`, `/disposal-decision` | Lost & Found workflow | `lost_found` | `LostFoundRegister.jsx` |
| `POST /ops/transport-approval-requests/{id}/decide` | Decision synced to the driver request | `transport_decisions` | `requestApprovalsData` |
| `GET /ops/department-requests`, `POST …/{collection}/{id}/decide` | JD inbox | `department_requests` | JD Request Approvals |
| `GET /campus-audit/assigned/observations`, `POST /campus-audit/assigned/{stream}/observations/{id}/corrective-action` | Audit recipient workflow | `campus_audit_collections` | `AssignedAuditObservations.jsx` |
| `POST /communication/conversations/groups` | Group conversations | `communication.create_group` | `createGroupConversationApi` |
| `POST /files` (task/ticket attachment types), `GET /files/attached` | Attachments | `attachments` | `FileUploadField.jsx`, `ResourceAttachments.jsx` |
| `GET /hr/relieving/mine`, `POST /hr/relieving` | Staff relieving self-service | `hr.apply_relieving` | `StaffRelievingApply.jsx` |

## 2. Generic collection writes now refused (append-only or workflow-owned)

| Collection | Write path |
|---|---|
| `stationery-issue-returns` | Only `issue-return` |
| `library-issues` | Only `/library/issues` |
| Lost & Found | Only the `/ops/lost-found` actions |
| Finance receipts (P0) | Only fee collection or gateway confirmation |

For tickets, history is merged and kept, and a non-IT bulk replace or delete is refused. For audit observations, the department response fields are server-owned. For stationery purchases, status, approvals, PO and goods-receipt fields are kept from the stored record.

## 3. Frontend behaviour (all touched modules)

- **Loading, error and empty states** on every rewritten page, e.g. tickets, Lost & Found, relieving, gate-pass approvals, attendance, timetables, audit inbox, compliance and lists.
- **Success only after the server confirms:** library issue/return, relieving, gate decisions, TC override, Lost & Found, ticket assign/status, Store requests, attachments.
- **No silent local fallback in API mode:**
  - Extended-class and audit-schedule stores refuse to save before loading.
  - The ticket view edits only the server copy.
  - Offline/demo branches remain only where API mode is off.
- **Payload names:** ticket aliases (`title`/`ticketTitle` → `subject`) are normalised on the server and responses are always canonical. Attendance field names were verified to match.

## 4. Persistence across sessions

Browser runs re-read server data after a page refresh or a separate login (see `QMIS_BROWSER_UAT_EVIDENCE.md`). Backend tests re-read records through the API after every write. Data survives logout and login because nothing in these flows lives only in browser memory or `localStorage` in API mode.

## 5. Migrations

- `0025_attendance_sync_source` (attendance `source`, `source_ref`)
- `0026_communication_groups` (conversation `is_group`, `title`, `created_by_id`)

The chain is linear with a single head. Startup helpers (`attendance_migrate`, `communication_migrate`) add missing columns on existing databases.
