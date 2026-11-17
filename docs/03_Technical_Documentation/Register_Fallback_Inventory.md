# QMIS – Register / Browser Persistence Fallback Inventory

**Date:** 13–14 November 2026 · **Baseline:** `main` @ `02589d4` + local P0 changes (uncommitted)
**Question asked:** where does the app save to localStorage, sessionStorage or memory after a **server** failure and still report success?

Classification:
- **FIXED:** a server-failure fallback that reported success has been removed.
- **GUARDED:** server writes are protected by the new load guard.
- **OFFLINE-ONLY:** browser storage is used only when the API is off (demo mode), so it is labelled or gated and not a fallback.
- **SESSION:** auth or session caches, not business data.
- **UNCHANGED (noted):** optimistic, but the failure is surfaced elsewhere.

## A. Shared mechanisms

| Mechanism | File / function | Before | After | Status |
|-----------|-----------------|--------|-------|--------|
| Campus JSON store, whole-list save | `src/services/campusJsonStore.js` `setCampusMemory`, `persistCampusJson` | Replaced the server collection even if it had never loaded (or the load failed → `[]`); unsaved rows stayed in memory after a failed save | Refuses a whole-list replace until the collection has **loaded** (`campusLoadGuard`); rolls memory back on failure; returns `{success:false, blocked:true, message}` | **FIXED / GUARDED** |
| Campus JSON store, load state | `hydrateCampusKey`, new `getCampusLoadState` | Failure silently became an empty list | `idle / loading / loaded / failed` + server error message exposed to pages | **FIXED** |
| Academics collections | `src/services/academicsCollectionStore.js` `saveAll` | Replace before load; memory kept after failure | Throws `REPLACE_BLOCKED_MESSAGE` until loaded; rollback on failure | **FIXED / GUARDED** |
| Generic register page | `src/Common/demoDomain/RegisterPage.jsx` `persistRecord` | API failure (incl. 403) → wrote localStorage, toast "Saved locally", returned success | Error toast with server message; nothing written to the browser; form and draft kept for retry; Add disabled and loading/error/empty rows while loading or after a failed load | **FIXED** |
| Finance flush | `src/Pages/AccountHead/financeDomain/FinanceContext.jsx` `flushFinanceToApi` | Before finance loaded → `success: true`, "Saved locally — will sync" (the server snapshot then overwrote it) | `success: false`, "Nothing was saved — refresh and try again" | **FIXED** |
| Finance wallet recharge message | same file | "Wallet updated locally but finance API push failed" | "Wallet recharge was not saved — the finance server did not accept it" | **FIXED** (wording) |
| Ticket update | `src/Common/demoDomain/itTickets.js` `updateTicket` | Whole-list save, success toast before server reply | API mode: single-ticket upsert, awaited, `{success, message}` | **FIXED** |
| HR store | `src/Pages/HR/domain/hrStore.js` `write` / `schedulePush` | Throws when HR API not loaded; push failure sets `hydrateError` shown by `HRLayout` | — | **UNCHANGED (noted)** |

## B. Pages and modules (direct callers)

