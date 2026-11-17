# QMIS – Final P0 Financial Security Report

**Date:** 14 November 2026
**Scope:** Unauthorised receipt creation and the admission registration-fee gate (Task 1). Store request concurrency (Task 4) is included because it turned out to be a data-integrity defect.
**Environment:** Local development only (local API on `127.0.0.1:8000`, local PostgreSQL, integrations forced to `stub`). Nothing was committed, pushed, merged or deployed. No production data was touched.

---

## 1. Summary

The previous report left one open financial risk: Admin could author a receipt that clears the enrolment fee gate. The audit found the hole was wider than Admin:

| Path | Before | After |
|---|---|---|
| `PUT /finance/state` and `PUT /finance/receipts` (any `finance.write` holder: Admin, Super Admin, Managing Director, Account Head, Finance Manager) | Whatever `receipts` list the client sent was saved, and the fee gate read it | Saves can no longer add, change or remove a receipt. Only reprint fields may change. A new receipt is refused with **403 `receipt_server_only`**. |
| `POST /finance/actions/collect-payment` and `settle-cheque` | Any `finance.collect` / `finance.write` holder, so Admin too | **Finance desk roles only** (Account Head, Finance Manager, Finance Assistant, Account Assistant). Admin, Super Admin and Managing Director get 403. |
| `POST /finance/actions/pay-my-fees` (parent / student) | Recorded a settled UPI receipt from the portal's word alone, with no gateway check | **Refused with 403 `gateway_required`.** The portal already pays through the gateway; this route was used only by a test. |
| `POST /finance/actions/gateway-confirm` | Trusted the amount, instalments and status of the payment link in the editable snapshot, and did not check that the Razorpay order matched the link | Uses a **server-side payment intent** recorded when the order is created. A mismatched order gets **400 `order_mismatch`**. A link the server never created gets **409 `unknown_payment_intent`**. A settled intent cannot be settled again. |
| Razorpay webhook | Settled any snapshot link with a matching order ID | Resolves the **server intent** first. A captured amount that differs from the intent gets **409 `amount_mismatch`**. A paid intent is skipped. |
| `POST /finance/state/reset` | Deleted the snapshot, including every receipt | **Refused with 409 `receipts_present`** once any receipt exists. |
| Enrolment fee gate | Read receipts from the editable snapshot | Reads only the **server receipt ledger** (`fee-receipt-ledger`), and only entries with a trusted server source. |

The Registration Fee Waivers workflow (Account Head page and `POST /admissions/{id}/fee-waiver`) is unchanged and still clears the gate. Waivers are stored separately (`admission-fee-waiver`) and never create a payment receipt.

---

## 2. Audit findings

### 2.1 Every path that can create or change a Finance receipt

| Layer | Path | Creates a receipt? | Notes |
|---|---|---|---|
| API | `PUT /api/v1/finance/state` → `finance.save_state` | Yes, before this change | Whole-snapshot save from the Finance screens |
| API | `PUT /api/v1/finance/{collection}` → `replace_collection` → `save_state` | Yes, before this change | `PUT /finance/receipts` replaced the receipt list |
| API | `POST /finance/actions/collect-payment` → `_apply_collection` | Yes | Desk cash / UPI / card / cheque |
| API | `POST /finance/actions/pay-my-fees` → `collect_payment` | Yes, before this change | Portal "paid" claim with no verification |
| API | `POST /finance/actions/gateway-confirm` → `_settle_gateway_link` → `_apply_collection` | Yes | Razorpay signature, provider sync, or development stub |
| API | `POST /api/v1/webhooks/razorpay` → `apply_razorpay_webhook` → `_settle_gateway_link` | Yes | Signed webhook; writes the snapshot row directly |
| API | `POST /finance/actions/settle-cheque` | Changes status (Held → Issued) | Cheque clearance |
| API | `POST /finance/actions/send-receipt` | Changes delivery fields only | Email / WhatsApp status |
| API | `POST /finance/state/reset` | Deletes all receipts | Not used by the frontend |
| Model | `finance_records` row `snapshot/current`, JSON `receipts` | Storage | Editable by `finance.write` saves |
| Frontend | `FinanceContext.collectFeePayment` | API mode calls `collect-payment` (or `pay-my-fees` for portal roles) | Local mode builds receipts in the browser (offline demo only) |
| Frontend | `FinanceContext.reprintReceipt` | Changes reprint fields | Sent through the snapshot save |
| Frontend | `FinanceContext.issueActivityFeeReceipt` | Built a full "Issued" cash receipt in the browser | No page uses it; now refused in API mode |
| Frontend | `FinanceContext.settleCheque` | API mode calls `settle-cheque` | |

