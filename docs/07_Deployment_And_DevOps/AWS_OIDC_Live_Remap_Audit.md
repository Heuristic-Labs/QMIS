# QMIS – AWS OIDC Recovery, Live Role Remapping & Portal Verification

**Status:** Phase 1 complete. **Phase 2 read-only complete pending admin trust JSON** — IAM **not** modified; live DB **not** touched. Stopped for explicit approval before any AWS change.

**Date:** 2026-11-06  
**Repo:** `Karan19022004/QMIS` (remote `qmis`)  
**Account:** `626357443497` · **Region:** `ap-south-1` · **Role:** `qmis-github-deploy`

---

## Phase 1 – Repository and workflow audit

### 1.1 Git state (read-only)

| Item | Value |
|---|---|
| Branch | `main` (tracks `qmis/main`) |
| HEAD | `4112960` — `ops: add live File Room/CCTV role remap via ECS one-off task` |
| Remotes | `origin` → `karan4533/ERP-dev`; `qmis` → `Karan19022004/QMIS` |
| Working tree | **Uncommitted** local edit: `.github/workflows/deploy-aws-ecs.yml` (remap mode jobs; **not pushed**) |
| On remote `main` | Also contains committed `live-fileroom-cctv-remap.yml` + remap scripts from `4112960` |

**Rule:** No further commit/push/deploy without explicit approval. Local uncommitted work preserved.

### 1.2 Workflows

| Workflow file | Purpose | On remote `main`? |
|---|---|---|
| `.github/workflows/deploy-aws-ecs.yml` | Primary ECS deploy (OIDC → `qmis-github-deploy`) | Yes (committed version **without** remap jobs) |
| `.github/workflows/live-fileroom-cctv-remap.yml` | Separate remap-only workflow | Yes (committed at `4112960`) |

Local working copy of `deploy-aws-ecs.yml` adds `workflow_dispatch` input `mode: deploy | remap-fileroom-cctv` and remap jobs — **not applied to remote yet**.

### 1.3 AWS auth step (deploy workflow, committed)

```yaml
permissions:
  id-token: write
  contents: read

env:
  AWS_REGION: ap-south-1
  AWS_ROLE_ARN: arn:aws:iam::626357443497:role/qmis-github-deploy

# in build-push / deploy jobs:
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ env.AWS_ROLE_ARN }}
    aws-region: ${{ env.AWS_REGION }}
    # audience defaults to sts.amazonaws.com
```

| Setting | Value |
|---|---|
| Region | `ap-south-1` |
| Role ARN | `arn:aws:iam::626357443497:role/qmis-github-deploy` |
| OIDC audience (action default) | `sts.amazonaws.com` |
| GitHub repository | `Karan19022004/QMIS` (id `1435385221`) |
| Branch trigger | `push` to `main`; also `workflow_dispatch` |
| GitHub Environment | **None** (no `environment:` key) |
| Extra OIDC claims in workflow | None (no `role-session-name` / custom claims) |

### 1.4 Failure evidence

