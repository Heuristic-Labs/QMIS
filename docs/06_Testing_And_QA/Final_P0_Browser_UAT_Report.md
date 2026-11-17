# QMIS – Final P0 Browser UAT Report

**Date:** 14 November 2026

**Environment:**
- QMIS frontend on `http://127.0.0.1:5180`. Port 5173 belongs to a different project and was not used.
- Local API on `http://127.0.0.1:8000` with `INTEGRATIONS_MODE=stub`, so no real email, WhatsApp or payment calls.
- Local PostgreSQL database.
- Headless Chromium through Playwright, driving the real UI (logins, clicks, typing, downloads, refreshes).
- Results were checked against the server API.

**Rule followed:** a workflow is reported as browser-verified only if it was completed in the browser. Anything checked only through the API is labelled that way.

---

## 1. Results at a glance

| Suite | Script | Result |
|---|---|---|
| ATR execution-screen save, Process + Quality (Task 2) | `docs/_audit_extracts/_final_p0_atr_execute_uat.py` | **14/14** |
| Real Excel / PDF exports and role checks (Task 3) | `docs/_audit_extracts/_final_p0_export_uat.py` | **10/10** |
| Store request concurrency (Task 4) | `docs/_audit_extracts/_final_p0_store_concurrency_uat.py` | **7/7** (run twice); 4/7 before the fix |
| Receipt source and protection (Task 1) | `docs/_audit_extracts/_final_p0_receipt_browser_uat.py` | **4/4** |
| Earlier P0 workflows, re-run | `docs/_audit_extracts/_p0_browser_uat.py` | **9/9** |
| ATR loading scenarios, re-run | `docs/_audit_extracts/_p0_atr_browser_uat.py` | **4/4** |
| **Total** | | **48/48** |

The result JSON files are next to each script (`*_results.json`). The exported files are in `docs/_audit_extracts/_final_p0_exports/` and the screenshots in `docs/_audit_extracts/_final_p0_screens/`.

---

## 2. Task 2 – ATR execution-screen save

**Flow (run for both auditors):**
1. Through the API, add a test audit to *My Audits* and two **sentinel ATRs**: unrelated records that must not change.
2. Sign in, open **My Audits**, use the row menu and click **Start Audit**.
3. Answer non-compliant: "No" for Process, 1 star for Quality.
4. Fill title, description, assignee and CAPA deadline, then click **Save Observation**.
5. Edit the description and click **Save Observation** again.
6. Click **Submit Observation**, which creates the ATR/CAPA.
7. Refresh, and compare every pre-existing ATR on the server field by field.

### First run: 3/7 for Process; Quality could not start

**Defects found and fixed:**

| Defect | Cause | Fix |
|---|---|---|
| **The edited description was lost.** The second save stored the first text, and the refresh showed it. | When a save finished, the screen replaced the form with the copy it had sent, wiping edits typed in the meantime. | The form is only replaced if nothing changed since the save started. Applied to both auditors' `ExecuteAudit.jsx`. |
| **The observation never reached the observations register.** No write was sent; the console showed "save was blocked". | The execution screen never loaded the register, so the load guard blocked the write. Before the guard, this write would have replaced the whole register with one record. | The register now loads with the draft and the ATRs. `upsertObservation` refuses to write until it has loaded, and the screen shows an error if a write is blocked. |
| **The submit updated another audit's ATR** (`ATR-PA-2026-1794640687`) instead of creating a new one. | Observation numbers came from a per-browser counter starting at 151. Every new browser or sign-in produced `OBS-2026-00152`, and the ATR save matches by observation number. | New numbers skip every number already used in the register, the ATRs and the draft. Register and CAPA saves now refuse a record that belongs to a different audit. |
| **The Quality Auditor's My Audits list was empty** on a direct load or refresh. | The page relied on the Dashboard to load its data and never re-rendered after its own background load. | Both auditors' My Audits pages now load from the server on open and then render. |

The comparison also showed that saving the whole ATR list makes the server re-stamp `_createdAt` and `_updatedAt` on every row. Business fields were unchanged. This is recorded as a minor audit-trail risk below.

### Final run: 14/14

| Check | Process Auditor | Quality Auditor |
|---|---|---|
| Opened from My Audits → Start Audit | PASS | PASS |
| Observation saved, then updated (both saves returned 200; server has the updated text) | PASS (`OBS-2026-00153`) | PASS (`OBS-2026-00152`) |
| Observation in the register; earlier observations kept | PASS (kept `OBS-2026-00152`, `OBS-PA-LIVE-1`) | PASS (kept 8 earlier observations) |
| Submit created exactly one new ATR, with no error message | PASS (`ATR-PA-2026-1794640688`) | PASS (`ATR-QA-2026-003`) |
| After refresh the saved title and updated description are shown | PASS | PASS |
| No existing ATR overwritten | PASS (12/12 unchanged, sentinels intact) | PASS (8/8 unchanged, sentinels intact) |
| No failed writes | PASS | PASS |

The Process Auditor skipped `00152` because the server already had it. Process and Quality keep separate registers, so the Quality Auditor correctly started at `00152`.

Screenshots after refresh:
- `_final_p0_screens/atr_execute_process_after_refresh.png`
- `_final_p0_screens/atr_execute_quality_after_refresh.png`

---

## 3. Task 3 – Export verification

Signed in as Account Head. Each export used the real **Export Register** or **Export Report** button and the export dialog.

