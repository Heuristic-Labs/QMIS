# QMIS UAT cleanup — review pack (A+B approved; no writes yet)

**Date:** 28 October 2026  
**Mode:** Dry-run / review only on original `qmis_erp`  
**Approved reference pair:** A + B  
**Not done:** isolated cleanup, live writes, seed edits, Git commit/push

---

## 1. Reference A+B re-verified (MATCH)

### A — portal demo

| Field | Value |
|---|---|
| Student UUID | `97fee98f-f419-4f0c-99a9-9b2a1f05f292` |
| Admission # | `ADM-DEMO-001` |
| Name | Demo Child Sharma |
| Class / section / roll | Grade 10 / A / 1 |
| Placement | `placed` |
| Parent user | `ebe628c7-…` · `parent@qmis.edu` · active |
| Student user | `9b357b5b-…` · `student@qmis.edu` · active |
| Guardians / attendance / marks / FO | none |

### B — placed staff-demo child

| Field | Value |
|---|---|
| Student UUID | `f371a4cf-0877-49d3-9c1c-74f827f5dbb7` |
| Admission # | `DEMO-ADM-1001` |
| Name | Aarav Mehta |
| Class / section / roll | Grade 5 / B / 1 |
| Placement | `placed` (`section_id` + `class_id` set) |
| Parent / student login | none |
| Attendance | 1 |
| FO | `student-gate-passes:DEMO-FO-SGP-001` |

---

## 2. Exact proposed isolated cleanup (this pass only)

### S1 — soft-deactivate 6 smoke parent logins

Via supported `PATCH /admin/users/{id}` with `status: Inactive` (`users.is_active=false`).  
**No** student/admission/guardian/attendance deletes.

| Parent user UUID | Email | Linked student | Admission |
|---|---|---|---|
| `a5ee3038-0b1a-40fe-be3e-a334f48e749b` | `smoke.parent.a980f0de@example.com` | `84327c1f-…` `ADM-0006` | Enrolled; guardians 1; attendance 1 |
| `816f855d-a289-448f-8c61-f4fc514d7a3f` | `smoke.parent.f12c1b65@example.com` | `5c53bcf5-…` `ADM-0007` | Enrolled; guardians 1 |
| `3f126c4a-6db2-48ae-86c7-efd00be6b2b7` | `smoke.parent.e0170732@example.com` | `1f9b0bdd-…` `ADM-0008` | Enrolled; guardians 1 |
| `4880719e-08af-488c-8505-adfea5adf753` | `smoke.parent.248c1b95@example.com` | `db5d10ad-…` `ADM-0009` | Enrolled; guardians 1; attendance 1 |
| `fcedbe2c-8100-4144-94e4-1b5568d160fa` | `smoke.parent.311139e0@example.com` | `7b02f7e1-…` `ADM-0010` | Enrolled; guardians 1 |
| `25eb3a5c-f7a9-4c36-af87-da099f32e028` | `smoke.parent.c0bf8955@example.com` | `44aa8799-…` `ADM-0011` | Enrolled; guardians 1 |

**Dependency impact of S1:** smoke children, admissions, guardians, attendance rows **unchanged** (still visible in student lists). Only login blocked.

### S2 — soft-deactivate 3 DEMO enquiries

Via supported `PATCH /admissions/enquiries/{id}` → `status: In Active`.

| Enquiry UUID | Code | Current status | Converted admission id |
|---|---|---|---|
| `4a63ea11-529b-41eb-a08c-560cb21f738d` | `DEMO-ENQ-001` | Active | null |
| `ddb26774-eee1-49a6-ad7e-8bff818747eb` | `DEMO-ENQ-002` | Success | `fa049c9e-…` (set) |
| `fda7df1a-d64c-4f42-9b41-0c46f876c3bd` | `DEMO-ENQ-003` | Success | `9d40bf5e-…` (set) |

**Risk (S2):** `DEMO-ENQ-002/003` are already `Success` with conversion links. Setting `In Active` is API-allowed but changes historical enquiry status semantics. Safer subset: **S2a = DEMO-ENQ-001 only**; leave Success rows until you confirm.

### Explicitly NOT in this pass

