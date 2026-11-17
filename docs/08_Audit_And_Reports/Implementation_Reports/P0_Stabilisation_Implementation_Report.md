# QMIS – P0 Data Integrity and Security Stabilisation: Implementation Report

**Date:** 13–14 November 2026 (IST)
**Baseline:** `main` @ `02589d4` (Heuristic-Labs). Changes are uncommitted local edits.
**Safety:** No production database, deploy, commit, push or merge. Stash `wip-before-heuristic-main-ff` untouched. Browser UAT ran against a **local** API (`127.0.0.1:8000`, database `localhost:5432/qmis_erp`, `ENVIRONMENT=development`, integrations forced to stub for the process) and the QMIS Vite dev server on `127.0.0.1:5180`.
**Evidence:** `docs/QMIS_P0_REGRESSION_TEST_EVIDENCE.md` · Register inventory: `docs/QMIS_REGISTER_FALLBACK_INVENTORY.md`

---

## Outcome

| Gate | Result |
|------|--------|
| Full backend pytest | **844 passed, 35 skipped, 0 failed** (was 820) |
| New backend regression tests | 24 (store requests 11, tickets 6, fee gate 5 net new + 1 replaced, payments 2) |
| Node unit tests (pure FE modules) | **19 passed** (load guard 5, fee live stats 8, list filtering 6) |
| Frontend production build | **PASS** |
| Browser UAT (real UI actions + API cross-checks) | **9/9** workflow checks + **4/4** ATR network scenarios |

### Correction to the remaining-work audit

The audit's R10 item said `test_finance_actions.py` leaked `ENVIRONMENT=development` into the full run. `tests/conftest.py` deliberately pins `ENVIRONMENT=development` for the whole suite before any app import, because the API refuses to start otherwise and demo accounts are only seeded in development. So the extra line was redundant, not a leak. The real defect was in **production code**: `02589d4` made `payments.create_payment_intent` read `PAYMENT_PROVIDER` from the process environment so pytest could force a stub, and the stub reported `providerConfigured: True` in any environment. That is fixed below.

---

## Issue 1 — Test integrity (Phase 1)

| | |
|---|---|
| **Root cause** | (a) `payments.create_payment_intent` read `os.environ["PAYMENT_PROVIDER"]` and honoured `stub` in every environment. (b) Tests loosened in `02589d4`: exact attendance-audit dict became field checks; Director task-assignee check became a subset; TC tests force-approved NOCs directly in the DB; the delete-authorization test accepted 400 *or* 403, and 400 fired before authorization. |
| **Changed files** | `backend/app/services/integrations/payments.py`, `backend/app/services/ops_collections.py` (`delete_item`, `upsert_record` order), `backend/tests/test_finance_actions.py`, `test_attendance_audit.py`, `test_escalations_tasks.py`, `test_tc_noc_workflow.py`, `test_admin_remaining_modules.py`, `test_p1_security_isolation.py` |
| **Backend behaviour** | Provider comes only from `settings.payment_provider`. `stub` opens an intent only when `is_development` or demo integrations; otherwise `NOT_CONFIGURED`. Item delete/upsert now check authorization **before** "not supported", so unauthorized callers always get 403. |
| **Test changes** | Finance fixture uses `monkeypatch.setattr(settings, "payment_provider", "stub")` (auto-restored); redundant module-level `ENVIRONMENT` line removed. Attendance audit asserts the exact `new` dict and `changed` list again (now including `session`, `checkInTime`, `checkOutTime`). Director assignees asserted as an exact set. TC tests approve every NOC through the API with the seeded Account Head login and assert no NOC is left pending. Delete test asserts 403 and that the record still exists. |
| **Security impact** | A production config with `PAYMENT_PROVIDER=stub` can no longer create "configured" payment intents. Delete authorization is genuinely tested. |
| **Tests added** | `test_stub_provider_is_not_configured_outside_development`, `test_stub_provider_opens_an_intent_in_development` |
| **Browser verification** | Not applicable (backend/test only). |
| **Remaining risk** | The suite runs in development mode by design. Production-behaviour checks must override settings explicitly, as the new payment test does. |

## Issue 2 — ATR data loss (Phase 2)

