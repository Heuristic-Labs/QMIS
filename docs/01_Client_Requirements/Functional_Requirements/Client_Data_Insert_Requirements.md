# QMIS — Client Data Insert Requirements (Workflow UAT)

**Purpose:** What the school / client must enter so teams can walk real workflows (admission → class → marks → parent view, transport, fees, store, gate, etc.).  
**Date:** 2026-11-04  
**Rule:** Insert **masters first**, then people, then day-to-day transactions. Wrong order causes empty dropdowns and “Unknown subject” errors.

---

## 0. All data we need (complete list)

### A. Login / role accounts
- Super Admin, Admin  
- PRM (Front Office)  
- Principal, Coordinator, Teacher, Director  
- Parent portal user(s), Student portal user(s)  
- Transport Manager, Driver  
- Stationery Store Manager, Gate Keeper, Gate Keeper Manager  
- Housekeeping / Canteen / Library / IT (if those portals are tested)  
- HR, Account Head / Finance (if fees/HR workflows are tested)

### B. Academic master data
- Academic year (e.g. 2026-27)  
- Classes / grades (Grade 1 … Grade 12 as used by the school)  
- Sections per class (A, B, …)  
- Subjects (exact names: English, Mathematics, Computer Science, Science, …)

### C. Staff / employee data
- Full name, employee code/ID  
- Login email (must match allocation / attendance linking)  
- Mobile, designation, department  
- Joining date / basic HR fields as required  
- Teacher ↔ class / section / subject **allocation**

### D. Student details
- Full name, DOB, gender  
- Admission number / student code  
- Academic year, class, section (after placement)  
- Contact phone, address  
- Photo / documents (if school collects them in admission)  
- Student portal email (if student login is used)  
- Sibling / transport / hostel flags if used

### E. Parent / guardian details
- Father / Mother / Guardian name(s)  
- Mobile number(s), email (portal login)  
- Address, ID details as per school policy  
- **Parent ↔ student (child) link** (required for parent app)

### F. Admission / Front Office
- Admission enquiry records  
- Full admission form data  
- Enrolment (creates student record + optional parent/student logins)  
- Re-enrolment data (if testing that flow)  
- Student / parent / staff database entries as maintained by PRM

### G. Report card / exams / results
- Exam name / type (unit test, term, …)  
- Exam timetable / schedule (dates, subjects, section)  
- Director approval of exam schedule  
- Marks per student per subject (max marks + scored marks)  
- Approval chain completion (publish)  
- Optional: marks correction requests after publish

### H. Attendance
- Daily / session student attendance for placed classes  
- Staff own attendance (HR-linked) where tested

### I. Finance / fees
- Fee heads (tuition, transport, books, …)  
- Fee structure / amounts by class or category  
- Academic year on fee records  
- Student fee dues / invoices  
- Payments / receipts (cash collect or online)  
- Concessions / discounts if used  
- Transport fee linkage if charged via finance

### J. Transport information
- Driver details (name, license, contact, login)  
- Vehicles (number, type, capacity, status)  
- Routes and stops  
- Student ↔ route / vehicle assignment  
- Driver duty / trip records (if live tracking tested)  
- Fuel / maintenance requests (optional)

### K. Store / inventory
- Product / item master (name, code, unit, quantity, reorder level, cost)  
- Stock requests / approvals  
- Issue & return transactions  
- Purchase / procurement records (if purchase workflow tested)  
- Material gate pass (if product-out tested)

### L. Gate / security
- Visitor register (name, purpose, host, in/out time)  
- Gate keeper duty assignments (with **login email**)  
- Student / hostel / material gate passes  
- Incidents / handover / vendor logs (if those screens are tested)

### M. Other non-academic (as needed)
- Library: books, members, issues  
- Housekeeping: schedules, inventory, lost & found  
- Canteen: menu / inventory / orders  
- IT: assets / support tickets  
- File Room / CCTV / PRO registers (if those portals are in scope)  
- Announcements, calendar events, leave requests

