# Engine 1 Individual Portfolio & Gate 0–4 Document

**Student Name:** Shalina (Member 1)  
**Allocated Engine:** **Engine 1 — Data & Integrity (Database Management Systems)**  
**Project Title:** **CIARS (SCIRAS)** — Smart College Infrastructure & Resource Allocation System  
**Theme:** **Theme 2 — Search and Ranking System**  
**Institution:** Department of BCA · KLE Technological University, Hubballi  
**Course:** Foundation Integration Course (Four Themes · Four Engines · Five Gates · 50 Marks)  

> **Core Engine 1 Responsibility:** *"Tables, keys and constraints. Makes sure bad data cannot get in, even if the form is skipped."*

---

## Master Progress Overview (Stages S0–S7 · Five Gates · 50 Marks)

| Stage | Sprint | Gate | Marks | CO | What Shalina (Engine 1) Produced |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **S0** | — | **Gate 0** | **05** | `CO1` | Real user interviews/observation (Coordinator, Faculty, Admin, Maintenance, Student), current manual workflow vs. proposed CIARS scope, The One Rule, and Integration Map v1 |
| **S1** | — | **Gate 1** | **10** | `CO2` | Data-focused Functional Requirements (`FR-01`–`FR-10`), Data Limits & Constraint Matrix (Form vs. Service vs. DB), and User Stories |
| **S2 → S3** | Sprint 1 | **Gate 2** | **10** | `CO3` | Four-Engine architecture diagram, complete 25-table ER model with PK/FK/Unique/`CHECK` constraints, normalization justification, Engine 1→2 data contract, Integration Map v2 |
| **S4 → S5** | Sprint 2 | **Gate 3** | **15** | `CO4` | Implemented all 25 SQLAlchemy models (`app/models/`), `READ COMMITTED` + `FOR UPDATE` locking, additive `upgrade-*` migrations, BCA 5th Sem Div A seed data, and direct DB constraint-refusal tests |
| **S6 → S7** | Sprint 3 | **Gate 4** | **10** | `CO5` | Fixed `session_version` migration, MySQL isolation stale-read design, seed idempotency, and SQLite teardown lock; verified full 79-test integration, filled Gate Assessment Sheets & Viva Q&A |

---

## GATE 0 — Understand the Problem, Scope & Integration Map v1
*(Stage S0 · Weeks 1–2 · 5 Marks · Course Outcome: CO1)*

### 1. Who Has the Problem (Real Users)
1. **Resource / Timetable Coordinator:** Manually tracks classroom schedules, lab sessions, and ad-hoc faculty requests across spreadsheets and printed registers; clashes between regular lectures and guest events are caught late.
2. **Faculty Members:** Request rooms or projectors by phone/paper without knowing live room capacity, equipment health, or whether a timetable class occupies the room; when a room is busy, they have no ranked alternatives.
3. **Administrator:** Approves room bookings manually without an audit trail or simultaneous-booking protection.
4. **Maintenance Staff:** Logs broken projectors/rooms separately, so rooms under repair still get booked by mistake.
5. **Students (5th Sem BCA Div A):** Need one reliable place to see their weekly timetable, assigned lecturers per subject, and any cancelled/replacement/extra classes.

### 2. How It Works Now vs. Proposed System
- **Current Manual Process:** Timetable is static on paper/PDF (`LHC-301`, `LHC-207`); room availability is checked by calling staff or walking to rooms; oversized halls (e.g., 250-seat auditorium) get allocated to small 50-student sessions while equipment shortages or maintenance issues are discovered on the day of the event.
- **Proposed CIARS System:** Stores all rooms, equipment stock, maintenance tickets, timetables, exceptions, and bookings in a normalized relational SQL database with strict constraints, paired with a constraint-based search and weighted `0–100` ranking engine.

### 3. Project Scope & The One Rule (Theme 2)
- **Theme 2 Core Question:** *"Why does this result come first — did you decide that, or did the database?"*
- **The One Rule (in one sentence):**  
  > *A facility is returned and ranked (`0–100` using configurable Equipment, Capacity-Fit, and Building weights) **only if** it is active, operational, maintenance-free, meets capacity and healthy equipment stock, and has zero overlaps with confirmed bookings or live timetable occurrences—and every rule is backed by database keys and constraints so invalid or conflicting records can never be stored.*

### 4. Integration Map v1 (Five Subjects in CIARS)

