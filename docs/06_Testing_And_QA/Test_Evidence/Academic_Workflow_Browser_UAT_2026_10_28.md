# QMIS ERP — Academic workflow browser UAT (28 Oct 2026)

**Commit under test:** `6ac09cc` (`main` = `qmis/main`)  
**Mode:** Isolated only — SQLite `backend/local/uat/academic_uat.sqlite` on `:8001` + Vite `:5181`  
**Live `qmis_erp` Postgres:** not written for this UAT  
**Git:** no commit / push from this UAT (`.gitignore` + local `.env.local` only)  
**Passwords:** redacted (demo `@qmis.edu` seed passwords; synthetic UAT family used `example.com` accounts)

---

## Environment

| Check | Result |
|---|---|
| Git status at start | Clean vs `qmis/main` at `6ac09cc` + untracked local UAT helpers/logs |
| Isolated API `:8001` | Started with `ENVIRONMENT=development`, SQLite URL, `CORS_ORIGINS` includes `:5181` (env override; `.env` not edited) |
| Vite `:5181` | `VITE_API_BASE_URL=http://127.0.0.1:8001/api/v1` via `.env.local` (gitignored) |
| Live `:8000` | Left running; **not** used for UAT writes |
| Client sign-off | **Not recommended** — see blockers |

---

## Workflow case results

| ID | Stage | Role / page | Expected | Actual | Status |
|---|---|---|---|---|---|
| UAT-01 | Auth / landing | Admin → Sign-in → Admin Admissions | Login + land on admissions | Login succeeded when React controlled inputs received native `input` events; landed `/admin/front-office/admission-list` with sidebar (Admissions, Class Details, …). `browser_fill` alone did not sync React state. | **PASS** (with automation note) |
| UAT-02 | Auth persistence | Full page reload / hard navigate with session | Stay signed in | After reload, `/auth/me` returned **401**; UI showed “session has expired”. Isolated API then logged SQLite `InterfaceError` on permissions query and later **crashed** (process exit). | **FAIL** |
| UAT-03 | Masters | Admin Class Details | Classes/sections usable | Seeded current academic year + Grade 7 / section A via API on isolated DB (browser create **NOT RUN** this pass). | **NOT RUN** (API setup only) |
| UAT-04 | Admission / enrol | Admin admissions | Create + enroll synthetic child | API created `ADM-0001` **Uat Meera**, parent/student portal users, password change completed. Browser create-form **NOT RUN**. List briefly shown empty before seed; post-seed browser re-check blocked by UAT-02. | **PARTIAL** |
| UAT-05 | Placement | Principal place API | `placement_status=placed`, section A | API place as `principal@qmis.edu` → placed / A. Browser placement UI **NOT RUN**. | **PARTIAL** |
| UAT-06 | Coordinator placement route | `/coordinator/student-placement` | Screen available | Route **exists** in `CoordinatorRoutes.jsx` (`PendingPlacementList` / `PlaceStudent`). Browser open **NOT RUN** (session instability). Prior audit “no route” is **outdated in code**. | **NOT RUN** (code review PASS for route presence) |
| UAT-07 | Teacher allocation | Principal/Teacher UI | Persist mapping | **NOT RUN** | **NOT RUN** |
| UAT-08 | Timetable / lesson plans | Teacher/Principal UI | Create + persist | **NOT RUN** | **NOT RUN** |
| UAT-09 | Examination | Exam create + Director approve | Approval gate | **NOT RUN** | **NOT RUN** |
| UAT-10 | Marks entry + approval chain | Teacher → Coord → Principal → Director | Ordered approvals | **NOT RUN** | **NOT RUN** |
| UAT-11 | Results + portals | Parent/Student UI | Published result visible | **NOT RUN** in browser. Synthetic parent/student logins API **PASS** (`/auth/me` 200 after password change). | **PARTIAL** (API login only) |
| UAT-12 | Unauthorized create admission | Principal/Teacher/Parent/Student | 403 | API: all non-admin roles **403**; admin **201**. | **PASS** |
| UAT-13 | Forced password change | New parent/student | Must change before continue | API `must_change_password` then change-password **PASS** for UAT family. Browser **NOT RUN**. | **PARTIAL** |
| UAT-14 | Role landing paths | Code `ROLE_HOME_PATHS` | Admin → admission-list; parent/student portals | Confirmed in code; browser landings beyond admin **NOT RUN**. | **PARTIAL** |

---

## Known-gap investigation

| Gap | Finding |
|---|---|
| Coordinator placement screen | **Route present** in current code (`/coordinator/student-placement`). Browser exercise blocked by session/API crash. |
| Class/section validation | **NOT RUN** in browser |
| Re-placement / roll duplicates | **NOT RUN** |
| Teacher allocation / timetable / LP | **NOT RUN** |
| Exam / marks approval sequence | **NOT RUN** |
| Published results visibility | **NOT RUN** (no exam/marks published this pass) |
| Isolated API SQLite stability | **FAIL** — `/auth/me` hit `sqlite3.InterfaceError: bad parameter` on permissions join; uvicorn process later exited. Causes false “session expired” in UI. |

---

## Defects (this UAT)

| Sev | Defect | Repro | Fix this pass? |
|---|---|---|---|
| **Critical** | Isolated SQLite API: `/auth/me` can 401 with SQLAlchemy `InterfaceError` on role permissions; server may crash | Run academic UAT against SQLite `:8001`, login, hard-navigate authenticated routes | **No** — needs dedicated SQLite UUID/threading fix; not applied (avoid risky mid-UAT change without green matrix) |
| Medium | Vite default `.env` points at `:8000`; `:5181` needs CORS allow-list | Open `:5181` without `CORS_ORIGINS` override | Workaround only (env + `.env.local`); no permanent `.env` edit |
| Low | Automation: `browser_fill` does not update React controlled login fields | Fill email/password via tool without native `input` events | N/A (test harness) |

**No academic product code fixes committed.** `.gitignore` updated to ignore `.env.local` / `.env.*.local`.

---

## Synthetic data on isolated DB only

| Item | Value (non-secret) |
|---|---|
| Admission | `ADM-0001` / id `678f7e10-…` |
| Student | Uat Meera / id `d7d55902-…` / placed Grade 7-A |
| Parent email | `uat.parent.meera@example.com` |
| Student email | `uat.student.meera@example.com` |

---

## Tests / build

| Check | Result |
|---|---|
| Related pytest (earlier same day on mainline) | Admissions/finance subset previously green |
| Full academic browser stages | Incomplete — see NOT RUN |
| Frontend production build | See follow-up command in session (if run) |

---

## Remaining blockers

1. Complete browser click-through for Masters → Exam → Marks → Results on a **stable** isolated DB (Postgres clone preferred; SQLite currently unstable).  
2. Fix SQLite `/auth/me` InterfaceError before relying on SQLite for UAT.  
3. Exercise coordinator placement UI, teacher allocation, timetable, lesson plans, exam approval, marks chain, parent/student result screens in browser.  

---

## Client sign-off recommendation

**Not ready for academic client sign-off.**  
Evidence shows admin sign-in and admissions shell work, API enroll/place and role denials work on isolated data, but **critical session/API instability** and **most academic stages not browser-exercised** after `6ac09cc`.
