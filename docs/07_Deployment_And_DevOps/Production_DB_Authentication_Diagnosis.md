# QMIS — Production PostgreSQL Authentication Diagnosis

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Mode** | Read-only investigation |
| **AWS account (verified)** | `626357443497` |
| **Region** | `ap-south-1` |
| **Status** | Root cause **CONFIRMED** — no production writes, rotation, snapshot, deploy, or credential sync performed |

### Status legend

| Status | Meaning |
|---|---|
| **PASS / CONFIRMED** | Verified with evidence |
| **BLOCKED** | Could not proceed |
| **ASSUMED** | Not proven |

---

## 1. Root cause (confirmed)

**The laptop connection attempt used the RDS master username `qmis_admin` with a chat-supplied password. The live application does not authenticate as `qmis_admin`.**

| Fact | Evidence | Confidence |
|---|---|---|
| RDS master username is `qmis_admin` | `aws rds describe-db-instances` → `MasterUsername` | **CONFIRMED** |
| Application DB user in Secrets Manager is **`qmis_app`** | Parsed `DATABASE_URL` user from secret `qmis-erp/backend` (value not printed) | **CONFIRMED** |
| Secret `DATABASE_URL` connects successfully | SSL `require` → connected DB `qmis_erp`, user `qmis_app`, `users` table present | **CONFIRMED** |
| Chat `qmis_admin` + password → auth failed | Prior probe: `FATAL: password authentication failed` | **CONFIRMED** |
| Production backend ECS wiring is correct | Task def `qmis-backend:18` injects `DATABASE_URL` from Secrets Manager JSON key | **CONFIRMED** |

**Category:** Incorrect database username for the connection attempt (master vs application user), and/or incorrect/outdated master password.  
**Not** an ECS secret-reference bug, **not** a backend env-var name mismatch, **not** a URL-encoding failure for the application secret password.

---

## 2. AWS configuration findings

| Item | Value | Status |
|---|---|---|
| `aws sts get-caller-identity` Account | `626357443497` | **PASS** |
| Caller ARN | `arn:aws:iam::626357443497:root` | Verified (operator used root/console login) |
| RDS instance ID | `qmis-erp-db` | **PASS** |
| RDS status | `available` | **PASS** |
| RDS endpoint | `qmis-erp-db.cluaoe2wimep.ap-south-1.rds.amazonaws.com:5432` | **PASS** |
| RDS engine | `postgres` | **PASS** |
| RDS master username | `qmis_admin` | **PASS** (metadata) |
| RDS initial DB name | `qmis_erp` | **PASS** |
| Publicly accessible | `true` | **PASS** (explains laptop TCP reachability) |

---

## 3. ECS and Secrets Manager findings

| Item | Value | Status |
|---|---|---|
| Cluster | `qmis-erp` | **PASS** |
| Service | `qmis-backend` ACTIVE, desired=1, running=1 | **PASS** |
| Active task definition | `qmis-backend:18` | **PASS** |
| Running task uses same revision | `:18` | **PASS** |
| Container image | `…/qmis-backend:dd55893` | Recorded |
| Plain env keys | `OTP_DEBUG`, `INTEGRATIONS_MODE`, `CORS_ORIGINS`, `ENVIRONMENT` | No DB password in plaintext env |
| Secret injection | **Single JSON secret** `qmis-erp/backend` → env var `DATABASE_URL` (and other seed/JWT keys) | **PASS** |
| Secret ARN suffix | `…:secret:qmis-erp/backend-CUu7LX` | Matches task def `valueFrom` |
| Secret `AWSCURRENT` version | Present; last changed 2026-11-06; accessed 2026-11-10 | **PASS** |
| Execution role | `qmis-ecs-execution-role` | **PASS** |
| Execution role secret policy | Inline `read-qmis-secret` allows `secretsmanager:GetSecretValue` on `qmis-erp/backend-*` | **PASS** |
| Task role | `null` | App does not need SM at runtime once env injected |
| Separate `DB_HOST` / `DB_USER` env | **Not used** | **CONFIRMED** |

### Secret JSON structure (key names only — values never printed)

Present keys include: `DATABASE_URL`, `APP_DB_PASSWORD`, `JWT_SECRET`, and multiple `*_SEED_PASSWORD` keys (13 keys total).

| Check | Result |
|---|---|
| `DATABASE_URL` present | **Yes** |
| Separate `DB_HOST`/`DB_USER`/`DB_PASSWORD` keys | **No** |
| Parsed host matches RDS endpoint | **Yes** |
| Parsed DB name | `qmis_erp` |
| Parsed app user | `qmis_app` (**not** `qmis_admin`) |
| App user equals RDS master | **No** |
| `APP_DB_PASSWORD` equals URL password | **Yes** (boolean compare only) |
| URL password needs encoding for specials | **No** (for current secret password) |

