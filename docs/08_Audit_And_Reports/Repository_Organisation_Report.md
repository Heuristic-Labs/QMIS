# Repository Organisation Report

**Date:** 17 November 2026  
**Branch:** `main` @ `38e535b` (plus local doc-organisation working tree; **not committed**)  
**Stash:** `wip-before-heuristic-main-ff` preserved  
**Scope:** Documentation reorganisation + root cleanup. Application source layout left in place.

### Cleanup checkpoint (locked)

This tree state is the **current cleanup checkpoint**.

- Do **not** delete further files unless a specific path is re-verified as unused by app code, tests, CI/CD, deploy, and documentation.
- Preserve client requirements, technical docs, daily reports, historical archives, reusable scripts/prompts, credentials, migrations, and uncommitted work.
- **Before the next production push** (`heuristic/main` / ECS auto-deploy), run fresh:
  1. Frontend production build (`npm run build`)
  2. Full backend regression (`python -m pytest tests/ -q`)
  3. Browser UAT for affected workflows

---

## 1. Original repository structure (summary)

```text
/
├── src/                          # React app
├── backend/app|alembic|tests|docs
├── docs/                         # Flat QMIS_*.md pile + scripts + credentials risk
├── reports/                      # Daily reports + journey guides + agent prompts
├── erp complete documentation/   # Client PDFs + credential CSVs + cred.txt
├── client review/                # Client review materials
├── deploy/, public/, .github/
├── Root QMIS_ERP_*.md reports
├── Root _*.txt build/pytest dumps
└── Credential xlsx at root / docs
```

Problems: mixed client vs technical docs; credentials beside manuals; root polluted with logs; outdated root README (claimed “no live backend”).

---

## 2. New documentation structure

```text
docs/
├── 01_Client_Requirements/
├── 02_Product_Documentation/
├── 03_Technical_Documentation/ (+ Backend/)
├── 04_Role_Workflows/ (Academic / Admin / Finance / Operations / Management)
├── 05_Daily_Process_Documentation/   # index → reports/*
├── 06_Testing_And_QA/ (+ Test_Evidence/)
├── 07_Deployment_And_DevOps/
├── 08_Audit_And_Reports/
│   ├── Security_Audit/
│   ├── Implementation_Reports/
│   ├── Issue_Tracking/
│   ├── Release_Reports/
│   ├── Historical_Audits/
│   ├── Archive_Local_Build_Logs/
│   ├── Archive_Agent_Prompts/
│   └── Repository_Organisation_Report.md
├── 99_Archive/Scripts/
└── README.md
```

Canonical daily files remain:

- `reports/daily-work-report.md`
- `reports/testing-report.md`

Credentials moved to **gitignored** `local/credentials/archive/` (not under published docs).

---

## 3. Documents moved

**156 moves** recorded in `organisation_manifest.json` (same folder).

Highlights:

| From | To |
|---|---|
| Root `QMIS_ERP_*.md` / pending requirements | `01_` / `03_` / `04_` / `08_` |
| Flat `docs/QMIS_*.md` | Classified under 01–08 |
| `backend/docs/*.md` | `docs/03_Technical_Documentation/Backend/` (+ pointers) |
| Extra `reports/*` (guides, prompts) | `06_Testing_And_QA/` or `08_…/Archive_Agent_Prompts/` |
| Root `_*.txt` | `08_…/Archive_Local_Build_Logs/` |
| `erp complete documentation/` | `01_…/Client_Source_PDFs/erp_complete_documentation/` (+ creds → local archive) |
| `client review/` | `01_…/Client_Approvals/client_review/` |
| Credential xlsx/csv/json | `local/credentials/archive/` |

---

## 4. Documents created

| File | Purpose |
|---|---|
| `docs/README.md` | Documentation index |
| `docs/05_Daily_Process_Documentation/README.md` | Daily report contract + links |
| `docs/02_Product_Documentation/Product_Overview.md` | Short current product overview |
| `docs/03_Technical_Documentation/Authentication_Authorization.md` | Authz pointer (tech vs client) |
| `docs/07_Deployment_And_DevOps/CI_CD_Documentation.md` | ECS deploy trigger notes |
| `backend/docs/README.md` | Pointer to moved backend docs |
| `docs/08_Audit_And_Reports/Repository_Organisation_Report.md` | This report |
| `docs/08_Audit_And_Reports/organisation_manifest.json` | Machine-readable move log |
| Root `README.md` | Replaced obsolete demo README |

Empty folders such as `Module_Requirements/`, `Non_Functional_Requirements/`, `Management_Roles/` were created for structure only — **no filler documents**.

---

## 5. Files renamed

Renames occurred as part of moves to clearer Pascal_Case / descriptive names (examples):

- `QMIS_FINAL_BUG_CLOSURE_REPORT.md` → `Issue_Tracking/Final_Bug_Closure_Report.md`
- `QMIS_P1_SECURITY_FIX_REPORT.md` → `Security_Audit/P1_Security_Fix_Report.md`
- `ARCHITECTURE_OVERVIEW.md` → `Backend/Architecture_Overview.md`

---

## 6. Files merged

None this pass. Historical duplicates were **archived by relocation**, not content-merged (avoids losing dated evidence).

---

## 7. Deletion review (conservative pass)

### Deleted (clearly unnecessary only)

Verified: **not** referenced by application code, tests, `.github/workflows`, Dockerfiles, or live manager reports (`reports/testing-report.md`, `reports/daily-work-report.md`). Mentions exist only inside the move manifest / this organisation trail.

