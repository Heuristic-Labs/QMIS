# QMIS – Post-Deployment Missing Login Roles Investigation

**Deploy run:** [42213417033](https://github.com/Heuristic-Labs/QMIS/actions/runs/42213417033) (`success`)  
**Repo / commit deployed:** `Heuristic-Labs/QMIS` @ `4112960`  
**Images:** `qmis-backend:4112960`, `qmis-frontend:4112960`  
**Live API:** ALB `/health` → `200 {"status":"ok"}`  
**Audit type:** Read-only (API + code + deploy logs). **No** password resets, DB writes, IAM changes, commits, pushes, or deploys.  
**Local tree:** Uncommitted `.github/workflows/deploy-aws-ecs.yml` preserved (not part of this audit).

---

## 4. Deployment confirmation

| Check | Result |
|---|---|
| Workflow conclusion | `success` |
| OIDC | Authenticated as `AROAZDVOQDOUVLDBWH4GH:GitHubActions` |
| Head SHA | `41129608291bf3786bb5b45e051a41e30815c5e7` |
| Backend/Frontend tags | `4112960` |
| What that commit contains for roles | App + FE routing for `fileroom` / `cctv` / `pro` / etc. Plus **remap scripts/workflow files** — **scripts are not copied into the Docker image** (`Dockerfile` only copies `app/`). |
| Does deploy update `users.role_id`? | **No.** ECS rollout does not remap staff roles or reissue passwords. |

**Conclusion:** Live is running the expected commit/images. Missing correct portals is **not** a failed image deploy; it is **live account data** (password mismatch and/or wrong `role_id`).

---

## Auth model (why API can’t show DB for 401s)

`backend/app/services/auth.py` `login()` returns the **same** `401 invalid_credentials` for: unknown email, wrong password, or inactive user.  
Without live DB (not opened in this audit), existence/active/hash for the six 401 accounts remain **unknown**.

Login payload returns top-level `role` (and `/auth/me` returns `role`, `role_name`, `permissions`, `is_active`, `must_change_password`). Role is **not** missing from the token path when login succeeds — FE routes from that role code via `ROLE_HOME_PATHS`.

---

## Frontend routing (intended)

From `src/context/AuthContext.jsx` `ROLE_HOME_PATHS` (present in deployed `4112960`):

| Role code | Home portal path |
|---|---|
| `pro` | `/pro/dashboard` |
| `fileroom` | `/file-room/dashboard` |
| `cctv` | `/cctv-room/dashboard` |
| `stationerystoremanager` | `/stationery-store-manager/dashboard` |
| `gatekeeper` | (gatekeeper routes; not File Room / CCTV) |
| `transportmanager` | `/transport-manager/dashboard` |
| `housekeepingmanager` | `/housekeeping-manager/dashboard` |

Role codes exist in `src/constants/roles.js` and backend permission matrix for the expected portals. **No evidence of FE “role normalization” bug** for successful logins: API role → home path is consistent.

---

## 1–3. Live account / role / login findings

Passwords/hashes/tokens are **not** recorded below.

| Email | Expected | Login | Login API / `/auth/me` role | Active | `must_change_password` | Perms (count) | Portal if that role | Notes |
|---|---|---|---|---|---|---|---|---|
| `vaiyapuri.gurusamy@queenmira.com` | `pro` | **401** | — | ? | ? | — | — | Credential/account gate; DB role unread |
| `jeyakumarselvam@queenmira.com` | `pro` | **OK** | `pro` / PRO | true | true | 25 | PRO | Correct role + routing |
| `vengadeshwari1999@gmail.com` | `cctv` | **401** | — | ? | ? | — | — | Credential/account gate |
| `meenavijitha92@gmail.com` | `cctv` | **401** | — | ? | ? | — | — | Credential/account gate |
| `shanmugavalli1987@gmail.com` | `fileroom` | **401** | — | ? | ? | — | — | Credential/account gate |
| `emp-qmis-117@queenmira.com` | `fileroom` | **OK** | `stationerystoremanager` | true | true | 23 | **Stationery** | Role returned correctly for DB value; **wrong assignment** for File Room |
| `ecacoordinator@queenmira.com` | `transportmanager` | **401** | — | ? | ? | — | — | Credential/account gate |
| `kausikg1@gmail.com` | `housekeepingmanager` | **401** | — | ? | ? | — | — | Credential/account gate |

---

## 5. Diagnostic table (requested format)

| Email | Expected Role | Actual Database Role | Login API Role | Portal | Root Cause | Required Fix |
|---|---|---|---|---|---|---|
| `vaiyapuri.gurusamy@queenmira.com` | `pro` | *unread (need live DB)* | *(no token — 401)* | Cannot enter | Sheet password ≠ live **or** missing/inactive (indistinguishable via API) | Live DB confirm → admin **reset-password** if exists; ensure role `pro`; do **not** remap if already `pro` |
| `jeyakumarselvam@queenmira.com` | `pro` | *implied `pro`* (API) | `pro` | PRO `/pro/dashboard` | **None** for role | Optional: complete forced password change UX (`must_change_password=true`) |
| `vengadeshwari1999@gmail.com` | `cctv` | *unread* | 401 | Cannot enter | Auth gate (pw / missing / inactive) | DB confirm → reset if needed; **remap** `role_id` → `cctv` (+ HR title) if still `gatekeeper`/other |
| `meenavijitha92@gmail.com` | `cctv` | *unread* | 401 | Cannot enter | Auth gate | Same as above → `cctv` |
| `shanmugavalli1987@gmail.com` | `fileroom` | *unread* | 401 | Cannot enter | Auth gate | DB confirm → reset if needed; **remap** → `fileroom` if still stationery/other |
| `emp-qmis-117@queenmira.com` | `fileroom` | *implied `stationerystoremanager`* | `stationerystoremanager` | Stationery (not File Room) | **Wrong live `users.role_id`**; API/FE behaving correctly | **Remap only** to `fileroom` (+ HR title). Password OK; no reset required for access |
| `ecacoordinator@queenmira.com` | `transportmanager` | *unread* | 401 | Cannot enter | Auth gate; role may also still be legacy (e.g. JDA) once readable | DB confirm → reset if needed; remap to `transportmanager` only if wrong |
| `kausikg1@gmail.com` | `housekeepingmanager` | *unread* | 401 | Cannot enter | Auth gate | DB confirm → reset if needed; remap only if not `housekeepingmanager` |

\* “Implied” = login/`/auth/me` role is loaded from live `users.role_id` join; full SQL not run in this pass.

---

## Root-cause summary

1. **Deploy succeeded** and serves role-aware app at `4112960`.  
2. **ECS deploy does not fix staff roles or passwords.**  
3. **One confirmed wrong role on live:** File Room officer `emp-qmis-117@…` is still `stationerystoremanager` → Stationery portal (API role present and correct for that bad assignment; FE routing OK).  
4. **Six accounts cannot authenticate** with the credential-sheet temps → cannot observe API role; not a “role missing from JWT” bug until login succeeds.  
5. **PRO `jeyakumar…` is fine** for role/portal (forced pw change flag only).  
6. Live DB SELECT for the other six + permission rows was **not** executed (would need approved dry-run ECS task on `Heuristic-Labs` / live DB read — OIDC works on that org).

---

## Stop — approval needed for next steps

No production writes performed.

To continue, approve explicitly, for example:

1. **`yes, live DB dry-run read`** (ECS one-off / `REMAP_DRY_RUN` or SELECT-only for all eight)  
2. **`yes, reset passwords for confirmed 401 accounts`** (admin reset workflow only)  
3. **`yes, remap File Room/CCTV four accounts on live`**  
4. Optional Transport/Maintenance remap if dry-run shows wrong roles  

---

*Passwords, hashes, tokens, and DATABASE_URL intentionally omitted.*
