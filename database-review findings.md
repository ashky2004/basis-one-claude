# BASIS One - Phase 0 Database Review

**Date:** 2026-12-07
**Agent:** Database Architect
**Model:** inherit
**Scope:** Design recommendations only - no migrations or database modifications

---

## 1. Entity-Relationship Overview

BASIS One is a multi-tenant school ERP platform supporting multiple schools and branches. The database must enforce strict tenant isolation while supporting common school management functions across British curriculum institutions.

### Core Entities and Relationships:

- **School** → has many **Branches** → has many **Classes**
- **School** → has many **Users** (students, staff, teachers, parents)
- **User** ↔ **Roles** (many-to-many)
- **Class** → belongs to a **Branch** and **School**
- **Class** → has many **Students** (enrollment)
- **Student** ↔ **Guardians** (parents) (many-to-many)
- **Teacher** ↔ **Classes** taught (many-to-many)
- **Subject** → taught in **Classes**
- **Attendance** → recorded per **Student** per **Class** session
- **Assignment** → given to **Class**, submitted by **Student**
- **Grade** → for **Assignment** submissions
- **Fee** → charged to **Student**/Guardian
- **Transaction** → payment records
- **Timetable** → scheduling of **Classes** and **Subjects**
- **Exam** → associated with **Class**/**School**
- **Result** → exam outcomes per **Student**

### Key Relationship Patterns:

- **School → Branch**: 1:N (one school can have multiple branches)
- **Branch → Class**: 1:N (one branch has multiple classes/grades)
- **Class → Student**: N:M via enrollment (a student enrolls in classes; a class has multiple students)
- **User → Role**: N:M (users have roles; roles apply across schools)
- **Teacher → Class**: N:M (teachers teach multiple classes; classes have multiple teachers)
- **Student → Guardian**: N:M (student has guardians; guardian has multiple students)
- **Class → Subject**: N:M (classes study multiple subjects; subjects taught in multiple classes)

---

## 2. Core Entities with Key Fields

### 2.1 School
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR(255) | NOT NULL, unique per tenant |
| code | VARCHAR(50) | NOT NULL, unique |
| address | TEXT | |
| city | VARCHAR(100) | |
| state/region | VARCHAR(100) | |
| country | VARCHAR(100) | default 'Qatar' |
| phone | VARCHAR(20) | |
| email | VARCHAR(255) | |
| timezone | VARCHAR(50) | default 'Asia/Qatar' |
| currency | VARCHAR(3) | default 'QAR' |
| established_date | DATE | |
| is_active | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |

### 2.2 Branch
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| name | VARCHAR(255) | NOT NULL |
| code | VARCHAR(50) | NOT NULL |
| address | TEXT | |
| phone | VARCHAR(20) | |
| principal_name | VARCHAR(255) | |
| is_active | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(school_id, code) |

### 2.3 "User" (base auth entity)
BASIS uses Better Auth for authentication. This is the base user table shared across all schools.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| email | VARCHAR(255) | NOT NULL, unique |
| password_hash | VARCHAR(255) | NOT NULL |
| full_name | VARCHAR(255) | |
| picture | VARCHAR(500) | |
| is_email_verified | BOOLEAN | default false |
| is_active | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |

### 2.4 SchoolUser (junction: User + School + Role)
This is the multi-tenant link between users and schools.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| user_id | UUID | FK → User(id), NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| role | VARCHAR(50) | NOT NULL (e.g., 'school_admin', 'branch_admin', 'teacher', 'staff', 'parent', 'student') |
| branch_id | UUID | FK → Branch(id), nullable |
| permissions | JSONB | default '{}' |
| is_primary | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(user_id, school_id, role) |

> **Note:** Role-based access control is implemented at the application layer using this junction table. Each user's effective permissions per school are determined by their SchoolUser record(s).

### 2.5 Student
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| user_id | UUID | FK → User(id), NOT NULL, UNIQUE |
| school_id | UUID | FK → School(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| admission_date | DATE | |
| expected_graduation_date | DATE | |
| current_grade_level | VARCHAR(20) | |
| date_of_birth | DATE | |
| gender | VARCHAR(20) | |
| blood_group | VARCHAR(10) | optional |
| emergency_contact_name | VARCHAR(255) | |
| emergency_contact_phone | VARCHAR(20) | |
| address | TEXT | |
| current_status | VARCHAR(30) | default 'active' (e.g., 'active', 'withdrawn', 'graduated') |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(user_id, school_id) |

### 2.6 Guardian
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| user_id | UUID | FK → User(id), NOT NULL, UNIQUE |
| school_id | UUID | FK → School(id), NOT NULL |
| relationship_to_student | VARCHAR(50) | default 'parent' |
| phone | VARCHAR(20) | |
| email | VARCHAR(255) | |
| address | TEXT | |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(user_id, school_id) |

### 2.7 StudentGuardian (junction: Student + Guardian)
| Field | Type | Constraints |
|---|---|---|
| student_id | UUID | FK → Student(id), PK, NOT NULL |
| guardian_id | UUID | FK → Guardian(id), PK, NOT NULL |
| relationship | VARCHAR(50) | default 'parent' |
| is_primary | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| PRIMARY KEY(student_id, guardian_id) |

### 2.8 Teacher
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| user_id | UUID | FK → User(id), NOT NULL, UNIQUE |
| school_id | UUID | FK → School(id), NOT NULL |
| employee_id | VARCHAR(50) | NOT NULL, unique per school |
| hire_date | DATE | |
| specialization | VARCHAR(255) | |
| qualification | VARCHAR(255) | |
| status | VARCHAR(30) | default 'active' (e.g., 'active', 'on_leave', 'terminated') |
| branch_id | UUID | FK → Branch(id), nullable |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(user_id, school_id) |

### 2.9 Class (Grade/Year Level)
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| name | VARCHAR(100) | NOT NULL (e.g., 'Grade 1', 'Year 10', 'Kindergarten') |
| level | VARCHAR(20) | (e.g., 'primary', 'secondary', 'high_school') |
| section | VARCHAR(50) | nullable (e.g., 'A', 'B', 'French Stream') |
| capacity | INTEGER | default 30 |
| academic_year | VARCHAR(20) | NOT NULL (e.g., '2025-2026') |
| semester | VARCHAR(20) | default 'Fall' |
| is_active | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(school_id, name, academic_year, section) |

### 2.10 Enrollment
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| student_id | UUID | FK → Student(id), NOT NULL |
| class_id | UUID | FK → Class(id), NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| guardian_id | UUID | FK → Guardian(id), nullable |
| admission_date | DATE | |
| withdrawal_date | DATE | nullable |
| current_status | VARCHAR(30) | default 'active' |
| enrollment_date | DATE | default now() |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(student_id, class_id, school_id) |

### 2.11 Subject
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| name | VARCHAR(255) | NOT NULL |
| code | VARCHAR(20) | nullable |
| description | TEXT | |
| credits | INTEGER | default 1 |
| is_core | BOOLEAN | default true |
| academic_year | VARCHAR(20) | NOT NULL |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(school_id, name, academic_year) |

### 2.12 ClassSubject (junction: Class + Subject)
| Field | Type | Constraints |
|---|---|---|
| class_id | UUID | FK → Class(id), PK, NOT NULL |
| subject_id | UUID | FK → Subject(id), PK, NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| term | VARCHAR(20) | nullable |
| created_at | TIMESTAMPTZ | default now() |
| PRIMARY KEY(class_id, subject_id) |

### 2.13 TeacherClass (junction: Teacher + Class)
| Field | Type | Constraints |
|---|---|---|
| teacher_id | UUID | FK → Teacher(id), PK, NOT NULL |
| class_id | UUID | FK → Class(id), PK, NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| primary_teacher | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| PRIMARY KEY(teacher_id, class_id) |

### 2.14 TimetableSlot
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| class_id | UUID | FK → Class(id), NOT NULL |
| teacher_id | UUID | FK → Teacher(id), NOT NULL |
| subject_id | UUID | FK → Subject(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| day_of_week | VARCHAR(20) | NOT NULL (e.g., 'Monday') |
| period | VARCHAR(20) | NOT NULL (e.g., 'Period 1', '9:00-10:00') |
| room_number | VARCHAR(50) | nullable |
| academic_year | VARCHAR(20) | NOT NULL |
| created_at | TIMESTAMPTZ | default now() |
| UNIQUE(school_id, class_id, teacher_id, day_of_week, period) |

### 2.15 Attendance
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| student_id | UUID | FK → Student(id), NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| class_id | UUID | FK → Class(id), NOT NULL |
| timetable_slot_id | UUID | FK → TimetableSlot(id), nullable |
| date | DATE | NOT NULL |
| status | VARCHAR(30) | NOT NULL (e.g., 'present', 'absent', 'late', 'excused') |
| notes | TEXT | nullable |
| created_at | TIMESTAMPTZ | default now() |
| UNIQUE(student_id, date, class_id) |

### 2.16 Assignment
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| class_id | UUID | FK → Class(id), NOT NULL |
| title | VARCHAR(255) | NOT NULL |
| description | TEXT | nullable |
| due_date | DATE | NOT NULL |
| max_score | DECIMAL(10,2) | default 100.00 |
| is_weighted | BOOLEAN | default false |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |

### 2.17 AssignmentSubmission
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| assignment_id | UUID | FK → Assignment(id), NOT NULL |
| student_id | UUID | FK → Student(id), NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| submitted_at | TIMESTAMPTZ | default now() |
| score | DECIMAL(10,2) | nullable |
| max_score | DECIMAL(10,2) | default null (if not graded yet) |
| status | VARCHAR(30) | default 'submitted' (e.g., 'submitted', 'graded', 'late', 'resubmitted') |
| file_path | VARCHAR(500) | nullable (stored file location) |
| created_at | TIMESTAMPTZ | default now() |
| UNIQUE(assignment_id, student_id) |

### 2.18 Grade
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| submission_id | UUID | FK → AssignmentSubmission(id), NOT NULL, UNIQUE |
| numerical_score | DECIMAL(5,2) | |
| letter_grade | VARCHAR(5) | nullable (e.g., 'A', 'B+', 'C') |
| graded_at | TIMESTAMPTZ | |
| graded_by_user_id | UUID | FK → User(id), nullable |
| comments | TEXT | nullable |
| created_at | TIMESTAMPTZ | default now() |

### 2.19 Fee
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| name | VARCHAR(255) | NOT NULL (e.g., 'Tuition Fee', 'Transport Fee') |
| description | TEXT | nullable |
| fee_type | VARCHAR(50) | NOT NULL (e.g., 'tuition', 'transport', 'uniform', 'activity') |
| amount | DECIMAL(12,2) | NOT NULL |
| currency | VARCHAR(3) | default 'QAR' |
| billing_cycle | VARCHAR(30) | default 'annual' (e.g., 'annual', 'termly', 'monthly') |
| due_date | DATE | NOT NULL |
| is_active | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |
| UNIQUE(school_id, name, fee_type) |

### 2.20 FeeInvoice
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| fee_id | UUID | FK → Fee(id), NOT NULL |
| student_id | UUID | FK → Student(id), NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| invoice_number | VARCHAR(50) | NOT NULL, unique per (fee_id, school_id) |
| amount | DECIMAL(12,2) | NOT NULL |
| balance_due | DECIMAL(12,2) | default 0.00 |
| paid_amount | DECIMAL(12,2) | default 0.00 |
| status | VARCHAR(30) | default 'unpaid' (e.g., 'unpaid', 'partially_paid', 'paid', 'write_off') |
| issue_date | DATE | default now() |
| due_date | DATE | NOT NULL |
| paid_date | DATE | nullable |
| notes | TEXT | nullable |
| created_at | TIMESTAMPTZ | default now() |
| UNIQUE(invoice_number, school_id) |

### 2.21 Transaction
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| invoice_id | UUID | FK → FeeInvoice(id), nullable |
| student_id | UUID | FK → Student(id), nullable |
| fee_id | UUID | FK → Fee(id), nullable |
| type | VARCHAR(30) | NOT NULL (e.g., 'tuition', 'transport', 'refund', 'adjustment') |
| amount | DECIMAL(12,2) | NOT NULL |
| currency | VARCHAR(3) | default 'QAR' |
| payment_method | VARCHAR(50) | nullable (e.g., 'cash', 'card', 'bank_transfer', 'online') |
| transaction_id | VARCHAR(100) | nullable (external payment gateway ref) |
| status | VARCHAR(30) | default 'pending' (e.g., 'pending', 'completed', 'failed', 'refunded') |
| reference_number | VARCHAR(100) | nullable |
| description | TEXT | nullable |
| recorded_at | TIMESTAMPTZ | default now() |
| created_at | TIMESTAMPTZ | default now() |

### 2.22 Exam
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| school_id | UUID | FK → School(id), NOT NULL |
| name | VARCHAR(255) | NOT NULL (e.g., 'Midterm Exam', 'Final Exam') |
| code | VARCHAR(20) | nullable |
| exam_type | VARCHAR(30) | NOT NULL (e.g., 'midterm', 'final', 'quiz', ' practical') |
| class_id | UUID | FK → Class(id), NOT NULL |
| branch_id | UUID | FK → Branch(id), nullable |
| term | VARCHAR(30) | NOT NULL (e.g., 'Fall', 'Spring', 'Summer') |
| total_marks | DECIMAL(5,2) | default 100.00 |
| passing_marks | DECIMAL(5,2) | default 50.00 |
| date | DATE | NOT NULL |
| duration_minutes | INTEGER | NOT NULL |
| is_active | BOOLEAN | default true |
| created_at | TIMESTAMPTZ | default now() |
| updated_at | TIMESTAMPTZ | default now() |

### 2.23 ExamResult
| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| exam_id | UUID | FK → Exam(id), NOT NULL |
| student_id | UUID | FK → Student(id), NOT NULL |
| school_id | UUID | FK → School(id), NOT NULL |
| score_obtained | DECIMAL(5,2) | NOT NULL |
| grade_letter | VARCHAR(5) | NOT NULL |
| passed | BOOLEAN | NOT NULL |
| attempted_at | TIMESTAMPTZ | default now() |
| created_at | TIMESTAMPTZ | default now() |
| UNIQUE(exam_id, student_id) |

### 2.24 Schedule / Timetable (high-level)
This is a view/derived table combining TimetableSlot, Class, Teacher, Subject info for display purposes. Not a physical table but a materialized view or ORM query.

---

## 3. Relationship Types and Cardinality

| Relationship | Type | Cardinality |
|---|---|---|
| **School → Branch** | 1:N | One school can have multiple branches; each branch belongs to one school |
| **Branch → Class** | 1:N | One branch has multiple classes; each class belongs to one branch (nullable, as some classes may be school-wide) |
| **School → Class** | 1:N | Classes are scoped to schools |
| **Class → Student** | N:M | Many students in many classes via Enrollment. A student can be enrolled in multiple classes across branches/years. |
| **Student → Guardian** | N:M | Many students have many guardians; many guardians have multiple students via StudentGuardian junction |
| **Teacher → Class** | N:M | Many teachers teach many classes; tracked via TeacherClass junction |
| **Class → Subject** | N:M | Many classes study many subjects; tracked via ClassSubject junction |
| **School → User (via SchoolUser)** | N:M | Users have roles per school; a user can belong to multiple schools with different roles |
| **School → Fee** | 1:N | One school has many fee types; each fee belongs to one school |
| **Fee → FeeInvoice** | 1:N | One fee generates many invoices; each invoice is for one fee |
| **FeeInvoice → Transaction** | 1:N | One invoice has many transactions (partial payments, refunds) |
| **Exam → ExamResult** | 1:N | One exam has many results; each result is for one student |
| **Assignment → AssignmentSubmission** | 1:N | One assignment has many submissions; each submission is for one student |
| **Student → Attendance** | N:M | Many attendance records per student; each record is per student per date/class |
| **Teacher → TimetableSlot** | 1:N | One teacher has many timetable slots |
| **Class → TimetableSlot** | 1:N | One class has many timetable slots |

---

## 4. Multi-Tenant Isolation Strategy

### Recommended Approach: **Schema-Partitioned Multi-Tenancy with Row-Level Security**

Given the BASIS One requirements (Qatar private schools, ~500 fictional students per school, need for data isolation), the recommended strategy combines:

#### 4.1 Primary: Schema Isolation (PostgreSQL Schemas)
- Each school gets its own database **schema** (e.g., `school_123`, `school_456`)
- All tables are created within the school's schema
- Schema name derived from school ID or unique school code
- Advantages:
  - Complete data isolation at the physical level
  - Queries are automatically tenant-scoped (search path)
  - Easy backup/restore per school
  - No cross-school query risk without explicit schema qualification
  - PostgreSQL-native support, no extensions required

- **Implementation**: Use `CREATE SCHEMA school_123 AUTHORIZATION db_user;` and set the search_path per connection
- **Security**: GRANT/REVOKE permissions at schema level; users only have access to their assigned school schema

#### 4.2 Secondary: Row-Level Security (RLS) as Backup
- Even with schema isolation, enable RLS on critical tables (Student, FeeInvoice, ExamResult)
- RLS policies enforce: `school_id = current_setting('app.current_school_id')::uuid`
- Defense-in-depth: even if connection leaks to wrong schema, RLS blocks cross-school data access
- **Note**: RLS has overhead; only enable on tables with highest sensitivity (student records, fees, grades)

#### 4.3 Application-Layer Tenant Validation
- All queries must include school_id filter or use search_path
- Better Auth middleware validates user's school membership before any DB operation
- Never rely solely on frontend permissions
- Audit logging tracks which school's data was accessed by which user

#### 4.4 Schema vs. Row-Level Comparison

| Aspect | Schema Isolation | Row-Level Only |
|---|---|---|
| **Physical Isolation** | ✅ Each school in separate schema | ❌ All data in same schema/tables |
| **Query Performance** | ✅ Search_path makes queries fast, no extra WHERE clause | ❌ Every query needs `school_id = ...` filter |
| **Backup/Restore** | ✅ Per-school schemas, independent | ❌ Whole database dump/restore |
| **Security Boundary** | ✅ Strong (schema = tenant boundary) | ❌ Weaker (must trust application layer) |
| **Management Overhead** | ✅ One schema per school | ✅ Single schema, simpler admin |
| **Cross-School Reporting** | ❌ Requires UNION or separate queries | ✅ Easy (same tables, filter by school_id) |
| **Migration Complexity** | ⚠️ Need schema-aware migrations | ✅ Single schema, simpler migrations |
| **Qatar Data Residency** | ✅ Can map schemas to physical locations | ⚠️ All data in same DB location |

### **Recommendation**: Use **schema isolation as primary strategy** with RLS as defense-in-depth. This gives strong isolation for Qatar data residency requirements while maintaining performance through search_path configuration.

---

## 5. Index Recommendations

### 5.1 Primary Indexes (auto-created via PK/FK constraints)
- Primary keys on all tables (id UUID)
- Foreign key indexes on all FK columns

### 5.2 Critical School-Tenanted Indexes

#### Per-School Schema (prefixed or search_path):
```sql
-- School lookup by code
CREATE INDEX idx_school_code ON school(code);

-- Branch lookup by school
CREATE INDEX idx_branch_school ON branch(school_id);
CREATE INDEX idx_branch_code ON branch(code);

-- Student lookup
CREATE INDEX idx_student_school ON student(school_id);
CREATE INDEX idx_student_guardian ON student(guardian_id);
CREATE INDEX idx_student_class ON student(class_id);
CREATE INDEX idx_student_active ON student(school_id, is_active) WHERE is_active = true;

-- Enrollment queries
CREATE INDEX idx_enrollment_student ON enrollment(student_id);
CREATE INDEX idx_enrollment_class ON enrollment(class_id);
CREATE INDEX idx_enrollment_school ON enrollment(school_id);

-- Teacher queries
CREATE INDEX idx_teacher_school ON teacher(school_id);
CREATE INDEX idx_teacher_branch ON teacher(branch_id);

-- Class queries
CREATE INDEX idx_class_school ON class(school_id);
CREATE INDEX idx_class_branch ON class(branch_id);
CREATE INDEX idx_class_year ON class(school_id, academic_year);
CREATE INDEX idx_class_active ON class(school_id, is_active) WHERE is_active = true;

-- Subject queries
CREATE INDEX idx_subject_school ON subject(school_id);
CREATE INDEX idx_subject_active ON subject(school_id, is_core, academic_year);

-- Timetable queries
CREATE INDEX idx_timetable_school ON timetableslot(school_id);
CREATE INDEX idx_timetable_class ON timetableslot(class_id);
CREATE INDEX idx_timetable_teacher ON timetableslot(teacher_id);
CREATE INDEX idx_timetable_day ON timetableslot(school_id, day_of_week);
CREATE INDEX idx_timetable_unique UNIQUE(school_id, class_id, teacher_id, day_of_week, period);

-- Attendance queries
CREATE INDEX idx_attendance_student ON attendance(student_id);
CREATE INDEX idx_attendance_date ON attendance(date, school_id);
CREATE INDEX idx_attendance_student_class ON attendance(student_id, school_id, class_id);
CREATE INDEX idx_attendance_school_date ON attendance(school_id, date);

-- Assignment queries
CREATE INDEX idx_assignment_school ON assignment(school_id);
CREATE INDEX idx_assignment_class ON assignment(class_id);
CREATE INDEX idx_assignment_due ON assignment(school_id, due_date);

-- Assignment submission queries
CREATE INDEX idx_submission_assignment ON assignmentsubmission(assignment_id);
CREATE INDEX idx_submission_student ON assignmentsubmission(student_id);
CREATE INDEX idx_submission_school ON assignmentsubmission(school_id);

-- Grade queries
CREATE INDEX idx_grade_submission ON grade(submission_id);
CREATE INDEX idx_grade_student ON grade(school_id, student_id);

-- Fee queries
CREATE INDEX idx_fee_school ON fee(school_id);
CREATE INDEX idx_fee_type ON fee(school_id, fee_type);
CREATE INDEX idx_invoice_school ON feeinvoice(school_id);
CREATE INDEX idx_invoice_status ON feeinvoice(school_id, status);
CREATE INDEX idx_transaction_school ON transaction(school_id);
CREATE INDEX idx_transaction_fee ON transaction(fee_id);

-- Exam queries
CREATE INDEX idx_exam_school ON exam(school_id);
CREATE INDEX idx_exam_class ON exam(class_id);
CREATE INDEX idx_exam_date ON exam(school_id, date);
CREATE INDEX idx_result_exam ON examresult(exam_id);
CREATE INDEX idx_result_student ON examresult(student_id, school_id);

-- User/SchoolUser queries
CREATE INDEX idx_schooluser_school ON schooluser(school_id);
CREATE INDEX idx_schooluser_role ON schooluser(school_id, role);
CREATE INDEX idx_schooluser_user ON schooluser(user_id);
```

### 5.3 Partitioning Recommendations (for large tables)

For tables expected to grow significantly (>1M rows):

- **Partition Student table by range on admission_date** (per school schema, or globally with school_id column)
- **Partition FeeInvoice by range on issue_date** 
- **Partition Attendance by range on date** (most queried by date range)
- **Partition ExamResult by range on attempted_at**

Partition strategy:
```sql
-- Example: Partition student table by admission_date range
CREATE TABLE student PARTITION OF school.student
FOR VALUES FROM ('2020-09-01') TO ('2021-09-01');

CREATE TABLE student_2021_2022 PARTITION OF school.student
FOR VALUES FROM ('2021-09-01') TO ('2022-09-01');
```

*Note: Partitioning works within a schema. With schema-per-school, each school's student table can be independently partitioned.*

### 5.4 Materialized Views for Reports

Consider materialized views for common report queries that join across multiple tables (e.g., student demographics with grades, fee summaries):

```sql
CREATE MATERIALIZED VIEW school.attendance_summary AS
SELECT s.school_id,
       s.class_id,
       COUNT(a.id) as total_records,
       COUNT(a.status FILTER (WHERE a.status = 'present')) as present_count,
       COUNT(a.status FILTER (WHERE a.status = 'absent')) as absent_count,
       COUNT(a.status FILTER (WHERE a.status = 'late')) as late_count
FROM student s
LEFT JOIN attendance a ON s.id = a.student_id AND s.school_id = a.school_id
GROUP BY s.school_id, s.class_id;
```

---

## 6. Migration Strategy Outline

### 6.1 Migration Framework
- **Tool**: Drizzle ORM migrations (project-approved) or PostgreSQL native migrations
- **Naming**: `YYYYMMDDHHMMSS_descriptive_name.sql`
- **Direction**: Each migration has `up.sql` and `down.sql` (reversible)
- **Ordering**: Timestamp-based, tracked in `drizzle__migrations` table

### 6.2 Phase 0 Migration Plan (Design Only - No Execution)

#### Migration 001: Initial Schema Setup
```sql
-- Create extension if needed
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create core enum types
CREATE TYPE user_role AS ENUM ('super_admin', 'school_admin', 'branch_admin', 'teacher', 'staff', 'parent', 'student');
CREATE TYPE student_status AS ENUM ('active', 'withdrawn', 'graduated', 'suspended');
CREATE TYPE attendance_status AS ENUM ('present', 'absent', 'late', 'excused');
CREATE TYPE fee_type AS ENUM ('tuition', 'transport', 'uniform', 'activity', 'other');
CREATE TYPE fee_status AS ENUM ('unpaid', 'partially_paid', 'paid', 'write_off');
CREATE TYPE transaction_type AS ENUM ('tuition', 'transport', 'refund', 'adjustment');
CREATE TYPE exam_type AS ENUM ('midterm', 'final', 'quiz', 'practical');
CREATE TYPE grade_status AS ENUM ('ungraded', 'submitted', 'graded');

-- Create schemas per school (run once per school onboarding)
-- Example: CREATE SCHEMA school_123 AUTHORIZATION basis_user;
```

#### Migration 002: Core Tables (School, Branch, User)
```sql
-- School table
CREATE TABLE school (...);

-- Branch table with FK to School
CREATE TABLE branch (...);

-- User table (Better Auth managed, minimal columns here)
CREATE TABLE "user" (...);
```

#### Migration 003: SchoolUser Junction Table
```sql
CREATE TABLE school_user (...);
-- Add RLS policies later
```

#### Migration 004: Student & Guardian Tables
```sql
CREATE TABLE student (...);
CREATE TABLE guardian (...);
CREATE TABLE student_guardian (...);
```

#### Migration 005: Academic Tables (Class, Subject, Teacher)
```sql
CREATE TABLE class (...);
CREATE TABLE subject (...);
CREATE TABLE class_subject (...);
CREATE TABLE teacher_class (...);
CREATE TABLE teacher (...);
```

#### Migration 006: Timetable & Scheduling
```sql
CREATE TABLE timetable_slot (...);
-- Add exclusion constraint to prevent teacher/class conflicts
ALTER TABLE timetable_slot ADD CONSTRAINT no_teacher_conflict EXCLUDE USING gist (
    school_id WITH =,
    teacher_id WITH =,
    day_of_week WITH =,
    period WITH =
);
```

#### Migration 007: Attendance & Assessment
```sql
CREATE TABLE attendance (...);
CREATE TABLE assignment (...);
CREATE TABLE assignmentsubmission (...);
CREATE TABLE grade (...);
```

#### Migration 008: Fee & Billing
```sql
CREATE TABLE fee (...);
CREATE TABLE feeinvoice (...);
CREATE TABLE transaction (...);
```

#### Migration 009: Exam & Results
```sql
CREATE TABLE exam (...);
CREATE TABLE examresult (...);
```

#### Migration 010: Indexes and Constraints
```sql
-- Add all indexes from Section 5
-- Add unique constraints
-- Add check constraints (e.g., score ranges, percentage validations)
```

#### Migration 011: RLS Policies
```sql
-- Enable RLS on sensitive tables
ALTER TABLE student ENABLE ROW LEVEL SECURITY;
ALTER TABLE feeinvoice ENABLE ROW LEVEL SECURITY;
ALTER TABLE examresult ENABLE ROW LEVEL SECURITY;
ALTER TABLE assignmentsubmission ENABLE ROW LEVEL SECURITY;

-- Create RLS policies
CREATE POLICY school_isolation ON student
USING (school_id = current_setting('app.current_school_id')::uuid);

CREATE POLICY school_isolation ON feeinvoice
USING (school_id = current_setting('app.current_school_id')::uuid);
```

#### Migration 012: Triggers for Audit
```sql
-- Create updated_at triggers on all tables
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_school_updated_at BEFORE UPDATE ON school FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
-- Repeat for all tables
```

### 6.3 Migration Best Practices

1. **Always include down.sql** for reversible migrations
2. **Test migrations on fresh database** before applying to existing
3. **Batch similar changes** (all table creates, then all indexes, then all RLS)
4. **Document breaking changes** and coordinate with CTO
5. **Backup before migrations** on production-like data
6. **Use transaction blocks** for atomic migrations
7. **Avoid locking tables** during business hours (use `CREATE INDEX CONCURRENTLY`)
8. **Version migration scripts** in git alongside code

### 6.4 Rollback Strategy
- Each migration's `down.sql` must be tested
- For schema changes: `DROP CASCADE` carefully, preserve data if possible
- For RLS policy changes: `DROP POLICY` is safe
- For index changes: `DROP INDEX CONCURRENTLY`
- Maintain migration changelog in `CHANGELOG.md`

---

## 7. Data Validation and Integrity Requirements

### 7.1 Check Constraints (per table)

| Table | Constraint | Purpose |
|---|---|---|
| **student** | `check(length(gender) > 0)` | Valid gender values |
| **student** | `check(date_of_birth < current_date - interval '5 years')` | Minimum age 5 |
| **student** | `check(expected_graduation_date > admission_date)` | Graduation after admission |
| **teacher** | `check(hire_date >= admission_date_or_graduation)` | Reasonable hire age |
| **teacher** | `check(length(specialization) > 0)` | Specialization required |
| **class** | `check(capacity > 0 AND capacity <= 500)` | Reasonable class size |
| **class** | `check(academic_year ~ '^\d{4}-\d{4}$')` | Valid year format |
| **fee** | `check(amount > 0)` | Positive fee amount |
| **fee** | `check(fee_type in ('tuition','transport','uniform','activity'))` | Valid fee types |
| **feeinvoice** | `check(balance_due >= 0)` | Non-negative balance |
| **feeinvoice** | `check(paid_amount >= 0)` | Non-negative paid amount |
| **transaction** | `check(amount > 0)` | Positive transaction amount |
| **exam** | `check(total_marks > 0)` | Positive total marks |
| **exam** | `check(passing_marks >= 0 AND passing_marks <= total_marks)` | Valid passing mark |
| **examresult** | `check(score_obtained >= 0 AND score_obtained <= total_marks)` | Valid score |
| **assignment** | `check(max_score > 0)` | Positive max score |
| **assignment submission** | `check(score >= 0 AND score <= max_score)` | Valid submission score |
| **attendance** | `check(status in ('present','absent','late','excused'))` | Valid attendance status |
| **schooluser** | `check(role in ('super_admin','school_admin','branch_admin','teacher','staff','parent','student'))` | Valid roles |

### 7.2 Unique Constraints (enforced)
- `UNIQUE(code)` on School
- `UNIQUE(school_id, code)` on Branch
- `UNIQUE(user_id, school_id)` on Student (one student per user per school)
- `UNIQUE(user_id, school_id)` on Guardian (one guardian per user per school)
- `UNIQUE(user_id, school_id)` on Teacher (one teacher profile per user per school)
- `UNIQUE(school_id, name, academic_year, section)` on Class
- `UNIQUE(invoice_number, school_id)` on FeeInvoice
- `UNIQUE(exam_id, student_id)` on ExamResult
- `UNIQUE(assignment_id, student_id)` on AssignmentSubmission
- `UNIQUE(student_id, class_id, school_id)` on Enrollment

### 7.3 Referential Integrity (FK constraints)
- All FK columns must match referenced PK
- `ON DELETE RESTRICT` on most relationships (cannot delete school if branches exist)
- `ON DELETE CASCADE` where appropriate:
  - Fee → FeeInvoice (if fee deleted, invoices orphaned - consider SET NULL instead)
  - Class → Enrollment (if class deleted, enrollments should be restricted, not cascaded)
  - Student → Attendance/Grades/Results (if student withdrawn, historical records preserved)
  - Teacher → TimetableSlot (if teacher deleted, slots should be nullified or reassigned)

### 7.4 Soft Deletes
- Use `is_active` boolean column on all entity tables instead of hard deletes
- `withdrawn_date` on Student/Enrollment for tracking withdrawals
- `terminated_date` on Teacher
- Never permanently delete student/staff records (Qatar data residency requirements)

### 7.5 Audit Requirements
- `created_at` and `updated_at` on all tables (triggers auto-populate)
- `created_by` and `updated_by` columns (link to User who made change) - optional for Phase 0
- Consider `deleted_at` soft-delete column on core tables
- Trigger-based audit logging for critical tables (Student, FeeInvoice, ExamResult)

### 7.6 Data Quality Rules

| Rule | Table/Field | Validation |
|---|---|---|
| **School code format** | school.code | `^[A-Z]{2,10}$` (e.g., 'BASIS', 'DOHA') |
| **Branch code format** | branch.code | `^[A-Z]{2,10}$` |
| **Email format** | user.email, guardian.email | Valid email regex |
| **Phone format** | user.phone, guardian.phone, student.emergency_contact_phone | Qatari format: `^\+974[0-9]{8}$` or local `^4[0-9]{7}$` |
| **Student ID format** | student.user_id | UUID v4 format |
| **Academic year** | class.academic_year | Must be `YYYY-YYYY` format |
| **Score range** | examresult.score_obtained | `0 <= score <= total_marks` |
| **Percentage range** | grades.numerical_score | `0.00 <= score <= 100.00` |
| **Currency** | fee.currency, transaction.currency | ISO 4217 three-letter codes, default 'QAR' |

### 7.7 Qatar-Specific Validations
- **Phone numbers**: Must be Qatari format (+974 followed by 8 digits, or local 477 + 7 digits)
- **QAR currency**: All fee amounts stored in Qatari Riyals unless school config says otherwise
- **Islamic calendar awareness**: Optional conversion of admission dates
- **Arabic name support**: Ensure VARCHAR lengths accommodate Arabic characters (increase to 255+)
- **QATAR residency**: School records must not be deletable, only soft-deactivated

---

## 8. Security Considerations for Student/Staff Data

### 8.1 Data Classification
| Data Type | Sensitivity | Access Level |
|---|---|---|
| Student names, DOB, addresses | High | Teachers/class advisors; branch admin; parents of that student |
| Grades/Exam results | High | Teachers; school admin; student themselves (own results) |
| Emergency contact info | Very High | School admin; parents/guardians only |
| Medical info (blood group) | Very High | School nurse; selected staff; parents/guardians |
| Fee/financial data | High | School admin; finance staff; parents/guardians |
| Staff personal info | High | School admin; HR; line manager |
| Authentication credentials | Critical | Never exposed; Better Auth handles hashing |

### 8.2 Access Control Model

#### Role Hierarchy (Better Auth + SchoolUser):
```
super_admin: All schools, all branches, all data
school_admin: Single school, all branches, all data within school
branch_admin: Single branch, own branch's data
teacher: Own classes' students, own classes' grades, own timetable slots
staff: Limited tables (attendance, basic student info) per assigned branch
parent: Own child's data only (attendance, grades, fees, assignments)
student: Own data only (own attendance, grades, assignments, fees)
```

#### RLS Policy Example (Student table):
```sql
-- School admins and branch admins can all student data in their scope
CREATE POLICY "school_admins_and_branch_admins_select_students" ON student
FOR ALL USING (
    school_id = current_setting('app.current_school_id')::uuid
    AND (
        EXISTS (SELECT 1 FROM school_user su WHERE su.school_id = school.school_id AND su.user_id = current_user_id AND su.role IN ('school_admin', 'branch_admin'))
        OR EXISTS (SELECT 1 FROM student s2 WHERE s2.user_id = current_user_id AND s2.school_id = school.school_id)  -- student own data
        OR EXISTS (SELECT 1 FROM guardian g WHERE g.user_id = current_user_id AND g.school_id = school.school_id)  -- guardian own children
    )
);

-- Teachers can see students in their classes
CREATE POLICY "teachers_select_students" ON student
FOR SELECT USING (
    school_id = current_setting('app.current_school_id')::uuid
    AND EXISTS (
        SELECT 1 FROM teacher_class tc
        JOIN class c ON c.id = tc.class_id AND c.school_id = tc.school_id
        WHERE tc.teacher_id = current_user_id
        AND EXISTS (
            SELECT 1 FROM enrollment e
            WHERE e.student_id = student.id AND e.class_id = c.id AND e.school_id = c.school_id
        )
    )
);
```

### 8.3 Data Encryption
- **At rest**: PostgreSQL `pgcrypto` or Transparent Data Encryption (TDE) if available
- **In transit**: Always use TLS/SSL connections (pgbouncer, pgpool, or direct SSL)
- **Sensitive fields**: Consider encrypting `emergency_contact_phone`, `blood_group` with application-level encryption
- ** never store** raw QID/national ID numbers if not absolutely required; if stored, encrypt at rest

### 8.4 Session Management
- Better Auth handles JWT sessions with `expiresIn`
- `current_setting('app.current_user_id')` and `current_setting('app.current_school_id')` set at connection level
- Session timeout: 24 hours maximum, configurable per role
- Concurrent session limit: Configurable per user role

### 8.5 Prevention of Cross-Tenant Access
1. **Schema isolation**: Each school in separate schema, search_path set per connection
2. **RLS policies**: Defense-in-depth on critical tables
3. **Application middleware**: Better Auth checks before any DB operation
4. **Audit logging**: All queries logged with user_id, school_id, timestamp, operation type
5. **Database-level grants**: Users only GRANTed access to their assigned school schema
6. **No cross-JOIN without school_id**: Application layer prevents queries that don't filter by current school

### 8.6 GDPR/PDPA Considerations (Qatar)
- **Right to access**: Students/parents can request their data export
- **Right to deletion**: Soft-delete only; records preserved with `is_active = false`
- **Data retention**: Define retention periods (e.g., student records kept 3 years after graduation/withdrawal)
- **Consent tracking**: Guardian consent flags for data processing
- **Data breach notification**: Track access patterns, alert on anomalous queries

### 8.7 SQL Injection Prevention
- Use parameterized queries / prepared statements through Drizzle ORM
- Never concatenate user input into SQL
- RLS adds automatic WHERE clause, but still validate inputs
- Use ORM-level validation (Drizzle's type-safe queries prevent injection)

### 8.8 Connection Security
- Pool connections per school (or use session-level search_path)
- Never share connections between schools
- Use `pg_ident.conf` for peer/mapped authentication
- Limit connection counts per school to prevent DoS

---

## Summary and Recommendations

### 8.1 Key Design Decisions

1. **Multi-tenant strategy**: Schema isolation (primary) + RLS (defense-in-depth)
   - Each school gets its own PostgreSQL schema
   - search_path set to school schema per connection
   - RLS on Student, FeeInvoice, ExamResult tables

2. **ORM**: Drizzle ORM with type-safe schema definitions
   - All tables defined in drizzle schema files
   - Migration auto-generated from schema
   - Query builder prevents SQL injection

3. **Connection pooling**: PgBouncer or pgpool with session-level tenant context
   - Each request sets `app.current_school_id` and `app.current_user_id`
   - Connection reuse within same school session

4. **Index strategy**: Composite indexes for common query patterns
   - `school_id` as leading column on all entity tables
   - Targeted indexes on frequently-filtered columns
   - Partial indexes for active-only queries (`WHERE is_active = true`)

5. **Migration approach**: Drizzle schema → migration files
   - Phase 0: Design only, no execution
   - Phase 1: Set up migration framework, create initial schemas for pilot school
   - Ongoing: Squash migrations periodically, test down migrations

6. **Qatar-specific**: 
   - QAR currency default
   - Qatari phone number validation
   - Arabic name support (VARCHAR(255+))
   - Data residency: No cross-school data access

### 8.2 Immediate Actions (Phase 0 → Phase 1)

| Action | Owner | Priority |
|---|---|---|
| Finalize ER diagram with CTO | Database Architect | High |
| Define Drizzle schema types | Full-Stack Developer | High |
| Set up migration directory structure | DevOps Engineer | High |
| Implement RLS policy templates | Database Architect | Medium |
| Create sample school schema (pilot) | Database Architect | Medium |
| Define authentication flow with Better Auth | Full-Stack Developer | High |
| Plan data migration from demo to real schemas | Database Architect | Medium |
| Set up test environment with mock school data | QA Engineer | Medium |

### 8.3 Risks and Blockers

| Risk | Mitigation |
|---|---|
| Schema-per-school complexity in ORM | Use Drizzle's `schema` modifier; test with single schema first |
| RLS performance overhead | Only enable on 3 critical tables; monitor query performance |
| Cross-school reporting needs | Materialized views or separate reporting DB; not Phase 0 |
| Qatar data residency compliance | Schema isolation + application-layer validation; legal review |
| Migration downtime | Use `CREATE INDEX CONCURRENTLY`, online schema changes |
| ORM compatibility with custom types | Test Drizzle with UUID, ENUM, JSONB types before commit |

### 8.4 Success Criteria for Phase 0 Completion

- [ ] ER diagram approved by CTO
- [ ] Drizzle schema defined for all core entities
- [ ] Multi-tenant isolation strategy documented and approved
- [ ] Migration framework set up (empty, ready for Phase 1)
- [ ] Index strategy documented
- [ ] Data validation constraints defined
- [ ] Security model (RLS + application auth) documented
- [ ] Qatar-specific requirements addressed
- [ ] No code executed against production data
- [ ] Report delivered to CTO with all required sections

---

**End of Phase 0 Database Review**

**Prepared by:** Database Architect Agent  
**Date:** 2026-12-07  
**Model:** inherit  
**Next:** CTO review and Phase 1 authorization request