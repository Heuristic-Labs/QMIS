# QMIS ERP — Finance and Academic Integration Audit

| Field | Value |
|---|---|
| **Date** | 29 October 2026 |
| **Mode** | Audit complete; **FA-01 implemented** (year/section mirror only) — no schema/migrations; FA-02+ untouched |
| **Branch inspected** | `feature/class-section-catalog-consistency` @ `48a77ce` (tracking `qmis/…`) |
| **Local `main`** | `617af49` → `qmis/main` (untouched) |
| **Environment** | Code + focused pytest + `npm run build`; **no** browser UAT; **no** production writes |
| **Working tree** | Uncommitted manuals/logs/scripts left untouched; FA-01 edits uncommitted |

Evidence labels: **VERIFIED** (code/tests), **PARTIAL**, **GAP**, **UNTESTED**, **ASSUMPTION**.

---

## 1. Executive verdict

Finance does **not** auto-create a fee ledger when a student is enrolled. The canonical **Student** row is merged into Finance for identity, but **fee structures and installments are created later by Account Head** (frontend `defineFeeStructure` / `applyFeeStructuresToStudents` → `PUT /finance/state`). Parent/Student Academic Payment reads scoped installments via `GET /finance/my-fees`.

| Area | Verdict |
|---|---|
| Canonical student record used by Finance | **PARTIAL** — UUID student ids from `students` table are merged into finance snapshot; finance also keeps JSON collections |
| Auto fee demand on enroll | **GAP** — enroll creates Student + Guardian + optional parent/student users only |
| Class/section/year on finance student card | **VERIFIED (FA-01)** — year from `AcademicYear.name` via `academic_year_id`; section from placement / `section_id`; empty when unset |
| Payment confirmation | **VERIFIED** desk collect + gateway confirm path; gateway tests **fail** when Razorpay keys absent |
| Parent isolation | **VERIFIED** in code (`_child_student_ids_for_actor` + scoped my-fees) |
| Admission `fees_group` / registration fees → fee structure | **GAP** — fields stored on admission; not used to assign finance structures |

---

## 2. Current architecture (actual)

```text
Enquiry → Admission (Admin/PRM/PRO)
    → POST /admissions/{id}/enroll
        → Student (+ Guardian, parent/student User)
        → placement_status = pending
        → NO FinanceRecord / installments

Coord/Principal place student
    → POST /students/{id}/place  (section_id)
        → Student.section / FKs updated
        → Finance mirror picks up section on next GET /finance/state (FA-01)

Account Head
    → Define fee categories/structures (FE)
    → defineFeeStructure → generates installments for matching class/year students
    → PUT /finance/state  (JSON snapshot in finance_records)

Desk collect / Parent pay
    → POST /finance/actions/collect-payment | pay-my-fees | gateway-intent + gateway-confirm
        → updates installments, receipts, transactions in snapshot
```

**Persistence model:** one campus JSON snapshot (`FinanceRecord` collection=`snapshot`, `public_id=current`) holding `feeStructures`, `installments`, `receipts`, etc. — **not** normalized fee-demand tables per student.

---

## 3. End-to-end onboarding → finance (step matrix)

