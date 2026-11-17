# QMIS Live Account Recovery – Authentication and Role Audit

**Date:** 2026-11-06  
**Live API:** `http://qmis-erp-alb-1734592549.ap-south-1.elb.amazonaws.com`  
**Scope:** Eight credential-sheet accounts (PRO ×2, CCTV ×2, File Room ×2, Transport, Maintenance)  
**Status:** Phases 1–2 complete (read-only). **Phase 3 — stopped for explicit approval.** No password resets, role writes, IAM, deploy, commit, or push performed.

---

## Limits of this audit (important)

| Needed for full Phase 1 | Available? |
|---|---|
| Live Postgres (`users`, `roles`, `audit_logs`) | **No** — no `LIVE_DATABASE_URL`; AWS OIDC still broken |
| Live Super Admin / `users.read` API | **No** — working PRO login returns **403** on `/admin/users` |
| Live CloudWatch / ECS logs for `LOGIN_FAILED` | **No** — no AWS CLI/creds |

Therefore Phase 1 for **401** accounts uses only the public login API. Per `backend/app/services/auth.py`, missing user, wrong password, and inactive account all return the **same** `401 invalid_credentials` (timing-safe). Those three causes **cannot** be distinguished from the ALB alone.

Local Postgres was inspected **for reference only** and is labeled clearly — it is **not** live.

---

## Phase 1 – Read-only authentication audit (live API)

### 1.1 Normalized emails (exact)

| # | Sheet label | Normalized email used |
|---|---|---|
| 1 | PRO | `vaiyapuri.gurusamy@queenmira.com` |
| 2 | PRO | `jeyakumarselvam@queenmira.com` |
| 3 | CCTV Room | `vengadeshwari1999@gmail.com` |
| 4 | CCTV Room | `meenavijitha92@gmail.com` |
| 5 | File Room | `shanmugavalli1987@gmail.com` |
| 6 | File Room | `emp-qmis-117@queenmira.com` |
| 7 | Transport Manager | `ecacoordinator@queenmira.com` |
| 8 | Maintenance | `kausikg1@gmail.com` |

### 1.2 Live login / `/auth/me` results (passwords never logged)

| Email | Live login | Live role (`/auth/me`) | `is_active` | `must_change_password` | Auth conclusion |
|---|---|---|---|---|---|
| `jeyakumarselvam@queenmira.com` | **200 OK** | `pro` | `true` | `true` | Account exists, active; sheet password accepted |
| `emp-qmis-117@queenmira.com` | **200 OK** | `stationerystoremanager` | `true` | `true` | Account exists, active; sheet password accepted; **wrong role for File Room portal** |
| `vaiyapuri.gurusamy@queenmira.com` | **401** | — | unknown | unknown | Collapsed failure: missing **or** wrong password **or** inactive |
| `vengadeshwari1999@gmail.com` | **401** | — | unknown | unknown | Same |
| `meenavijitha92@gmail.com` | **401** | — | unknown | unknown | Same |
| `shanmugavalli1987@gmail.com` | **401** | — | unknown | unknown | Same |
| `ecacoordinator@queenmira.com` | **401** | — | unknown | unknown | Same |
| `kausikg1@gmail.com` | **401** | — | unknown | unknown | Same |

**401 response shape:** HTTP 401 with application code `invalid_credentials` / message “Invalid email or password.” (same for all six).  
**Not indicated by API:** dedicated “inactive”, “missing role”, or “auth misconfiguration” codes for these failures.

**Auth configuration:** Live API is reachable; successful logins issue tokens and `/auth/me` works. Failure mode for the six is **credential/account gate**, not ALB/API down.

**PRO privilege check:** Token for `jeyakumarselvam@queenmira.com` → `GET /admin/users` → **403**. Cannot use PRO to list other users or read hash/audit fields.

### 1.3 Password hash / change flags

| Source | Finding |
|---|---|
| Live (OK logins) | `must_change_password=true` on both successful accounts |
| Live (401) | Hash format / mcp **unknown** without DB |
| Local DB (reference only) | All eight emails **exist**, `is_active=true`, `must_change_password=true`, password hash **present** (length 60; consistent with bcrypt). **Hashes not printed.** |

### 1.4 Authentication logs

| Source | Finding |
|---|---|
| Live `audit_logs` (`LOGIN` / `LOGIN_FAILED`) | **Not readable** without live DB or AWS log access |
| Code behavior | Failed attempts write `LOGIN_FAILED` with email in `details`; successes write `LOGIN` with `entity_id` |

**Hypothesis for the six 401s (ordered):** sheet temporary password **no longer matches** live hash (reissued/changed elsewhere, or never applied on live), **or** account missing on live, **or** inactive — indistinguishable until live DB read.

---

## Phase 2 – Role audit and dry-run

