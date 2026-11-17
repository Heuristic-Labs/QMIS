# QMIS Live PRM Authentication & End-to-End Verification Audit

**Date:** 2026-11-04  
**Live deploy SHA:** `081a5cd` (GitHub Actions deploy success)  
**Live base:** `http://qmis-erp-alb-1734592549.ap-south-1.elb.amazonaws.com`  
**Scope:** Read-only inspection and probes. No production writes, password resets, IAM/AWS changes, commits, pushes, merges, or deploys.  
**Secrets:** Passwords, tokens, and `DATABASE_URL` credentials are not recorded in this report.  
**Code changes:** None — existing WIP left untouched.

---

## Simple status (read this first)

| Question | Answer |
|---|---|
| Is the live website up? | **Yes** |
| Does local PRM work? | **Yes** |
| Can a real staff PRM sign in on live? | **Yes** (3 of 4 CLIENT PRM accounts signed in) |
| Can that PRM open Parent Database / admissions / gate passes on live? | **Not yet** — system forces **change password first** (`must_change_password`) |
| Is live PRM fully working end-to-end? | **Not fully confirmed** until one PRM finishes first password change, then we re-check |

**What you need to do:** Ask one live PRM staff user (e.g. Pear Morrish N / John Martin / Annie) to sign in once and **change their temporary password**. After that, we can re-run the live checks. Do **not** use the old demo login `prm@qmis.edu` on live — that is for local only.

---

## Verdict

| Environment | Authenticated PRM E2E | Notes |
|---|---|---|
| **Local** | **PASS** | Demo PRM login + admissions / parents / students / FO reads succeeded. |
| **Live (production ALB)** | **PARTIAL** | Staff PRM **login works** and role/`permissions` are correct. Module APIs return `403 password_change_required` until first password change. Full module E2E **not claimed**. |

---

## 1. Local vs production authentication / seeding

### Code and config (source of truth)

| Control | Behavior | Evidence |
|---|---|---|
| Default `ENVIRONMENT` | `production` | `backend/app/core/config.py` |
| `seed_demo_accounts` | `True` only when `ENVIRONMENT` ∈ `{development,dev,local}` | `Settings.seed_demo_accounts` |
| Demo users including `prm@qmis.edu` | Created only when `seed_demo_accounts` is on | `backend/app/services/seed.py` |
| Production startup | Refuses weak JWT, `OTP_DEBUG`, `*` CORS, demo integrations, default DB password | `insecure_production_problems` + validator |
| Frontend demo logins | Compiled off in Docker image (`VITE_ENABLE_DEMO_LOGINS=false`) and gated to `import.meta.env.DEV` | `Dockerfile.frontend`, `src/services/apiClient.js` |
| Commit `081a5cd` “drop demo seed bleed” | **Frontend** mock/list bleed removal under API auth — **not** a backend demo-user wipe | `git show 081a5cd --stat` |

### Observed runtime flags

| Check | Local | Live |
|---|---|---|
| `ENVIRONMENT` (from `backend/.env`) | `development` | Not readable without ECS/Secrets access (`aws` CLI absent on this workstation) |
| OTP challenge returns `debug_code` | **Yes** (`OTP_DEBUG` honored in development) | **No** — same generic message for known-shaped and unknown emails |
| Demo `prm@qmis.edu` / `admin@qmis.edu` login with local seed passwords | **200** | **401** `invalid_credentials` |
| Unauthenticated PRM routes | N/A (local signed-in tests) | **401** `not_authenticated` / login `invalid_credentials` |

**Conclusion on seeding:** Production **does not seed** demo `@qmis.edu` accounts on startup. Local does. That alone explains why “local demo works, same demo password fails on live” is expected **if** live never had those rows, or had different hashes / inactive flags. Historical handoff notes (`docs/QMIS_Staff_Live_Provision_Result.md`) claimed demo logins once existed on the live DB; this audit **cannot** confirm whether those rows still exist.

### Login failure modes (API contract)

`backend/app/services/auth.py` collapses these into one client response:

- user missing  
- wrong password  
- inactive user (`not user.is_active`)

All return **401** `invalid_credentials` / “Invalid email or password.”  
Lockouts return **429** `too_many_attempts` (not observed as the dominant response in this short probe set).  
OTP challenge is intentionally identical for existing and non-existing emails.