| # | Subject | How It Appears in CIARS |
| :--- | :--- | :--- |
| **1** | **Database Management Systems (Engine 1 — Shalina)** | 25 normalized SQL tables, Primary/Foreign/Unique/`CHECK` constraints, `READ COMMITTED` isolation, `FOR UPDATE` row locking, `SearchLog` & audit tables |
| **2** | **Data Structures & Programming (Engine 2 — Niyati)** | Hand-built `0–100` weighted scoring with `1.25×` capacity decay, `dict`/`set` $O(1)$ equipment & clash lookups, interval overlap (`s1 < e2 and e1 > s2`), MRR analytics |
| **3** | **Web Technologies (Engine 3 — Misbah)** | Flask Blueprints, 6 role-based dashboards, WTForms + CSRF, `@roles_required`, `session_version` logout invalidation, Crimson Noir sidebar UI |
| **4** | **Software Engineering & SDLC (Engine 4 — Vaibhavi)** | Requirements (`FR` list), 79 automated `unittest` cases, Test Table, Defect Log, Root Cause Notes, Git Gate progression |
| **5** | **Object-Oriented Programming (All Engines)** | SQLAlchemy ORM model classes with encapsulation (`set_password`, `check_password`, `@property` helpers), custom domain exceptions (`AllocationError`, `TimetableError`), modular service classes/functions |

### 5. Gate 0 Assessment Sheet (Self-Check — Engine 1)

| # | What You Must Bring | CO | You (Y/P/N) | Where It Is | Mentor (Y/P/N) | Marks |
| :--- | :--- | :--- | :---: | :--- | :---: | :---: |
| G0-1 | Real users identified & current process mapped | `CO1` | Y | Section 1 & 2 above | | / 1.5 |
| G0-2 | Clear scope and "The One Rule" written before coding | `CO1` | Y | Section 3 above | | / 1.5 |
| G0-3 | Integration Map v1 showing all 5 subjects | `CO1` | Y | Section 4 above | | / 2.0 |

---

## GATE 1 — Requirements Specification, Data Limits & User Stories
*(Stage S1 · Weeks 3–4 · 10 Marks · Course Outcome: CO2)*

### 1. Functional Requirements (FR List — Engine 1 Data & Integrity Focus)

| ID | Requirement | Integrity / Data Rule Enforced |
| :--- | :--- | :--- |
| **FR-01** | Store users with unique emails and role links | `users.email` (`UNIQUE`), `users.role_id` (`FK -> roles.id` NOT NULL), hashed passwords only |
| **FR-02** | Maintain departments, facilities, and capacity limits | `facilities.facility_code` (`UNIQUE`), `capacity > 0` (`CHECK`), `department_id` (`FK`) |
| **FR-03** | Track equipment inventory & room assignments | `total_quantity >= 0` (`CHECK`), `uq_facility_equipment(facility_id, equipment_id)`, `quantity > 0` (`CHECK`), assigned sum `<= total_quantity` |
| **FR-04** | Log maintenance issues with target validation & cost fields | Must reference a `facility_id`, `equipment_id`, or both; open tickets block facility availability |
| **FR-05** | Store facility allocation requests with valid times & headcount | `reference_code` (`UNIQUE`), `expected_attendees > 0` (`CHECK`), `end_time > start_time` (`CHECK`) |
| **FR-06** | Maintain two-step allocation & immutable decision history | Separate `allocations` (`Approved`/`Confirmed`/`Cancelled`) and `allocation_decisions` audit log |
| **FR-07** | Store academic hierarchy (Years, Terms, Programs, Groups, Subjects) | `end_date > start_date` (`CHECK`), `uq_term_year_code`, `uq_student_group_cohort`, `semester_number > 0`, `credits > 0` |
| **FR-08** | Store weekly recurring timetable + multi-faculty/equipment links | `ck_tt_entry_time_order`, `ck_tt_entry_dates`, `day_of_week` `0..6`, `uq_tt_entry_faculty`, `version` optimistic lock |
| **FR-09** | Support dated timetable exceptions without deleting weekly patterns | `timetable_exceptions` (`Cancelled`, `Replacement`, `Additional`) + `timetable_change_history` |
| **FR-10** | Log search queries & user rank selections for Theme 2 evaluation | `search_logs` table storing `ranking_profile`, `weights_json`, `eligible_count`, `top_facility_id`, `selected_facility_id`, `selected_rank` |

