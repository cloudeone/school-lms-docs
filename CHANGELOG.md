# Changelog — School LMS V0

## [Unreleased]
### Added
- **Phase 0**: Initialized three independent repositories (`school-lms-web`, `school-lms-api`, `school-lms-docs`) on `develop` branch with feature branches (`feat/v0-docs`, `feat/v0-api`, `feat/v0-web`).
- **Phase 1**: Authored full architecture, PRD, SRS, ERD, database design, RBAC matrix, API specification, authentication design, UI/UX Stitch mapping, testing strategy, deployment guide, and ADRs in `school-lms-docs`.
- **Phase 2-6 (`school-lms-api`)**: Implemented Prisma schema, PostgreSQL migrations (`init_school_lms_schema`, `init_learning_assessments_and_policies` applied to Supabase project `yxdwfqdjgcblonlrltlg`), composite FK `(subject_id, teacher_id)` constraint, partial unique indexes, domain triggers, 4 private Supabase Storage buckets, Hono REST API (`/api/v1/*`), structured JSON logging, rate limiting, audit logging, and 10 passing Vitest tests.
- **Phase 3-7 (`school-lms-web`)**: Implemented Next.js 15.5 App Router frontend with Stitch design tokens, Supabase SSR Auth portals (`/login/murid`, `/login/guru`, `/login/admin`), Landing & Program pages, and full Student (12), Teacher (11), and Admin (12) views with real API integration and loading/empty/error states.
