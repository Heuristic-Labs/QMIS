# QMIS ERP — Two-reference student UAT dry-run (v3)

**Date:** 28 October 2026  
**Status:** Inspection + proposal only. **No DB writes. No seed code changed. No Git commit.**  
**DB target (redacted):** `localhost:5432` / `qmis_erp` / `qmis_app`  
**Current counts:** students **30** · admissions **35** · guardians **24** · `@example.com` parent users **14** (all active)

---

## Proposed 2 reference students (awaiting your approval)

Chosen as **confirmed synthetic** demo data with the best portal / placement coverage.  
**Not** using genuine-looking gmail students (`ADM-0033`–`0035`).

### Reference A — parent + student portal login

| Field | Value |
|---|---|
| Student UUID | `97fee98f-f419-4f0c-99a9-9b2a1f05f292` |
| Admission # | `ADM-DEMO-001` |
| Name | Demo Child Sharma |
| Class / section / roll | Grade 10 / A / 1 |
| Placement | `placed` |
| Parent login | `parent@qmis.edu` (active) |
| Student login | `student@qmis.edu` (active) |
| Admission row | none (seed-only child) |
| Guardians / attendance / marks | 0 / 0 / 0 |
| Source | `backend/app/services/seed.py` |

**Why:** Only approved `@qmis.edu` parent+student pair for portal UAT.

### Reference B — placed child with FO + attendance (staff demo)

| Field | Value |
|---|---|
| Student UUID | `f371a4cf-0877-49d3-9c1c-74f827f5dbb7` |
| Admission # | `DEMO-ADM-1001` |
| Name | Aarav Mehta |
| Class / section / roll | Grade 5 / B / 1 |
| Placement | `placed` (`section_id` + `class_id` set) |
| Parent / student login | none |
| Attendance | 1 row (2026-10-16 Present) |
| Front Office | `DEMO-FO-SGP-001` (student gate pass) |
| Source | `backend/scripts/demo_seed_evening.py` |

**Why:** Best synthetic placed student with section/roll and FO/attendance for staff screens. No personal/real data.

### Alternate for Reference B (if you need a second portal login pair)

| Field | Value |
|---|---|
| Student UUID | `5397875c-d806-406c-a5cb-50e027c4fbde` |
| Admission # | `ADM-0016` |
| Name | Browser Child |
| Class | Grade 3 (pending placement) |
| Parent / student | `browser.parent@example.com` / `browser.student@example.com` |
| Guardian | 1 |
| Source | browser UAT residue (strong test naming; not `@qmis.edu`) |

Reply **A+B** (recommended) or **A+alternate** (or name two other IDs).

---

## What stays outside the “2 reference” set

### Genuine / retain (not demo; not cleaned)

| UUID | Admission # | Name | Parent |
|---|---|---|---|
| `69a9855f-dec8-4f41-9489-f354e34b50e8` | `ADM-0033` | karan lokesh | `karan@gmail.com` |
| `3eed573f-186b-4306-a333-302660aad9d8` | `ADM-0034` | Inward | `karan@gmail.com` |
| `75c8b005-5337-47ec-b944-208da0a7f0cc` | `ADM-0035` | sanjay | `sanjay@gmail.com` |

After cleanup the DB will have **more than 2 students** (2 reference + these genuine + any skipped review rows). The **demo reference set** is exactly the 2 you approve.

### Confirmed dummy — proposed cleanup candidates (not reference)

| Bucket | Admission #s | Linked |
|---|---|---|
| Evening seed (if B = 1001) | `DEMO-ADM-1002`…`1005` | attendance, `TC-DEMO-*`, FO REN/TRF, enquiries, etc. |
| Smoke script | `ADM-0006`…`0011` | `smoke.parent.*@example.com`, admissions Enrolled |

### Uncertain / review — **skip** unless you name them

`ADM-0001` Aarav, Flow/Browser/ZZ/LiveParent/Verify/Persist/`ADM-0005` Karan+`saved.parent@example.com`, etc.

---

## Cleanup plan (isolated DB only, after your OK)

### Supported now (no invented APIs)

1. **Soft-deactivate** smoke parent logins: `smoke.parent.*@example.com` → `is_active=false`  
2. **Soft-deactivate** DEMO enquiries: `DEMO-ENQ-001`…`003` → `In Active`  
3. Optionally soft-deactivate other confirmed test parent/student logins you list (never `@qmis.edu` staff/parent/student used by Reference A)

### Not supported without inventing delete

- Removing student rows / unenrol / PATCH Enrolled admissions  
- Student rows for smoke / DEMO-ADM-1002… will **remain listed** unless you later approve a marker-based seed cleanup script (S3) rehearsed on isolated DB

### Sequence

1. Backup `qmis_erp` via `backup_live_db.py` + verify  
2. Restore to isolated DB (e.g. `qmis_erp_uat_cleanup`)  
3. Apply approved soft-deactivations only  
4. Before/after counts; portal login smoke on isolated API  
5. **Stop** — no write to original `qmis_erp` until a second explicit live approval  

---

## Prevent unwanted reseed (proposed code — **not applied**)

Today `seed_demo_accounts` is always on when `ENVIRONMENT=development`, which recreates `ADM-DEMO-001` and demo `@qmis.edu` users on every startup.

**Smallest safe change:** honor optional env `SEED_DEMO_ACCOUNTS` so UAT can set `false` while keeping default-on for normal local development.

See chat for exact proposed diff in `backend/app/core/config.py`. No file has been modified for this yet.

UAT `.env` would then include:

```env
SEED_DEMO_ACCOUNTS=false
```

(or omit / `true` to keep intentional demo seeding).

---

## Decision checklist

- [ ] Approve **Reference A** `97fee98f-…` / `ADM-DEMO-001`  
- [ ] Approve **Reference B** `f371a4cf-…` / `DEMO-ADM-1001` **or** alternate `ADM-0016`  
- [ ] Confirm genuine `ADM-0033`–`0035` retained  
- [ ] Approve soft-deactivate smoke parents (+ optional DEMO-ENQ) on **isolated** DB first  
- [ ] Approve proposed `SEED_DEMO_ACCOUNTS` config diff (show-only until you say apply)  
- [ ] Confirm when isolated cleanup is OK to start (still not live)

**Nothing deleted or deactivated until you approve the exact two IDs and plan.**