### N. Documents & communication (optional UAT)
- Student / employee document uploads  
- Announcements to roles  
- In-app notifications after publish / approvals  

**Without A–E + placement + allocation, most academic and parent workflows will look “empty” even if the software is working.**

---

## 1. Insert order (do not skip)

```
1. Users & roles (who can log in)
2. Academic masters (year, class, section, subject)
3. HR / staff directory (teachers linked to logins)
4. Students + parents (admission / enrol / link)
5. Placement (student → class + section)
6. Teacher allocation (teacher → class/section/subject)
7. Finance masters + fee structures / student fees
8. Transport (vehicles, routes, drivers, student assignment)
9. Exams → marks → publish (report card path)
10. Ops modules (store inventory, gate visitors, HK, etc.)
```

---

## 2. Foundation — users & campus access

| What to create | Who creates | Why needed |
|---|---|---|
| Admin / Super Admin | Privileged bootstrap | Masters, user creation |
| PRM, Principal, Coordinator, Teacher, Director | Super Admin / Admin User Creation | Admission, allocation, exams, approvals |
| Parent & Student portal logins | On **enrol** (or staff parents/students APIs) | Parent/student apps |
| Ops roles (Store, Gate, Transport, HK, Library, …) | Admin / Super Admin as allowed | Non-academic portals |

**Minimum for academic UAT:** Admin, PRM, Principal, Coordinator, Teacher, Director, 1 Parent, 1 Student.

---

## 3. Academic masters (Admin)

| Data | Example | Blocks if missing |
|---|---|---|
| **Academic year** | `2026-27` | Exams, placement, fees year filters |
| **Classes / grades** | Grade 1 … Grade 12 | Admission, placement, timetable |
| **Sections** | A, B (per class) | Placement, attendance, marks |
| **Subjects** | Mathematics, English, Computer Science, … | Teacher allocation, mark entry, sample questions |

> Subjects must match **exact names** used in allocation (e.g. `Mathematics` not free-text `Maths` if master says Mathematics).

---

## 4. Staff / HR details

| Data | Why |
|---|---|
| Employee name, email, designation, department | Directory, allocation, leave |
| Link staff email ↔ login user | Teacher portal assignments, My Attendance |
| Class teacher / teaching subjects (via **Teacher Allocation**) | Sample questions, mark entry scope, Assigned Class |

**Minimum:** 1 teacher with email = teacher login, allocated to Grade X / Section Y / Subject Z.

---

## 5. Student details

| Field group | Examples |
|---|---|
| Identity | Full name, DOB, gender, admission no / student code |
| Academic | Academic year, class, section (after placement) |
| Contact | Phone, address |
| Documents | As required by admission checklist |
| Portal | Student login email (if student app used) |

**Path:** PRM/Admin → Enquiry → Admission → **Enrol** → Coordinator/Principal **placement**.

Without **placement**, mark entry and many class filters stay empty or blocked.

---

## 6. Parent details

| Field group | Examples |
|---|---|
| Identity | Father/Mother/Guardian name |
| Contact | Mobile, email (portal login) |
| Link | Parent ↔ one or more children (student IDs) |
| Address / ID | As school policy |

**Path:** Set parent account at **enrol**, or maintain via Parent Database / staff parents APIs.

Without parent↔child link, parent app shows no child / no results / no fees for that student.

---

## 7. Report card / exams / results path

Insert / run in this order:

1. Subjects + teacher allocation  
2. **Examination** (Principal) + Director **approve** timetable  
3. Teacher **marks batch** (exam + subject + section + students)  
4. Approvals: Coordinator → Principal → Director (**publish**)  
5. Parent/Student open **Exam Results**

| Data needed | Notes |
|---|---|
| Exam name / type / dates / section schedule | Must be approved before practical mark use |
| Max marks, student marks | Per subject batch |
| Academic year consistent | Same year on exam, placement, fees |