**Therefore:** From the public API alone, the failed live demo login **cannot** be classified as missing user vs wrong password vs disabled account. Distinguishing those requires a production admin read-only DB/audit check.

### Role mapping (code — not live-user proof)

| Item | Status |
|---|---|
| Role code `prm` in permission matrix | Present |
| PRM permissions include `admissions.write`, `students.read`, `frontoffice.read/write`, `hr.self` | Present (`matrix.py`) |
| Parent list API gated on `students.read` | Present (`parents.py`) |
| Staff designation map: PRM / Parent Relationship Manager → `prm` | Present (`staff_designation_map.py`) |
| Dry-run roster listed live PRM staff (masked emails): EMP-QMIS-082, 104, 110, 112 | Documented in `docs/QMIS_Staff_Live_Provision_DryRun.md` |

Role **mapping in code looks correct** for PRM admissions / Parent Database / FO. Live assignment for a specific staff user was **not** verified without an authenticated session or DB read.

---

## 2. Safe auth / error evidence (no secrets)

### Live platform

| Test | Evidence | Status |
|---|---|---|
| ALB `/health` | `200` `{"status":"ok"}` | PASS |
| Frontend `/` | `200`, title `QMIS School ERP - Demo` | PASS |
| Deploy workflow | Latest successful run head `081a5cd` | PASS |
| OpenAPI present | `/openapi.json` `200` | PASS |
| `/api` path hits API (not SPA HTML) | Login returns JSON error body | PASS |
| Frontend image nginx proxies `/api` | `deploy/nginx-spa.conf` has **no** `/api` proxy — ALB path routing must forward `/api/*` to backend | INFO |
| CloudWatch / ECS task env inspection | `aws` CLI not installed on workstation | BLOCKED |

### Live auth probes (unauthenticated / wrong-password only)

| Test | Evidence | Status |
|---|---|---|
| Login unknown email | `401` `invalid_credentials` | PASS (expected opaque failure) |
| Login `prm@qmis.edu` wrong password | `401` `invalid_credentials` | PASS (opaque; **does not prove** account exists) |
| Login `admin@qmis.edu` wrong password | `401` `invalid_credentials` | PASS (opaque) |
| Login empty password / bad shape | Validation `422` (schema) | PASS |
| OTP challenge `prm@qmis.edu` | `200`, no `debug_code`, generic message | PASS (prod-like OTP posture) |
| OTP challenge unknown email | Identical shape to above | PASS (no account oracle) |
| Demo seed password (from local env) against live | `401` `invalid_credentials` | FAIL for demo access (expected if prod-safe) |

### Live route presence (auth required)

| Route | Unauthenticated | Status |
|---|---|---|
| `GET /api/v1/auth/me` | 401 | Present |
| `GET /api/v1/admissions/enquiries` | 401 | Present |
| `GET /api/v1/admissions` | 401 | Present |
| `GET /api/v1/parents` | 401 | Present |
| `GET /api/v1/students` | 401 | Present |
| `GET /api/v1/front-office/student-gate-passes` | 401 `not_authenticated` | Present |

---

## 3. Local results (separate from production)

Local API: `http://127.0.0.1:8000/api/v1`  
Account: seeded demo PRM (`PRM_SEED_EMAIL` from local `.env`). Password not recorded.

| Test | Evidence | Status |
|---|---|---|
| PRM login | `200`, token issued, `must_change_password=false` | PASS |
| `GET /auth/me` | `200`, role `prm` | PASS |
| Enquiries list | `200`, count 28 | PASS |
| Admissions list | `200`, count 37 | PASS |
| Parents (Parent Database API) | `200`, count 32 | PASS |
| Students | `200`, count 32 | PASS |
| FO student gate passes | `200`, count 1 | PASS |
| OTP debug echo | `debug_code` present | INFO (dev-only; must not appear on live) |

**Local enrollment write / browser UAT:** Not re-run in this audit pass (read-focused). Local read path for PRM core modules is healthy.

---

## 4. Live authenticated E2E (PRM)

Used CLIENT staff sheet PRM rows only (passwords never printed). No app code changed.