| # | Step | Frontend | Backend | DB / SoT | Triggers Finance? | Status |
|---|---|---|---|---|---|---|
| 1 | Enquiry / application | Admin FO / PRM enquiry & admission forms | `POST /admissions/enquiries`, convert, `PATCH /admissions/{id}` | `enquiries`, `admissions` | No | **VERIFIED** |
| 2 | Admission “approval” FSM | — | None beyond status fields | Admission `status` | No Principal/Director admit-approve | **GAP** vs some SOPs (known academic audit) |
| 3 | Enroll / onboard | Admission enroll UI | `POST /admissions/{id}/enroll` | `students`, `guardians`, `users` | **No fee rows** | **VERIFIED** |
| 4 | Student / admission number | Generated at enroll | `admission_code` / `Student.admission_number` | Unique admission number | Identity only | **VERIFIED** |
| 5 | Academic year / class / section | Class on admission; section via placement | `canonical_class_name`, `current_academic_year`, `place_student` | `students.academic_year_id`, placement FKs | Finance merge uses year label + section (**FA-01**) | **VERIFIED** |
| 6 | Parent association | Account info on admission | `_ensure_parent_user` → `parent_user_id` | `users` + `Student.parent_user_id` | Used for my-fees scope | **VERIFIED** |
| 7 | Fee structure assignment | Account Head Fees Management | FE `defineFeeStructure` / bootstrap apply | Snapshot `feeStructures` | Manual | **VERIFIED** (manual) |
| 8 | Fee account / ledger | Same | Installment rows in snapshot | `installments[]` | Manual generate | **PARTIAL** |
| 9 | Invoice / demand | Installment schedule as demand proxy | No separate invoice entity | Installment status/amounts | Manual | **PARTIAL** |
| 10 | Payment | Fee Collection / Parent Academic Payment | `collect-payment`, `pay-my-fees`, gateway | Snapshot transactions | Yes | **VERIFIED** paths |
| 11 | Receipt + balance | Receipt list / my-fees | `_apply_collection` updates paid/balance | `receipts[]`, installment balances | Yes | **VERIFIED** |
| 12 | Reports / portal | Account Head dashboards; Parent Academic Payment | `GET /finance/state`, `GET /finance/my-fees` | Snapshot | Yes | **PARTIAL** |

---

## 4. Academic → Finance data flow

| Field expected by Finance | Source | Actually delivered | Status |
|---|---|---|---|
| Student UUID | `students.id` | Merged into snapshot `students[].id` | **VERIFIED** |
| Admission number | `students.admission_number` | `admissionNo` | **VERIFIED** |
| Name | `full_name` | `name` | **VERIFIED** |
| Parent / family | `parent_user_id`, admission father/mother | `familyId`, father/mother names from admission | **PARTIAL** (phone often admission mobile, not parent portal email) |
| Academic year | `academic_year_id` → year name | `AcademicYear.name` (or `""` if FK missing) — **FA-01** | **VERIFIED** |
| Class | `class_name` | `className` | **VERIFIED** |
| Section | Placement / section FK | `student.section` or `Section.name` via `section_id` (or `""` if unplaced) — **FA-01** | **VERIFIED** |
| Fee category / fees group | Admission `fees_group` | Stored on admission; **not** mapped into structures | **GAP** |
| Fee structure / components | Account Head masters | Manual; match by **class name string** (+ year if both set) | **PARTIAL** |
| Concessions / scholarships | Snapshot `concessions` + HR apply action | Optional; `apply-hr-concessions` exists | **PARTIAL** |
| Due dates / schedule | Structure frequency → `buildPaymentSchedule` | On define structure | **VERIFIED** (when defined) |
| Demand / paid / outstanding | Installment fields | Updated on collect | **VERIFIED** |

**Canonical student:** Finance prefers DB-enrolled UUID students and merges them into the snapshot (`get_state`). It does **not** create a second student table. Risk: legacy non-UUID demo student rows can remain alongside (`existing = [s for s in … if not _looks_uuid]`).

**Second disconnected ledger?** Installments live only in the JSON snapshot keyed by `studentId`. If Account Head never defines/applies a structure, parent portal shows enrolled children with **no** dues — not a second student, but **missing demand**.

---

## 5. Finance workflows audit

| Capability | Implementation | Notes |
|---|---|---|
| Fee categories / structures | Snapshot + FE define/configure/CSV | Campus-scoped via `FinanceRecord` |
| Student fee assignment | FE match class (+ year) → installment rows | Not on enroll |
| Demand / invoice | Installments act as demand lines | No formal invoice number entity beyond receipt/txn seq |
| Full / partial payment | `_apply_collection` caps to live balance | **VERIFIED** tests for collect |
| Verified gateway status | `confirm_gateway_payment` verifies signature; settle once via `settledTransactionId` | **VERIFIED** code; **tests fail** without Razorpay config |
| Receipts | Created with collection; `send-receipt` notify | Idempotent parent notify by receipt no. |
| Outstanding | `balanceAmount` / helpers | FE + BE live fine calc |
| Concessions / refunds / cancel | Concessions collection; statuses WAIVED/CANCELLED; refunds not fully traced | **PARTIAL** |
| Parent/student visibility | `GET /finance/my-fees` | Role-gated |
| RBAC | `finance.read/write/collect/pay/approve` | Account Head full; assistants collect; parent pay |
| Tenant isolation | `campus_id` on snapshot + student queries | **VERIFIED** pattern |
| Duplicate payment | Gateway settle skipped if `settledTransactionId`; collect rejects settled instalments | **VERIFIED** intent |
| Transport fees | `post-transport-enrollment-fee` + route-billed structures | Separate from tuition path |