---

## 4. Application configuration findings

| Check | Result | Status |
|---|---|---|
| Backend settings field | `Settings.database_url` in `backend/app/core/config.py` | **PASS** |
| Env binding | Pydantic Settings maps env `DATABASE_URL` → `database_url` | **PASS** |
| Default fallback (local only) | `postgresql+psycopg://postgres:root@localhost:5432/qmis_erp` | Not used when ECS injects secret |
| Expects split `DB_*` vars | **No** | **CONFIRMED** |
| Driver prefix | App/secret use `postgresql+psycopg://` | **PASS** |
| Logs hide settings input errors | `hide_input_in_errors=True` | **PASS** |

**Conclusion:** Application configuration matches ECS injection. No code fix is required for this authentication failure.

---

## 5. Why the chat credentials failed (confirmed vs assumed)

| Statement | Classification |
|---|---|
| `qmis_admin` is the RDS **master** username | **CONFIRMED** (RDS API) |
| Live app connects as **`qmis_app`** | **CONFIRMED** (secret URL + successful connect) |
| Chat password failed for `qmis_admin` | **CONFIRMED** (Postgres FATAL) |
| Chat password equals current master password | **ASSUMED false** / unverified — master password is not stored as a dedicated key in `qmis-erp/backend`; not tested further to avoid lockouts |
| Production ECS backend cannot talk to RDS | **NOT SUPPORTED** — secret URL auth succeeded; service has a running task on `:18` |

---

## 6. Recommended remediation (no action taken)

### For operators connecting from a laptop
1. **Do not use** chat-shared master passwords.  
2. Retrieve `DATABASE_URL` only via AWS Secrets Manager (`qmis-erp/backend`) or an approved SSM/ECS one-off.  
3. Connect as the **application user** embedded in that URL (`qmis_app`), with SSL required.  
4. Rotate any password that was pasted into chat (master and/or others) through the **approved AWS process** — **not done here**.

### If master password rotation is required later (needs explicit approval)
1. Rotate via RDS / Secrets Manager approved runbook.  
2. Keep application `DATABASE_URL` / `APP_DB_PASSWORD` in sync for `qmis_app`.  
3. ECS tasks read secrets at **task start** — a service redeploy/restart is required to pick up changed secret values.  
4. Do not embed passwords in task-definition plaintext, git, or chat.

### Application code
- **No change recommended** for this incident.

---

## 7. Validation results (read-only)

### Connection test (from Secrets Manager, in-memory)

| Check | Result |
|---|---|
| Source | Secrets Manager `qmis-erp/backend` → `DATABASE_URL` |
| SSL | `require` |
| Auth | **SUCCESS** |
| Connected database | `qmis_erp` |
| Connected user | `qmis_app` |
| Mutations | **None** |

### Production CLIENT (5) passwordless dry-run (roles/emails only)

Evidence: `docs/_audit_extracts/client5_prod_preflight_from_secret.json` (no passwords).

| Metric | Count |
|---|---:|
| Production `users` rows (total) | **203** |
| Workbook accounts | **122** |
| Distinct workbook roles | **22** |
| Would **create** | **2** (`adminerp@gmail.com`, `superadminerp@gmail.com`) |
| Would **update** | **120** |
| Would **skip** | **0** |
| Role mismatches to correct | **5** |

Role changes that a future approved sync would apply:

| Email | Current (prod) | Desired (CLIENT 5) |
|---|---|---|
| `ecacoordinator@queenmira.com` | `jointdirectorassistant` | `transportmanager` |
| `vengadeshwari1999@gmail.com` | `gatekeeper` | `cctv` |
| `meenavijitha92@gmail.com` | `gatekeeper` | `cctv` |
| `shanmugavalli1987@gmail.com` | `stationerystoremanager` | `fileroom` |
| `emp-qmis-117@queenmira.com` | `stationerystoremanager` | `fileroom` |

**Synchronization was not executed.**

---

## 8. Remaining blockers (for credential sync write — separate approval)

1. Explicit approval of the production counts above (create **2** / update **120** / skip **0** / role changes **5**).  
2. Approved RDS snapshot before any write.  
3. Secure delivery of the gitignored PRODUCTION workbook (fresh temps) — do not reuse exposed sheet passwords if regenerating.  
4. Prefer ECS one-off or Secrets Manager–sourced URL; do not paste DB passwords in chat.  
5. Consider rotating credentials exposed in chat.

---

## 9. Safety confirmation

- No production database writes.  
- No password rotation.  
- No RDS snapshot created.  
- No ECS deploy / service restart.  
- No credential synchronization / user insert-update.  
- No secrets, connection strings, or passwords printed or committed.  
- Local uncommitted WIP preserved; no commit/push/merge.
