# API Specification — School LMS V0 (`/api/v1`)

Base URL: `/api/v1` (plus `/health` for readiness probe).
All protected routes require `Authorization: Bearer <supabase_access_token>`.

## Auth & Profile
- `GET /health` — Service & DB health check.
- `GET /api/v1/auth/me` — Get authenticated user's server profile (`id`, `email`, `role`, `class`, `major`, `avatarUrl`).
- `PATCH /api/v1/auth/me` — Update own phone / avatarPath (role & class cannot be self-edited).

## Admin Academic & User Management (`ADMIN` only)
- `GET/POST /api/v1/admin/users`, `PATCH/DELETE /api/v1/admin/users/:id`
- `GET/POST /api/v1/admin/academic-years`, `PATCH/DELETE /api/v1/admin/academic-years/:id`
- `GET/POST /api/v1/admin/semesters`, `PATCH/DELETE /api/v1/admin/semesters/:id`
- `GET/POST /api/v1/admin/majors`, `PATCH/DELETE /api/v1/admin/majors/:id`
- `GET/POST /api/v1/admin/classes`, `PATCH/DELETE /api/v1/admin/classes/:id`
- `GET/POST /api/v1/admin/subjects`, `PATCH/DELETE /api/v1/admin/subjects/:id`
- `POST/DELETE /api/v1/admin/subjects/:id/teachers` — Manage subject teacher pool (`subject_teachers`).
- `GET/POST /api/v1/admin/courses`, `PATCH/DELETE /api/v1/admin/courses/:id` — Enforces teacher is in subject teacher pool.
- `GET /api/v1/admin/monitoring` — School-wide learning, course access, submission, and exam monitoring.
- `GET /api/v1/admin/reports` — Academic performance summary per major/class/course.
- `GET/PATCH /api/v1/admin/settings` — System settings (default KKM, school metadata).
- `GET /api/v1/admin/audit-logs` — Filterable audit log entries.

## Teacher Workspace (`TEACHER` only)
- `GET /api/v1/teacher/dashboard` — Assigned courses, recent submissions, average metrics.
- `GET /api/v1/teacher/subjects` — Subject catalog & pool status.
- `GET /api/v1/teacher/courses` — All courses (`?scope=mine` for assigned courses).
- `GET /api/v1/teacher/courses/:courseId` — Course workspace details (teacher must own `course.teacherId`).
- `POST/PATCH/DELETE /api/v1/teacher/courses/:courseId/materials` & `.../materials/:materialId`
- `GET /api/v1/teacher/courses/:courseId/progress` — Student access & material completion progress.
- `POST/PATCH/DELETE /api/v1/teacher/courses/:courseId/assignments` & `.../assignments/:assignmentId`
- `GET /api/v1/teacher/assignments/:assignmentId/submissions`
- `PATCH /api/v1/teacher/submissions/:submissionId/grade` — Set `score`, `feedback`, `isGradePublished`, and recompute `grades.assignmentAverage`.
- `POST/PATCH/DELETE /api/v1/teacher/courses/:courseId/exams` & `.../exams/:examId`
- `POST/PATCH/DELETE /api/v1/teacher/exams/:examId/questions` & `.../questions/:questionId`
- `PATCH /api/v1/teacher/exams/:examId/publish-scores` — Toggle `isScorePublished`.
- `GET /api/v1/teacher/courses/:courseId/gradebook` — Student list with separated `assignmentAverage`, `examAverage`, `kkm`.

## Student Learning Flow (`STUDENT` only)
- `GET /api/v1/student/dashboard` — Active courses preview, upcoming deadlines, announcements, real counts.
- `GET /api/v1/student/subjects` — Subject catalog with eligible course counts for student's `classId` & `majorId`.
- `GET /api/v1/student/subjects/:subjectId` — Subject detail + Available Courses matching student's `classId` & `majorId` + whether already accessed.
- `POST /api/v1/student/courses/:courseId/access` — Explicit `Access Course` action (checks eligibility, upserts `student_course_accesses`, inserts `course_access_logs`).
- `GET /api/v1/student/my-courses` — Explicitly accessed active courses (`My Course`).
- `GET /api/v1/student/courses/:courseId/workspace` — Verifies active `student_course_accesses` + matching `classId`/`majorId`, logs `OPENED_WORKSPACE`, returns published materials, assignments, and exams.
- `POST /api/v1/student/materials/:materialId/complete` — Mark material completed.
- `GET /api/v1/student/assignments` — Assignments across accessed courses.
- `POST /api/v1/student/assignments/:assignmentId/submit` — Submit/update answer with backend deadline validation.
- `GET /api/v1/student/exams` — Scheduled exams across accessed courses.
- `POST /api/v1/student/exams/:examId/start` — Start timed attempt (server computes `expiresAt`, strips `isCorrect` flags from options).
- `POST /api/v1/student/exams/:examId/answer` — Save answer during active attempt.
- `POST /api/v1/student/exams/:examId/submit` — Finalize attempt, auto-grade objective questions in transaction, update `grades.examAverage`.
- `GET /api/v1/student/grades` — Student gradebook (`assignmentAverage`, `examAverage`, `kkm`) per accessed course.
- `GET /api/v1/student/calendar` — Unified deadlines & exam schedule.

## Notifications & Storage (Role-Scoped Authenticated)
- `GET /api/v1/notifications`, `POST /api/v1/notifications` (Admin/Teacher), `POST /api/v1/notifications/:id/read`
- `POST /api/v1/storage/signed-upload` — Validate role, ownership, bucket, MIME type, and file size; return signed upload URL + path.
- `POST /api/v1/storage/signed-download` — Verify user has read access to referenced entity/bucket; return short-lived signed download URL.
