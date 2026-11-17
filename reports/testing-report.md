# Testing report

Latest regression: remaining partial closure — HK/Canteen requests, #34 delete gates, #38a search, #42 file uploads (17 November 2026).

## Full suite

```bash
cd backend
python -m pytest tests/ -q --tb=line -p no:cacheprovider
```

**Result:** **1031 passed**, 35 skipped, **0 failed**  
Previous run (14 November, evening): 1007 passed, 35 skipped. The skipped tests are PostgreSQL-only migration tests.

## Focused checks (same day)

| Suite | Result |
|---|---|
| `test_file_fields_uploads.py` | 12 passed |
| `test_ops_lostfound_transport_receive.py` (department requests) | passed |
| `test_frontend_fixes_static.py` (HK/Canteen/IT add-request + #38a wires) | green after lesson-plan assertion update |
| Combined FO/file/static/admin docs slice | 138 passed, 1 fixed flake (lesson-plan submit string) |
| `node --test src/Common/listFiltering.test.mjs` | 6 passed |

## Coverage notes

- HK/Canteen create → JD inbox → decide → reread + 403 for wrong roles.
- Academic attachments: study-material PNG ok / exe rejected / unauthorized 403; admission profile same pattern.
- Delete gates: teacher activity delete returns exact 403 and record remains.
- List search: Gatekeeper / JD Audit Planning / Super Admin date filters + batch of 12 `filterListRows` wires covered by static assertions.

## Frontend

No full Vite production build claimed in this pass. Node unit tests for `listFiltering` are green.