| Run | When | Event | Result | Auth error |
|---|---|---|---|---|
| [42187614850](https://github.com/Karan19022004/QMIS/actions/runs/42187614850) | ~08:25Z | `push` `244fd2d` | **success** | Assumed `AROAZDVOQDOUVLDBWH4GH:GitHubActions` |
| [42206879122](https://github.com/Karan19022004/QMIS/actions/runs/42206879122) | ~11:00Z | `push` `4112960` | **failure** | `Not authorized to perform sts:AssumeRoleWithWebIdentity` |
| [42206916759](https://github.com/Karan19022004/QMIS/actions/runs/42206916759) | ~11:00Z | remap workflow | **failure** | Same OIDC denial |
| [42207336171](https://github.com/Karan19022004/QMIS/actions/runs/42207336171) | ~11:03Z | `workflow_dispatch` Deploy | **failure** | Same OIDC denial |

Earlier same-day **success** proves role + provider + workflow file shape were valid at 08:25Z. Failures from 11:00Z onward mean **token subject/claims no longer match the role trust policy** (or the trust policy was changed), not a bad remap script.

Note: 2026-11-05 deploy failures were **ECS circuit breaker**, not OIDC (OIDC succeeded then).

### 1.5 Exact denial reason (workflow-visible)

```
Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity
```

This is an **IAM trust-policy / OIDC claim mismatch** (or missing OIDC provider), returned by STS. It is **not** an ECS, ECR, or application error. Credentials never issue, so no live DB access via Actions.

### 1.6 GitHub OIDC subject customization (read via API)

```json
{
  "use_default": true,
  "use_immutable_subject": true,
  "sub_claim_prefix": "repo:Karan19022004@321290469/QMIS@1435385221"
}
```

With **immutable subjects**, GitHub `sub` looks like:

`repo:Karan19022004@321290469/QMIS@1435385221:ref:refs/heads/main`

not the classic:

`repo:Karan19022004/QMIS:ref:refs/heads/main`

If the IAM trust `StringLike`/`StringEquals` on `sub` still expects the **classic** form, STS will deny exactly as observed. This is the leading hypothesis for Phase 2 (must be confirmed by reading the live trust policy in AWS).

### 1.7 This workstation

- AWS CLI: **not installed**
- `~/.aws` config/credentials: **absent**
- Cannot call `iam:GetRole` / `iam:ListOpenIDConnectProviders` from here

---

## Phase 2 – AWS OIDC trust diagnosis (read-only; **stop before apply**)

### 2.1 Current trust policy — **not yet obtained**

| Source | Result |
|---|---|
| This workstation AWS CLI / `~/.aws` | **Absent** — cannot call `iam:GetRole` |
| Repo / IaC / docs | **No** stored copy of `qmis-github-deploy` trust JSON |
| GitHub Actions logs | Show STS denial only; **do not** print the role trust document |
| Authorized AWS administrator | **Required** — paste Trust relationships JSON from IAM console |

**Blocker:** Step “obtain current IAM trust” cannot finish until the AWS admin pastes the live policy. Everything below compares **known GitHub OIDC claims** to that missing document and prepares the **minimum** fix for approval.

**Admin read-only path (Console):**  
AWS account `626357443497` → IAM → Roles → `qmis-github-deploy` → **Trust relationships** → copy JSON.  
Also confirm IAM → Identity providers → `token.actions.githubusercontent.com` exists.

---

### 2.2 Actual GitHub OIDC claims (verified read-only)

| Claim | Expected value for this project |
|---|---|
| Issuer (`iss`) | `https://token.actions.githubusercontent.com` |
| Audience (`aud`) requested by `aws-actions/configure-aws-credentials@v4` | `sts.amazonaws.com` |
| Repository | `Karan19022004/QMIS` (GitHub repo id `1435385221`) |
| Owner id | `321290469` (`Karan19022004`) |
| Branch used by failing runs | `main` → ref `refs/heads/main` |
| GitHub Environment in workflow | **None** |
| Role ARN in workflow | `arn:aws:iam::626357443497:role/qmis-github-deploy` |
| Region | `ap-south-1` |

**Repo OIDC subject customization** (`GET …/actions/oidc/customization/sub`):

```json
{
  "use_default": true,
  "use_immutable_subject": true,
  "sub_claim_prefix": "repo:Karan19022004@321290469/QMIS@1435385221"
}
```

**Subject strings GitHub will present for `main`:**

| Form | `sub` value |
|---|---|
| Immutable (repo setting **on**) | `repo:Karan19022004@321290469/QMIS@1435385221:ref:refs/heads/main` |
| Classic (if immutable off) | `repo:Karan19022004/QMIS:ref:refs/heads/main` |

Workflow permission `id-token: write` is already set on Deploy / remap workflows — token issuance is fine; **STS trust match** is what fails.

---

### 2.3 Failure cause — confirmation logic (pending trust paste)

| If current trust `sub` condition is… | Diagnosis |
|---|---|
| Classic only, e.g. `repo:Karan19022004/QMIS:ref:refs/heads/main` or `repo:Karan19022004/QMIS:*` | **Classic vs immutable mismatch** — **most likely** given `use_immutable_subject: true` and same-day success→failure pattern |
| Immutable `…@321290469/QMIS@1435385221:…` but wrong ref/workflow/environment | **Changed / over-narrowed IAM condition** after 08:25Z |
| Missing federated principal / wrong provider ARN / missing `aud` | **Other condition** (provider or audience) |
| Matches immutable `main` exactly and provider OK | Unexpected — re-check CloudTrail / clock / wrong account |

**Timeline constraint:** AssumeRole **succeeded** at ~08:25Z on this same role and repo, then **denied** from ~11:00Z. So the OIDC provider and role existed; either **GitHub `sub` shape** or **trust JSON** changed in that window. Immutable-subject mismatch is the leading explanation until the admin paste proves otherwise.

**Not the cause:** remap Python scripts, ECS task overrides, or app role data (those never run if OIDC fails first).

---

### 2.4 Proposed minimum corrected trust policy

**Scope:** QMIS repo + `main` only. No `repo:*`. Does **not** change the role’s **permissions** policy (ECR/ECS/etc.) — trust only.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GitHubActionsQMISmain",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::626357443497:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": [
            "repo:Karan19022004@321290469/QMIS@1435385221:ref:refs/heads/main",
            "repo:Karan19022004/QMIS:ref:refs/heads/main"
          ]
        }
      }
    }
  ]
}
```

- **Primary allow:** immutable `sub` for `main` (matches current GitHub setting).  
- **Secondary allow:** classic `sub` for `main` (rollback safety if GitHub toggles immutable subjects off).  
- **Not included:** other branches, forks, `pull_request`, or `repo:…:*` wildcards.

---

### 2.5 Current vs proposed (diff) and security implications

**Current (live):** `« PENDING — AWS admin paste »`

| Aspect | Current (unknown until paste) | Proposed |
|---|---|---|
| Federated principal | Must be GitHub OIDC provider in `626357443497` | Same provider ARN (unchanged if already correct) |
| Action | `sts:AssumeRoleWithWebIdentity` | Same |
| `aud` | Unknown | Exact `sts.amazonaws.com` |
| `sub` | Unknown — **likely classic-only** | Immutable `main` **plus** classic `main` only |
| Other branches / PRs | Unknown | **Denied** (not listed) |
| Role permission policy | Untouched | Untouched |

**Security implications of applying the proposal**

| Effect | Assessment |
|---|---|
| Restores CI deploy/remap auth for `main` | Intended |
| Allows both classic and immutable `sub` for same repo/`main` | Small compatibility surface; still one repo + one branch |
| Does **not** grant new ECR/ECS/Secrets rights | Trust update only |
| Does **not** allow every workflow file on `main` to assume the role | Any workflow on `main` with `id-token: write` that targets this role can assume it — same as typical classic `ref:refs/heads/main` trusts. Tighter option: also condition on `job_workflow_ref` for `…/deploy-aws-ecs.yml@refs/heads/main` only (admin may prefer after paste). |
| Broader than necessary? | **No** `*` on repo; **no** extra accounts |

**Do not apply** until: (1) current JSON is pasted and compared, (2) explicit AWS admin approval of this (or a tightened) policy.

---

### 2.6 STOP — explicit approval required

**No IAM change, no DB change, no git push, no deploy config change performed in this Phase 2 pass.**

**AWS administrator — please reply with:**

1. Full **current** trust JSON for `qmis-github-deploy`.  
2. Explicit approval text, e.g. **`yes, apply OIDC trust §2.4`** (or an alternate approved JSON).  
3. Confirmation after apply (screenshot or `aws iam get-role` excerpt with secrets omitted).

Then Phase 3 can re-verify `AssumeRoleWithWebIdentity` (no unrelated app deploy required for an auth-only check).

---

## Prepared next: File Room / CCTV dry-run (not executed)

Once OIDC works, **dry-run only** (no writes until a separate approval):

| Email | Action in dry-run |
|---|---|
| `shanmugavalli1987@gmail.com` | Report current role; propose → `fileroom` |
| `emp-qmis-117@queenmira.com` | Report current role; propose → `fileroom` |
| `vengadeshwari1999@gmail.com` | Report current role; propose → `cctv` |
| `meenavijitha92@gmail.com` | Report current role; propose → `cctv` |
| `vaiyapuri.gurusamy@queenmira.com` | Read-only — must stay `pro` |
| `jeyakumarselvam@queenmira.com` | Read-only — must stay `pro` |

**Mechanism (already in repo):** `backend/scripts/_live_fileroom_cctv_remap.py` with `REMAP_DRY_RUN=1` (SELECT only; refuses localhost). ECS helper: `backend/scripts/_run_live_fileroom_cctv_remap_ecs.sh`.  
**Not run in this phase.** Live `UPDATE` requires a later explicit approval after dry-run output is reviewed.

---

## Phase 3–8 – Blocked until OIDC trust is approved and applied

| Phase | Status |
|---|---|
| 3 Deploy auth verification | Blocked — need approved trust apply + working AssumeRole |
| 4 Live role audit | Blocked |
| 5 Safe remapping | Blocked — need dry-run + **separate** live-write approval |
| 6–8 | Blocked / deferred |

---

## Next action required from AWS admin

1. Paste **current** `qmis-github-deploy` trust JSON.  
2. Approve **§2.4** (or supply alternate minimum policy).  
3. Apply in IAM only after that approval — agent will not apply without it.  
