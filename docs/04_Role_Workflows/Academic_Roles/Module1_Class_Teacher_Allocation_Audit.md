# QMIS ERP — Module 1: Class and Teacher Allocation Audit

**Audit date:** 28 October 2026  
**Type:** Read-only audit (code + isolated automated tests). **No live PostgreSQL writes. No commits.**  
**Scope:** Academic year → class/section → subjects → student section assignment → teacher allocation → portal visibility.  
**Out of scope for fixes this pass:** Timetable, online class, examinations, marks, progress reports (dependencies noted only).

**Evidence key:** **A** = isolated API/pytest, **C** = code inspection, **U** = prior browser UAT notes (not re-run this pass).

---

## 1. User-facing class allocation workflow

```text
Admin (masters)
  Academic Year (current)  →  Class + Sections  →  Subjects (campus catalogue)
        │
        ▼
PRM / Admin
  Admission → Enroll student
  Student starts placement_status = pending (no section / roll yet)
        │
        ▼
Principal
  Assign Coordinator grade bands (which grades a coordinator may place)
        │
        ▼
Coordinator (band) or Principal / Director / Admin (bypass)
  Section Assignment: pick section → auto roll → placement_status = placed
        │
        ▼
Principal
  Teacher Allocation: class teacher (optional) + teaching classes + subjects + class/section/subject mappings
        │
        ▼
Teacher / Student / Parent portals
  Teacher sees roster scoped to class-teacher sections + allocation mappings
  Student/Parent see class/section only after placed
```

### Navigation (existing roles — no new roles invented)

| Step | Role code | Screen |
|---|---|---|
| Academic years | `admin` | `/admin/class/academic-years` |
| Classes / sections | `admin` | `/admin/class/class-details` |
| Subjects | `admin` | `/admin/class/subjects` |
| Coordinator grade bands | `principal` | `/principal/coordinator-grade-bands` |
| Section assignment | `coordinator` | `/coordinator/student-placement` (+ `/place/:id`, `/promote`) |
| Placement override | `principal` | `/principal/student-allocation-approval` |
| Teacher allocation | `principal` | `/principal/academic/teacher-allocation` |
| Teacher assigned classes | `teacher` / `coordinator` | `/teacher/...` Assigned Class / attendance (scoped) |

### Permissions reused (matrix)

| Permission | Who (allocation-relevant) |
|---|---|
| `masters.read` / `masters.write` | Admin masters for years/classes/sections/subjects |
| `students.place` / `students.promote` | `coordinator`, `principal`, `director` (+ admin bypasses via role sets in placement) |
| Academics collection write for `teacher-allocations` | `principal`, `director`, `admin`, `superadmin`, `managing_director` |
| Teacher roster scope | Derived from `sections.class_teacher_user_id` **and** `academics_records` collection `teacher-allocations` |

### Persistence model

| Concern | Storage |
|---|---|
| Academic year | `academic_years` (`is_current`) |
| Class / section / class teacher FK | `school_classes`, `sections` (`class_teacher_user_id`) |
| Subjects | `subjects` (campus-wide catalogue) |
| Student placement | `students` (`class_id`, `section_id`, `roll_number`, `placement_status`, `academic_year_id`) |
| Coordinator bands | `coordinator_grade_bands` |
| Teacher ↔ class/subject mappings | `academics_records` where `collection = 'teacher-allocations'` (JSON body) |
| Promotion history | internal `academics_records` collection `student-promotions` |

---

## 2. Scenario results

