# QMIS ERP — Module 2: Student and Teacher Timetable Audit

**Audit date:** 28 October 2026  
**Type:** Read-only audit (code inspection + isolated automated tests). **No live PostgreSQL writes. No commits. No code changes.**  
**Scope:** Class timetable create/edit/approve, teacher weekly view, student/parent published view, change-request API (UI currently disabled).  
**Out of scope:** Examination timetable, online classes, marks, progress reports. Module 1 browser UAT remains a separate follow-up.

**Evidence key:** **A** = isolated API/pytest, **C** = code inspection, **U** = browser (not run this pass).

---

## 1. Actual end-to-end timetable workflow

```text
Masters (Admin)
  Academic years (current) → Classes / sections → Campus subjects
        │
        ▼
Module 1 — Principal Teacher Allocation
  Active mappings: teacher ↔ class / section / subject
  (also sections.class_teacher_user_id for class-teacher scope)
        │
        ▼
Coordinator or Principal (create/edit)
  Class Timetable form:
    owner teacher → periods (day, period #, class, section, subject, start/end)
    Subjects / classes / sections options come from that teacher’s allocation
    Save → academics_records collection "class-timetables" (approvalStatus = Pending)
        │
        ▼
Principal (list) and/or Director (approvals screen)
  Approve or Deny (field on the JSON record; not approval_requests)
        │
        ▼
Publication
  Parent / Student GET class-timetables → only Approved + own class/section
  Teacher Class Routine → periods matching teacher identity (Approved + Pending shown)
```

**Term** is a free-text dropdown (`Term 1`–`Term 3`) on the form; there is no separate term master table.  
**Room** is not modelled on timeline rows.  
**Teacher change-request UI** exists in code but is **commented out / returns null**; API collection `class-timetable-change-requests` still exists for staff.

---

## 2. Screens and roles

| Step | Role | Route / screen |
|---|---|---|
| Academic year / class / section / subjects | `admin` | Masters Class Details / Subjects / Academic Years |
| Teacher ↔ subject allocation (dependency) | `principal` | `/principal/academic/teacher-allocation` |
| Create / list / edit / self-approve | `principal` | `/principal/class-timetable`, create, `/principal/edit-class-timetable/:id` |
| Create / list / edit (no approve in route config) | `coordinator` | `/coordinator/class/class-timetable`, create, edit |
| Approvals + edit | `director` | `/director/class-timetable-approvals`, `/director/edit-class-timetable/:id` (sidebar link present) |
| Create / list (approve disabled in route helper) | `admin` | `/admin/class/timetable-list`, add, edit — **wired to Principal timetable components** (not the unused demo stub under `Admin/Class/Timetable/`) |
| Teacher weekly view | `teacher` | `/teacher/class/class-routine` |
| Coordinator weekly view | `coordinator` | `/coordinator/class/class-routine` |
| Student timetable | `student` | `/student/class/timetable-list` |
| Parent timetable | `parent` | `/parent/class/timetable-list` (`weeklyOnly`) |

### Permissions (matrix / service)

| Concern | Rule |
|---|---|
| `academics.read` / `academics.write` | Staff academic roles + portals have read; write permission is broad, but **collection write** is further gated in `academics_collections._can_write` |
| `class-timetables` write | `principal`, `director`, `admin`, `superadmin`, `managing_director`, **`coordinator`** |
| `class-timetable-change-requests` write | above + **`teacher`** |
| Portal list | Parents/students: **Approved only**, scoped to linked student’s class/section; staff-only collections return `[]` |

---

## 3. API and data relationships

| Concern | Storage |
|---|---|
| Timetable document | `academics_records` where `collection = 'class-timetables'` (JSON body) |
| Change requests | `academics_records` / `class-timetable-change-requests` |
| Academic year | Masters `academic_years` (FE loads names into form); timetable stores **string** `academicYear` |
| Class / section / subject options | Masters + Module 1 allocation JSON (FE); **not re-validated on timetable PUT** |
| Class teacher FK | `sections.class_teacher_user_id` (Module 1 sync) — used for teacher roster scope, not required to save a timetable period |

### Typical JSON shape (C)

```text
{
  id, className, section, academicYear, term,
  ownerTeacherId, ownerTeacherName, ownerTeacherEmail,
  createdByRole, submittedDate, approvalStatus,   // Pending | Approved | Denied
  timelines: [{ id, periodNumber, day, className, section, subject, teacher, startTime, endTime }]
}
```

**Endpoints:** `GET/PUT /api/v1/academics/{collection}` with `academics.read` / `academics.write`.

**Module 1 link (C):** Create UI calls `getSubjectsForTimetableTeacher` / `getClassesForTimetableTeacher` / `getSectionsForTimetableTeacher` from allocation mappings. Empty allocation → empty subject list + warning. Backend PUT does **not** enforce that subjects/teachers match Module 1.

---

## 4. Scenario checklist vs evidence