`pay_my_fees` currently calls **`collect_payment` directly** (online modes only). Gateway intent/confirm is a separate path for Razorpay checkout — portal may use either depending on UI wiring (`FeesPayemnt.jsx`).

---

## 6. Data integrity findings

| Risk | Severity | Evidence |
|---|---|---|
| Enroll without fee demand leaves student “fee-invisible” until AH action | **P1** | `enroll_admission` has no finance calls |
| Hardcoded finance `academicYear` / empty `section` breaks year-scoped structure matching & section filters | **Fixed (FA-01)** | `_enrolled_students` resolves year + section; no fabricated year |
| Full snapshot replace (`PUT /finance/state`) can race / overwrite concurrent desk edits | **P1** | Single JSON document SoT |
| Failed enroll rolls back student (single commit) — no orphan fees | **OK** | No fee side effects on enroll |
| Re-enroll blocked (`already_enrolled`) | **OK** | 409 |
| `fees_group` unused | **P2** | Admission model vs finance |
| Demo non-UUID students retained in snapshot | **P2** | Merge logic |
| Gateway tests require live keys — suite fragile in local CI | **P2** | 3 failed this pass |
| Parent cannot see other families’ fees | **OK** (code) | Scoped ids |

---

## 7. Role / access control

| Role | Finance access | Notes |
|---|---|---|
| Account Head / Finance Manager | write + collect + approve | Shared portal family |
| Finance / Account Assistant | collect + read | No write/approve (**VERIFIED** permission tests) |
| Parent / Student | read + pay | my-fees scoped |
| Teacher / Coordinator | No finance write | — |
| Admin / Super Admin | Via admin-level grants as configured | Snapshot campus-scoped |

---

## 8. Test results (this audit)

### Commands (original audit)

```text
cd backend
python -m pytest tests/test_finance.py tests/test_finance_actions.py tests/test_phase1_finance_foundation.py tests/test_finance_assistant_ui_access.py -q --import-mode=importlib

cd ..
npm run build
```

### Results (original audit)

| Suite | Result |
|---|---|
| Focused finance pytest | **15 passed, 3 failed** |
| Failures | `test_gateway_intent_and_approval`, `test_verified_gateway_payment_settles_the_instalments_once`, `test_gateway_payment_for_an_already_settled_instalment_is_flagged_not_lost` — **503 NOT_CONFIGURED** (Razorpay keys / integrations mode) |
| `npm run build` | **PASS** (exit 0) |
| Browser UAT onboarding → fee demand → parent pay | **Not performed** |
| Production / write tests | **Not run** |

### FA-01 verification (29 Oct 2026, post-fix)

```text
cd backend
python -m pytest tests/test_finance.py tests/test_finance_actions.py tests/test_phase1_finance_foundation.py tests/test_finance_assistant_ui_access.py tests/test_academic_phase4.py -q --import-mode=importlib

cd ..
npm run build
```

| Suite | Result |
|---|---|
| Focused finance + placement pytest | **34 passed, 3 failed** |
| New FA-01 tests in `test_finance.py` | **5 passed** (placed year/section; unplaced empty section; missing year → `""`; legacy+UUID merge; parent scope) |
| Failures (unchanged FA-05) | Same 3 Razorpay gateway tests — **503 NOT_CONFIGURED** |
| `npm run build` | **PASS** (exit 0) |
| Browser UAT | **Not performed** |
| Production / write tests | **Not run** |