### 2.1 Approved expected roles

| Email | Expected role code | Portal |
|---|---|---|
| `vaiyapuri.gurusamy@queenmira.com` | `pro` | PRO (**preserve**) |
| `jeyakumarselvam@queenmira.com` | `pro` | PRO (**preserve**) |
| `vengadeshwari1999@gmail.com` | `cctv` | CCTV Room |
| `meenavijitha92@gmail.com` | `cctv` | CCTV Room |
| `shanmugavalli1987@gmail.com` | `fileroom` | File Room |
| `emp-qmis-117@queenmira.com` | `fileroom` | File Room |
| `ecacoordinator@queenmira.com` | `transportmanager` | Transport Manager (per credential prep) |
| `kausikg1@gmail.com` | `housekeepingmanager` | Housekeeping / Maintenance portal (per credential prep) |

Role codes `fileroom`, `cctv`, `pro`, `transportmanager`, `housekeepingmanager` are valid in `admin_users.STAFF_ROLES` / Super-Admin-only sets as applicable.

### 2.2 Dry-run — current vs expected

| Email | Live current (API) | Expected | Proposed action (dry-run only) |
|---|---|---|---|
| `jeyakumarselvam@queenmira.com` | `pro` | `pro` | **None** (role OK). Optional: user must change password on next UI flow (already flagged). |
| `emp-qmis-117@queenmira.com` | `stationerystoremanager` | `fileroom` | **Remap** `users.role_id` → `fileroom`; align `hr_employees.role_title` (e.g. File Room). **No password change required for login** (sheet pw works). |
| `vaiyapuri.gurusamy@queenmira.com` | unknown (401) | `pro` | After DB confirm: if exists+active+wrong pw → **reset via admin workflow** + `must_change_password`; if wrong role → fix to `pro` only if not already `pro`. |
| `vengadeshwari1999@gmail.com` | unknown (401) | `cctv` | DB confirm → reset if needed; **remap** to `cctv` if not already. |
| `meenavijitha92@gmail.com` | unknown (401) | `cctv` | Same. |
| `shanmugavalli1987@gmail.com` | unknown (401) | `fileroom` | DB confirm → reset if needed; **remap** to `fileroom` if not already. |
| `ecacoordinator@queenmira.com` | unknown (401) | `transportmanager` | DB confirm → reset if needed; remap **only if** live role ≠ `transportmanager` (local ref still `jointdirectorassistant` — live unknown). |
| `kausikg1@gmail.com` | unknown (401) | `housekeepingmanager` | DB confirm → reset if needed; remap only if live ≠ `housekeepingmanager`. |

### 2.3 Local reference roles (NOT live — for orientation)

| Email | Local role |
|---|---|
| `vaiyapuri…` / `jeyakumar…` | `pro` / `pro` |
| CCTV ×2 | `cctv` / `cctv` |
| File Room ×2 | `fileroom` / `fileroom` |
| `ecacoordinator…` | `jointdirectorassistant` (still needs Transport remap locally historically) |
| `kausikg1…` | `housekeepingmanager` |

Live File Room sample (`emp-qmis-117`) still shows **pre-remap** stationery role — consistent with “local fixed, live not”.

### 2.4 Authorized remaps for next phase (when approved)

**In scope for role write (File Room / CCTV only, per original recovery objective):**

1. `shanmugavalli1987@gmail.com` → `fileroom`  
2. `emp-qmis-117@queenmira.com` → `fileroom`  
3. `vengadeshwari1999@gmail.com` → `cctv`  
4. `meenavijitha92@gmail.com` → `cctv`  

**Preserve:** both PRO accounts’ `pro` role.  
**Transport / Maintenance:** report live role after DB access; remap only with **separate** explicit approval if wrong.

**Password reset candidates (six 401s)** — only after live existence/active confirmed; use Admin **reset-password** API / approved provisioner, set `must_change_password=true`. Never raw hash overwrite.

---

## Phase 3 – Approval gate (STOP)

**No further writes until you explicitly approve.**

Please reply with clear approvals, for example:

1. **`yes, allow live DB read`** — provide `LIVE_DATABASE_URL` or restore GitHub→AWS OIDC so we can finish Phase 1 (existence, active, hash format, `LOGIN_FAILED` rows) without guessing on the six 401s.  
2. **`yes, reset passwords for confirmed 401 accounts`** — list emails after DB confirm.  
3. **`yes, remap live File Room/CCTV four accounts`** — only the four emails above.  
4. Optional: **`yes, audit/remap Transport and Maintenance if wrong`**.

Until then: **no** password resets, **no** role updates, **no** IAM/deploy/commit/push.

---

## Phase 4–5 – Deferred

Controlled recovery and per-account portal/API verification wait on Phase 3 approvals and live DB (or working admin) access.