### 2. Data Limits & Validation Matrix (Form vs. Service vs. Database)

| Data Rule / Limit | Checked in Web Form? | Checked in Service? | Enforced in Database (Engine 1)? |
| :--- | :---: | :---: | :--- |
| Facility capacity must be positive (`> 0`) | Yes (`NumberRange`) | Yes (`InfrastructureError`) | **Yes:** `ck_facilities_capacity_positive` |
| Equipment stock cannot be negative (`>= 0`) | Yes (`NumberRange`) | Yes (`InfrastructureError`) | **Yes:** `ck_equipment_qty_nonneg` |
| One equipment item assigned once per room | — | Yes (upsert logic) | **Yes:** `uq_facility_equipment` |
| Request end time must be after start time | — | Yes (`AllocationError`) | **Yes:** `ck_alloc_req_time_order` |
| Expected attendees must be positive (`> 0`) | Yes (`NumberRange`) | Yes (`AllocationError`) | **Yes:** `ck_alloc_req_attendees_pos` |
| Academic year & term dates valid (`end > start`) | — | Yes (`AcademicFoundationError`) | **Yes:** `ck_acad_year_dates`, `ck_acad_term_dates` |
| No duplicate student cohort in a year | — | Yes (`AcademicFoundationError`) | **Yes:** `uq_student_group_cohort` |
| Timetable weekday strictly `0..6` | Yes (`SelectField`) | Yes (`TimetableWorkingDay`) | **Yes:** `ck_tt_entry_dow` |
| No orphan requests, facilities, or bookings | Yes (dropdowns) | Yes (`db.session.get`) | **Yes:** `FOREIGN KEY` constraints on every child table |

### 3. User Stories
- **US-01 (Faculty):** *As a Faculty member, I want to search rooms by date, time, attendees, and required equipment so I get ranked rooms with reasons why others were excluded.*
- **US-02 (Administrator):** *As an Administrator, I want two-step Approve → Confirm booking with row locking and a decision audit log so concurrent approvals never double-book a room.*
- **US-03 (Coordinator):** *As a Coordinator, I want to schedule recurring classes and dated exceptions (`Cancelled`, `Replacement`, `Additional`) while preventing room, faculty, division, and booking clashes.*
- **US-04 (Maintenance Staff):** *As Maintenance Staff, I want open tickets on a room to automatically block new bookings/classes until resolved with resolution details.*
- **US-05 (Student):** *As a 5th Sem BCA Div A Student, I want a dedicated dashboard showing today's classes, assigned lecturers per subject, and any timetable changes.*

### 4. Gate 1 Assessment Sheet (Self-Check — Engine 1)

| # | What You Must Bring | CO | You (Y/P/N) | Where It Is | Mentor (Y/P/N) | Marks |
| :--- | :--- | :--- | :---: | :--- | :---: | :---: |
| G1-1 | Numbered FR list (`FR-01`–`FR-10`) | `CO2` | Y | Gate 1 Section 1 | | / 3.0 |
| G1-2 | Explicit data limits & DB-level enforcement table | `CO2` | Y | Gate 1 Section 2 | | / 4.0 |
| G1-3 | Clear user stories & measurable acceptance criteria | `CO2` | Y | Gate 1 Section 3 | | / 3.0 |

---

## GATE 2 — Architecture, ER Diagram, Normalization & Interfaces (Sprint 1)
*(Stages S2 → S3 · Weeks 5–7 · 10 Marks · Course Outcome: CO3)*

### 1. Four-Engine Architecture Diagram

```mermaid
flowchart LR
    U["Users (6 Roles: Admin, Coordinator, Faculty, Maintenance, Viewer, Student)"] --> E3
    subgraph E3["Engine 3: Interface & Access (Misbah)"]
        R["Routes, WTForms, CSRF, @roles_required, Templates"]
    end
    subgraph E2["Engine 2: Logic & Rule (Niyati)"]
        L["Eligibility Filter, 0-100 Ranking, Clash Detector, State Machine"]
    end
    subgraph E1["Engine 1: Data & Integrity (Shalina)"]
        D["25 SQL Tables, PK/FK, UNIQUE, CHECK Constraints, FOR UPDATE Locks"]
    end
    subgraph E4["Engine 4: Testing & Validation (Vaibhavi)"]
        T["79 Automated Tests, Test Table, Defect Log, Git SDLC"]
    end
    E3 -- "Validated params + actor" --> E2
    E2 -- "Ranked list / clashes / status" --> E3
    E2 -- "ORM queries + row locks" --> E1
    E1 -- "Typed rows / IntegrityError" --> E2
    E4 -. "Verifies all layers" .-> E1
    E4 -. "Verifies all layers" .-> E2
    E4 -. "Verifies all layers" .-> E3
```

