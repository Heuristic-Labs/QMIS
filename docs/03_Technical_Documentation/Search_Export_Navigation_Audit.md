# QMIS – Search, Filter, Export and Navigation Audit

**Date:** 13 November 2026 · **Baseline:** `main` @ `02589d4` · **Mode:** read-only source audit
Paths are relative to `src/` unless stated.

**Method:** scripted scan of all list pages (files rendering a `<table>`), calibrated by hand against 15 files (e.g. `Admin/Class/OnlineClass`, ProcessAuditor `AuditSchedule`, `Coordinator/UnitTests`, `Gatekeeper/MyDuty`, AccountHead `DefaultersTab`, `TransportManager/VehicleManagement`, `FrontOffice/GoodsReceivedPass`). Heuristic counts carry some error; individual listings below were checked by pattern, not every file read.

**Browser evidence:** none in this pass. Priorities refer to `QMIS_REMAINING_WORK_MASTER_AUDIT.md` §4.

---

## A. Search, filters, pagination, empty state

### A1. Totals (389 list pages)

| Control | Working | Inert / fake | Absent |
|---------|--------:|-------------:|-------:|
| Search box | 111 | **119** | 159 (includes detail/report pages that need none) |
| Filter controls (select / DatePicker) | — | **~189 pages with ≥1 inert control** | — |
| Clear Filters | 100 | 109 with no handler; 2 reset only inert controls (`Gatekeeper/MyDuty`, `GateKeeperManager/AssignDuty`) | — |
| Pagination | **9** real | 105 fake "Showing 1 to {n} of {n}"; 39 hardcoded "1 to 10 of 20"; 58 static chevrons | 178 |
| "Entries per page" select | — | 49 with no handler | — |
| Empty-state row | 156 | — | 233 |
| Hardcoded single `<tr>` (no data) | — | 36 | — |

**Shared helper available:** `src/Common/listFiltering.js` (`filterListRows`, `parseListDate`, `filterObservations`, `filterIssueReturns`, `filterStudentGatePassesByRange`). Reference implementations: `Common/Observations/AuditorObservationsList.jsx`, `StationeryStoreManager/IssueReturns/IssueReturnsList.jsx`.

**Pitfall before wiring:** many inert DatePickers default to `new Date()` (e.g. `Admin/Class/OnlineClass`, `JointDirectorAudit/Escalations`). Wiring them as-is would hide every row not dated today.

**Real pagination (9):** `Common/UserDatabase/EmployeeDatabaseListView`, `Common/UserDatabase/StudentDatabaseListView`, `FrontOffice/GoodsReceivedPass`, `FrontOffice/MaterialGatePass`, `FrontOffice/ParentManagement/ParentsList`, `Principal/ClassTimetable/ClassTimetableList`, `StationeryStoreManager/Inventory`, `Student/Results/ResultDetails`, `SuperAdmin/ActivityLogs`.

### A2. Per-role counts