### 2.2 How Admin got Finance write permission

`backend/app/permissions/matrix.py` gives Admin, Super Admin and Managing Director every permission code (`_ADMIN = ALL_PERMISSION_CODES`). That includes `finance.write` and `finance.collect`. Admin's permissions were **not** reduced. Instead, the receipt-creating actions now check the **role code**, the same way the registration-fee waiver already did (`FEE_WAIVER_ROLES`).

### 2.3 Additional defects found while testing

- **Duplicate receipt numbers.** The receipt counter (`sequence.rec`) lives in the editable snapshot. A save that reset it made the server issue an existing receipt number again. Found because a test's snapshot reset produced `REC-0002` four times.
- **Bounced cheques kept counting.** Clearing a cheque and then marking it bounced left the receipt "Issued".
- **Gateway order not bound to the link.** A real signature for a cheap order could settle a different, larger link.

---

## 3. Implementation

### 3.1 Backend

**`backend/app/services/finance.py`**
- `RECEIPT_LEDGER_COLLECTION = "fee-receipt-ledger"`, `_CLIENT_RECEIPT_FIELDS` (reprint fields only), `RECEIPT_SERVER_ONLY_MESSAGE`.
- `save_state(..., server_authored=False)`. A client save keeps every stored receipt in order. An existing receipt may only get its reprint fields updated. An unknown receipt ID returns 403 `receipt_server_only`. Receipts left out of the save are kept, so a stale browser tab cannot delete them.
- `reset_state` refuses with 409 `receipts_present` when the snapshot holds receipts.

**`backend/app/services/finance_actions.py`**
- `DESK_COLLECTOR_ROLES = {accounthead, financemanager, finance_assistant, accountassistant}` and `_require_desk_collector`, used by `collect_payment` and `settle_cheque`.
- `_receipt_source(...)` stamps every server receipt with `receiptSource`. The stamp records the channel (`desk_collection` / `online_gateway`), `verifiedBy: "server"`, and who recorded it (user ID, email, role) and when. Gateway receipts also carry the gateway, `confirmedVia`, provider payment and order IDs, and the payment reference.
- `_record_receipt_ledger` writes the server-only ledger row in the same transaction as the snapshot, plus a `FEE_RECEIPT_ISSUED` audit-log entry (channel, amount, status, student, recorded by).
- `_set_ledger_status` keeps the ledger in step with cheques (Issued / Held / Bounced / Cancelled) and appends a `statusHistory` entry.
- `create_gateway_intent` records the server intent (`payment-intent`: amount, student, instalments, order ID, creator) and skips any reference already in use.
- `confirm_gateway_payment` and `apply_razorpay_webhook` take amount, instalments, student and order ID from the intent. They then check the order ID and the captured amount, and mark the intent paid.
- `pay_my_fees` refuses with 403 `gateway_required`.
- `_apply_collection` never reuses a receipt number already present and adds `admissionNo` to the receipt.

**`backend/app/services/admissions.py`**
- `_has_verified_admission_fee_receipt` reads only `fee-receipt-ledger` and matches on admission number or student identifier. A matching name is not enough.
- Only settled statuses count, the fee head must be admission or registration, and the total must cover the fee.
- `_trusted_receipt_source` accepts desk and gateway receipts verified by the server. Stub-confirmed gateway receipts count only in development or demo mode.

**`backend/app/services/stationery_workflow.py`** (Task 4)
- `_lock_request_sequence` takes a `SELECT … FOR UPDATE` lock on a per-campus counter row (`stationery-request-sequence`, which has no API route). Request numbering and the `clientRequestId` duplicate check now run one at a time per campus.
- The duplicate check is repeated after the lock is taken. The `IntegrityError` retry stays as a fallback.

### 3.2 Frontend

- `FinanceContext.jsx`: `issueActivityFeeReceipt` is refused in API mode.
- `feeLiveStats.js` and `ReceiptManagementTab.jsx`: new **Recorded By** column on screen and in exports, e.g. "Finance desk · accounthead@qmis.edu" or "Online payment · …". Receipts issued before this change show "Earlier record".
- `RequestProductFromStore.jsx`: a guard ignores a second submit while the first is still being sent.

