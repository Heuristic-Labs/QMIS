# QMIS – Final Regression Report

**Date:** 14 November 2026 · local only.

| Check | Command | Result |
|---|---|---|
| Full backend suite | `cd backend; python -m pytest tests/ -q -p no:cacheprovider` | **1007 passed, 35 skipped, 0 failed** (`docs/_audit_extracts/_final_regression_pytest.txt`) |
| Ticket and integration suites after the last backend edit | `pytest tests/test_ticket_access_control.py tests/test_ticket_contract_routing.py tests/test_it_tickets_self_service.py tests/test_integrations_ready.py` | **41 passed** |
| Frontend static-check suites after the last frontend edit | `pytest tests/test_*static*.py` | **129 passed** |
| Frontend Node tests | `node --test backend/scripts/_test_*.mjs` | **46 passed** (load guard, fee stats, list filtering, list pagination, global search, audit compliance) |
| Production build | `npm run build` | **PASS** (last run after the final frontend fixes) |
| Lint on coordinator-edited files | `npx eslint …` | Clean; 2 pre-existing errors in `CommonSidebar.jsx` (present at HEAD) |
| Sidebar route integrity | `node backend/scripts/_check_sidebar_routes.mjs` | 29 roles, 1,435 routes, **0 problems** |
| Export inventory | `node backend/scripts/_export_inventory.mjs` | 219 export buttons classified; no demo-constant rows |
| Browser UAT | see `QMIS_BROWSER_UAT_EVIDENCE.md` | **55 / 55** |

The 35 skipped tests are PostgreSQL-only migration tests; no PostgreSQL test server ran.

## Test growth

The suite grew from 858 (start of this pass) to 1007. New test files:

| Area | Test file |
|---|---|
| Timetables and allocation | `test_timetable_allocation_extended.py` |
| Exams, report cards, analytics | `test_exams_reportcards_analytics.py` |
| Attendance | `test_attendance_sync.py` |
| Audit module | `test_audit_module_workflows.py` |
| Gate passes | `test_gate_pass_approvals.py` |
| TC override | `test_tc_clearance_override.py` |
| Tickets | `test_ticket_contract_routing.py` |
| Stock receiving | `test_stock_receiving_reconciliation.py` |
| Library | `test_library_issue_limits.py` |
| Staff relieving | `test_staff_relieving_selfservice.py` |
| Lost & Found, transport, JD inbox | `test_ops_lostfound_transport_receive.py` |
| Communication | `test_communication_groups.py` |
| File uploads | `test_file_fields_uploads.py` |

## Existing tests changed (no assertion loosened)

| Test | Change |
|---|---|
| `test_frontend_fixes_static.py` | Sidebar checks now evaluate the rendered menus with Node, because menus are built by shared helpers. Each check is per role. |
| `test_pro_frontend_static.py` | The PRO segment-match guard is checked in the shared resolver, and must come after `/process-auditor`. |
| `test_coordinator_portal_apis.py` | The coordinator gets a Grades 1–8 band before creating an exam, as the #59 rule requires. |
| `test_stationery_gate_workflows.py` | The goods-receipt test goes through the real Store → JD → Finance purchase chain instead of a list-save bypass. Assertions unchanged. |

## P0 protections re-checked

Covered by the browser suites and P0 tests, all passing:
- ATR never overwritten by demo data
- Register error states shown instead of a fake save
- No demo finance rows or exports
- Store request ownership, approval and issue rules
- Server request numbers under concurrency
- Enrolment fee gate
- Admin cannot forge receipts
- Fee waivers only by Finance with a reason
- Ticket department isolation and append-only history
- Payment stub not available in production