| Role | Pages | Search ok | Search inert | Inert filter | Clear ok / dead | Real / fake / hardcoded pagination | Empty state | Hardcoded tbody |
|------|------:|---:|---:|---:|---|---|---:|---:|
| AccountHead | 42 | 6 | 11 | 15 | 0/0 | 0/0/0 | 16 | 0 |
| Admin | 34 | 11 | 12 | 17 | 9/11 | 0/6/11 | 13 | 11 |
| CanteenManager | 6 | 0 | 4 | 5 | 1/4 | 0/3/0 | 2 | 0 |
| Coordinator | 23 | 6 | 13 | 19 | 6/13 | 0/13/3 | 6 | 3 |
| Director | 10 | 5 | 4 | 5 | 5/4 | 0/1/3 | 4 | 3 |
| Driver | 7 | 7 | 0 | 5 | 6/0 | 0/6/0 | 7 | 0 |
| FrontOffice | 13 | 6 | 3 | 7 | 6/2 | 3/0/0 | 9 | 0 |
| Gatekeeper + GK Manager | 7 | 0 | 7 | 7 | 0/5 (+2) | 0/0/2 | 5 | 0 |
| HR | 18 | 1 | 0 | 0 | 0/2 | 0/0/0 | 5 | 0 |
| HousekeepingManager | 9 | 1 | 2 | 5 | 1/3 | 0/3/0 | 3 | 0 |
| ITSupportManager | 8 | 1 | 1 | 4 | 3/1 | 0/2/0 | 4 | 0 |
| JointDirector / Assistant | 5 / 5 | 0 / 0 | 3 / 3 | 3 / 3 | 0/3 each | 0/3/0 each | 1 / 1 | 0 |
| JointDirectorAudit | 18 | 9 | 5 | 15 | 9/6 | 0/14/0 | 1 | 0 |
| Principal | 23 | 6 | 6 | 8 | 3/7 | 1/1/5 | 9 | 5 |
| ProcessAuditor / QualityAuditor | 13 / 13 | 3 / 3 | 5 / 5 | 7 / 7 | 3/5 each | 0/10/0 each | 0 / 1 | 0 |
| StationeryStoreManager | 11 | 3 | 1 | 3 | 3/1 | 1/1/0 | 4 | 0 |
| Student | 23 | 4 | 11 | 12 | 6/11 | 1/1/12 | 7 | 11 |
| SuperAdmin | 14 | 8 | 1 | 4 | 8/1 | 1/5/0 | 10 | 0 |
| Teacher | 27 | 8 | 14 | 22 | 9/14 | 0/12/3 | 13 | 3 |
| TransportManager | 12 | 2 | 7 | 8 | 3/7 | 0/7/0 | 4 | 0 |
| Common/* | 45 | 21 | 1 | 9 | 21/1 | 2/3/0 | 25 | 0 |

Smaller roles mostly have no search: CctvRoom 3, FileRoom 2, Librarian 4, MaintenanceManager 1, Parent 1, Pro 1.

### A3. Pages with inert search (119) — priority P2 (`P2-1`)

Paths under `Pages/` unless marked.

- **AccountHead (11):** `Approvals/Components/{ApprovedTab,PendingTab,RejectedTab}`; `FeesManagement/Components/{DefaultersTab,ReceiptManagementTab}`; `TransportFinance/Components/{FleetServiceTab,FuelExpenseClaimsTab,MaintenanceDamageTab}`; `WalletManagement/Components/{RechargeRecordsTab,SpendingHistoryTab,UserWalletsTab}`
- **Admin (12):** `Attendance/LeaveRequest`, `Class/ExtendedClass`, `Class/OnlineClass`, `Class/Timetable`, `LibraryDetails/IssuedBooks`, `Notification/EventList`, `Notification/ExamList`, `Students/ParentDetails`, `Students/StudentDetails`, `TcRequest/TcRequestApprovalList`, `Transport/AssignedRouteList`, `Transport/RouteDetails`
- **CanteenManager (4):** `Inventory`, `MenuManagement`, `Orders`, `RequestsApprovals`
- **Coordinator (13):** `Activities/{Competitions,Cultural,Sports}`, `Attendance`, `AttendanceHistory`, `CreateExamSchedule`, `ExamHallDuty`, `MarksResults/{EnterMarks,ResultSummary}`, `OnlineClass`, `StudentEvaluation/{QuestionBanks,StudentTransfer}`, `Syllabus`
- **Director (4):** `Activities/{Competitions,Cultural,Sports}`, `TaskManagement`
- **FrontOffice (3):** `Attendance/MyAttendance`, `StudentTransfer`, `TcRequest/TcRequestList`
- **GateKeeperManager (3):** `AssignDuty`, `Attendance`, `IncidentManagement`
- **Gatekeeper (4):** `GatePass`, `HosteGatePass`, `Incidents`, `MyDuty`
- **HousekeepingManager (2):** `Inventory`, `RequestsApprovals`
- **ITSupportManager (1):** `AssetManagement`
- **JointDirector / JointDirectorAssistant (3 each):** `AssetsInventory`, `Escalations`, `TaskManagement`
- **JointDirectorAudit (5):** `AuditMonitoring`, `AuditPlanning`, `Escalations`, `FindingsCompliance`, `TaskManagement`
- **Principal (6):** `Documents`, `EmployeesManagement/Components/EmployeeListPage`, `EmployeesManagement/{Coordinators,Teachers}`, `Students`, `TaskManagement`
- **ProcessAuditor / QualityAuditor (5 each):** `AuditHistory`, `MyAudits`, `CorrectiveActions/Escalations`, `RootCauseAnalysis`, `Reports/ObservationReports`
- **StationeryStoreManager (1):** `RequestsApprovals`
- **Student (11):** `Activities/{CompetitionList,CulturalList,SportsList}`, `AssessmentList/AssignmentList`, `Notifications/{EventNotification,ExamNotification,HolidayNotification,PaymentNotification}`, `StudentEvaluation/ExamDetailsList`, `Studies/{SampleQuestionsList,StudyMaterialList}`
- **SuperAdmin (1):** `UserManagement/StudentDatabase/StudentsList`
- **Teacher (14):** `Activities/{Competitions,Cultural,Sports}`, `AssignedClass`, `Attendance`, `AttendanceHistory`, `CreateExamSchedule`, `ExamHallDuty`, `ExtraClass`, `MarksResults/{EnterMarks,ResultSummary}`, `StudentEvaluation/{QuestionBanks,StudentTransfer}`, `Syllabus`
- **TransportManager (7):** `AssignDuty`, `DriverManagement`, `RouteManagement`, `StudentTransport`, `TransportExpenses`, `VehicleMaintenance`, `VehicleManagement`
- **Common (1):** `Common/EmployeeManagement/DriversList`

---

## B. Export

### B1. Shared export code defects (affect all 221 sites) — `P1-12`

| # | Defect | Location | Evidence |
|---|--------|----------|----------|
| 1 | "Excel (XLSX)" is CSV text (`text/csv` blob) saved as `.xls` → Excel format-mismatch warning. `xlsx` ^0.18.5 is installed but unused | `src/Common/exportDownload.js` `downloadTableExcel` (L54–65) | Verified in source |
| 2 | PDF opens with `window.open('', '_blank', 'noopener,noreferrer,…')`. With `noopener` browsers return `null` → `openTablePdf` returns false → "Export failed". Same pattern in `Common/printDocument.js` L2 | `exportDownload.js` L82 | Verified in source; **needs one browser confirmation** |
| 3 | Unknown format silently falls back to CSV | `runTableExport` ~L99 | Source |
| 4 | No `columns` prop → columns inferred from first row; exports internal keys (`initials`, `avatarColor`) and nested objects as JSON | `normalizeRows` | Source |
| 5 | With date range set, rows lacking a parseable date are dropped | `listFiltering.filterListRows` | Source |

### B2. Call-site classification (221)

| Class | Count | Meaning |
|-------|------:|---------|
| Filtered | 91 | rows = list as filtered on screen |
| Unfiltered | 67 | full store list (55 because page filters are inert; 10 pages have no filters; **2 real mismatches**) |
| **Demo / hardcoded** | **37** | exports fake data — correctness issue |
| **Bare** | **21** | no `rows` → nothing exported |
| Partly filtered | 4 | status/tab only; search inert |
| Legacy local modal | 1 | `Admin/FrontOffice/AdmissionEnquiry` imports `./Components/ExportModal` (no-op) |
| Date range enabled | 9 | Observations list, FO GatePass, Store IssueReturns, PA/QA AuditReports, ComplianceReports, ObservationReports |
| Explicit `columns` | 19 | others auto-infer |

### B3. Demo / hardcoded exports (37) — `P0-5` / `P2-2`

| Type | Files |
|------|-------|
| **Live rows mixed with fake registers (finance, P0)** | `AccountHead/FeesManagement/Components/DefaultersTab` (`[...liveDefaulters, ...DEFAULTERS_REGISTER]`), `ReceiptManagementTab` (`[...liveRows, ...RECEIPTS_REGISTER]`), `ConcessionsWaiversTab` (`[...live, ...CONCESSIONS_REGISTER]`). The on-screen tables render the same mix |
| **Imported demo arrays (8)** — 3 wired in the 12 Nov pass | `Director/TaskManagement` (`ASSIGNED_TASKS`)\*, `JointDirectorAudit/Escalations` (`ESCALATIONS`)\*, `JointDirectorAudit/TaskManagement` (`TASKS`)\*, `Common/EmployeeManagement/DriversList` (`DRIVERS`), `Teacher/Attendance` (`ATTENDANCE_LIST`), `Teacher/AttendanceHistory` (`ATTENDANCE_HISTORY`), `Teacher/ExamHallDuty`, `Teacher/Syllabus` |
| **One-row `EXPORT_ROWS` constant (26)** | Admin (18): `Attendance/Employees/.../{DateWise,EmployeeWise,RoleWise}`, `Attendance/LeaveRequest`, `Attendance/Students/.../{ClassWise,DateWise,StudentWise,SubjectWise}`, `Class/{ExtendedClass,OnlineClass,Timetable/TimeTable}`, `LibraryDetails/IssuedBooks`, `Notification/{EventList,ExamList}`, `Students/{ParentDetails,StudentDetails}`, `Transport/{AssignedRouteList,RouteDetails/RouteDetailsList}` · Principal (5): `Documents`, `EmployeesManagement/{Coordinators,Teachers}`, `Students/StudentsList`, `TaskManagement` · Teacher (3): `Activities/{Competitions,Cultural,Sports}` |

\* added during the 12 Nov export-backlog pass (regression R8 in the master audit).

Not demo despite ALL_CAPS: TransportManager `VEHICLES`/`DRIVERS`, Canteen `MENU_ITEMS` (React state from store getters; seed only offline).

### B4. Bare exports (21) — `P2-2`

AccountHead: `Accounting`, `Approvals`, `Collections`, `ReportsAnalytics`, `TransportFinance`, `WalletManagement` · Coordinator: `Activities/{Competitions,Cultural,Sports}`, `Attendance`, `AttendanceHistory`, `ExamHallDuty`, `OnlineClass`, `Syllabus`, `LessonPlanApproval/{MyLessonPlan,SubmitLessonPlan}` · Director: `Activities/{Competitions,Cultural,Sports}` · JointDirectorAudit: `ReportsAnalytics` · Common: `LessonPlanApproval/LessonPlanApprovalListPage`.
(`docs/_audit_extracts/_export_modal_wire_report.json` lists 18; the three LessonPlan pages were missed there.)

### B5. Visible-vs-exported mismatch (2)

- `HousekeepingManager/TaskManagement` renders `visibleTasks`, exports `tasks`.
- `ITSupportManager/RequestsApprovals/RequestsApprovalsList` renders `visible`, exports `requests`.

### B6. CSV remnants (requirement: PDF + Excel only)

- Shared: `exportDownload.downloadTableCsv` + CSV fallback in `runTableExport`; `HrUi.jsx` re-exports `downloadCsv` (unused).
- **27 legacy `**/Components/ExportModal.jsx` copies** with CSV/Excel/PDF radios and a no-op button; 26 dead, 1 live (`Admin/FrontOffice/AdmissionEnquiry`).
- Direct CSV exports: `Common/demoDomain/RegisterPage.jsx` ("CSV exported."), `TransportManager/BuildingMaintenance/BuildingMaintenance.jsx`, `Student/Results/ResultDetails.jsx`.
- CSV **import** templates (acceptable): FeesManagement, IT DataImport, procurement quotation templates, SOM templates.

---

## C. Navigation

Source: `Common/CommonSidebar/Components/sidebarLinks.js`, `Routes/*Routes.jsx`, `App.jsx`, `context/AuthContext.jsx` `ROLE_HOME_PATHS`. Every sidebar `to` (incl. nested sub-links, `#0` parents, `:param`/`*` matching, `TaskManagementRoutes`/`StudentStarRatingsRoutes` additions) was checked against the role's routes file.

| Check | Result | Fix (`P2-4`) |
|-------|--------|---|
| Broken sidebar links | **1** — TransportManager "Announcement" → `/transport-manager/broadcast`; `TransportManagerRoutes.jsx` imports `AnnouncementList`/`ViewAnnouncement` but declares no route → catch-all to dashboard | Add routes |
| `#0` parents with no children | 0 | — |
| Duplicate title/path within a role | 0 exact; near-duplicate Store "Purchase Workflow" vs "Receive Goods (GRN)" (`?stage=receive`) — intentional | — |
| Cross-portal links | 0 (Admin "Dashboard" → `/dashboard` is allowed by `App.jsx`) | — |
| Role home gaps | `managing_director` has no `ROLE_HOME_PATHS` entry or `App.jsx` branch → likely redirect loop. GK home `/gate-keeper/dashboard` and GKM dashboard have no sidebar link | Add home + branch + links |

### C1. Orphan routes (reachable only by URL; excludes `:param`/add/edit/view/catch-all)

PRM 5 · Librarian 7 · Store 2 · HK 3 · Maint 3 · TM 2 · Driver 3 · IT 0 · Canteen 0 · GKM 9 · GK 8 · HR 4 · File Room 2 · CCTV 4 · PRO 7 · Account Head 7 · PA 9 · QA 9 · JD Audit 6 · Admin 32 · Super Admin 16 · JD 4 · JDA 4 · Director 12 · Principal 16.

Notable:
- **PA/QA:** `corrective-actions/escalations`, `corrective-actions/root-cause-analysis`, `audit-management/execute-audit`, `reports/pending-actions`, `reports/closed-actions` (escalations/RCA/pending/closed removed from menu on purpose; execute-audit reached from My Audits).
- **Gate:** `/gatekeeper-manager/dashboard`, `/gate-keeper/dashboard`, `/gatekeeper-manager/leave-approval-list`.
- **Others:** HK `movements`; CCTV `incident-management`, `alerts-events`; Account Head `settings`, `book-fee`, `fee-projection`; Super Admin `star-ratings/*` + 3 activity-log pages; Principal `employees-management/*` (6); Director `student-transfer`, `student-allocation*`; Admin ~25 legacy `library-details`/`transport`/`expenses`/`exam-details`/`student/*` + `/admin/task-management/my-tasks`.

Decide per orphan: link it, or delete the route and page (P2/P3).

The role × common-module presence matrix is in `docs/QMIS_ROLE_WORKFLOW_GAP_MATRIX.md` §1.
