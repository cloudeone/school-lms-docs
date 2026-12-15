# Testing Strategy — School LMS V0

## 1. Backend (`school-lms-api`)
- **Unit Tests (Vitest)**:
  - Business logic: gradebook averages (terpisah `assignmentAverage` vs `examAverage`, KKM check), deadline validation (`SUBMITTED` vs `LATE` vs rejected), objective exam auto-grading, MIME/size upload validator.
  - Zod schema validation tests.
- **Integration & RBAC Tests (Vitest + Hono `app.request`)**:
  - Unauthenticated requests rejected (`401`).
  - Cross-role access blocked (`403`): Student accessing Admin/Teacher routes, Teacher accessing unassigned course.
  - Student Course Access flow: eligible vs accessed separation, explicit `Access Course` required before accessing Course Workspace.
  - Course teacher pool enforcement check.

## 2. Frontend (`school-lms-web`)
- **Unit & Component Tests (Vitest + Testing Library)**:
  - Form validation (login, assignment submission, course access), design tokens, UI state rendering (empty/loading/error).
- **End-to-End Tests (Playwright)**:
  - Landing & navigation links, login portal validation, responsive mobile viewport check (no horizontal overflow), keyboard accessibility checks.
