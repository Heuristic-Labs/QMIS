# QMIS ERP — Documentation Update Proposal  
## For approval before rewriting client manuals

| Field | Value |
|---|---|
| **Date** | 10 November 2026 |
| **Mode** | Proposal only — **do not treat as published client manuals yet** |
| **Preserves** | Client terminology where still valid; marks conflicts explicitly |
| **Does not** | Modify application code; claim production verification; include passwords |

Companion reports:

- `QMIS_Doc_Code_CrossCheck_Discrepancy_Report.md`
- `QMIS_Doc_Code_Traceability_Matrix.md`
- `QMIS_Role_Permission_Matrix_Proposed.md`

---

## 1. Overall Client User Manual — proposed deltas

Source structure from `docs/QMIS_ERP_Overall_Client_User_Manual.docx` headings extract.

### 1.1 §3 General Sign-In — add

- Temporary password + forced change on first login.
- OTP available for recovery where email/OTP is configured (**integration-dependent**).
- Demo emails `@qmis.edu` are **local/development only**, not live campus credentials.
- Central operators (when provisioned): `adminerp@gmail.com` (Admin), `superadminerp@gmail.com` (Super Admin). **No passwords in the manual.**

### 1.2 §4 Overview of User Roles — replace with bridge table

Insert the terminology bridge from `QMIS_Role_Permission_Matrix_Proposed.md` §1.  
Add footnotes:

- Hostel Warden: **not implemented**; hostel screens may exist without a warden login.
- Conductor: **not implemented**.
- Maintenance: currently mapped to Housekeeping Manager portal unless client approves a split.
- Security Supervisor/Officer = Gate Keeper Manager / Gate Keeper in the application.

### 1.3 §5.1 Super Admin / §5.2 Admin — clarify Doc 7 vs product

**Proposed wording:**

> Super Admin (`superadmin`) configures the ERP and may create elevated staff logins including campus Admin, File Room, and CCTV.  
> Admin (`admin`) manages permitted campus modules and staff logins within its creatable role list.  
> Neither role shares credentials with PRO, CCTV, File Room, Transport, or other staff.  
> Documented Doc 7 rule “Admin never creates staff (HR only)” **differs from the current User Management product**; resolve before training materials go final.

Add: configuration changes requiring MD approval are **documented intent**; **not fully enforced in software today**.

### 1.4 §7.1 PRM — keep ownership of admissions

State PRM owns Front Office admission workflow. PRO has a **separate** portal focused on government liaison (and limited FO/enquiry tools), not a second Admin.

### 1.5 New subsections (recommended)

Confirmed missing from Overall Client User Manual **heading extract** (PDF inventory via [PDF extract](7e617d18-5fff-49cc-abc8-7e07eec09132)):

- § PRO (Government Liaison)  
- § File Room  
- § CCTV / Camera Room  
- § Gate Keeper / Gate Keeper Manager  
- § Transport Manager / Driver  
- § Housekeeping Manager (and Maintenance mapping note)  
- §12.5 Hostel note: clarify **no Hostel Warden login**; Audit SOP “hostel checking” is auditor checklist work, not a warden portal  
- Audit: clarify Control Room Auditor (proposed) vs Camera Room `cctv` operator

### 1.6 Parent / Student

Either:

- **Option A (update Master Overview):** acknowledge separate Parent and Student portals as implemented, or  
- **Option B (change product):** remove parent login (large breaking change).  

**Requires client decision** — do not silently pick one in the published manual.

---

## 2. Role Workflow Document — proposed deltas

Align Non-Academics §8–§9 confirmed decisions with code status table:

| Confirmed decision (Doc 2) | Manual status line to add |
|---|---|
| HK and Maintenance separate | **Application today:** single `housekeepingmanager` portal; Maintenance Officer designation maps there. Split pending decision. |
| Camera Room separate | Implemented as `cctv` portal; live video depends on NVR. |
| File Room custody | Implemented as `fileroom`; per-file confidentiality list **not** complete. |
| Security two roles | Implemented as Gate Keeper Manager / Gate Keeper. |
| PRO government liaison | Implemented module path; verify with live data. |
| GPS every bus | Depends on ProTrack credentials/config. |

---

## 3. Academic Workflow Reference — proposed deltas

- Keep DA language but footnote: application role code is `director`.
- Exam/marks chain: keep Coordinator → Principal → Director; cite academic manuals already in `docs/`.
- Admission: clarify student portal creation timing (enrol vs Finance payment) — **Partial vs Master 6.1**.
- Gate pass: Security verification = Gate Keeper roles.

---

## 4. Non-Academics Department PDF — errata sheet (do not silently rewrite PDF)

Publish a one-page **Errata / Implementation Notes** attached to Doc 2:

1. Role code mapping table (Camera Room→`cctv`, File Room→`fileroom`, Security→gatekeeper*).  
2. Maintenance mapping note.  
3. Conductor missing.  
4. Footage/file confidentiality gaps.  
5. Tickets/store dual-path caution (demo vs API).

---

## 5. Implementation & Verification Status Report

Use `QMIS_Doc_Code_CrossCheck_Discrepancy_Report.md` as the status report for this cycle.  
When Excel Review 2/3 is fully mapped, append REQ-CR-* closures.

**Evidence standard:** do not mark “production verified” without named deploy SHA + login/API evidence.

---

## 6. Central accounts appendix (for manuals)

| Item | Text |
|---|---|
| Admin email | `adminerp@gmail.com` |
| Super Admin email | `superadminerp@gmail.com` |
| Roles | `admin` / `superadmin` |
| Password | Issued only at provision/reset; change on first login |
| Live create | Separate approval; create-missing-only |
| Staff passwords | Not reset by central provision |

---

## 7. Approval checklist

Please approve or amend:

- [ ] Publish terminology bridge (Admin/SA, Security naming, PRO/File/CCTV).  
- [ ] Parent login: update docs **or** change product (choose).  
- [ ] Housekeeping vs Maintenance: keep combined **or** approve new role.  
- [ ] Doc 7 staff-creation rule: update docs to match Admin Users **or** restrict code.  
- [ ] Attach Non-Academics errata sheet.  
- [ ] Proceed to rewrite Overall Client User Manual body after checklist.  
- [ ] Separate: approve live central-admin provision (not part of doc rewrite).
- [ ] Add designation-map entries for Security Supervisor / Security Officer / Gate Keeper → `gatekeepermanager` / `gatekeeper` (product change) **or** document manual role assignment only.
- [ ] Document MD portal gap (`managing_director` home path) or implement dedicated MD routing.

---

## 8. Files generated this audit (uncommitted unless you request)

| Path | Role |
|---|---|
| `docs/QMIS_Doc_Code_CrossCheck_Discrepancy_Report.md` | Phase 6 discrepancy + verification status |
| `docs/QMIS_Doc_Code_Traceability_Matrix.md` | Phase 1/4 traceability |
| `docs/QMIS_Role_Permission_Matrix_Proposed.md` | Phase 7 role matrix |
| `docs/QMIS_Documentation_Update_Proposal.md` | This proposal |
| `docs/_audit_extracts/*` | Working PDF/Excel extracts (internal) |
| `docs/_audit_extracts/codebase_role_route_api_inventory.md` | Codebase role/route/API inventory (10 Nov) |
| `docs/_audit_extracts/*_roles_modules.md` | Per-PDF / manual role-module inventories (10 Nov) |

**Not modified:** application code, `deploy-aws-ecs.yml`, production accounts, git commit/push/deploy.