### 2. Entity-Relationship (ER) Diagram (Core Schema)

```mermaid
erDiagram
    ROLES ||--o{ USERS : assigns
    DEPARTMENTS ||--o{ USERS : employs
    DEPARTMENTS ||--o{ FACILITIES : owns
    USERS ||--o| FACULTY_PROFILES : has
    USERS ||--o| STUDENT_PROFILES : has
    FACILITIES ||--o{ FACILITY_EQUIPMENT : stocks
    EQUIPMENT ||--o{ FACILITY_EQUIPMENT : assigned_in
    FACILITIES ||--o{ MAINTENANCE_RECORDS : targets
    EQUIPMENT ||--o{ MAINTENANCE_RECORDS : targets
    USERS ||--o{ ALLOCATION_REQUESTS : submits
    ALLOCATION_REQUESTS ||--o{ REQUEST_EQUIPMENT : requires
    ALLOCATION_REQUESTS ||--o{ ALLOCATIONS : produces
    FACILITIES ||--o{ ALLOCATIONS : booked_for
    ALLOCATION_REQUESTS ||--o{ ALLOCATION_DECISIONS : logs
    ACADEMIC_YEARS ||--o{ ACADEMIC_TERMS : contains
    PROGRAMS ||--o{ STUDENT_GROUPS : cohorts
    PROGRAMS ||--o{ SUBJECTS : syllabus
    STUDENT_GROUPS ||--o{ TIMETABLE_ENTRIES : scheduled
    FACILITIES ||--o{ TIMETABLE_ENTRIES : hosts
    TIMETABLE_ENTRIES ||--o{ TIMETABLE_ENTRY_FACULTY : taught_by
    TIMETABLE_ENTRIES ||--o{ TIMETABLE_EXCEPTIONS : overridden_by
```

### 3. Complete 25-Table Inventory & Constraints (Owned by Shalina)

| Domain | Tables & Exact Model Files | Key Constraints (`PK`, `FK`, `UNIQUE`, `CHECK`) |
| :--- | :--- | :--- |
| **Auth & Profiles** | `roles`, `users` (`user.py`), `faculty_profiles` (`faculty_profile.py`), `student_profiles` (`student_profile.py`) | `users.email` UNIQUE, `users.role_id` FK, `faculty_profiles.employee_code` UNIQUE, `student_profiles.roll_number` UNIQUE, `session_version` NOT NULL DEFAULT 1 |
| **Infrastructure** | `departments` (`department.py`), `facilities` (`facility.py`), `equipment` (`equipment.py`), `facility_equipment` (`facility_equipment.py`), `maintenance_records` (`maintenance.py`) | `departments.(code, name)` UNIQUE, `facilities.facility_code` UNIQUE, `ck_facilities_capacity_positive` (`capacity > 0`), `ck_equipment_qty_nonneg` (`total_quantity >= 0`), `uq_facility_equipment`, `ck_facility_equipment_qty_positive` (`quantity > 0`) |
| **Allocations & Analytics** | `allocation_requests` (`allocation_request.py`), `request_equipment` (`request_equipment.py`), `allocations` (`allocation.py`), `allocation_decisions` (`allocation_decision.py`), `search_logs` (`search_log.py`), `notifications` (`notification.py`) | `reference_code` UNIQUE, `ck_alloc_req_attendees_pos` (`expected_attendees > 0`), `ck_alloc_req_time_order` (`end_time > start_time`), `uq_request_equipment`, `ck_request_equipment_qty_pos` |
| **Academic Foundation** | `academic_years` (`academic_year.py`), `academic_terms` (`academic_term.py`), `programs` (`program.py`), `student_groups` (`student_group.py`), `subjects` (`subject.py`) | `ck_acad_year_dates`, `ck_acad_term_dates`, `uq_term_year_code`, `ck_program_semesters_pos`, `uq_student_group_cohort`, `ck_group_semester_pos`, `ck_group_strength_pos`, `ck_subject_sem_pos`, `ck_subject_credits_pos` |
| **Timetable** | `timetable_working_days`, `timetable_entries`, `timetable_entry_faculty`, `timetable_entry_equipment`, `timetable_exceptions`, `timetable_change_history` (`timetable.py`) | `ck_tt_entry_time_order`, `ck_tt_entry_dates`, `ck_tt_entry_dow` (`0..6`), `uq_tt_entry_faculty`, `uq_tt_entry_equip`, `ck_tt_equip_qty_pos`, `version` NOT NULL DEFAULT 1 |

