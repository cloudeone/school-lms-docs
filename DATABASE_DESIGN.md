# Database Design — School LMS V0

## 1. Engine & Connection Strategy
- **Database**: Supabase PostgreSQL 17.
- **ORM**: Prisma ORM.
- **Connection Pooling**:
  - `DATABASE_URL`: Supabase Transaction Pooler (port `6543`, `?pgbouncer=true&connection_limit=1`) untuk runtime serverless.
  - `DIRECT_URL`: Direct PostgreSQL connection (port `5432`) untuk Prisma Migrate.

## 2. Core Tables Summary
1. `profiles`: ID UUID sinkron dengan `auth.users.id`, `email`, `fullName`, `role`, `status`, `nis`, `nip`, `classId`, `majorId`, `avatarPath`.
2. `academic_years`: `id`, `name`, `startDate`, `endDate`, `isActive` (partial unique index maksimal 1 aktif).
3. `semesters`: `id`, `academicYearId`, `name` (`GANJIL`/`GENAP`), `startDate`, `endDate`, `isActive` (partial unique index maksimal 1 aktif).
4. `majors`: `id`, `code`, `name`, `description`.
5. `classes`: `id`, `name`, `gradeLevel`, `majorId`, `academicYearId`.
6. `subjects`: `id`, `code`, `name`, `description`, `majorId`, `gradeLevel`, `isActive`.
7. `subject_teachers`: `id`, `subjectId`, `teacherId`, `assignedAt` (`UNIQUE(subject_id, teacher_id)`).
8. `courses`: `id`, `title`, `description`, `subjectId`, `teacherId`, `classId`, `majorId`, `academicYearId`, `semesterId`, `kkm`, `isPublished`.
9. `student_course_accesses`: `id`, `studentId`, `courseId`, `status`, `accessedAt`, `lastAccessedAt`, `accessCount` (`UNIQUE(student_id, course_id)`).
10. `course_access_logs`: `id`, `studentId`, `courseId`, `action`, `occurredAt`, `metadata`.
11. `learning_materials`: `id`, `courseId`, `createdById`, `title`, `description`, `content`, `filePath`, `fileName`, `fileMimeType`, `fileSize`, `orderIndex`, `status`, `publishedAt`.
12. `material_progress`: `id`, `materialId`, `studentId`, `completedAt` (`UNIQUE(material_id, student_id)`).
13. `assignments`: `id`, `courseId`, `createdById`, `title`, `instructions`, `dueAt`, `maxScore`, `allowLate`, `status`.
14. `assignment_attachments`: `id`, `assignmentId`, `filePath`, `fileName`, `fileMimeType`, `fileSize`.
15. `assignment_submissions`: `id`, `assignmentId`, `studentId`, `answerText`, `attachmentPath`, `attachmentName`, `attachmentMimeType`, `attachmentSize`, `status`, `score`, `feedback`, `isGradePublished`, `submittedAt`, `gradedAt`, `gradedById` (`UNIQUE(assignment_id, student_id)`).
16. `exams`: `id`, `courseId`, `createdById`, `title`, `description`, `startAt`, `endAt`, `durationMinutes`, `status`, `isScorePublished`.
17. `exam_questions`: `id`, `examId`, `questionText`, `questionType`, `points`, `orderIndex`.
18. `exam_options`: `id`, `questionId`, `label`, `optionText`, `isCorrect`.
19. `exam_attempts`: `id`, `examId`, `studentId`, `startedAt`, `expiresAt`, `submittedAt`, `status`, `rawScore`, `maxScore`, `percentageScore` (`UNIQUE(exam_id, student_id)`).
20. `exam_answers`: `id`, `attemptId`, `questionId`, `selectedOptionId`, `isCorrect`, `pointsEarned` (`UNIQUE(attempt_id, question_id)`).
21. `grades`: `id`, `courseId`, `studentId`, `assignmentAverage`, `examAverage`, `kkmSnapshot`, `updatedAt` (`UNIQUE(course_id, student_id)`).
22. `notifications`: `id`, `senderId`, `recipientId`, `targetRole`, `courseId`, `title`, `message`, `category`, `createdAt`.
23. `notification_reads`: `id`, `notificationId`, `userId`, `readAt` (`UNIQUE(notification_id, user_id)`).
24. `system_settings`: `key`, `value`, `updatedById`, `updatedAt`.
25. `audit_logs`: `id`, `actorId`, `actorRole`, `action`, `entityType`, `entityId`, `metadata`, `ipAddress`, `createdAt`.

## 3. Custom SQL Integrity Constraints
1. **Composite Foreign Key** `courses(subject_id, teacher_id) -> subject_teachers(subject_id, teacher_id)` mencegah guru non-pool mengampu course.
2. **Partial Unique Indexes**: `uq_active_academic_year` dan `uq_active_semester` menjamin hanya satu tahun ajaran & satu semester aktif pada satu waktu.
3. **Database Triggers**:
   - Memastikan `subject_teachers.teacher_id` ber-role `TEACHER`.
   - Memastikan `courses.major_id` konsisten dengan `classes.major_id`, dan `semesters.academic_year_id = courses.academic_year_id`.
   - Memastikan `student_course_accesses` hanya aktif bagi user ber-role `STUDENT` yang `class_id` dan `major_id`-nya cocok dengan `courses`.
4. **Row Level Security (RLS)**: Diaktifkan pada tabel domain untuk melindungi akses langsung via Supabase PostgREST sementara API menggunakan koneksi server Prisma.