---

## 9. Defect register (prioritized)

| ID | Pri | Finding | Recommended direction |
|---|---|---|---|
| FA-01 | **P0 → Done** | Finance student mirror hardcodes academic year and blank section | **Implemented** — see §14 |
| FA-02 | **P1** | No automatic fee demand on enroll / place | Product decision: auto-apply matching structures vs explicit AH “Generate demands” |
| FA-03 | **P1** | Structure match depends on fragile class string + year; year gap (FA-01) causes missed installments | After FA-01; optionally match by class UUID |
| FA-04 | **P1** | Snapshot-wide PUT concurrency / partial update risk | Prefer action endpoints for installment mutations; optimistic versioning |
| FA-05 | **P1** | Gateway tests/env: Razorpay not configured → local suite fails | Stub mode for tests; document required env |
| FA-06 | **P2** | `fees_group` / registration fees unused for structure selection | Confirm policy then wire or drop from UX |
| FA-07 | **P2** | No formal invoice entity; receipts only | Confirm if demand note / invoice PDF required |
| FA-08 | **P2** | Legacy non-UUID finance students | Migration/cleanup of snapshot |
| FA-09 | **P3** | Parent Academic Payment UX / transport split | Already separate routes; UAT needed |
| FA-10 | **P3** | Refunds / cancellations completeness | Policy + audit trail UAT |

---

## 10. Recommended implementation order (next phase)

1. ~~**FA-01** — Fix `_enrolled_students` year + section~~ **Done** (see §14).  
2. **FA-05** — Stabilize gateway tests under stub/config.  
3. **FA-02 / FA-03** — Partner-approved demand generation (auto vs button).  
4. **FA-04** — Harden snapshot writes.  
5. **FA-06–FA-08** — Policy and cleanup.  
6. Browser UAT: enroll → place → define structure → parent sees dues → pay → receipt.

---

## 11. Questions for partner / business

1. Should enroll (or place) **automatically** create fee installments from active structures for that class/year?  
2. How should admission **`fees_group`** map to fee categories/structures?  
3. Is **registration fee** collected before enroll, and should it appear as a finance installment/receipt?  
4. Are **section-specific** fee amounts required, or class-level only?  
5. Must parents see dues before section placement, or only after placement?  
6. Is Razorpay **required** in UAT, or is desk collect + stub gateway enough?

---

## 12. Confirmed working vs broken (summary)

**Working (verified in code/tests):**  
Enroll creates canonical Student; finance merges UUID students; AH can define structures and generate installments; desk collect updates balances/receipts; parent my-fees scoping; assistant permissions; transport enrollment fee action exists; gateway settle-once design.

**Broken / missing:**  
No enroll→demand automation; fees_group unused; gateway tests fail without keys; no browser proof of full chain this pass.

**Fixed in FA-01:** Finance `_enrolled_students` academic year + section mapping.

---

## 13. Stop point

Audit complete. **FA-01 implemented** (see §14). FA-02+ still deferred pending partner answers in §11. No commit/push/merge in this task.

---

## 14. FA-01 implementation evidence

| Item | Detail |
|---|---|
| **Scope** | Finance student mirror year + section only |
| **Files** | `backend/app/services/finance.py`, `backend/tests/test_finance.py`, this audit doc |
| **Year** | `_academic_year_label_for_student` → `AcademicYear.name` via `student.academic_year_id`; `""` if FK or row missing (no `"2026-2027"` fabricate) |
| **Section** | `_section_label_for_student` → `student.section`, else `Section.name` via `section_id`; `""` if unplaced |
| **Unchanged** | Fee structures, installments, payments, receipts, enroll/place rules, RBAC, schema/migrations, gateway |
| **Tests** | `test_finance_mirror_uses_placed_year_and_section`, `…_unplaced_student_has_empty_section`, `…_missing_academic_year_is_empty`, `…_keeps_legacy_rows_and_canonical_uuid`, `…_parent_scope_unchanged_with_year_section` — all **PASS** |
| **Schema** | No migration required |
