# QMIS – Final P0 Release Readiness

**Date:** 14 November 2026
**State:** All P0 work is implemented and verified **locally**. Nothing is committed, pushed, merged or deployed. HEAD is still `02589d4`, and the stash `stash@{0}: wip-before-heuristic-main-ff` is preserved.

**Recommendation:** ready for **code review and a staging deployment**. Do **not** deploy to production until the production checklist in section 4 is complete.

---

## 1. P0 status

| P0 item | Status | Evidence |
|---|---|---|
| Test integrity (finance env leak, loosened asserts) | Done (earlier round) | `QMIS_P0_STABILISATION_IMPLEMENTATION_REPORT.md` |
| ATR data-loss protection | Done; execution-screen save now browser-verified | 4/4 loading scenarios + 14/14 execution-screen checks |
| Silent "saved locally" fallbacks removed | Done (earlier round) | `QMIS_REGISTER_FALLBACK_INVENTORY.md` |
| Finance demo data and demo exports | Done; real Excel and PDF files verified | 10/10 export checks |
| Store request security | Done; concurrency defects found and fixed | 7/7 (two runs), plus 11 backend tests and a new counter test |
| Enrolment fee-gate loopholes | Done (earlier round) | `test_enroll_fee_gate.py` |
| **Unauthorised receipt creation (Admin and others)** | **Done** | `QMIS_FINAL_P0_FINANCIAL_SECURITY_REPORT.md`, 13 new tests, 4/4 browser checks |
| Ticket access control | Done (earlier round) | `test_ticket_access_control.py` |

### Defects found and fixed in this round

**Financial**
1. Finance saves (`PUT /finance/state`, `PUT /finance/receipts`) could create, change or delete receipts. That was open to any `finance.write` holder, including Admin.
2. Admin, Super Admin and Managing Director could record desk payments.
3. A portal "paid by UPI" claim produced a settled receipt with no gateway check.
4. Gateway confirm trusted the editable payment link and did not bind the Razorpay order to the link.
5. Webhooks did not check the captured amount.
6. A reset could delete every receipt.
7. Receipt numbers could repeat after a counter reset.
8. Bounced cheques still counted as paid for the fee gate.

**Audit**

9. An edit typed during a save was overwritten when the save finished.
10. The execution screen never loaded the observations register, so register writes were blocked silently.
11. Duplicate observation numbers across browsers made a submit overwrite another audit's ATR.
12. My Audits could show an empty list on a direct load or refresh.

**Store**

13. Simultaneous submissions were refused with 409.
14. A double submit created duplicate requests.

---

## 2. Verification results (all rerun in this round)

| Check | Result |
|---|---|
| Focused suites: finance, finance actions, fee gate, integrations, demo, end-to-end, fee reminders, admissions | 81 passed (with `test_receipt_integrity.py`) |
| Store suites: `test_stationery_request_security.py`, `test_stationery_gate_workflows.py` | 19 passed |
| **Full backend suite** | **858 passed, 35 skipped, 0 failed** (was 844), in `docs/_audit_extracts/_final_p0_full_pytest.txt` |
| Frontend Node unit tests (load guard, fee stats including "Recorded By", list filtering) | 20 passed |
| `npm run build` | PASS |
| Lint on edited files | No errors |
| **Browser UAT** | **48/48** (details in `QMIS_FINAL_P0_BROWSER_UAT_REPORT.md`) |

---

## 3. What changes for users

| Who | Change |
|---|---|
| Account Head / Finance desk | Receipts show **Recorded By**. Older receipts show "Earlier record". Finance data that holds receipts can no longer be reset. |
| Admin, Super Admin, Managing Director | Can no longer record desk payments or clear cheques (403). All other Admin access is unchanged. |
| Admissions | Enrolment needs a receipt issued by the server, a Finance waiver, or a zero fee. Receipts issued before this release do not count, so Finance waives those with a reason. |
| Parents / students | No change: the portal already pays through the gateway. The unused `pay-my-fees` route now refuses. |
| Process / Quality Auditors | My Audits always loads. Observations reach the register. Edits made during a save are kept. Observation numbers no longer collide. |
| Department managers | Store requests no longer fail under load and are never duplicated. |

---

## 4. Production checklist (blockers)

1. **Code review and commit** of the uncommitted P0 changes. The working tree also holds older uncommitted work, so the P0 changes should be split into reviewable commits. The audit extracts under `docs/_audit_extracts/` and the test uploads under `backend/uploads/` should not be committed.
2. **Staging run** of the same browser suites against a staging copy of production data. Exported files should also be opened in desktop Excel and Acrobat there.
3. **Live Razorpay sandbox test:** order → checkout → signature confirm → receipt, the webhook, and the amount-mismatch refusal. Live payment was not exercised locally.
4. **Before switching over, Finance should check:**
   - any pending admissions whose only proof of payment is a receipt issued before this release (handle with a Registration Fee Waiver, quoting the old receipt number);
   - any payment links still open (they must be recreated after the release).
5. **Role decisions to confirm with the school:**
   - Super Admin and Managing Director are excluded from desk collection;
   - IT Support sees all departments' tickets.
6. **Production settings** stay as they are: `INTEGRATIONS_MODE` not `demo`, `PAYMENT_PROVIDER=razorpay`, and the Razorpay keys and webhook secret set. Stub receipts are trusted only in development.
7. **No database migration is needed.** The new data uses existing tables (`finance_records`: `fee-receipt-ledger`, `payment-intent`; `ops_records`: `stationery-request-sequence`).

---

## 5. Remaining risks (not blockers for staging)

| Risk | Impact | Suggested follow-up |
|---|---|---|
| Instalments, transactions, payment links and concessions are still saved as part of the editable Finance snapshot (`finance.write`, including Admin) | Balances on Finance screens can be edited, but no receipt is created and the fee gate is unaffected | P1: move those writes to server actions and lock the rest of the snapshot |
| Observation numbers are still allocated in the browser | Two auditors pressing Save at the same instant could get the same number. The cross-audit guard then blocks the overwrite and shows an error rather than losing data. | P1: allocate observation numbers on the server |
| Saving a whole campus-audit list re-stamps `_createdAt` on every row | Bookkeeping timestamps only; business fields are unchanged | P1: keep `_createdAt` on replace, or move ATRs to item upserts |
| Receipt preview drawer Close button sits under the app header | It can't be clicked; users close by clicking the dimmed area | UI fix (raise the drawer's z-index) |
| Concurrency tested with a single API process | The row lock is database-level, so multiple processes are covered by design but untested | Repeat the concurrency script on staging |
| Remaining P1 items from the master audit (gate-pass approvals, Goods Received Pass, TC NOC override, auditor uploads, audit recipient model) | Unchanged | Next phase |

---

## 6. Local test data created

All of it is in the local database only, under names containing **UAT**:
- receipts `REC-0006` to `REC-0011` and their test students
- test audits `AUD-PR-UAT-EXEC-*` and `AUD-QU-UAT-EXEC-*`, with their observations and ATRs
- sentinel ATRs (`ATR-*-SENTINEL-*`)
- Store requests up to `REQ-ST-0110`

Exported files are in `docs/_audit_extracts/_final_p0_exports/`.
