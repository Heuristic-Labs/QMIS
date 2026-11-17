# QMIS – Final Bug Closure Audit (All 38 Tracker Items)

**Original audit date:** 10 November 2026 (IST)  
**Closure refresh:** 12 November 2026 (IST)  
**Codebase:** Heuristic-Labs `main` @ `02589d4` (`feat: complete Store/Library/TC ops slice and clear full regression suite`)  
**Also see:** `QMIS_P1_SECURITY_FIX_REPORT.md`, `QMIS_REMAINING_P1_IMPLEMENTATION_REPORT.md`, `QMIS_STORE_LIBRARY_TC_SLICE_IMPLEMENTATION_REPORT.md`, `QMIS_FULL_REGRESSION_TRIAGE_RELEASE_READINESS.md`, `reports/whatsapp-checklist-closure.md`

---

## 1. Executive counts (after 12 Nov closure refresh)

| Status | Count (10 Nov) | Count (12 Nov) |
|--------|---------------:|---------------:|
| VERIFIED FIXED | 10 | **24** |
| IMPLEMENTED – NOT VERIFIED | 11 | **6** |
| PARTIALLY FIXED | 8 | **5** |
| STILL FAILING | 9 | **3** |
| BLOCKED | 0 | 0 |
| **Total tracker items** | 38 | **38** |

**Verified fixed rate:** 24 / 38 (63%).  
**Still open in some form (partial + failing + implemented-not-verified):** 14 / 38.

P1 security items **#31 / #34 / #55 / #58a / #59** remain closed (see `QMIS_P1_SECURITY_FIX_REPORT.md`). Full local pytest after triage: **820 passed / 0 failed**.

---

## 2. All 38 items — status matrix (12 Nov)

| ID | Module | Description | Status (12 Nov) | Evidence |
|----|--------|-------------|-----------------|----------|
| **1** | Attendance | Auto + manual | **PARTIALLY FIXED** | Manual upsert tested; biometric/ESSL not merged |
| **2** | Exam Timetable | Create HTTP 500 | **VERIFIED FIXED** | Exam create round-trip; schema ensure |
| **3b** | Timetable | Individual + class-wise | **IMPLEMENTED – NOT VERIFIED** | UI toggles; deep dual-mode E2E thin |
| **5** | Teacher Allocation | Admin + Principal | **VERIFIED FIXED** | Admin write 403; principal/SA/MD owners |
| **6a** | Exams | Principal view exams/marks | **VERIFIED FIXED** | Principal shared read/write tests |
| **7** | Navigation | Academic role menus diverge | **STILL FAILING** | Teacher vs Coordinator trees still differ |
| **9** | PRM | Dashboard | **IMPLEMENTED – NOT VERIFIED** | Route + home path; FO UAT not re-run this refresh |
| **11** | Audit Schedule | Saved schedule not visible | **VERIFIED FIXED** | Search + hydrate; no empty reseed wipe; PA/QA schedule |
| **12** | Observation | Schedule → Component | **VERIFIED FIXED** | Schedule attaches component/rubrics; obs form merges schedule components |
| **13** | Observation | NA can't be cleared | **VERIFIED FIXED** | Blank free-text Grade/Section/Subject |
| **17** | Observation | Reference editable / Open list | **VERIFIED FIXED** | Form + `AuditorObservationsList` Reference column |
| **19** | Components | Save API unavailable | **VERIFIED FIXED** | `audit-components` writers PA/QA; campus persist merge |
| **20** | Components | Rubrics only 1 of 4 | **VERIFIED FIXED** | Rubric-1..4 fields + schedule attach |
| **21** | Components | Can't save or find | **VERIFIED FIXED** | Same as #19; Components page list/search |
| **22** | Communication | Member chat / self redirect | **IMPLEMENTED – NOT VERIFIED** | Multi-select + inbox routes; deep person-click UAT thin |
| **24** | Compliance report | Blank page | **VERIFIED FIXED** | Hydrate + null-safe compliance data |
| **31** | Reports | Unrelated / cross-stream data | **VERIFIED FIXED** | P1 stream isolation + tests |
| **33** | Navigation | Non-academic/Audit/Admin menus | **STILL FAILING** | Per-role sidebar drift remains |
| **34** | Global | Delete unauthorized | **VERIFIED FIXED** | `canShowDeleteOption` + API 403 |
| **35** | Navigation | Leave / My Attendance dup | **VERIFIED FIXED** | Sidebar cleanup; single leave+attendance entries |
| **38a** | Search | Broken / missing | **PARTIALLY FIXED** | Obs/IssueReturns/GatePass/ATR/Schedule wired; ~30 lists still inert |
| **40a** | Export | Fails / 7-day only | **PARTIALLY FIXED** | Excel+PDF + date range on high-traffic; ~18 shells deferred |
| **42** | Forms | File fields as text | **PARTIALLY FIXED** | Obs/SOM/evidence uploaders; other modules may still be text |
| **43** | Uploads | PNG support | **VERIFIED FIXED** | `.png` / `image/png` on Obs + SOM (+ related uploaders) |
| **44** | Star of the Month | Browse styling | **VERIFIED FIXED** | Styled Browse button |
| **45** | Leave/Outing | Warden approval | **VERIFIED FIXED** | Parent + Principal only; `wardenApproval` stripped on write |
| **46** | TC Request | Manager-level NOC | **VERIFIED FIXED** | Transport/Accounts/Librarian/Store NOCs; `test_tc_noc_workflow` |
| **47a** | Gate Pass | Principal approval | **VERIFIED FIXED** | Principal student gate-pass approvals + decide helper |
| **49** | Store/Audit | Receiving missing | **VERIFIED FIXED** | Receive Goods (GRN) + issue-return Receiving; qty persist UAT |
| **51** | Task Management | Many roles can't create | **PARTIALLY FIXED** | Hierarchy expanded; many roles still view-only |
| **54** | Lost & Found | Only some roles | **IMPLEMENTED – NOT VERIFIED** | Admin/FO/HK/Principal links; full ACL matrix not proven |
| **55** | Timetable | Class-wise everyone’s | **VERIFIED FIXED** | Server allocation/grade-band scope |
| **56** | Extended Class | No Create/Receive/View | **IMPLEMENTED – NOT VERIFIED** | Teacher create/list/view; no distinct Receive concept |
| **58a** | CA/RCA | Visible to all | **VERIFIED FIXED** | Ownership scoping; RCA API 403 |
| **59** | Exam Timetable | Teachers can create | **VERIFIED FIXED** | No `exams.write`; POST 403 |
| **60** | Performance Analytics | Class/individual missing | **IMPLEMENTED – NOT VERIFIED** | Toggles present; empty without marks |
| **62a** | Issue Book | Dropdowns / limits | **VERIFIED FIXED** | Book+member selects; staff 5 / student 1 |
| **64** | Sidebar | Create without Receive | **PARTIALLY FIXED** | Store/TC/relieving/enrol/leave Receive pairs; systemic matrix incomplete |