| | |
|---|---|
| **Root cause** | `atrData.getAtrRecords` (Process and Quality) returned `DEFAULT_ATR_RECORDS` and **saved them** whenever the store had no loaded copy. In API mode that save is a whole-collection replace, so a cold open of the ATR page, or `ExecuteAudit` creating a CAPA, could overwrite real ATRs with demo rows. A failed load set memory to `[]`, which a later single upsert then replaced the server list with. Neither ATR page ever loaded from the API. |
| **Changed files** | `src/services/campusLoadGuard.js` (new), `src/services/campusJsonStore.js`, `src/Pages/{Process,Quality}Auditor/CorrectiveActions/ActionTakenReports/{atrData.js, ActionTakenReports.jsx, ViewAtr.jsx}`, `src/Pages/{Process,Quality}Auditor/AuditManagement/ExecuteAudit/ExecuteAudit.jsx` |
| **Frontend behaviour** | Store-level guard: each collection's load state is tracked (`idle/loading/loaded/failed`). A **whole-collection replace is refused unless that collection actually loaded from the server**; a failed save rolls memory back. ATR modules never seed in API mode; `getAtrLoadState()` drives distinct **loading**, **error** (with server message), **empty** and **populated** rows on the list and view pages. `upsertCapaRecord` refuses (returns `saveBlocked`) until ATRs are loaded, which also prevents duplicate ATR numbers; `ExecuteAudit` loads ATRs with the draft and shows an error toast instead of recording a CAPA id. |
| **Security / integrity impact** | Server ATRs can no longer be replaced by demo or partial data from any page using `campusJsonStore` whole-list saves (protects observations, schedules, RCA, escalations, compliance and other audit collections too). |
| **Tests added** | `backend/scripts/_test_campus_load_guard.mjs` (5) |
| **Browser verification** | Done. `_p0_atr_browser_uat.py`: existing records shown and preserved across refresh; slow API (request held) shows *Loading…* with **0 writes**; failed API (aborted) shows the error state, renders **no demo rows**, **0 writes**; refresh after failure recovers the real records; server IDs identical before and after. Cold open on an empty collection showed *No action taken reports yet* and wrote nothing (`_p0_browser_uat.py` check 4). |
| **Remaining risk** | "Save after successful load" for ATRs is reached through `ExecuteAudit`; it was verified by code path and guard tests, **not** clicked through in the browser. Other audit pages are protected by the store guard but do not yet show their own loading/error rows. |

## Issue 3 — Silent browser persistence (Phase 3)

| | |
|---|---|
| **Root cause** | `RegisterPage` (used by every `SimpleRegister`, Lost & Found, HK/Maint registers, components) saved to localStorage on **any** API failure (incl. 403) and returned success; the next load deleted that copy. Same pattern in `BookRequests`, `RequestProductFromStore`; `FinanceContext.flushFinanceToApi` returned `success: true` ("will sync") before finance loaded, but the server snapshot overwrites local state on load; `transportFeeFinanceBridge` returned success when Finance rejected the bill; `academicsCollectionStore.saveAll` replaced the server collection even when it had never loaded and kept unsaved rows after a failure; ticket updates replaced the whole list and toasted success without awaiting the server. |
| **Changed files** | See `docs/QMIS_REGISTER_FALLBACK_INVENTORY.md` (full list with before/after). |
| **Behaviour** | No local write after a failed server save; the form stays open with the entered data for retry; success only after server confirmation; Add/Edit disabled until the list has loaded; loading/error/empty states on `RegisterPage`. Offline (non-API) mode keeps browser storage and is labelled as such. |
| **Security impact** | Permission denials are visible instead of masked; no phantom records. |
| **Tests added** | Load-guard node tests; behaviour covered by browser UAT check 8. |
| **Browser verification** | Done. As Front Office (no `ops.read`), `/front-office/lost-found` shows *Could not load records from the server*, **Add Entry is disabled**, and **no localStorage copy** is written. |
| **Remaining risk** | `hrStore` pushes optimistically and reports failures via the HR banner (unchanged; documented). |

## Issue 4 — Finance demo data and demo exports (Phase 4)

