# Changelog — School LMS V0

## [Unreleased]
### Added
- **Phase 0**: Initialized three independent repositories (`school-lms-web`, `school-lms-api`, `school-lms-docs`) on `develop` branch with feature branches (`feat/v0-docs`, `feat/v0-api`, `feat/v0-web`).
- **Phase 1**: Authored full architecture, PRD, SRS, ERD, database design, RBAC matrix, API specification, authentication design, UI/UX Stitch mapping, testing strategy, deployment guide, and ADRs in `school-lms-docs`.
- **Phase 2-6 (`school-lms-api`)**: Implemented Prisma schema, PostgreSQL migrations (`init_school_lms_schema`, `init_learning_assessments_and_policies` applied to Supabase project `yxdwfqdjgcblonlrltlg`), composite FK `(subject_id, teacher_id)` constraint, partial unique indexes, domain triggers, 4 private Supabase Storage buckets, Hono REST API (`/api/v1/*`), structured JSON logging, rate limiting, audit logging, and 10 passing Vitest tests.
- **Phase 9 (Production Deployment)**: Deployed `school-lms-api` (`https://school-lms-api-five.vercel.app`) and `school-lms-web` (`https://school-lms-web-kappa.vercel.app`) to Vercel (`sin1`), verified live `/health` (`200 OK`, `database: "ok"`), CORS, and authentication across all 3 seeded demo accounts.