| # | Scenario | Result | Evidence |
|---|---|---|---|
| 1 | Create for correct academic year / class / section | **PARTIAL** — FE requires academic year + complete period rows; year is free string from masters list; class/section come from allocation options when owner selected | C (`CreateClassTimetable.jsx`, `ClassTimelineEditor.jsx`); A replace/list |
| 2 | Only valid subjects / eligible teachers | **PARTIAL (FE only)** — dropdowns prefer Module 1 allocation; no server-side subject/teacher eligibility check on timetable PUT | C |
| 3 | Persist after refresh / new login | **PASS (API)** when PUT succeeds; **FAIL risk (UI)** — save uses fire-and-forget `.catch(() => {})` so UI can look saved when API failed | A `test_class_timetables_replace_and_list`; C `pushTimetables` |
| 4 | Student sees own class/section | **PASS (API)** Approved + class/section filter; FE also filters and shows empty (no demo schedule) when none match; requires student `placed` | A phase2/3a; C `TimeTableDetails.jsx`, `_portal_items` |
| 5 | Teacher sees assigned classes/subjects | **PARTIAL** — weekly grid matches owner identity / period teacher name; includes **Pending**; clashes only labelled in UI, not blocked | C `getTeacherWeeklyScheduleFromTimetables` |
| 6 | Changes reflected in portals | **PASS when Approved** on next hydrate; edit resets to Pending (students lose visibility until re-approved) | C |
| 7 | Invalid / conflicting assignments | **ABSENT (server)** — no period/teacher/room clash validation on save. FE create validate = required fields only. Teacher view may mark `(clash)` when two periods share slot | C |
| 8 | Unauthorized edit / restricted view | **PASS (API)** teacher 403 on class-timetables replace; portals cannot PUT; portals cannot see other classes’ Approved rows; change-requests empty for portals | A |
| 9 | Empty / API failure / loading | **PARTIAL** — student shows load error / empty copy; staff hydrate failure sets memory to `[]` (looks like empty campus, not error) | C |
| 10 | Failed load/save does not wipe peers | **FAIL risk** — same full-collection replace pattern as Module 1; hydrate catch assigns `[]`; save optimistic + silent catch can push incomplete list | C |

### Constraints: enforced vs absent

| Constraint | Enforced? |
|---|---|
| At least one complete period (day, class, section, subject, times) on create | **FE only** |
| Subject ∈ teacher Module 1 allocation | **FE dropdown only** (bypassable via raw API) |
| Subject ∈ campus masters catalogue | **No** on timetable PUT (unlike Module 1 allocation after CA-04) |
| Teacher period clash / class period duplicate | **Display only** (teacher grid); **not** blocked on save |
| Room conflict | **N/A** — room not in model |
| Overlapping time ranges within same day | **Not validated** |
| Portal sees only Approved | **Yes (API)**; student FE also treats empty/`active` as published if such rows ever appear client-side |
| Teacher change-request UI | **Disabled** (stub returns null) |

---

## 5. Automated tests run this pass (isolated SQLite)

```text
12 passed — tests/test_academics_collections.py
            (includes class-timetables replace/list, teacher 403, coordinator write,
             teacher change-request PUT)

4 passed, 36 deselected — tests/test_academic_access_phase2.py +
                          tests/test_academic_access_phase3a.py -k timetable
                          (--import-mode=importlib; default collection can fail when
                           site-packages/tests.conftest shadows the repo helper)

4 passed (subset) — tests/test_frontend_fixes_static.py -k "timetable or Timetable"
            (filters, principal edit route, student daily slot labels, weekly dates)
```

**Browser UAT:** **NOT RUN** this pass.

**Demo data:** Not used as proof of live API behaviour. Offline create path uses empty default list / localStorage when API auth is off.

---

## 6. Confirmed defects (smallest safe fixes)

### TT-01 — Timetable UI can hide save failures  
**Where:** `classTimetableData.js` → `pushTimetables` / `saveClassTimetables` (and change-request push)  
**Cause:** `replaceAcademicsCollectionApi(...).catch(() => {})`; memory updated before confirm.  
**Smallest safe fix:** Same pattern as Module 1 CA-01 — await PUT; revert on failure; toast; block duplicate in-flight saves.  
**Verify:** Stop API mid-save → error toast; reload shows prior server list.

### TT-02 — Failed hydrate can look like an empty collection (wipe risk on save)  
**Where:** `hydrateClassTimetablesFromApi` catch sets `apiMemoryTimetables = []`  
**Cause:** Distinguishes neither load failure nor “never hydrated”; full-collection replace then persists empty.  
**Smallest safe fix:** Same as Module 1 CA-05 — hydrate status gate; null on error; block save until ready; Retry UI.  
**Verify:** Fail GET then attempt save → must not DELETE peer timetables.

### TT-03 — No server validation that periods match Module 1 allocations / campus subjects  
**Where:** `replace_records` for `class-timetables`  
**Cause:** Untyped JSON put; eligibility is UI-only.  
**Smallest safe fix (optional for Module 2):** On PUT, optionally 422 when `subject` not in campus subjects and/or not in active allocation mappings for `ownerTeacherId` — only if product wants hard enforcement. Document if left FE-only.  
**Verify:** API PUT with unknown subject rejected or explicitly allowed by policy.