### 4. Normalization Defense ("Why Is This a Separate Table? What Repeats If Merged?")
*(Prepared directly for Slide 2 of the KLE evaluation rubric)*

1. **Why are `equipment` and `facility_equipment` separate from `facilities`?**
   - It is a many-to-many relationship (`Facility` ↔ `Equipment`) with an attribute `quantity`. If merged into `facilities`, a room with 3 items (Projector, Mic, Smart Board) would repeat `facility_name`, `building_name`, and `capacity` 3 times (update anomalies).
2. **Why are `allocations` and `allocation_decisions` separate from `allocation_requests`?**
   - One request can have multiple proposals (`Approved` → `Cancelled` → new alternative `Approved` → `Confirmed`) and many audit actions (`Requested`, `Alternative selected`, `Confirmation blocked`, `Approved`, `Confirmed`). Merging them would overwrite historical decisions and lose the audit trail.
3. **Why is `timetable_exceptions` separate from `timetable_entries`?**
   - `timetable_entries` holds the recurring semester pattern (`Mon 08:00–09:00`). Storing one-day `Cancelled`, `Replacement`, or `Additional` events inside `timetable_entries` would duplicate the entire recurring row or corrupt future weeks when cancelling a single day.
4. **Why is `timetable_entry_faculty` separate from `timetable_entries`?**
   - Sessions like `Mini Project-SH,SS` and `GENAI LAB-AH,LE` have **2 lecturers** (`Shivayogi Hubblikar + Sanju S`, `Anusha Hiremath + Lalita Ekalaspur`). A single `faculty_id` column cannot hold multiple lecturers without breaking 1NF (comma-separated IDs).
5. **Why are `faculty_profiles` and `student_profiles` separate from `users`?**
   - Every login account shares `users` (`email`, `password_hash`, `role_id`, `session_version`), while only Faculty have `employee_code`/`designation` and only Students have `roll_number`/`student_group_id`. Merging them creates sparse `NULL` columns for Admin/Maintenance/Viewer rows.

### 5. What Engine 1 Sends Engine 2 (Data Interface Contract)
- **Provides to Engine 2 (`app/services/`)**: Strongly typed SQLAlchemy ORM objects, relational back-references (`facility.equipment_assignments`, `entry.faculty_links`, `req.decisions`), transactional session (`db.session`), and row-locked queries (`with_for_update()`).
- **Refuses before Engine 2 commits**: Raises `sqlalchemy.exc.IntegrityError` on any FK violation, duplicate unique key, or `CHECK` constraint failure.

### 6. Integration Map v2 (Exact File Names Across All 5 Subjects)
- **DBMS:** `app/models/*.py`, `app/config.py`, `app/migrations/__init__.py`, `app/services/setup.py`, `app/services/seed.py`
- **DS & Programming:** `app/services/allocation.py`, `app/services/timetable.py`, `app/services/infrastructure.py`, `app/services/academic_foundation.py`
- **Web Technologies:** `app/routes/*.py`, `app/*_forms.py`, `app/services/authorization.py`, `app/templates/**/*.html`, `app/static/css/ciars.css`, `app/static/js/ciars.js`
- **SE & SDLC:** `tests/*.py`, `.gitignore`, `docs/README_Engine*.md`
- **OOP:** `app/models/*.py` (classes + methods + `@property`), `app/services/*.py` (custom exceptions `InfrastructureError`, `AllocationError`, `ConfirmationBlockedError`, `TimetableError`, `AcademicFoundationError`, `FacultyError`)

### 7. Gate 2 Assessment Sheet (Self-Check — Engine 1)