| # | Scenario | Result | Evidence |
|---|---|---|---|
| 1 | Select correct academic year | **PASS (API / Admin UI wired)** — current year drives class listing and placement year fallback | A (`test_class_details_*`), C (`AcademicYears.jsx`, `placement.current_academic_year`) |
| 2 | Create/select class and section | **PASS** — create/list/edit class + sections persist and reload | A (`test_class_details_api`, `test_class_details_edit` — capacity/room/class teacher saved) |
| 3 | Subjects exist for class | **PARTIAL** — subjects are a **campus catalogue**, not enforced per class. Teacher allocation mappings can name any subject string; no server check that subject belongs to that class | C (`Subjects.jsx` → `/masters/subjects`; allocation validate is FE-only) |
| 4 | Allocate teacher to class/subject | **PARTIAL** — PUT `/api/v1/academics/teacher-allocations` persists JSON and reloads (**PASS** A). UI save uses fire-and-forget `.catch(() => {})` so **API failure can look successful** (**FAIL** C). Class-teacher choice in allocation UI does **not** write `sections.class_teacher_user_id` (**FAIL** C dual SoT) |
| 5 | Assign student to class/section | **PASS (API)** — `POST /api/v1/students/{id}/place` sets section, roll, `placed`; coordinator band + capacity enforced | A (multiple academic suites place via principal), C (`placement.place_student`) |
| 6 | Save + refresh | **PASS** for masters + placement (DB). **PARTIAL** for teacher allocation (DB OK if PUT succeeds; UI may hide failure) | A/C |
| 7 | Reopen screens — data remains | **PASS** for placement/class details when API mode on. Teacher allocation hydrates from API when auth on; offline falls back to demo `DEFAULT_ALLOCATIONS` | C |
| 8 | Teacher sees only assigned classes | **PASS (backend scope)** — `_teacher_roster_scope` uses class-teacher FK **or** matching teacher-allocations row | A (privacy/access suites historically), C (`students.py`) |
| 9 | Student/parent class info | **PASS when placed** — portals keep `placementStatus`; awaiting notice until placed | C/A (`test_frontend_fixes_static` placementStatus mapping) |
| 10 | Admin / academic management views | **PASS** — principal/director/admin can place; only full writers change teacher-allocations; teacher **403** on replace | A (`test_academics_collections`) |
| 11 | Invalid / duplicate / unauthorized | **PASS (mostly)** — FE blocks duplicate class-teacher and mapping conflicts; capacity on place; coordinator class mismatch 400; teacher cannot PUT allocations; whole-collection replace rejects duplicate ids | C/A |
| 12 | Change allocation does not silently corrupt | **PARTIAL** — placement/promote audited; promote once per year. Teacher allocation **full-collection replace** can wipe peers if client sends incomplete list after a failed hydrate. No automatic sync to `sections.class_teacher_user_id`, so Class Details and Allocation can disagree | C |

### Automated tests run this pass (isolated SQLite, no live DB)

```text
99 passed — test_academics_collections, test_class_details_api,
            test_class_details_edit, test_students, test_frontend_fixes_static
```

Note: `test_academic_access_phase2/3a` and `test_academic_privacy` failed to collect in this environment because `tests.conftest` resolves to a **site-packages** shadow module (tooling issue, not product). Those suites exist in-repo and previously covered allocation scoping.

Browser scenarios 4/7/8 UI walkthrough: **NOT RE-RUN** this pass (prior UAT left teacher allocation **NOT RUN**).

---

## 3. Confirmed issues

### CA-01 — Teacher allocation UI can hide save failures  
**Where:** `src/Pages/Principal/TeacherAllocation/teacherAllocationData.js` → `saveAllocations`  
**Cause:** `replaceAcademicsCollectionApi(...).catch(() => {})` swallows errors; memory/UI still updates.  
**Smallest safe fix:** Await PUT; on failure revert memory, toast error, do not emit success. Add static test that `.catch(() => {})` is absent.  
**Verify:** Unit/static + Principal allocate → stop API → expect error toast; restart API → reload shows prior server data.

