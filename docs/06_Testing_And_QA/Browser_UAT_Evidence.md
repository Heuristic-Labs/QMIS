# QMIS – Browser UAT Evidence

**Date:** 14 November 2026.

**Setup:**
- Headless Chromium (Playwright) against QMIS Vite on `http://127.0.0.1:5180`.
- Local API on `:8000` with `INTEGRATIONS_MODE=stub`, so no real email, SMS or payments.
- Local PostgreSQL.

Every check logs in as a real seeded role, clicks through the UI, then reads the server through the API. Where stated, it also refreshes the page and tries the action as a role that should be refused.

## Results

| Suite | Script | Result |
|---|---|---|
| 43-issue workflows (this pass) | `docs/_audit_extracts/_final_43_browser_uat.py` | **7 / 7** |
| P0 workflows (re-run) | `_p0_browser_uat.py` | **9 / 9** (after the ticket fix) |
| ATR execution-screen save | `_final_p0_atr_execute_uat.py` | **14 / 14** |
| ATR loading states | `_p0_atr_browser_uat.py` | **4 / 4** |
| Receipt source and protection | `_final_p0_receipt_browser_uat.py` | **4 / 4** |
| Real Excel/PDF exports | `_final_p0_export_uat.py` | **10 / 10** |
| Store concurrency | `_final_p0_store_concurrency_uat.py` | **7 / 7** |
| **Total** | | **55 / 55 browser checks** |

## 43-issue workflows (`_final_43_browser_uat_results.json`, screenshots in `_final_43_screens/`)

| Check | What happened in the browser | Server afterwards | Denied path |
|---|---|---|---|
| **#47a** Principal gate pass | PRM created a pass (API) that claimed status "Approved". Principal opened Student Gate Pass Approvals and clicked **Approve**, then refreshed. | Created as **Pending** (Approved claim ignored), then **Approved** with `decidedByEmail` = principal. Row gone from the queue after refresh. | Teacher decision → **403** |
| **#54** Lost & Found | PRM clicked **Record Found Item**, filled the form, saved, refreshed, clicked **Claim**, filled the claim and saved. Principal opened the register. | `LF-2026-0003` **Claimed**, 2 history entries. Principal sees it, with no Record button. | Teacher create → **403** |
| **#62a** Library | Librarian issued book 1 to a student through Issue Book, then tried book 2 for the same student. | One loan; the book's available count dropped by 1. The second attempt showed "Student borrowing limit is 1. … already has 1 open loan(s)." | Limit enforced by the server |
| **Staff relieving** | Teacher submitted a relieving application and refreshed. | First run: `EXT-003` visible after refresh and in HR Exit Formalities. Re-run: the second application was refused with the server message (no fake success). | Duplicate open application → 409 |
| **#38a / #33** Search and common modules | Store Manager typed "leave" in the header search → "My Leave Requests" → Enter. Typed "approval mark" → "No pages match". Opened Communication, Calendar, Notifications and My Leave. | Navigated to `/stationery-store-manager/leave-request/my-requests`; all four pages rendered. | Pages outside the role's menu never appear in results |
| **Audit receiving** | Process Auditor assigned an observation to Housekeeping (API). Housekeeping opened **Audit Observations**. | Observation visible to Housekeeping. | Store inbox doesn't contain it; Teacher → **403** |
| **Section 8 pagination** | PRM opened the Front Office gate pass list. | Footer "Showing 1 to 6 of 6 entries" from the shared pagination component. | – |

## Issue found and fixed during UAT

P0 check 7 failed at first: a Housekeeping status change to **In Progress** was saved as **Raised**. The ticket history recorded "Status Open → Raised". The capture showed that the ticket view rendered a cached copy, and the late server load then reset the user's selection.

After the fix (`ViewSupportTicket.jsx` waits for the server load), the check passed: the server status is In Progress and a bulk replace returns 403.

Separately, P0 check 8 was re-targeted. Front Office is now authorised for Lost & Found (#54), so its refusal state no longer occurs there. The "server refuses → error shown, Add disabled, nothing saved locally" behaviour is now verified by forcing a 403 on the Housekeeping Duty Allotment register.

One run of the 43-issue suite timed out on the search check while the production build ran at the same time. The immediate re-run passed 7/7.

## Not verified in a browser (automated tests only)

- #1 attendance sync
- #2/#59 exam flow
- #3a/#4/#5/#56 timetables
- #6b report cards
- #11/#12/#13/#17/#19–#21/#24 audit forms
- #22 group chat
- #42 attachments
- #45 hostel parent decision
- #46 TC override panel
- #49 partial receiving UI
- Transport sync
- JD department-request inbox
- Procurement chain