| Test | Evidence | Status |
|---|---|---|
| Staff PRM login EMP-QMIS-103 Pear Morrish N | `200`, `must_change_password=true`, role later `prm` | **PASS (login)** |
| Staff PRM login EMP-QMIS-109 John Martin | `200`, `must_change_password=true` | **PASS (login)** |
| Staff PRM login EMP-QMIS-112 Annie | `200`, `must_change_password=true` | **PASS (login)** |
| Staff PRM login EMP-QMIS-104 Aarthi A T | `401` (temp password on sheet no longer valid — likely already changed) | FAIL / different password |
| `GET /auth/me` after login | `role=prm`; perms include `admissions.write`, `students.read`, `frontoffice.read/write` | **PASS** |
| Enquiries / admissions / parents / students / FO | `403 password_change_required` while `must_change` is true | **BLOCKED (by design)** |
| Enrollment write | Not attempted (would need post–password-change session + write approval) | **NOT RUN** |

**Live PRM login + role mapping: OK. Live module screens/API data: waiting on first password change.**

---

## 5. Causal analysis (what evidence supports)

| Hypothesis | Supported? | Why |
|---|---|---|
| Demo seeding disabled in production | **Yes (by design)** | `seed_demo_accounts` tied to development only; live OTP has no `debug_code` |
| Local demo password valid on live | **No** | Live returns `invalid_credentials` for local seed passwords |
| Missing live `prm@qmis.edu` user | **Possible, unproven** | API hides existence |
| Wrong password / rotated hash on live | **Possible, unproven** | Same opaque 401 |
| Disabled (`is_active=false`) account | **Possible, unproven** | Same opaque 401 |
| Role-mapping bug blocking login | **Unlikely for login** | Login does not check PRM permissions; role applies after token issue |
| Auth service / ALB broken | **No** | Health OK; structured 401/OTP JSON from `/api/v1` |
| `081a5cd` deleted demo DB users | **No evidence** | Commit is frontend API-hydration / anti-mock bleed |
| Staff PRM accounts were provisioned historically | **Documented** | Live provision dry-run/result docs list multiple `prm` roster rows; handoff passwords are not available to this audit |

---

## 6. Blockers

1. **No authorized live PRM credential** in this session (credential stores were not used; handoff files are gitignored and must not be pasted into chat).  
2. **No AWS CLI** on the workstation → cannot read ECS task `ENVIRONMENT` / secret ARNs or CloudWatch `LOGIN_FAILED` / `LOGIN` audits.  
3. **Auth opacity** (correct security design) prevents API-only classification of missing vs wrong password vs inactive.  
4. **Production write ban** — this audit will not create users or reset passwords.

---

## 7. Next required actions (production administrator)

Perform **read-only** checks first (no password reset unless separately approved):

1. Confirm ECS backend task `ENVIRONMENT` is non-development and `OTP_DEBUG` is false.  
2. Query live DB (redact in tickets):
   - whether `prm@qmis.edu` exists, `is_active`, linked `role.code`
   - whether staff PRM users (e.g. EMP-QMIS-082 / 104 / 110 / 112) exist, are active, and map to `prm`
3. From audit log: recent `LOGIN_FAILED` / `LOGIN` / `LOGIN_LOCKED` for those emails (counts only; no secrets).  
4. Provide **one authorized PRM test login** through an approved channel (or perform the login yourself) so the authenticated checklist below can be completed.  
5. If demo `@qmis.edu` accounts were never meant for live: document that campus must use staff PRM logins only.  
6. If a staff PRM exists but cannot sign in: admin-approved password reissue with `must_change_password=true` (out of scope for this audit until approved).

### Authenticated live checklist (run only after step 4)

- [ ] Login → `200`, role `prm`, note `must_change_password`  
- [ ] `GET /auth/me` permissions include admissions + students.read + frontoffice.*  
- [ ] Enquiries + admissions list  
- [ ] One student detail (read)  
- [ ] Parents list (Parent Database)  
- [ ] FO student gate passes list  
- [ ] Optional: one non-destructive create/delete of a clearly marked FO test row **only if write testing is approved**  
- [ ] Negative: teacher/other role cannot write FO if control account available  

---

## 8. Summary for stakeholders

Live QMIS at `081a5cd` is **up**, frontend loads, and PRM-related APIs are **deployed and auth-protected**. Local PRM demo auth and core reads **work**. Live demo seed credentials **do not** work, which matches production’s “no demo seed on startup” design. **Live PRM end-to-end functionality is not verified** until an authorized production PRM account completes the authenticated checklist above.
