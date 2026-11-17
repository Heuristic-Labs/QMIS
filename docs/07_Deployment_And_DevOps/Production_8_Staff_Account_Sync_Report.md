# QMIS Production — 8 Staff Login Account Sync Report

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Mode** | **EXECUTED** after `APPROVE 8-STAFF SYNC` |
| **AWS account** | `626357443497` |
| **DB host** | `qmis-erp-db.cluaoe2wimep.ap-south-1.rds.amazonaws.com` |
| **DB user / name** | `qmis_app` / `qmis_erp` |
| **Password source** | Option A — gitignored `Queen_Mira_Staff_Login_Credentials_PRODUCTION.xlsx` |
| **Manual snapshot** | `qmis-erp-db-pre-8staff-sync-20261110-140114` (**available**) |
| **Evidence** | `docs/_audit_extracts/eight_staff_prod_sync_result.json` (no passwords) |

### Status legend

| Status | Meaning |
|---|---|
| **PASS** | Verified with evidence |
| **FAIL** | Failed |
| **NOT TESTED** | Not executed |

---

## 1. Execution summary

| Metric | Count | Status |
|---|---:|---|
| Scope accounts | 8 | **PASS** |
| Created | 0 | **PASS** |
| **Rows modified** | **7** | **PASS** |
| Skipped no-op | 1 (`jeyakumarselvam@queenmira.com`) | **PASS** |
| Role remaps applied | 5 | **PASS** |
| Password resets (fresh PRODUCTION temps) | 6 | **PASS** |
| Role-only updates | 1 (`emp-qmis-117@…`) | **PASS** |
| Unrelated accounts modified | 0 | **PASS** |
| Secrets Manager changed | No | **PASS** |
| Transaction | Committed after per-row hash verify | **PASS** |

---

## 2. Per-account results

| Email | Action | Role before → after | Password reset | mcp |
|---|---|---|---|---|
| `vaiyapuri.gurusamy@queenmira.com` | Updated | `pro` → `pro` | Yes (fresh) | true |
| `jeyakumarselvam@queenmira.com` | **Skipped** | `pro` → `pro` | No | true |
| `vengadeshwari1999@gmail.com` | Updated | `gatekeeper` → `cctv` | Yes (fresh) | true |
| `meenavijitha92@gmail.com` | Updated | `gatekeeper` → `cctv` | Yes (fresh) | true |
| `shanmugavalli1987@gmail.com` | Updated | `stationerystoremanager` → `fileroom` | Yes (fresh) | true |
| `emp-qmis-117@queenmira.com` | Updated | `stationerystoremanager` → `fileroom` | No (kept) | true |
| `ecacoordinator@queenmira.com` | Updated | `jointdirectorassistant` → `transportmanager` | Yes (fresh) | true |
| `kausikg1@gmail.com` | Updated | `housekeepingmanager` → `housekeepingmanager` | Yes (fresh) | true |

Maintenance confirmed as `housekeepingmanager`.

---

## 3. Authentication verification (API — no password printing)

Live ALB health: **200**.

| Email | Login | API role | Role OK | must_change_password |
|---|---|---|---|---|
| `vaiyapuri.gurusamy@queenmira.com` | **PASS** | `pro` | **PASS** | true |
| `jeyakumarselvam@queenmira.com` | **PASS** | `pro` | **PASS** | true |
| `vengadeshwari1999@gmail.com` | **PASS** | `cctv` | **PASS** | true |
| `meenavijitha92@gmail.com` | **PASS** | `cctv` | **PASS** | true |
| `shanmugavalli1987@gmail.com` | **PASS** | `fileroom` | **PASS** | true |
| `emp-qmis-117@queenmira.com` | **PASS** | `fileroom` | **PASS** | true |
| `ecacoordinator@queenmira.com` | **PASS** | `transportmanager` | **PASS** | true |
| `kausikg1@gmail.com` | **PASS** | `housekeepingmanager` | **PASS** | true |

Hash verify for 6 fresh PRODUCTION temps: **PASS** (boolean only).

---

## 4. Dashboard / browser verification

| Check | Status |
|---|---|
| Browser open of each role dashboard / sidebar | **NOT TESTED** |
| Cross-role direct URL denial in browser | **NOT TESTED** |

API login confirms correct roles and first-login password-change gate. Users will land on `/change-password` until they set a new password, then the configured portal home.

---

## 5. Credential handoff (secure)

| Group | Password to use |
|---|---|
| 6 reset accounts | Fresh temps in gitignored `local/credentials/Queen_Mira_Staff_Login_Credentials_PRODUCTION.xlsx` only — deliver via approved secure channel |
| `jeyakumarselvam@…` | Unchanged — existing CLIENT (5) temp still valid |
| `emp-qmis-117@…` | Unchanged — existing CLIENT (5) temp still valid; role now `fileroom` |

**Do not** paste temps into chat, tickets, git, or docs.

---

## 6. Backup / rollback

| Item | Value |
|---|---|
| Pre-sync manual snapshot | `qmis-erp-db-pre-8staff-sync-20261110-140114` |
| Status | `available` |
| Rollback | Restore this snapshot via approved RDS procedure if needed |

---

## 7. Safety confirmation

- Only the approved 8 emails were in scope; **7** changed, **1** skipped.  
- No Secrets Manager edits.  
- No passwords printed or committed.  
- No full 122-account sync.  
- No commit / push / deploy performed as part of this sync.
