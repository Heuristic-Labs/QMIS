# QMIS Audit Module – P0 Bug Fix and Full Workflow Completion

**Date:** 2026-11-12  
**Scope:** Local implementation and testing only (no production data changes, deploy, commit, or push)

## Summary

Fixed Process/Quality **Execute Audit** draft persistence (reload + API array shape), made Campus/Building/Area/Date editable, extended checklist response controls (Yes/No/Error, Date, Place, Text), and wired observation → CAPA → history write-through with real file evidence references.

## Root causes addressed

1. `loadExecuteAuditDraft` called `JSON.parse` on an already-parsed `loadCampusJson` value → catch → empty draft.
2. `setCampusMemory` coerced non-arrays to `[]`, wiping object drafts in campus-audit API mode.
3. Place/date were display-only; date/place checklist types rendered as Yes/No only.
4. Observations stayed inside the draft blob; evidence stored filenames only; submit did not create CAPA/history.

## Files changed

### Shared / services
- `src/Common/auditDomain/executeAuditDraftStore.js` *(new)* — normalize/find/upsert draft list; `coerceCampusRows`
- `src/services/campusJsonStore.js` — preserve object drafts via coerce; `persistCampusJson` aligned

### Process Auditor
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/executeAuditData.js`
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/ExecuteAudit.jsx`
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/Components/AuditWorkspaceHeader.jsx`
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/Components/ResponseControl.jsx`
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/Components/EvidenceUploader.jsx`
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/Components/InlineObservationCard.jsx`
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/Components/FindingsPanel.jsx`
- `src/Pages/ProcessAuditor/AuditManagement/ExecuteAudit/Components/ParameterCard.jsx`
- `src/Pages/ProcessAuditor/Observations/observationsData.js` — `upsertObservation`
- `src/Pages/ProcessAuditor/CorrectiveActions/ActionTakenReports/atrData.js` — `upsertCapaRecord`
- `src/Pages/ProcessAuditor/AuditManagement/AuditHistory/auditHistoryData.js` — `appendAuditHistory`

### Quality Auditor (parallel)
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/executeAuditData.js`
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/ExecuteAudit.jsx`
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/Components/AuditWorkspaceHeader.jsx`
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/Components/ResponseControl.jsx`
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/Components/EvidenceUploader.jsx`
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/Components/InlineObservationCard.jsx`
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/Components/FindingsPanel.jsx`
- `src/Pages/QualityAuditor/AuditManagement/ExecuteAudit/Components/ParameterCard.jsx`
- `src/Pages/QualityAuditor/Observations/observationsData.js`
- `src/Pages/QualityAuditor/CorrectiveActions/ActionTakenReports/atrData.js`
- `src/Pages/QualityAuditor/AuditManagement/AuditHistory/auditHistoryData.js`

### Tests / helpers
- `backend/tests/test_audit_execute_draft_persistence.py` *(new)*
- `backend/scripts/_tmp_test_execute_audit_draft_store.mjs` *(new)* — object/array draft helper regressions

## Behaviour now

| Area | Behaviour |
|------|-----------|
| Draft I/O | Array of drafts keyed by audit id; legacy object still loads; no double-parse |
| Header | Campus, Building, Area, Date editable and saved with draft |
| Checklist | Yes/No/Error preserved; Date / Place / Text inputs by `responseType` |
| Findings | Compliant / Minor NC / Major NC + risk on observations; summary panel updated |
| Observations | Upsert into `process-observations` / `quality-observations` |
| Evidence | Upload via `/files` (`audit-evidence`); stores `fileId` + download path |
| CAPA | ATR stub with owner + deadline on observation submit |
| History | Appended on audit submit with campus/building/area/findings |
| Security | Existing campus-audit role gates unchanged; teacher denied; Process≠Quality |

## Test commands and results

```bash
# Draft store regressions (object + array)
node backend/scripts/_tmp_test_execute_audit_draft_store.mjs
# → All execute-audit draft store regressions passed

# Focused backend suites
cd backend
python -m pytest tests/test_audit_execute_draft_persistence.py tests/test_p1_security_isolation.py tests/test_ops_and_audit_collections.py -q
# → 24 passed

# Production build
npm run build
# → success (vite build)
```

### Manual UAT checklist (local UI)

1. Create/open execute audit draft  
2. Enter Campus, Building, Area, Date → Save Draft / wait debounce  
3. Complete checklist (Yes/No + any date/place/text items) + remarks  
4. Refresh → values persist  
5. Add observation + evidence upload + CAPA owner/deadline → Submit Observation  
6. Submit audit → history + my-audits status  
7. Confirm Process cannot read Quality collections (covered by pytest)

## Remaining gaps

- JD published templates / five process-check pillars still not fully wired into Execute (hardcoded templates remain).
- CAPA owner is selected from static assign-to list (not live HR directory).
- Overdue CAPA escalation to MD is not automated.
- Evidence upload requires authenticated API; offline/localStorage-only mode still saves draft but cannot upload binaries.
- Cross-campus isolation relies on existing campus_id scoping in campus-audit service (not newly extended for draft ownership per auditor user beyond role + campus).
- No separate Vitest/Jest frontend suite in repo; draft helper coverage is via Node script + API pytest.

## Unrelated work

Left untouched: housekeeping/maintenance demo data, production DB, git commit/push.
