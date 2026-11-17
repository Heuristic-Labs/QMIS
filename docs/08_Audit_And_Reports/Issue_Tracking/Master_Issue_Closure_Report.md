# QMIS – Master Issue Closure Report

**Date:** 14 November 2026
**Branch:** `main` @ `02589d4`, plus uncommitted local changes. Nothing was committed, pushed, merged or deployed. Stash `wip-before-heuristic-main-ff` is intact. Only the local development database was used.
**Per-issue detail:** `QMIS_43_ISSUE_IMPLEMENTATION_MATRIX.md`.

## 1. Outcome

| | Count |
|---|---:|
| Issue items | **43** |
| Browser UAT verified | **6** |
| Automated test verified | **30** |
| Implemented, not separately verified | **3** |
| In progress (partially implemented) | **4** |
| Blocked (whole item) | **0** — 3 sub-parts blocked on client decisions |

**Verification:**

| Check | Result |
|---|---|
| Backend suite | **1007 passed, 35 skipped, 0 failed** (was 858 before this work) |
| Frontend Node tests | **46 passed** |
| Frontend static-check suites (after the last frontend edit) | **129 passed** |
| `npm run build` | **PASS** |
| Browser UAT | **55 / 55** across 7 suites |
| Sidebar route check | 29 roles, 1,435 routes, 0 broken or duplicate links |

## 2. How the work was done

1. Re-scored every item against the source code. The 13 Nov master audit supersedes several earlier "VERIFIED FIXED" claims.
2. Seven parallel workstreams ran on disjoint files:
   - gate pass and hostel approvals
   - TC clearance override
   - support tickets
   - timetables, allocation and extended class
   - exams, report cards and analytics
   - attendance
   - the audit module
3. A second wave handled:
   - operations (Lost & Found, transport sync, JD inbox, procurement)
   - file uploads
   - communication
   - list search, filters and pagination
4. Shared files (permission matrix, routes, sidebar, ops collections) were changed only by the coordinator. Every workstream result was reviewed, integrated and re-tested.
5. The full backend suite and build ran after integration. Browser UAT then ran against the local API (integrations stubbed) and Vite on port 5180.

## 3. Defects found during verification (beyond the brief)

| Found by | Defect | Fix |
|---|---|---|
| Browser UAT | The ticket view page reset a status the user had just chosen when the server load landed; Save then stored the old value. | Form renders only after the server load (`ViewSupportTicket.jsx`). |
| Integrated test run | Sidebar consolidation broke literal-string static tests; the PRO segment-match check moved. | Tests now evaluate the rendered menus; the resolver is tested. |
| Integrated test run | Coordinator exam create returned 403 after the grade-band rule. | Rule kept; test setup gives the coordinator a band. |
| Route checker | The catch-all `path="*"` made every link look valid. | Wildcard routes ignored; helper-generated routes expanded. |
| Workstreams | Coordinators could delete timetables by saving a list without the row. Store could self-approve purchase orders. A Process save could delete Quality components. Teachers saw every change request. Evidence downloads crossed audit streams. | All closed and tested. |

## 4. Blocked on client decisions

1. **Escalation targets for operational roles.** Housekeeping, Maintenance, Canteen, IT, Store, Transport, HR, Finance, the auditors, File Room, CCTV and the Driver have no escalation rule in the backend, so "Report Issue / Escalation" is not offered to them.
2. **Task assignment for operational roles** (#51). Decide who assigns tasks to Canteen, IT, HR, File Room and CCTV, and whether the assigner must verify completion.
3. **Grading** (#6b). Confirm the grade bands and the 33% pass mark (taken from the frontend `gradeRules.js`), the term → exam-type mapping, and whether an absent paper counts as zero.

Other client confirmations:
- Leave for operational managers goes Director → HR (the backend default); should it go to the Joint Director instead?
- The first Parent or Principal decision on a hostel pass is final.
- Admin and Director can delete timetables.
- Teachers can't edit extended classes created by the Principal.

## 5. Remaining risks

| Risk | Area | Severity |
|---|---|---|
| Record-level global search not built; ~20 sample-data list screens remain inert. | #38a | Medium |
| Academic and front-office file fields still store file names; attachments can't be deleted. | #42 | Medium |
| Delete buttons not re-inventoried page by page; Super Admin delete-request path not built. | #34 | Medium |
| Two teachers sharing a section can delete each other's CA/RCT records. | #58a | Medium |
| Housekeeping and Canteen "Add Request" forms don't save, so only IT requests reach the JD inbox. | Ops | Medium |
| A Transport Manager can create a new approval record already marked Approved through a list save. | Ops | Medium |
| Instalments, transactions and payment links still editable through Finance saves (no receipt is created and the fee gate is unaffected). | Finance (P0 carry-over) | Medium |
| Observation numbers still allocated in the browser (cross-audit overwrite is blocked); execute-audit "Assign To" is free text. | Audit | Low |
| Attendance scheduler runs in every API worker when enabled; no eSSL connector. | #1 | Low |
| Communication directory exposes staff emails to parents and students; groups can't be edited. | #22 | Low |
| Exports opened with openpyxl and pypdf only, not desktop Excel or Acrobat. | #40a | Low |

## 6. Database changes (local schema only)

- `0025_attendance_sync_source`: attendance `source`, `source_ref`.
- `0026_communication_groups`: conversation `is_group`, `title`, `created_by_id`.

Both are additive, with a single alembic head; startup helpers add the columns when they are missing. New JSON collections use the existing tables: `stationery-request-sequence`, `fee-receipt-ledger`, `payment-intent`, Lost & Found, and others. No production data was touched.