| Page / module | Users | Before | After | Status |
|---------------|-------|--------|-------|--------|
| Every `SimpleRegister` / `RegisterPage` screen: HK schedules, checklists, Star of Month, RO testing; Maintenance duty, schedules, checklists, materials, inventory requirement, purchase; Gate visitors, registers, handover, vendors; Lost & Found (Admin, FO, Principal, HK); audit components | HK, Maint, GK, Admin, PRM, Principal, PA, QA | Silent local save on 403/offline | Server-confirmed save only | **FIXED** (via RegisterPage) |
| `src/Pages/Librarian/BookRequests/BookRequests.jsx` submit + decide | Librarian | localStorage write after API failure, success toast | Error toast, form kept | **FIXED** |
| `src/Common/Store/RequestProductFromStore.jsx` | HK, Maint, TM, IT, Canteen | localStorage "offline fallback" after API failure | API create with idempotency key; error toast; offline demo mode explicitly labelled "saved in this browser (offline demo mode)" | **FIXED** |
| `src/Pages/StationeryStoreManager/RequestsApprovals/AddRequest.jsx` | Store | Whole-list save of client-numbered request | Server create endpoint | **FIXED** |
| `src/Pages/TransportManager/StudentTransport/transportFeeFinanceBridge.js` | TM | Finance rejection → `success: true`, "Saved locally" | `success: false`; page shows "fee bill was not posted to Finance" | **FIXED** |
| ATR list / view / ExecuteAudit CAPA (PA, QA) | PA, QA | Demo seed saved over server | Never seeds in API mode; writes blocked until loaded | **FIXED** |
| Transport pages: AddRoute, EditRoute, AddVehicle, EditVehicle, AddVehicleMaintenance, AddAssignDuty, AddStudentTransport, AddTransportExpense | TM | Error toast with default text "saved locally — API push failed" (page stays on form) | Same behaviour; wording corrected to "was not saved" (memory now rolled back) | **FIXED** (wording) |
| AccountHead TransportFinance `ComplianceTab`, `AddVehicleModal`; Fees `DefineFeeStructureModal` | Account Head | "Saved locally — API push failed" wording | "was not saved — the finance server did not accept it" | **FIXED** (wording) |
| `TransportManager/RequestApprovals/requestApprovalsData.js` | TM, Principal | "Approved locally but expense could not be posted" | "Approval was recorded, but the expense could not be posted to Finance" (approval itself is server-saved) | **FIXED** (wording) |

## C. Browser storage that is not a server-failure fallback

| File | Purpose | Status |
|------|---------|--------|
| `src/Common/TcRequest/tcRequestData.js` | sessionStorage only when `canUseTcApi()` is false | **OFFLINE-ONLY** |
| `src/Pages/SuperAdmin/Approvals/approvalsData.js` | Demo seeds only when `includeDemoApprovalSeeds()` (no API session); view says "Demo sample updated in this browser only" | **OFFLINE-ONLY** (labelled) |
| `src/Common/LeaveRequest/leaveRequestData.js` | localStorage + sessionStorage only when API memory is not in use | **OFFLINE-ONLY** |
| `src/Common/Announcement/announcementData.js`, Teacher/Coordinator `studentTransferData`, `questionBanksData`, `notificationsData`, `enterMarksData`, `examinationTimetableData`, `classTimetableData`, `teacherAllocationData`, `extraClassData`, `onlineClassData`, `createExamScheduleData`, `starRatingsData`, `studentStarRatingsData`, `studentAllocationData`, `lessonPlanApprovalData`, `markEntryApprovalData`, `activitiesData`, `parentAccountsData`, `createdUsersData`, `rolePermissionsData`, `academicsCatalogData`, `admissionEnquiryData`, `admissionListData` (local path), FO `gatePassData`, `materialGatePassData`, `goodsReceivedPassData`, `hostelGatePassData`, `studentReEnrollmentData` | Offline/demo persistence or API-gated paths that do not fall back after a failed server write | **OFFLINE-ONLY** (no change) |
| `src/Common/StudentStarRatings/somChecklist.js` | Local cache of server SOM config; server push on explicit save/reset | **OFFLINE-ONLY / cache** |
| `src/Pages/ProcessAuditor|QualityAuditor/.../executeAuditData.js` | Local observation-number counter | Local counter (not a record store) |
| `src/services/apiClient.js`, `src/context/AuthContext.jsx`, `ParentChildContext.jsx`, `SuperAdmin/ActivityLogs/liveAuditLogs.js`, `SignIn.jsx` | Token, session notice, selected child, log cache, remembered email | **SESSION** |
| `src/Pages/HR/domain/hrStorage.js` | HR cache mirror; HR store throws when not loaded | **SESSION / cache** |

## D. Modules with seed-on-empty getters now covered by the guard (no page change)

`ProcessAuditor`/`QualityAuditor`: `observationsData`, `auditHistoryData`, `auditScheduleData`, `auditReportsData`, `myAuditsData`, `rcaData`, `escalationsData`. Their `saveX(DEFAULT_X)` calls go through `saveCampusJson`, so in API mode the guard **refuses** the replace until the collection has loaded. These pages do not yet show their own loading or error rows (P2 follow-up).

## E. How to tell the difference in the UI now

- Server mode: success only after the API confirms. Failures show the server message, and the entered form data stays on screen.
- Offline demo mode (API disabled): messages say "saved in this browser (offline demo mode)" where applicable.