| Path | Why deleted |
|---|---|
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_auth_fix_verify_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_catalog_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_crashfix_frontend_build_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_crashfix_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_crashfix_static_guard_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_finance_audit_build_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_finance_audit_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_frontend_build_catalog_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_frontend_build_gap_fix_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_frontend_build_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_frontend_build_pg8000_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_frontend_build_schedule_fix_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_frontend_build_uat_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_gap_fix_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_marks_schema_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_pr_frontend_build_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_pr_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_pytest_full_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_pytest_full_out2.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_pytest_full_out3.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_pytest_full_schedule_fix_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_role_portal_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_stabilization_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_uat_regression_pytest_out.txt` | Generated local stdout dump |
| `docs/08_Audit_And_Reports/Archive_Local_Build_Logs/_verify_npm_build.txt` | Generated local stdout dump |
| `docs/__pycache__/_import_staff_to_hr_seed.cpython-313.pyc` | Python bytecode |
| `docs/__pycache__/` | Empty bytecode folder after pyc removal |
| `docs/_organise_repo_docs.py` | Spent one-shot organiser; not used by app/CI |
| `backend/_verify_pytest.txt` | Local pytest stdout dump |

**Total deleted this pass: 29 paths** (25 build-log txt + 1 pyc + 1 `__pycache__` dir + organiser + backend verify txt).

### Kept (uncertain, historical, or reusable)

| Candidate | Decision | Reason |
|---|---|---|
| `docs/08_…/Archive_Agent_Prompts/*` | **Keep** | Reusable prompts / historical process records |
| `docs/99_Archive/Scripts/*` | **Keep** | Potentially reusable helper scripts |
| Duplicate `*.updated.*` / `*.review.*` DOCX under client PDFs | **Keep** | Client SoT uncertain |
| Pending-requirements PDF + MD | **Keep** | Client requirements |
| `local/credentials/archive/*` | **Keep** | Credentials — never auto-delete |
| `vercel.json` | **Keep** | Purpose uncertain vs ECS primary deploy |
| Empty `Archive_Local_Build_Logs/` folder | **Keep** | Structure placeholder |

---

## 8. Files actually deleted

See exact paths in §7 (this cleanup pass).

Earlier same-day cleanup (separate request) also removed WhatsApp audio, `backend/scripts/_tmp_*`, and `docs/_audit_extracts/` when present.

---

## 9. Source-code organisation changes

**None applied.**

| Area | Decision |
|---|---|
| Move `src/` → `frontend/src/` | **Keep** — would break Vite, Docker frontend build, ECS paths |
| Rename `Pages`/`Common` → `features/` | **Keep** — mass import churn; no behaviour gain |
| Backend `app/` layout | **Keep** — already matches target (`api`, `core`, `models`, `schemas`, `services`, `permissions`, `integrations`) |
| Extract repositories layer | **Deferred** — behaviour change / large refactor; needs separate approval |

---

## 10. Import and configuration changes

| Change | Detail |
|---|---|
| `.gitignore` | Allow `docs/**/*.md`; keep ignoring credentials; ignore organiser script + `_audit_extracts` |
| `backend/docs/README.md` | Points to new technical paths |
| Root `README.md` | Production-accurate overview + docs index |

No Python/JS import paths changed.

---

## 11. Frontend build result

`npm run build` → **PASS** (after documentation reorganisation).

---

## 12. Backend test result

Focused smoke after organisation: `tests/test_frontend_fixes_static.py` → **69 passed**.  
Full suite baseline from earlier the same day (pre-doc-move commit): **1031 passed / 35 skipped**.

---

## 13. Remaining issues

- Some historical reports still use absolute old paths inside their body text (links not rewritten file-by-file).
- Empty planned folders await real client/NFR content.
- Frontend package name still `schoolerp-front` (cosmetic).
- Credential archives exist on disk under `local/credentials/archive/` — ensure they never get force-added to git.
- `local/client_data_audit/` may remain if Excel still locks files.

---

## 14. Risks and recommendations

1. Rewrite deep links inside long historical markdown in a follow-up (`docs/QMIS_` → new paths).
2. Keep application tree stable until a dedicated frontend package-layout project is approved.
3. Treat `01_Client_Requirements` as the only place for Confirmed/Pending client decisions.
4. Do not commit organisation + cleanup until review — no commit/push in this task.
5. Optionally remove empty `Archive_Local_Build_Logs/` later; scripts/prompts remain archived on purpose.

---

## Verification (cleanup pass)

| Check | Result |
|---|---|
| Grep app/tests/CI for deleted log basenames | No runtime references (only organisation manifest history) |
| Manager reports reference deleted dumps? | No |
| Files remaining after delete | Build-log folder empty; organiser/pycache/backend verify gone |
| Preserved | Agent prompts, archive scripts, credentials, client PDFs/DOCX variants |
| Commit / push | **Not performed** |

### Checkpoint verification (post-cleanup)

| Check | Result |
|---|---|
| `npm run build` | **PASS** |
| Full pytest (first run after doc moves) | **1030 passed**, 35 skipped, **1 failed** (`test_staff_reconciliation` — `_import_staff_to_hr_seed` moved) |
| Fix | Restored `docs/_import_staff_to_hr_seed.py`; Excel path falls back to `local/credentials/archive/`; reconciliation report path updated |
| Full pytest re-run | **1031 passed**, 35 skipped, **0 failed** |
| Browser UAT | **7/7 PASS** (`backend/local/uat/checkpoint_browser_uat_smoke.py` against isolated SQLite `:8000` + Vite `:5180`) |
| Further deletes | **Frozen** unless a specific path is re-verified unused |
| Commit / push | **Not performed** |
