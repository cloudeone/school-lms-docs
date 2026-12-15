# Entity Relationship Diagram (ERD) — School LMS V0

```mermaid
erDiagram
    ACADEMIC_YEARS ||--o{ SEMESTERS : "has"
    ACADEMIC_YEARS ||--o{ CLASSES : "organizes"
    MAJORS ||--o{ CLASSES : "contains"
    MAJORS ||--o{ PROFILES : "specializes"
    CLASSES ||--o{ PROFILES : "enrolls students"
    MAJORS ||--o{ SUBJECTS : "categorizes"

    SUBJECTS ||--o{ SUBJECT_TEACHERS : "has teacher pool"
    PROFILES ||--o{ SUBJECT_TEACHERS : "qualified teacher"

    SUBJECTS ||--o{ COURSES : "offered as"
    SUBJECT_TEACHERS ||--o{ COURSES : "composite FK (subject_id, teacher_id)"
    CLASSES ||--o{ COURSES : "assigned to"
    ACADEMIC_YEARS ||--o{ COURSES : "in year"
    SEMESTERS ||--o{ COURSES : "in semester"

    PROFILES ||--o{ STUDENT_COURSE_ACCESSES : "explicitly accesses"
    COURSES ||--o{ STUDENT_COURSE_ACCESSES : "accessed by"
    PROFILES ||--o{ COURSE_ACCESS_LOGS : "history"
    COURSES ||--o{ COURSE_ACCESS_LOGS : "logged"

    COURSES ||--o{ LEARNING_MATERIALS : "contains"
    LEARNING_MATERIALS ||--o{ MATERIAL_PROGRESS : "tracked by"

    COURSES ||--o{ ASSIGNMENTS : "contains"
    ASSIGNMENTS ||--o{ ASSIGNMENT_ATTACHMENTS : "has"
    ASSIGNMENTS ||--o{ ASSIGNMENT_SUBMISSIONS : "receives"

    COURSES ||--o{ EXAMS : "schedules"
    EXAMS ||--o{ EXAM_QUESTIONS : "has"
    EXAM_QUESTIONS ||--o{ EXAM_OPTIONS : "offers"
    EXAMS ||--o{ EXAM_ATTEMPTS : "taken in"
    EXAM_ATTEMPTS ||--o{ EXAM_ANSWERS : "records"

    COURSES ||--o{ GRADES : "summarizes"
    PROFILES ||--o{ GRADES : "earns"
    NOTIFICATIONS ||--o{ NOTIFICATION_READS : "read by"
```
