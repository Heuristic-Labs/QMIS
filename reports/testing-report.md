# Testing report

Latest regression: documentation organisation cleanup checkpoint (17 November 2026).

## Cleanup checkpoint rule

Do not delete further files unless a specific path is re-verified unused.  
**Before next production push:** fresh frontend build + full backend pytest + browser UAT.

## Frontend

```bash
npm run build
```

**Result:** **PASS** (Vite production build)

## Backend — full suite

```bash
cd backend
python -m pytest tests/ -q --tb=line -p no:cacheprovider
```

### First run (after doc moves)

**1030 passed**, 35 skipped, **1 failed**

- Failure: `tests/test_staff_reconciliation.py::test_excel_122_body_resolves_to_120_staff_aligned_with_seed`
- Cause: `_import_staff_to_hr_seed.py` had been archived; staff Excel moved to `local/credentials/archive/`.

### Fix (local, not committed)

- Restored `docs/_import_staff_to_hr_seed.py`
- Excel lookup falls back to `local/credentials/archive/Staff Name mail id and phone no (1).xlsx`
- Reconciliation report path → `docs/08_Audit_And_Reports/Historical_Audits/Staff_Reconciliation_Report.md`

### Full suite re-run (after fix)

**1031 passed**, 35 skipped, **0 failed** (630.38s)

Skipped (35): PostgreSQL-only Alembic migration integration tests when no Postgres URL is configured.

## Browser UAT (cleanup checkpoint)

Environment: isolated SQLite API on `:8000` (`INTEGRATIONS_MODE=stub`, development seed accounts) + Vite on `:5180`.  
Script: `backend/local/uat/checkpoint_browser_uat_smoke.py`  
Results: `backend/local/uat/checkpoint_browser_uat_results.json`

**7 passed, 0 failed**

| Check | Result |
|---|---|
| API health | PASS |
| Admin sign-in | PASS |
| HK Add Request persists | PASS |
| Canteen Add Request persists | PASS |
| Coordinator HomeFun file upload control | PASS |
| Gatekeeper gate-pass search | PASS |
| PRM Front Office gate-pass search | PASS |

Note: historical `docs/_audit_extracts/*_browser_uat.py` scripts are not present on disk (were untracked); this smoke covers the checkpoint workflows instead. Do not delete further files without per-path verification.