| | |
|---|---|
| **Root cause** | Defaulters, Receipt Management and Concessions tabs rendered and exported `[...live, ...DEMO_REGISTER]` and showed hardcoded cards, charts and totals (for example "1,022", "Showing 1-10 of 218"). 34 other pages exported static demo arrays (`EXPORT_ROWS`, `ASSIGNED_TASKS`, `ESCALATIONS`, `TASKS`, `DRIVERS`, Teacher lists); three of those exports were added in the 12 Nov pass. Shared export: "Excel" was CSV saved as `.xls`; PDF used `window.open(..., 'noopener')`, which returns `null`, so PDF export failed. |
| **Changed files** | `src/Pages/AccountHead/FeesManagement/feeLiveStats.js` (new), `Components/{DefaultersTab,ReceiptManagementTab,ConcessionsWaiversTab}.jsx` (rewritten), `src/Common/exportDownload.js`, `src/Common/CommonComponents/ExportModal.jsx`, 34 sample-only pages (listed in evidence doc) |
| **Behaviour** | All three tabs derive every card, chart and row from live Finance records (`students`, `installments`, `receipts`, `concessions`). Panels with no live dataset are removed (recovery trend, previous-year trend, reprint requests, activity log). Finance load/error states are shown. Filters (search, class, severity, payment mode, type) work. Exports use the filtered live rows with explicit columns. Excel export is a real `.xlsx` (SheetJS loaded on demand). The PDF window opens without `noopener` and clears its opener after writing. Unknown formats are refused instead of falling back to CSV. Sample-only pages pass no rows plus `unavailableReason`, so Export is disabled with an explanation. |
| **Security / correctness impact** | No invented fee, receipt or concession records in production views or exports. |
| **Tests added** | `backend/scripts/_test_fee_live_stats.mjs` (8, incl. empty → zero / no fallback, IST date-key fix) |
| **Browser verification** | Done. As Account Head, Defaulters, Receipt Management and Concessions show none of the demo markers. The receipt table count ("4 of 4 receipt(s)") equals the export count ("4 record(s) ready to export"). On JD Audit Escalations, Export is disabled with the sample-data message. |
| **Remaining risk** | Actual file download of Excel and PDF was not opened in a desktop app; the PDF change needs one manual check that pop-ups are allowed. Unused demo constants remain in `feesManagementData.js` and Super Admin `dashboardData.js` (not rendered). Sample-only pages still *display* sample tables (P2). |

## Issue 5 — Store request security (Phase 5)