**How the files were checked:**
- **Excel:** the downloaded `.xlsx` was opened with **openpyxl**, a strict Office Open XML reader.
- **PDF:** the app's PDF export opens a print-ready page and calls the print dialog. That page was saved with Chromium print-to-PDF, the same engine as "Save as PDF", and opened with **pypdf**.

| Check | Result | Evidence |
|---|---|---|
| Receipts Excel opens with the exact columns: Receipt No, Payment Date, Student, Admission No, Class, Fee Heads, Amount, Payment Mode, **Recorded By**, Status | PASS | `receipt-management.xlsx`, sheet "Export" |
| Receipts Excel values match the server | PASS | Set of receipt numbers equal to the server's (5 of 5 on the first run). The test receipt row shows ₹1,200, CASH, "Finance desk · accounthead@qmis.edu" and the admission number. |
| No demo rows in receipts | PASS | No `REC-2026-000101`. Every exported receipt exists on the server. |
| Receipts PDF opens with columns and values | PASS | `receipt-management.pdf`: 1 page, all headers and every server receipt number present |
| Defaulters Excel columns | PASS | Student, Admission No, Class, Due Since, Days Overdue, Outstanding, Fee Heads, Severity, Status |
| Defaulters Excel values match the server | PASS | Test student: ₹2,500 outstanding, due since 2026-10-01, 44 days overdue, Transport Fee. Every exported student exists on the server. |
| Defaulters PDF opens with columns and values | PASS | `fee-defaulters.pdf`: 2 pages |
| Teacher cannot load or export Finance data | PASS | API returns 403. The browser sends the teacher to `/teacher/dashboard`. |
| Sample-only page refuses export | PASS | Admin → Transport → Route Details: the reason is shown, Export is disabled, nothing downloads |
| Admin cannot record a payment | PASS | `collect-payment` returns 403 (API) |

Note: "Demo Child Sharma" (`ADM-DEMO-001`) in the receipts is a real row in the local database, not frontend demo data.

---

## 4. Task 4 – Store request concurrency

Five department managers were used: Housekeeping, Maintenance, Transport, IT Support and Canteen. Simultaneous submissions were released together with a thread barrier against the running API and PostgreSQL.

| Check | Before the fix | After the fix (two runs) |
|---|---|---|
| 30 simultaneous submissions (6 per department) all succeed with unique numbers | **FAIL**: 23 created, **7 refused with 409** "Could not allocate a request number" | PASS: 30/30 created, 30 unique consecutive numbers (`REQ-ST-0038`–`0067`, then `0074`–`0103`) |
| Department taken from the login, not the request (each request claimed "Finance") | PASS | PASS |
| Same request fired 3 times at once per department creates one request | **FAIL**: IT Support and Housekeeping got 3 requests each | PASS: one request per department |
| Browser double click on **Request from Store** (Housekeeping) creates one request | PASS (1 request sent) | PASS (1 request sent, `REQ-ST-0073`) |
| After refresh, Housekeeping sees all 6 of its own requests and none from other departments | PASS | PASS |
| Server keeps everything; Store's list has all of them | FAIL (33 of 36 expected) | PASS (36/36) |
| Each department's API list contains only its own department | PASS | PASS |

The before-fix results are saved in `_final_p0_store_concurrency_before_fix.json`.

**Fix:**
- **Server:** a per-campus row-locked counter, with the duplicate check repeated after the lock is taken.
- **Browser:** the submit guard in `RequestProductFromStore.jsx`.

---

## 5. Task 1 – Receipt protection in the browser

| Check | Result |
|---|---|
| Fee Collection → search student → tick instalment → **Pay / Collect** → **Confirm Collection** returns 200; the message reads "Collected ₹750. Receipt REC-0011" | PASS |
| The server receipt carries `receiptSource`: channel `desk_collection`, `verifiedBy: server`, `accounthead@qmis.edu`, role `accounthead` | PASS |
| Receipt Management shows "Finance desk · accounthead@qmis.edu" before and after a refresh | PASS (screenshot `receipt_recorded_by_after_refresh.png`) |
| Admin saving Finance data with a forged "Registration Fee ₹5,000" receipt gets 403 `receipt_server_only`; receipts unchanged (API on the live local stack) | PASS |

The API log for this session shows every Finance save from the browser (`PUT /finance/state`) returned 200. The full-snapshot save from the Finance screens still works now that receipts are locked.

**UI finding, not fixed (outside P0 scope):** after a collection, the receipt preview drawer's **Close** button sits under the fixed app header (drawer `z-50`, header `z-200`), so it can't be clicked. Users can close the drawer by clicking the dimmed area.

---

## 6. Earlier P0 suites, re-run after these changes

- `_p0_browser_uat.py`: **9/9**
  - Store request flow and its persistence
  - Maintenance isolation
  - Approval required before issue
  - ATR opened cold with nothing overwritten
  - Live-only fee tabs
  - Finance waiver unlocks enrolment
  - Ticket isolation
  - Register error state
  - Sample-page export disabled
- `_p0_atr_browser_uat.py`: **4/4** (existing, slow, failed and refreshed loads)

---

## 7. Not verified in a browser

- Excel and PDF files were opened with openpyxl and pypdf, not in desktop Excel or Acrobat. The PDF was produced by print-to-PDF, not through the browser's print dialog.
- Live Razorpay checkout. The gateway order and signature checks were exercised in the backend tests only, with demo secrets.
- The parent portal paying through the gateway (covered by backend tests only).
- Multiple API processes or servers (one local API process was used).
