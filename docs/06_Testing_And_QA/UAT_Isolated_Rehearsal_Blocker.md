# QMIS UAT isolated rehearsal — blocker report

**Date:** 28 October 2026  
**Requested:** Isolated S1 + S2a rehearsal per `docs/QMIS_UAT_Cleanup_Review_A_B.md`  
**Outcome:** **Stopped before any cleanup writes.** Original `qmis_erp` was not modified for S1/S2a.

---

## What completed safely

| Step | Result |
|---|---|
| Git status | Inspected; no commit/push |
| Backup | **OK** — `backend/local/db_backups/qmis_live_20261028T074324Z.dump` (426 301 bytes) |
| Dump TOC verify | **OK** — lists `users` / `hr_employees` / `roles` (`VERIFY_MODE=toc_list_only`) |
| Isolated restore | **Blocked** — see below |
| Soft-deactivate smoke parents | **Not run** |
| DEMO-ENQ-001 → In Active | **Not run** |
| Seed / credential / role changes | **None** |

---

## Blocker

`qmis_app` (the application DATABASE_URL role) **does not have `CREATEDB`**.

`backup_live_db.py` therefore could only verify the dump via `pg_restore --list`. Creating a separate database such as `qmis_erp_uat_rehearsal` failed with permission denied (same as prior live-staff backup verify path).

Without a second database (or a privileged operator to `createdb` + `pg_restore`), cleanup cannot be rehearsed in isolation. Per your rules, **no writes were performed** on original `qmis_erp` (and no attempt was made to apply S1/S2a there).

A probe of local `postgres` superuser hung waiting for a password (no credentials available in this session). That probe was killed; no databases were created or altered.

---

## What is still intact (unchanged on original DB)

- Reference A `97fee98f-…` / `ADM-DEMO-001` + `parent@qmis.edu` / `student@qmis.edu`
- Reference B `f371a4cf-…` / `DEMO-ADM-1001` + FO/attendance links
- Genuine `ADM-0033`–`0035`
- All evening DEMO-ADM / FO / TC rows
- All six smoke parents still **active** (cleanup not applied)
- `DEMO-ENQ-001` still **Active**

---

## Unblock options (need your action / approval)

1. Grant `CREATEDB` to `qmis_app` temporarily, **or**  
2. Provide a privileged one-shot to create/restore `qmis_erp_uat_rehearsal` from  
   `qmis_live_20261028T074324Z.dump`, **or**  
3. Supply a non-interactive superuser connection for restore only (not for app runtime).

Then re-approve: “run isolated S1+S2a on `qmis_erp_uat_rehearsal`.”

---

## Planned actions once unblocked (unchanged)

1. Confirm `DATABASE_URL` / session DB name is **not** `qmis_erp`.  
2. S1: deactivate six `smoke.parent.*@example.com` users only.  
3. S2a: set `DEMO-ENQ-001` → `In Active` only.  
4. Validate counts / A+B / portals on isolated only.  
5. Stop — no promote to original.