| | |
|---|---|
| **Root cause** | `stationery-requests` item upsert had no ownership or status guard: any requesting department could set `status: Approved` or overwrite another department's request. IDs were generated in the browser (`REQ-ST-NNNN`) and could collide. `requestedByEmail` was never stamped, so the self-approval check did nothing. `record_issue_return` issued against **Pending** requests. Requesting departments could read every department's requests. The Maintenance page rewrite hid historical `maint-requests`. |
| **Changed files** | `backend/app/services/stationery_workflow.py` (`create_request`, `guard_request_upsert`, `guard_request_delete`, `filter_requests_for_reader`, issue check), `backend/app/services/ops_collections.py` (hooks), `backend/app/api/v1/endpoints/ops_collections.py` (`POST /ops/stationery/requests`), `src/services/opsApi.js`, `src/Common/Store/RequestProductFromStore.jsx`, `src/Pages/StationeryStoreManager/RequestsApprovals/{requestsData.js,AddRequest.jsx}`, `src/Pages/MaintenanceManager/StoreRequests/StoreRequests.jsx`, `src/Pages/MaintenanceManager/Dashboard/dashboardData.js` |
| **Backend behaviour** | **Create:** `POST /ops/stationery/requests` assigns `REQ-ST-NNNN` on the server; uniqueness is enforced by the existing DB constraint `uq_ops_record (campus_id, collection, public_id)`, with retry on `IntegrityError`. Department, requester identity and `status=Pending` are server-set. `clientRequestId` makes resubmits idempotent. **Upsert:** requestors cannot create through upsert, can edit only their own Pending request, can only cancel (not approve or issue), and cannot change server fields (department, requester, decisions, issued quantity). Store cannot change status through upsert; that goes through decide or issue. **Delete:** requestors only their own Pending request; Store any, persisted server-side. **Issue:** a linked request must be Approved, Ready to Issue or Partially Issued, otherwise 409 `not_approved`, checked before any stock change. **Read:** requesting departments see only their department's requests. Store-raised requests keep Store's existing self-handled flow; they carry `createdBy*` audit fields, not the requester fields used by the self-approval rule. |
| **Frontend behaviour** | Department form calls the create API with a per-form `clientRequestId`; no local fallback; form kept on error; disabled while loading/failed. Store Add Request uses the same endpoint. Maintenance page shows **Earlier Maintenance Store Requests** (read-only `maint-requests`) below the form; dashboard counts both. |
| **Security impact** | Requesting departments can no longer approve, issue, overwrite or delete other departments' requests; issuing requires approval; numbers cannot collide. |
| **Tests added** | `backend/tests/test_stationery_request_security.py` (11): server numbering/department/identity; idempotent resubmit; retry on taken number; no create via upsert; requestor cannot approve (upsert or decide); read/edit/delete isolation HK vs Maint; owner edit + cancel only while Pending; Store cannot change status via upsert; issue blocked until approved (inventory unchanged), then issued (inventory decremented); deletes persisted and owner-scoped; unrelated role cannot create. |
| **Browser verification** | Done. Housekeeping created `UAT P0 Mop …` in the UI and got server ID `REQ-ST-0004` (department Housekeeping, Pending), which persisted after refresh. Maintenance API returned 0 rows and the page did not show it, and the history section is visible. An issue attempt before approval returned 409 `not_approved`. Store clicked **Approve** in the UI, and after refresh the status is Approved on the server. |
| **Remaining risk** | Concurrency was proven deterministically by forcing a number collision. No true multi-process load test was run on Postgres. Principal and Director hold decide rights but have no screen (from the audit). |

## Issue 6 — Enrolment fee-gate security (Phase 6)

| | |
|---|---|
| **Root cause** | Three bypasses: (1) receipts matched by **substring student name**; (2) `RegFeeStatus:Waived` in `fees_group`, which Admissions can edit, cleared the gate; (3) text such as "waived", "free" or "na" typed into `registration_fees` counted as zero. Receipts were accepted unless the status was in a reject list, so unknown statuses passed. Amount was not compared with the fee due. |
| **Changed files** | `backend/app/services/admissions.py`, `backend/app/api/v1/endpoints/admissions.py`, `backend/tests/test_enroll_fee_gate.py`, `src/services/admissionsApi.js`, `src/Pages/Admin/FrontOffice/AdminssionList/{admissionListData.js, Components/AdmissionInfo.jsx}`, `src/Pages/AccountHead/Referrals/AdmissionFeeWaivers.jsx` (new), `src/Routes/AccountHeadRoutes.jsx`, `sidebarLinks.js`, `financeRoleAccess.js` |
| **Backend behaviour** | Gate clears only for: **numeric zero / empty** fee; a **Finance-recorded waiver** (server-only `finance_records` row, collection `admission-fee-waiver`, no client API writes it); or **settled** receipts (allow-list: issued/paid/cleared/success/completed/generated/verified) of an admission/registration category owned by **identifier** (admission number, Finance student id mapped by admission number, or `studentId == admission code`), whose **total covers the numeric fee**. `POST /admissions/{id}/fee-waiver` needs `finance.write` **and** role in {Account Head, Finance Manager, Super Admin, Managing Director}, so Admin (all permissions) is refused. A reason is required, the action is audit-logged (`ADMISSION_FEE_WAIVED`) and idempotent. `GET /admissions/fee-pending` is Finance's queue. Existing verified-payment logic (gateway confirm, receipts) is unchanged. |
| **Frontend behaviour** | Admissions UI no longer treats Paid or Waived tokens or name matches as cleared. In API mode the server decides (409 `fee_pending` message shown). A new Account Head page **Registration Fee Waivers** lists pending admissions and records waivers with a reason. |
| **Security impact** | Admissions staff can no longer self-clear the fee gate; waivers are Finance-only and audited. |
| **Tests added / changed** | `test_enroll_fee_gate.py`: the old "Waived token allows enrolment" test encoded the loophole and is **replaced** by `test_waived_token_on_the_admission_form_is_not_a_waiver`. New: `test_finance_waiver_allows_enrolment_and_only_finance_can_waive` (Admin 403, PRM 403, reason 422, queue, idempotent, enrol 200), `test_textual_waived_fee_amount_is_not_zero`, `test_receipt_with_the_same_name_but_another_admission_is_rejected`, `test_receipts_must_cover_the_registration_fee` (partial, then sum), `test_unsettled_receipt_statuses_do_not_count`. |
| **Browser verification** | Done. A test admission created with `RegFeeStatus:Waived` and fee 5000 was refused enrolment (409). Admin waiver was refused (403). Account Head waived it in the UI with a reason; after refresh it left the queue, and Admin enrolment then succeeded (200). |
| **Remaining risk** | **Admin holds every permission including `finance.write`**, so Admin can still write receipts into the Finance snapshot through `PUT /finance/state`. Closing that needs server-authored receipts only (P1). The registration fee amount is entered by Admissions, and zero means no fee; binding it to the Finance fee structure is not done. |

