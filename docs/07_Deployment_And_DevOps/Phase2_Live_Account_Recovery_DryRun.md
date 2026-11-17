# QMIS – Phase 2 Live Account Recovery Dry-Run

**Baseline:** `docs/QMIS_Post_Deploy_Missing_Login_Roles_Investigation.md`  
**Deploy:** `42213417033` healthy — **not** redeployed in this phase.  
**Status:** Steps 1–3. **Stopped for approval.** No password resets, no role writes.

Local uncommitted `.github/workflows/deploy-aws-ecs.yml` preserved.

---

## Step 1 – Live DB verification (attempted)

### Authorized path tried (Heuristic-Labs OIDC)

| Attempt | Result |
|---|---|
| ECS one-off `RunTask` with SELECT script | **Denied** — `qmis-github-deploy` lacks `ecs:RunTask` on `qmis-backend` task def |
| Resolve `DATABASE_URL` from task definition secrets (`qmis-erp/backend`) | **Denied** — lacks `secretsmanager:GetSecretValue` |
| Direct SELECT from GitHub runner | Blocked until URL can be resolved |

Audit workflow runs (read-only only; no remaps):  
`42264914800`, `42265330909`, `42265603404` — infrastructure denials, **zero DB writes**.

### Live API evidence still valid (no hashes/tokens)

| Email | Login | API role | Active | `must_change_password` |
|---|---|---|---|---|
| `jeyakumarselvam@queenmira.com` | OK | `pro` | true | true |
| `emp-qmis-117@queenmira.com` | OK | `stationerystoremanager` | true | true |
| Six others (sheet temps) | 401 | unknown | unknown | unknown |

Full SQL fields (user id, role_id UUID, existence for 401s) **require** one of the IAM grants or an admin-provided read-only live DB session.

### Expected role definitions (code / matrix)

These codes exist in app role matrix and FE `ROLE_HOME_PATHS`:  
`pro`, `cctv`, `fileroom`, `transportmanager`, `housekeepingmanager`.

---

## Step 2 – Dry-run (current vs expected)

**Rule:** propose changes only where live differs from approved mapping. Missing accounts listed separately — **no duplicate creates**.

| Email | Expected | Live current (best evidence) | Proposed action |
|---|---|---|---|
| `vaiyapuri.gurusamy@queenmira.com` | `pro` | unknown (401) | After DB confirm: if missing → **provision once** (not duplicate); if exists + wrong pw → **reset**; if role ≠ `pro` → remap to `pro` |
| `jeyakumarselvam@queenmira.com` | `pro` | `pro` | **Unchanged** (role). Optional UX: complete password change (`mcp=true`) |
| `vengadeshwari1999@gmail.com` | `cctv` | unknown (401); historically often `gatekeeper` | DB confirm → reset if needed; **remap → `cctv`** if not already |
| `meenavijitha92@gmail.com` | `cctv` | unknown (401) | Same → `cctv` |
| `shanmugavalli1987@gmail.com` | `fileroom` | unknown (401); historically often stationery | DB confirm → reset if needed; **remap → `fileroom`** if not already |
| `emp-qmis-117@queenmira.com` | `fileroom` | **`stationerystoremanager` (confirmed)** | **Role remap only** → `fileroom` (+ HR title). **No password reset** required for login |
| `ecacoordinator@queenmira.com` | `transportmanager` | unknown (401); local ref was JDA | DB confirm → reset if needed; remap → `transportmanager` **only if** live ≠ expected |
| `kausikg1@gmail.com` | `housekeepingmanager` | unknown (401) | DB confirm → reset if needed; remap only if live ≠ expected |

### Buckets

**A. Unchanged (confirmed)**  
- `jeyakumarselvam@queenmira.com` — keep `pro`

**B. Role correction (confirmed without further DB read)**  
- `emp-qmis-117@queenmira.com` — `stationerystoremanager` → `fileroom`

**C. Password recovery candidates (401 with sheet temps — confirm on DB first)**  
- `vaiyapuri.gurusamy@queenmira.com`  
- `vengadeshwari1999@gmail.com`  
- `meenavijitha92@gmail.com`  
- `shanmugavalli1987@gmail.com`  
- `ecacoordinator@queenmira.com`  
- `kausikg1@gmail.com`  

**D. Likely role remaps after DB confirm (not yet SQL-proven on live)**  
- Two CCTV → `cctv`  
- Shanmugavalli → `fileroom`  
- Transport / Maintenance only if mismatched  

**E. Missing accounts**  
- Unknown until SELECT; **do not create** until listed under “exists=false”.

---

## Step 3 – Proposed operations and rollback (not executed)

### Role remap (SQL sketch — admin/ECS only after approval)

```sql
-- Example for one email; bind role code via roles.code
UPDATE users
SET role_id = (SELECT id FROM roles WHERE code = :new_code)
WHERE lower(email) = :email;

UPDATE hr_employees
SET role_title = :title   -- e.g. 'File Room' / 'CCTV Room' / 'Transport Manager' / ...
WHERE lower(email) = :email;
```

**Confirmed remap now:** `:email = emp-qmis-117@queenmira.com`, `:new_code = fileroom`.

Prefer Admin User Management / approved provisioner over raw SQL when a Super Admin session exists (`fileroom`/`cctv` are Super-Admin-assignable in product rules).

### Password recovery (after DB confirm exists + active)

Use `POST /api/v1/admin/users/{id}/reset-password` (or approved provisioner) so:
- New temporary password issued once  
- `must_change_password = true`  
- **No** direct hash overwrite  
- No duplicate users  

### Session handling

JWT is stateless; no server session table to purge. After role remap, user must **re-login** (or finish must-change-password) to get a token with the new role.

### Rollback

```sql
-- Restore prior role_id / role_title from dry-run snapshot taken immediately before write
UPDATE users SET role_id = :previous_role_id WHERE id = :user_id;
UPDATE hr_employees SET role_title = :previous_title WHERE lower(email) = :email;
```

Keep the pre-change snapshot (email, user_id, role_id, role_code, role_title) in the approval packet.

---

## Blocker to finish Step 1 SQL

Grant **one** of the following (minimum):

1. `secretsmanager:GetSecretValue` on `qmis-erp/backend` for `qmis-github-deploy` (plus network path to RDS from Actions **or**), or  
2. `ecs:RunTask` (+ `iam:PassRole` for the task execution/task roles) so the existing VPC audit task can run, or  
3. A short-lived read-only `LIVE_DATABASE_URL` for a single audited SELECT (URL never printed).

---

## STOP — explicit approvals required before Step 4

Reply with separate approvals as needed:

1. **`yes, grant read path`** — choose IAM option 1/2 or provide read-only DB access  
2. **`yes, remap emp-qmis-117 to fileroom`** — confirmed wrong role  
3. **`yes, after DB confirm, reset passwords for listed 401 accounts`**  
4. **`yes, remap CCTV/File Room (and Transport/Maintenance if wrong) per dry-run`**

No live writes until then.