### CA-02 — Dual source of truth for “class teacher”  
**Where:** Allocation UI (`teacher-allocations` JSON) vs Class Details / masters (`sections.class_teacher_user_id`)  
**Cause:** Saving an allocation never PATCHes the section’s `class_teacher_user_id`. Backend roster correctly unions both, so behaviour looks OK until one side is cleared.  
**Smallest safe fix:** On successful allocation save (and clear), sync section class-teacher FK for that academic year/class/section (or make Allocation UI call the existing section PATCH used by Class Details). Keep a single write path.  
**Verify:** Allocate class teacher → GET section shows same user; clear allocation → section FK cleared; attendance/teacher scope still correct.

### CA-03 — Offline fallback uses hardcoded demo allocations  
**Where:** `getAllocations()` when API auth off → `DEFAULT_ALLOCATIONS`  
**Cause:** Local demo seed treated as live data.  
**Smallest safe fix:** When API mode expected but offline, return `[]` + explicit “unavailable” banner; keep demos behind an explicit demo flag only.  
**Verify:** Static test that production API-auth path never reads `DEFAULT_ALLOCATIONS`.

### CA-04 — Subjects not bound to class on the server  
**Where:** Teacher allocation mappings; marks later choose subject freely  
**Cause:** Masters subjects are campus-global; allocation validation is frontend-only.  
**Smallest safe fix (Module 1):** Optional — validate mapping subject against `/masters/subjects` names on PUT `teacher-allocations` (warn or 422). Do **not** invent per-class subject tables unless product requires it.  
**Verify:** PUT allocation with unknown subject → 422 (if enforced) or documented accepted free-text.

### CA-05 — Full-collection replace race / partial hydrate  
**Where:** `academics_collections.replace_records` deletes all campus rows then inserts payload  
**Cause:** Correct for “SoT put”, but FE must always PUT the **full** list after hydrate. Failed hydrate + save of one teacher can wipe others.  
**Smallest safe fix:** Block save until hydrate succeeds; or switch to per-employee upsert endpoint (larger change — prefer hydrate gate first).  
**Verify:** Two-teacher fixture; fail first GET then save one → must not delete the other (with gate: save disabled).

---

## 4. What already works (do not rewrite)

- Academic year + class/section CRUD with capacity, room, class-teacher FK (**A**).  
- Enrol → `pending` → place → `placed` + roll; coordinator grade band; principal bypass (**C/A**).  
- Promote next-grade-only + once-per-year guard (**C**).  
- Teacher-allocations API read/write + teacher forbidden to replace (**A**).  
- Teacher roster scope from FK **or** allocations JSON (**C**).  
- Coordinator placement routes and sidebar present (**C**; older “no route” finding obsolete).  
- Portal `placementStatus` mapping kept so placed students are not stuck on “awaiting section” (**A** static).

---

## 5. Dependencies before Timetable module

1. **CA-01** fixed or principal trained to confirm reload — otherwise timetables built on “ghost” allocations.  
2. **CA-02** resolved or operational rule: “set class teacher only in Class Details **or** only in Allocation, and document which feeds timetable.” Timetable subject→teacher mapping today reads allocation/timetable JSON, not only section FK.  
3. Current academic year + classes/sections for target grades must exist before timetable create.  
4. Teacher `employeeId` in allocations must match HR employee code/email used by `resolveOwnTeacherProfile` / `_teacher_roster_scope`.  
5. Students need `placed` only for portal class views — timetables for staff can exist earlier, but parent/student publish rules require approved timetable + matching class/section.

**Verdict:** Class/teacher allocation is **usable via API and largely wired in UI**, but **not fully verified for production handoff** until CA-01/CA-02 are fixed and a Principal browser pass confirms save → refresh → teacher scope.

---

## 6. Recommended next steps (after you approve fixes)

1. Fix CA-01 (no silent catch) + CA-05 hydrate gate — smallest, highest leverage.  
2. Fix CA-02 sync or document single write path.  
3. Isolated browser UAT: academic year → class/section → subject list → place one synthetic student → allocate teacher → reload → teacher login sees only assigned class.  
4. Then start Timetable module.

**No code changes, commits, or live DB writes were made in this audit pass.**