## Issue 7 — Ticket access control (Phase 7)

| | |
|---|---|
| **Root cause** | Every department role could read all departments' tickets (department filter was a browser dropdown) and could `PUT` the whole ticket list, editing or erasing other departments' tickets; history could be rewritten; notifications only went to IT. Department ticket updates were whole-list saves that toasted success without awaiting the server. |
| **Changed files** | `backend/app/services/ops_collections.py` (`TICKET_DEPARTMENT_ROLES`, `_scope_tickets`, `_guard_ticket_upsert`, `_merge_ticket_history`, replace/delete/list hooks, notifications), `src/Common/demoDomain/itTickets.js`, `src/Pages/ITSupportManager/SupportTickets/ViewSupportTicket.jsx` |
| **Backend behaviour** | IT Support and admins keep full helpdesk access, including whole-list save. Department roles (Housekeeping, Facilities, Stationery Store, Transport, Canteen, plus mappings for Front Office, HR and Finance) **list only their department's tickets**, **update one ticket at a time** for their own department, cannot create via upsert (raise endpoint only), cannot bulk-replace or delete (403). Requester fields, ticket number, created dates and department are immutable on update. **History is append-only.** New tickets notify the owning department as well as IT. Multi-member assignment was not added (out of scope). |
| **Frontend behaviour** | `updateTicket` saves only the edited ticket through the API and resolves `{success, message}`; the view shows an error instead of a false success. |
| **Security impact** | Cross-department ticket read/write and audit-history tampering closed. |
| **Tests added** | `backend/tests/test_ticket_access_control.py` (6): department list scoping vs IT all; own-ticket update keeps requester, department and history; cross-department update 403; bulk replace / delete / create-via-upsert refused; IT whole-list save still works; owning department notified. |
| **Browser verification** | Done. As Housekeeping the inbox showed the Housekeeping ticket and **not** the Facilities ticket, and a bulk replace returned 403. Changing the status to In Progress in the UI succeeded; after refresh the server shows In Progress with history appended (2 entries). |
| **Remaining risk** | IT Support sees every department by design (central helpdesk); confirm with the client. Academics and General tickets still have no department inbox (audit item). |

---

## Production blockers still open (not fixed in this slice)

1. Admin `finance.write` can author snapshot receipts (fee gate trusts snapshot receipts).
2. Gate pass decisions by Principal / Parent still 403 (P1-1), Goods Received Pass unreadable by Store (P1-2), TC NOC no admin override (P1-3), auditor evidence upload 403 (P1-4), audit recipient model (P1-5). See `docs/QMIS_REMAINING_WORK_MASTER_AUDIT.md`.

## Local data created during UAT (local dev database only)

Test records with `UAT` names were created in `localhost:5432/qmis_erp`: stationery requests (`REQ-ST-0004…`), test admissions with a Finance waiver and enrolment, two test tickets, and three `ATR-PA-UAT-*` records. No production system was contacted. The Vite server on port 5173 belongs to another project (`C:\karan\irul`) and was left running untouched; QMIS ran on port 5180.