---

## 3. WhatsApp / client checklist — closed this refresh (non-38 extras)

| Theme | Status |
|-------|--------|
| Enrol ↔ Finance (PRM details → fee cleared → enroll) | **CLOSED** — receipt/Waived/zero gate |
| Request Product from Store (dept roles → Store decide) | **CLOSED** — HK/Maint/Transport/IT/Canteen |
| Library Dashboard + Request Book | **CLOSED** |
| Staff Relieving apply (employee → HR) | **CLOSED** (campus FE; no dedicated REST) |
| Escalation Management → Report Issue / Escalation | **CLOSED** (label) |
| PA/QA Escalation+RCA separate nav removed; recipient on observation | **CLOSED** |
| Pending/Closed Actions duplicate report nav removed | **CLOSED** |
| Observation title optional; attachments incl. PNG | **CLOSED** |
| ATR search | **CLOSED** |

Still **open / partial** vs WhatsApp list: campus-wide search/filters; remaining export shells; nav consistency (#7/#33); Raise Ticket multi-member; shared-deviation escalate action; Components still also a sidebar entity; Activity module merge; teacher student+parent+fee consolidate; DA gate-pass visibility; Create/Receive completeness; task-create for all roles.

---

## 4. Remaining work (severity order)

### Still failing
1. **#7 / #33** — Normalize academic + non-academic role menu profiles.

### Partial / verification debt
2. **#38a / Filters** — Batch-wire remaining inert Search pages.  
3. **#40a** — Finish deferred ExportModal shells with real datasets.  
4. **#42 / #51 / #64** — Remaining upload surfaces; task create matrix; Create↔Receive pairs.  
5. **#1** — Biometric/auto attendance into student marks.  
6. **#3b / #9 / #22 / #54 / #56 / #60** — Live browser + persistence UAT before claiming verified.

### Explicitly out of “closed” claim
- Raise Ticket multi-member select.  
- Shared Deviations escalate-to-recipient action.  
- Merge Activity module duplicates.  
- Production deploy proof.

---

## 5. Sign-off

| Question | Answer |
|----------|--------|
| All 38 IDs re-scored against `02589d4`? | **Yes** |
| Any marked VERIFIED FIXED without code/test/UAT evidence? | **No** |
| Are *all* WhatsApp items rectified? | **No** — see §3 open list |
| Production DB / accounts changed for this refresh? | **No** |
| Heuristic-Labs `main` contains this closure baseline? | **Yes** (`02589d4`) |

**Prepared as:** Closure refresh against documents + code on `02589d4` (12 Nov 2026).
