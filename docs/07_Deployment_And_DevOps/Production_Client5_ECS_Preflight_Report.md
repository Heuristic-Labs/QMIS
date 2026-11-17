# QMIS — CLIENT (5) Production Credential Sync — ECS Preflight Report

| Field | Value |
|---|---|
| **Date** | 10 November 2026 (updated same day — resume preflight-only) |
| **Authoritative workbook (emails/roles)** | `erp complete documentation/Queen_Mira_Staff_Login_Credentials_CLIENT (5).xlsx` |
| **Fresh credential release (gitignored)** | `local/credentials/Queen_Mira_Staff_Login_Credentials_PRODUCTION.xlsx` |
| **Passwordless manifest** | `backend/scripts/_client5_role_manifest_embedded.json` (emails + roles only) |
| **Status** | **STOPPED after production dry-run** — counts below are live read-only; **no production writes**. DB auth diagnosis: `docs/PRODUCTION_DB_AUTHENTICATION_DIAGNOSIS.md` |

### Status legend

| Status | Meaning |
|---|---|
| **PASS** | Completed with evidence |
| **FAIL** | Failed |
| **PARTIAL** | Incomplete |
| **BLOCKED** | Missing dependency / approval |
| **NOT TESTED** | Not executed |

---

## 1. Phase completion (resume)

| Step | Result | Notes |
|---|---|---|
| Workbook + hardened sync (prior) | **PASS** | 122 / 22; fresh temps; tests green |
| **Step 1 — AWS access** | **PASS** | Account `626357443497` verified via `sts` |
| **Step 2 — Prod env ID** | **PASS** | RDS `qmis-erp-db`, ECS `qmis-backend:18`, secret `qmis-erp/backend` |
| **Step 3 — RDS snapshot** | **BLOCKED** | Not created — needs explicit approval before any write |
| **Step 4 — Production dry-run** | **PASS** | Passwordless preflight via Secrets Manager URL (read-only) |
| **Step 5 — This report** | **PASS** | Updated with live counts |
| Sync write / role change / password reset | **NOT TESTED** | Forbidden until separate explicit approval of counts + snapshot |

---

## 2. Step 1 — AWS access check (executed)

| Check | Result | Evidence |
|---|---|---|
| AWS CLI installed | **PASS** | `aws-cli/2.39.7` |
| `aws sts get-caller-identity` | **PASS** | Account `626357443497` |
| Secrets Manager read (metadata + in-memory use) | **PASS** | `qmis-erp/backend` |
| Chat DB password used for writes | **No** | Diagnosis used Secrets Manager only |

Verified live targets: region `ap-south-1`, cluster `qmis-erp`, service `qmis-backend`, RDS `qmis-erp-db`.

---

## 3. Step 2 — Production environment identification

| Check | Result | Status |
|---|---|---|
| Authenticated AWS account | `626357443497` | **PASS** |
| Region / cluster / service | `ap-south-1` / `qmis-erp` / `qmis-backend` | **PASS** |
| Task definition | `qmis-backend:18` (running matches) | **PASS** |
| RDS instance | `qmis-erp-db` → `qmis-erp-db.cluaoe2wimep.ap-south-1.rds.amazonaws.com` | **PASS** |
| App DB user (from secret URL, not printed) | `qmis_app` (not master `qmis_admin`) | **PASS** |
| DB name | `qmis_erp` | **PASS** |
| Localhost used for these counts | **No** | **PASS** |

---

## 4. Step 3 — Backup

| Check | Status |
|---|---|
| Approved production RDS snapshot requested | **BLOCKED** — awaiting your explicit approval to create |
| Snapshot identifier | **None** |

**Stop rule:** no production sync **write** without a confirmed snapshot.

---

## 5. Step 4 — Production dry-run (EXECUTED — read-only)

Source: Secrets Manager `qmis-erp/backend` → `DATABASE_URL` (in-memory only).  
Evidence: `docs/_audit_extracts/client5_prod_preflight_from_secret.json`.

| Metric | Production count |
|---|---:|
| Total users in production DB | **203** |
| Workbook accounts | **122** |
| Distinct roles | **22** |
| Would **update** | **120** |
| Would **create** | **2** |
| Would **skip** | **0** |
| Role changes | **5** |

Create emails: `adminerp@gmail.com`, `superadminerp@gmail.com`.

Role changes:

| Email | From | To |
|---|---|---|
| `ecacoordinator@queenmira.com` | `jointdirectorassistant` | `transportmanager` |
| `vengadeshwari1999@gmail.com` | `gatekeeper` | `cctv` |
| `meenavijitha92@gmail.com` | `gatekeeper` | `cctv` |
| `shanmugavalli1987@gmail.com` | `stationerystoremanager` | `fileroom` |
| `emp-qmis-117@queenmira.com` | `stationerystoremanager` | `fileroom` |

---

## 6. Exact production counts (awaiting write approval)

| Metric | Production value |
|---|---|
| Accounts to **update** | **120** |
| Accounts to **create** | **2** |
| Accounts to **skip** | **0** |
| Role changes | **5** (listed above) |
| Snapshot ID | **None** (required before write) |
| ECS task (backend running) | `…/task/qmis-erp/7d9f083f68d54e7e81b91d755951badd` |

### Critical CLIENT (5) mappings still to verify on production

| Email | Desired role |
|---|---|
| `superadminerp@gmail.com` | `superadmin` |
| `adminerp@gmail.com` | `admin` |
| `vaiyapuri.gurusamy@queenmira.com` / `jeyakumarselvam@queenmira.com` | `pro` |
| `vengadeshwari1999@gmail.com` / `meenavijitha92@gmail.com` | `cctv` |
| `shanmugavalli1987@gmail.com` / `emp-qmis-117@queenmira.com` | `fileroom` |
| `ecacoordinator@queenmira.com` | `transportmanager` |
| `kausikg1@gmail.com` | `housekeepingmanager` |

---

## 7. Workbook checksums (unchanged)

| Artifact | SHA-256 |
|---|---|
| CLIENT (5) source | `cce4d0a4640d0441b6dc61e5b746e9e779a1f974b7e0ed59fac167f0b119103b` |
| PRODUCTION xlsx (fresh temps) | `31bcf743c371b9aed360bad8b5fb8a6f5e77d2a6fb811e704ddff0b721cc7978` |

Passwords were not printed or committed.

---

## 8. Mandatory stop

Completed:

1. AWS account verified.  
2. Production env + secret wiring verified.  
3. Auth failure diagnosed (`qmis_admin` chat creds ≠ app user `qmis_app`).  
4. Production read-only dry-run completed with exact counts.  
5. Did **not** run sync write, role changes, password resets, snapshot, commit, push, or deploy.

**Waiting for your explicit approval of:** create **2** / update **120** / skip **0** / role changes **5**, **and** approval to create an RDS snapshot before any write.

### Checklist before write approval

- [x] `aws sts get-caller-identity` shows account `626357443497`
- [x] Production RDS hostname identified (non-secret)
- [ ] Snapshot ID + timestamp recorded (`available`)
- [x] Production dry-run: exact **update** count = **120**
- [x] Production dry-run: exact **create** count = **2**
- [x] Production dry-run: exact **skip** count = **0**
- [x] Production dry-run: full **role change** list (5)
- [ ] Your explicit approval message for those counts + snapshot

---

## 9. Safety confirmation

- No production DB writes.  
- No sync script execution against production.  
- No password resets / role changes.  
- No commit / push / deploy / ECS service restart.  
- No AWS access keys requested or printed.  
- No IAM policy changes.  
- Localhost was not used as a production substitute for counts.