### 3.3 No schema migration

The new data uses existing tables, under new collection names:
- `finance_records`: `fee-receipt-ledger` and `payment-intent`
- `ops_records`: `stationery-request-sequence`

Existing receipts are not modified or deleted.

---

## 4. Security impact

- Admin and every other `finance.write` holder can no longer create, inflate, re-own or delete a receipt through Finance saves. The fee gate does not read those saves anyway.
- A settled payment receipt can only come from:
  - Finance desk collection by a desk role, or
  - a gateway payment confirmed by a valid signature, provider check or signed webhook, bound to an intent the server created.
- Typing "Paid", "Waived" or "Free" on the admission form, or into Finance data, cannot clear the gate. The earlier `fees_group` and text-amount protections still apply.
- Every receipt records its source on the receipt, in the server ledger and in the audit log.

---

## 5. Test evidence

**New suite, `backend/tests/test_receipt_integrity.py` (13 tests):**
- Admin forged receipt through `PUT /state` and through `PUT /finance/receipts` → 403, and enrolment stays blocked.
- Admin and Super Admin `collect-payment` → 403; Admin `settle-cheque` → 403.
- A desk receipt records its source, writes the ledger row and the `FEE_RECEIPT_ISSUED` audit entry, and clears the gate.
- A client save cannot change amount, status or student. Reprint fields do change. Receipts left out are kept, and reset is refused.
- A reset receipt counter never reuses a number.
- A receipt written straight into the snapshot does not clear the gate.
- A bounced cheque goes back to the waiver queue and blocks enrolment; the ledger history shows Issued → Bounced.
- Gateway confirm pays the server intent amount (100), not an edited link amount (5000). A re-opened link cannot settle twice.
- A link the server never created → 409 `unknown_payment_intent`.
- A signature from another order → 400 `order_mismatch`; reusing it without the order → 400 `invalid_signature`.
- A webhook with a different amount → 409 `amount_mismatch`; the right amount is accepted.
- Stub gateway receipts are trusted only in development.
- The Registration Fee Waiver still clears the gate and creates no receipt.

**Updated tests:**
- `test_finance.py`: a forged receipt in a state save gets 403; `pay-my-fees` gets 403, then a gateway payment succeeds; reset is refused while receipts exist.
- `test_enroll_fee_gate.py`: the helper now writes server-ledger entries, so status, ownership and amount matching are still covered.
- `test_stationery_request_security.py`: the collision-retry test is rewritten for the counter, plus a new counter-sequence test.

**Results:**
- Full backend suite: **858 passed, 35 skipped, 0 failed** (`docs/_audit_extracts/_final_p0_full_pytest.txt`).
- Browser check `_final_p0_receipt_browser_uat.py`: **4/4**. Desk collection in the Fee Collection screen issued `REC-0011` with source "desk_collection / accounthead". Receipt Management shows "Finance desk · accounthead@qmis.edu" before and after a refresh. On the live local stack, Admin's forged receipt was refused with 403 and the receipts were unchanged.
- Browser check `_p0_browser_uat.py`, workflow 6: Admin waiver → 403, the "Waived" token stays blocked, and a Finance waiver unlocks enrolment.

---

## 6. Remaining risks

1. **Receipts issued before this change** have no server source and are not in the ledger, so they no longer clear the gate. Finance must use Registration Fee Waivers for such cases, stating the old receipt number in the reason. None of the local legacy receipts are admission or registration fees.
2. **Payment links created before this change** have no server intent and will be refused (`unknown_payment_intent`). The parent or desk needs to create a new link.
3. **Super Admin and Managing Director can no longer record desk payments.** This is deliberate, but the school should confirm it.
4. **Other snapshot data is still editable by `finance.write`,** including Admin: instalments, transactions, payment links and concessions. Admin could mark an instalment paid or change balances shown on Finance screens. No receipt is created and the fee gate is unaffected. Moving those writes to server actions is a P1 item.
5. **Live Razorpay was not tested.** Signature paths ran with demo secrets only; live keys need a sandbox run before go-live.
6. **Concurrency was tested with one API process.** The row lock is database-level, so multiple API processes are covered by design, but that setup was not tested.