| # | What You Must Bring | CO | You (Y/P/N) | Where It Is | Mentor (Y/P/N) | Marks |
| :--- | :--- | :--- | :---: | :--- | :---: | :---: |
| G2-1 | Diagram of the four engines & what each owns | `CO3` | Y | Gate 2 Section 1 | | / 2.0 |
| G2-2 | ER diagram with keys, links, and constraints | `CO3` | Y | Gate 2 Section 2 & 3 | | / 3.0 |
| G2-3 | Normalization defense & Engine 1→2 contract | `CO3` | Y | Gate 2 Section 4 & 5 | | / 3.0 |
| G2-4 | Integration Map v2 with exact file names | `CO3` | Y | Gate 2 Section 6 | | / 2.0 |

---

## GATE 3 — Engine Implementation, Transactions & Direct DB Proofs (Sprint 2)
*(Stages S4 → S5 · Weeks 8–11 · 15 Marks · Course Outcome: CO4)*

### 1. What Shalina Built in Sprint 2
1. **All 25 SQLAlchemy Models (`app/models/`)**: Enforcing `NOT NULL`, `UNIQUE`, `FOREIGN KEY`, and `CHECK` constraints directly in DDL.
2. **Database Engine Configuration (`app/config.py`)**:
   - Strictly validates 6 environment variables (`SECRET_KEY`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`).
   - Configures MySQL with `pool_pre_ping=True` and `isolation_level="READ COMMITTED"` so concurrent sessions always see newly committed bookings and timetable changes during row locking.
   - Supports `DB_BACKEND=sqlite` for local evaluation and `:memory:` for unit tests.
3. **Additive Schema Migrations (`app/migrations/__init__.py`)**:
   - `_ensure_tables()` and `_ensure_column()` power 7 idempotent CLI migrations: `upgrade-infrastructure`, `upgrade-allocation-v1`, `upgrade-faculty-v1`, `upgrade-allocation-alternatives-v1`, `upgrade-academic-foundation-v1`, `upgrade-timetable-v1`, `upgrade-timetable-v2`.
4. **CLI Setup & Realistic BCA Seeding (`app/services/setup.py`, `app/services/seed.py`)**:
   - `init-ciars`, `add-ciars-user`, `reset-ciars-admin`, and `seed-demo` (idempotent seeding of 6 departments including `BCA`, 10 facilities including `LHC301` and `LHC207`, 4 equipment types, 18 users across all 6 roles, 24 timetable entries including all 22 slots of 5th Sem BCA Div A, 1 `Additional` workshop exception, sample requests, and `SearchLog`).

### 2. Direct Database Integrity Tests (Proving Forms Can Be Skipped Safely)
These tests bypass WTForms and routes completely and attempt invalid inserts directly into SQLAlchemy/SQLite/MySQL:

| Test # | Bad Data Attempted Directly on DB | Expected DB Response | Observed Result |
| :---: | :--- | :--- | :--- |
| **DB-01** | Insert `Facility(..., capacity=-5)` | `IntegrityError` (`ck_facilities_capacity_positive`) | **Rejected by DB** (`CHECK constraint failed`) |
| **DB-02** | Insert `Equipment(..., total_quantity=-1)` | `IntegrityError` (`ck_equipment_qty_nonneg`) | **Rejected by DB** |
| **DB-03** | Insert `AllocationRequest(..., start_time=11:00, end_time=10:00)` | `IntegrityError` (`ck_alloc_req_time_order`) | **Rejected by DB** |
| **DB-04** | Insert duplicate `(facility_id, equipment_id)` in `facility_equipment` | `IntegrityError` (`uq_facility_equipment`) | **Rejected by DB** |
| **DB-05** | Insert `Facility(..., department_id=9999)` (missing FK) | `IntegrityError` (`FOREIGN KEY`) | **Rejected by DB** |
| **DB-06** | Insert `TimetableEntry(..., day_of_week=8)` | `IntegrityError` (`ck_tt_entry_dow`) | **Rejected by DB** |
| **DB-07** | Insert duplicate cohort `(program_id, academic_year_id, sem=5, div='A')` | `IntegrityError` (`uq_student_group_cohort`) | **Rejected by DB** |

**1-Line Live Proof Command for Gate 3 Demo:**
```powershell
c:\MINI_project\.venv\Scripts\python.exe -c "from app import create_app; from app.extensions import db; from app.models import Facility; app=create_app(); app.app_context().push(); db.session.add(Facility(facility_code='BAD', facility_name='Bad', facility_type='Classroom', department_id=1, building_name='A', floor_number=0, capacity=-5)); db.session.commit()"
```

### 3. Theme 2 KPI Data Support
- `search_logs` stores every search query's `ranking_profile`, `weights_json`, `eligible_count`, `excluded_count`, `top_facility_id`, `selected_facility_id`, and `selected_rank`, enabling Engine 2 to compute live **MRR** and **Top-1 Hit Rate**.

### 4. Gate 3 Assessment Sheet (Self-Check — Engine 1)

| # | What You Must Bring | CO | You (Y/P/N) | Where It Is | Mentor (Y/P/N) | Marks |
| :--- | :--- | :--- | :---: | :--- | :---: | :---: |
| G3-1 | All 25 models & constraints built and migrated | `CO4` | Y | `app/models/*.py`, `app/migrations/__init__.py` | | / 5.0 |
| G3-2 | Direct DB refusal proof when form is skipped | `CO4` | Y | Gate 3 Section 2 (`DB-01`–`DB-07`) | | / 5.0 |
| G3-3 | Concurrency locking, seed data & `SearchLog` KPIs working with Engines 2 & 3 | `CO4` | Y | `app/config.py`, `app/services/seed.py`, `search_logs` | | / 5.0 |

---

## GATE 4 — Bug Fixes, Retests, Integration & Final Viva Defense (Sprint 3)
*(Stages S6 → S7 · Weeks 12–14 · 10 Marks · Course Outcome: CO5)*

### 1. Bugs Found, Root Causes & Fixes (Engine 1 Perspective)

| Issue ID | What Failed / Observed | Root Cause Analysis | What Was Changed & Retested |
| :--- | :--- | :--- | :--- |
| **BUG-01** | Adding `User.session_version` for logout invalidation broke queries on an already-seeded `ciars_local.db` (`no such column: users.session_version`) | SQLite `db.create_all()` creates new tables only and does not add new columns to existing tables | Added `_ensure_column("users", "session_version", "INTEGER NOT NULL DEFAULT 1")` inside `run_upgrade_infrastructure()` in `app/migrations/__init__.py` and ran `flask --app run.py upgrade-infrastructure` |
| **BUG-02** | `unittest` raised `ResourceWarning: unclosed database in <sqlite3.Connection>` on teardown | SQLAlchemy connection pool held SQLite file/memory handles open after `db.drop_all()` | Added `db.engine.dispose()` in `tests/helpers.py` `tearDown()`; re-ran full suite with zero warnings |
| **BUG-03** | Concurrent MySQL transactions under default `REPEATABLE READ` could miss a booking committed milliseconds earlier during `FOR UPDATE` confirmation | `REPEATABLE READ` snapshot reads see data as of transaction start rather than latest committed rows | Set `isolation_level="READ COMMITTED"` in `app/config.py` (`build_database_uri()`) so `SELECT ... FOR UPDATE` reads the latest committed bookings & timetable edits |
| **BUG-04** | Re-running `seed-demo` after adding 5th Sem BCA Div A or Student role needed to remain safe without duplicating rows | Existing demo DB already had CSE rows (`TimetableEntry.query.count() > 0`) | Scoped BCA seed checks per entity (`TimetableEntry.query.filter_by(student_group_id=grp_bca.id).count() == 0`), verified idempotency in `test_03_seed_demo_is_idempotent` |

### 2. Whole-System Integration & Retest Evidence
- **Command Run:** `c:\MINI_project\.venv\Scripts\python.exe -m unittest discover -s c:\MINI_project\tests -v`
- **Result:** **79 tests ran, 79 passed (`OK`)** across all 6 test suites:
  - `test_infrastructure.py` (10 tests)
  - `test_allocations.py` (13 tests)
  - `test_faculty_portal.py` (15 tests)
  - `test_academic_foundation.py` (8 tests)
  - `test_timetable.py` (28 tests)
  - `test_dashboards_and_users.py` (5 tests)
- **Live Server & Seeding Verified:** `flask --app run.py seed-demo` populated 6 departments, 10 facilities, 4 equipment types, 18 users, 24 timetable entries, and 1 exception cleanly; Flask server verified running at `http://127.0.0.1:5000`.

### 3. Four-Level Viva Questions & Answers for Shalina (Slide 9 Rubric)

1. **Level 1 — Basic:** *"Do you know what you built and why it exists?"*
   - **Answer:** *"I built Engine 1 (Data & Integrity) using 25 relational tables in SQLAlchemy (`MySQL InnoDB` / `SQLite`). It stores users, roles, departments, rooms, equipment, maintenance tickets, allocation requests, audit decisions, search logs, and academic timetables—using keys and `CHECK` constraints so invalid or orphaned data can never be saved."*
2. **Level 2 — Apply:** *"Can you show the idea being used in your own work?"*
   - **Answer:** *"In `app/models/facility.py` (`ck_facilities_capacity_positive`), `app/models/allocation_request.py` (`ck_alloc_req_time_order`), and `app/models/timetable.py` (`ck_tt_entry_dow`, `uq_tt_entry_faculty`), I enforce positive capacity, valid time ranges, and unique assignments directly in the schema. Even if someone inserts directly through Python shell skipping all web forms, the database raises `IntegrityError`."*
3. **Level 3 — Analyze:** *"Can you find the weak point yourself?"*
   - **Answer:** *"Yes—two honest limitations of SQL constraints alone: (a) A `CHECK` constraint validates values within a single row, so cross-row checks like 'two bookings on the same room overlapping `10:00–12:00` and `11:00–13:00`' cannot be written as a simple SQL `CHECK` constraint; we solve that by pairing row-level `FOR UPDATE` locking in Engine 1 with interval-overlap checks in Engine 2. (b) SQLite in local dev mode does not enforce `FOR UPDATE` row locks the same way MySQL InnoDB does, so concurrent multi-admin booking safety requires MySQL in production."*
4. **Level 4 — Decision:** *"Can you defend your choice against the alternative?"*
   - **Answer:**
     - **SQL (MySQL/SQLite) vs. NoSQL (MongoDB):** *"Chose SQL because rooms, equipment, timetables, and bookings are highly relational and need foreign keys, `CHECK` constraints, and ACID `READ COMMITTED` transactions."*
     - **Separate `allocations` + `allocation_decisions` vs. single status column on `allocation_requests`:** *"Keeping them separate preserves an immutable audit trail of every approval, blocked confirmation, replacement, and rejection without overwriting history."*
     - **`READ COMMITTED` vs. `REPEATABLE READ`:** *"Chose `READ COMMITTED` so `FOR UPDATE` locking sees the very latest committed booking from another admin instead of a stale transaction snapshot."*

### 4. Gate 4 Assessment Sheet (Self-Check — Engine 1)

| # | What You Must Bring | CO | You (Y/P/N) | Where It Is | Mentor (Y/P/N) | Marks |
| :--- | :--- | :--- | :---: | :--- | :---: | :---: |
| G4-1 | Bug root causes, fixes, and retests documented | `CO5` | Y | Gate 4 Section 1 | | / 3.0 |
| G4-2 | Whole system integrated & `79/79` tests passing | `CO5` | Y | Gate 4 Section 2 (`tests/`) | | / 4.0 |
| G4-3 | Individual Git repo commits (`Gate 0`–`4`) & viva readiness | `CO5` | Y | `docs/README_Engine1_Shalina.md`, Gate 4 Section 3 | | / 3.0 |

---

## Appendix — Short AI Usage & Engineering Change Log (Slide 30 Requirement)
*(In accordance with Slide 30 Rule #3: "You may use AI. You may not submit code you cannot explain. Keep a short log of what you asked and what you changed.")*

1. **Initial Architecture & Schema Generation:** Scaffolded the 25 SQLAlchemy models, `READ COMMITTED` config, and additive `app/migrations/` commands from the project specification; reviewed and verified every `ForeignKey`, `UniqueConstraint`, and `CheckConstraint`.
2. **Real Timetable Integration (5th Sem BCA Div A):** Added `BCA` department, `LHC301` & `LHC207` rooms, 10 BCA faculty accounts, 8 subjects (`26EBCC301`–`23EHSH301`), and 22 weekly schedule slots in `app/services/seed.py`.
3. **Session Security Migration:** Added `User.session_version` in `app/models/user.py` and `_ensure_column("users", "session_version", ...)` in `app/migrations/__init__.py` so server-side logout invalidation works seamlessly on existing databases.
4. **Student Profile Extension:** Added `StudentProfile` (`app/models/student_profile.py`), `ROLE_STUDENT`, and demo student `student@ciars.edu` (`BCA-S5-A`) with migration coverage in `run_upgrade_faculty_v1()`.