- Evening students `DEMO-ADM-1002`…`1005` and FO/TC/attendance companions — **unchanged** pending dependency verification  
- Reference A/B, genuine `ADM-0033`–`0035`, staff/`@qmis.edu` logins — **unchanged**  
- Student hard-delete / unenrol — **not invented**  
- Original `qmis_erp` writes — **forbidden until separate live approval**  
- `SEED_DEMO_ACCOUNTS` code apply — **review only**

---

## 3. `SEED_DEMO_ACCOUNTS` diff (not applied)

Current:

```python
@property
def seed_demo_accounts(self) -> bool:
    """Demo logins (admin/hr/teacher...) are created only in development."""
    return self.is_development
```

Proposed (review only):

```python
@property
def seed_demo_accounts(self) -> bool:
    """Demo logins + ADM-DEMO-001. Default: on in development.
    Set SEED_DEMO_ACCOUNTS=false for client UAT without changing ENVIRONMENT.
    """
    override = str(os.environ.get("SEED_DEMO_ACCOUNTS", "") or "").strip().lower()
    if override in {"0", "false", "no", "off"}:
        return False
    if override in {"1", "true", "yes", "on"}:
        return True
    return self.is_development
```

UAT `.env` (later): `SEED_DEMO_ACCOUNTS=false`.  
**Note:** Turning seeding off does **not** remove existing Demo Child Sharma; it only stops recreate/repair on startup.

---

## 4. Isolated-database rehearsal plan (prepared; not executed)

1. **Backup** original: `python scripts/backup_live_db.py` → verify size + TOC (`users` / `hr_employees` / `roles`).  
2. **Create isolated DB** (e.g. `qmis_erp_uat_rehearsal`) and `pg_restore --no-owner` from that dump.  
   - If `CREATEDB` denied: stop and report (do not write original).  
3. **Point a throwaway env** at the isolated URL only (do not edit committed `.env` for live). Integrations empty/stub.  
4. **Apply S1** on isolated: deactivate the 6 smoke parent user IDs above.  
5. **Apply S2 or S2a** on isolated: enquiry status → `In Active`.  
6. **Verify counts** match expected table below.  
7. **Login checks** on isolated API: `parent@qmis.edu`, `student@qmis.edu`, staff `@qmis.edu`; confirm smoke parents get inactive/forbidden.  
8. **Confirm** evening `DEMO-ADM-*` / FO / TC / attendance counts unchanged.  
9. **Stop** — discard or keep isolated DB; **no promote to original** without a new approval message.

---

## 5. Before / after counts (S1 + full S2 on isolated)

| Metric | Before (original, now) | After S1+S2 (expected) |
|---|---|---|
| students | 30 | 30 |
| admissions | 35 | 35 |
| guardians | 24 | 24 |
| users | 178 | 178 |
| users_active | 177 | **171** (−6 smoke) |
| parent_users | 17 | 17 |
| parent_users_active | 17 | **11** (−6 smoke) |
| student_users / active | 2 / 2 | 2 / 2 |
| student_attendance | 9 | 9 |
| tc_requests | 6 | 6 |
| admission_enquiries | 26 | 26 |
| demo_enq not inactive | 3 | **0** (or **2** if S2a only) |
| smoke_parents / active | 6 / 6 | 6 / **0** |
| evening DEMO-ADM students | 5 | 5 |
| Ref A + B present | yes | yes |

---

## 6. Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Smoke students remain in student lists | Medium (UX) | Expected without inventing delete; document for client |
| S2 on Success enquiries rewrites history | Medium | Prefer S2a (`DEMO-ENQ-001` only) unless you approve all three |
| Admin deactivate syncs HR status | Low for parents | Smoke users are `parent` role; HR sync no-ops if no employee |
| Accidental write to original DB | High | Isolated URL only; stop if CREATEDB/restore fails |
| Reseed still recreates A if seeding left on | Medium | Apply `SEED_DEMO_ACCOUNTS` only after separate approval |
| Evening DEMO-ADM-1002+ still visible | Low this pass | Intentionally deferred |

---

## 7. Decision gate (reply to proceed later)

- [ ] Proceed with **isolated** rehearsal of **S1** (6 smoke parents)  
- [ ] S2 = all 3 DEMO-ENQ **or** S2a = `DEMO-ENQ-001` only  
- [ ] Apply `SEED_DEMO_ACCOUNTS` config later (separate)  
- [ ] Still **no** original-DB writes until a further explicit live approval  

**Status now:** review complete; **cleanup not started.**