### TT-04 — Clash / overlap / duplicate period rules absent  
**Where:** Create/update path  
**Cause:** No clash engine; teacher UI only annotates `(clash)`.  
**Smallest safe fix:** FE validation first (same teacher + day + overlapping times; same class/section + day + overlapping times). Server later if required. Room N/A until field exists.  
**Verify:** Attempt overlapping periods → blocked with clear message.

### TT-05 — Publication / approval model is a JSON flag only  
**Where:** `approvalStatus` on timetable body; Principal can Approve on own list; Director approvals separate  
**Cause:** Not wired to `approval_requests` (unlike exam timetable). Edit resets to Pending (good) but Principal self-approve remains allowed by design of current UI.  
**Smallest safe fix:** Product choice — either keep dual Principal/Director approve, or restrict Approve to Director only in UI + optional server check. Out of scope to invent a new approval entity unless requested.  
**Verify:** Pending invisible to student/parent (already A); Approved visible after refresh.

### TT-06 — Teacher change-request UI disabled; approve path auto-Approves and can invent year  
**Where:** `TimetableChangePanel` stub; `applyChangeToTimetable`  
**Cause:** UI intentionally hidden; approval of a request mutates timetable and forces `approvalStatus: 'Approved'`, and can create a new timetable with hard-coded `academicYear: '2025-2026'`.  
**Smallest safe fix:** Leave UI disabled until designed; if re-enabled, do not auto-approve without Director/Principal rules and do not hard-code year.  
**Verify:** N/A while UI null; API-only change requests still writable by teacher (A).

### TT-07 — Student FE `isPublished` broader than API  
**Where:** `TimeTableDetails.jsx` `isPublished`  
**Cause:** Treats empty status / `active` as published; API already returns Approved-only for portals.  
**Smallest safe fix:** Align FE with `approvalStatus === 'Approved'` only (defence in depth).  
**Verify:** Static/unit assert; no Pending rows render for student.

---

## 7. Module dependencies

| Dependency | Why |
|---|---|
| **Module 1 Teacher Allocation** | Period subject/class/section pickers; empty allocation → empty timetable subjects. Class-teacher FK feeds teacher roster scope elsewhere. |
| Academic year + class/section masters | Year dropdown; class existence for placement/portals |
| Campus subjects | Soft dependency today (allocation CA-04); not timetable PUT |
| HR teacher directory | Owner picker (real EMP-* teachers when API on) |

**Do not reopen Module 1** unless a regression appears; Module 2 fixes should reuse the same hydrate/save patterns already applied there.

---

## 8. Browser UAT checklist (for after fixes)

Use **isolated** API + synthetic students/teachers. Do **not** claim pass until executed.

### Principal
1. Login → Class Timetable → list hydrates from API (not empty demo).  
2. Create timetable for current year, teacher with Module 1 mappings → Save → toast/confirm → hard refresh → row present as Pending.  
3. Approve → Student of that class/section sees periods; other section does not.  
4. Edit → status returns Pending → student no longer sees until re-approved.  
5. With API stopped: Save shows error; prior rows intact after reload.

### Teacher
6. Class Routine shows own periods; Pending labelled; other teachers’ periods absent.  
7. (Optional) Confirm change-request panel still hidden.

### Student / Parent
8. Unplaced student: awaiting notice, no timetable.  
9. Placed student: only Approved own class/section; Daily + Weekly coherent.  
10. Parent `weeklyOnly` same data scope.

### Coordinator / Director
11. Coordinator create → Pending on Principal/Director queues.  
12. Director approvals screen Approve/Deny works; Deny keeps portal empty.

---

## 9. Recommendation

**Timetable workflow is not ready for production handoff**, but it **is ready for a focused fix pass** (same shape as Module 1):

1. Implement **TT-01 + TT-02** first (save await + hydrate gate) — highest wipe/ghost-save risk.  
2. Align student published filter (**TT-07**); decide product rule for Principal vs Director approve (**TT-05**).  
3. Optionally add FE clash checks (**TT-04**) and/or server subject/allocation checks (**TT-03**).  
4. Leave change-request UI disabled until designed (**TT-06**).  
5. Then run the browser UAT checklist above on isolated data.  
6. Only after that, proceed to Online Classes / Examinations modules.

**Verdict:** Usable via API with solid portal scoping tests; UI persistence and empty-hydrate behaviour still mirror the pre-fix Module 1 defects. **Await approval before implementing fixes.**

---

## 10. What already works (do not rewrite)

- Campus JSON SoT for class timetables with Principal/Coordinator write and teacher forbidden to replace (A).  
- Portal scoping: Approved + own class/section; staff-only collections empty for portals (A).  
- FE allocation-driven period options and empty-allocation warning (C).  
- Student/parent pages refuse demo schedules when API mode expected (C).  
- Director approvals route + sidebar entry; Principal edit route present (C/static).  
- Teacher weekly identity matching by employee id / email / name with pending labels (C).