**Report card** in QMIS = published marks/results for the student (not a separate offline PDF master unless your school exports separately).

---

## 8. Transport information

| Data | Who | Why |
|---|---|---|
| Drivers | Transport Manager | Duties, vehicle link |
| Vehicles | Transport Manager | Routes, tracking |
| Routes + stops | Transport Manager | Assignment, fees |
| Student ↔ route assignment | Transport Manager | Parent/student bus view |
| Driver duties | Transport Manager / Driver | Live trip |

**Minimum:** 1 vehicle, 1 route, 1 driver, 1 student assigned to that route.

---

## 9. Finance details

| Data | Why |
|---|---|
| Fee heads / fee structure / academic year | Collect & show dues |
| Student fee ledger / invoices | Parent pay / Account Head collect |
| Payment records (collect or gateway) | Receipts, status |
| Concessions / transport fee (if used) | Correct balances |

**Minimum for UAT:** 1 enrolled + placed student with a fee line (tuition or transport) and one successful collection or online payment path.

> Do not rely on frontend “Paid” buttons alone — trusted status is backend/webhook for online pay.

---

## 10. Other modules (optional but useful for full school UAT)

| Module | Seed / insert |
|---|---|
| **Attendance** | Students placed in class; teacher/coordinator mark attendance |
| **Leave** | Staff HR profiles; leave requests |
| **Library** | Books, members |
| **Store** | Inventory items (name, qty, reorder), then requests / issue-return |
| **Gate / Security** | Visitors, duty assignments (assignee **login email**), gate passes |
| **Housekeeping / Canteen / IT** | Inventory / tickets as per portal |
| **File Room / CCTV / PRO** | Registers / cases if those portals are in scope |
| **Announcements / Calendar** | Optional communications UAT |

---

## 11. Suggested minimum dataset (one “happy path”)

| # | Record | Count |
|---|---|---|
| 1 | Academic year + 1 class + 1 section | 1 each |
| 2 | Subjects | ≥ 3 (e.g. English, Mathematics, Computer Science) |
| 3 | Staff logins | Admin, PRM, Principal, Coordinator, Teacher, Director |
| 4 | Teacher allocation | Teacher → that class/section + subjects |
| 5 | Students | ≥ 2 placed in same section |
| 6 | Parents | ≥ 1 linked to those students |
| 7 | Exam + approved schedule | 1 |
| 8 | Published marks | 1 subject batch |
| 9 | Fee line + 1 payment | 1 student |
| 10 | Transport route + assignment | 1 student |
| 11 | Store item + 1 issue | optional |
| 12 | 1 visitor / 1 gate duty | optional |

With this set, client can catch: **admission → parent login → class → exam → report/results → fees → transport**.

---

## 12. Common client mistakes

| Mistake | Symptom |
|---|---|
| Subjects not in Admin masters | “Unknown subject …” in allocation |
| Teacher not allocated | “No assigned subjects” on Sample Questions / deliverables |
| Student not placed | Empty class lists / mark entry blocked |
| Parent not linked to child | Parent portal empty |
| Exam not Director-approved | Marks / schedule issues |
| Using demo/localStorage only | Data disappears after refresh on live API mode |

---

## 13. Who enters what (RACI lite)

| Role | Owns data entry |
|---|---|
| **Admin / Super Admin** | Users, class/section/subject masters |
| **PRM** | Enquiry, admission, enrol, parent/student basics |
| **HR** | Employee directory (where used) |
| **Coordinator / Principal** | Placement, allocation, exams |
| **Teacher** | Marks, class deliverables |
| **Account Head** | Fee structures, collections |
| **Transport Manager** | Fleet, routes, assignments |
| **Store / Gate** | Inventory, visitors, duties |

---

**Note:** This is an operational checklist for UAT data. It does not replace school policy (ID proofs, fee rules, section naming A1/A2/AEP/NA, etc.). Confirm naming with Admin before bulk upload.
