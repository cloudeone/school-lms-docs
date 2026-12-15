# Authentication & Security Design — School LMS V0

## 1. Authentication Flow
- **Provider**: Supabase Auth (Email + Password, password reset via email recovery).
- **Portals**: `/login/murid`, `/login/guru`, `/login/admin` (plus unified `/login`) authenticate via Supabase Auth, then fetch `/api/v1/auth/me` to verify `profiles.role` and `profiles.status === 'ACTIVE'`.
- **Portal Role Guard**: If a `STUDENT` tries to sign in via `/login/admin`, the UI warns and signs out or redirects based on server role; backend NEVER trusts portal path or frontend claims.

## 2. Token Verification in `school-lms-api`
- Extracts `Authorization: Bearer <jwt>`.
- Verifies token via Supabase Auth (`supabase.auth.getUser(token)` or asymmetric JWT verification via project JWKS/secret), then looks up `profiles` in PostgreSQL by `authUser.id`.
- Rejects inactive profiles (`403 ACCOUNT_INACTIVE`) or missing profiles (`403 PROFILE_NOT_FOUND`).

## 3. Security Controls
- **CORS**: Explicit allowlist via `CORS_ORIGINS` env variable.
- **Secure Headers**: Hono `secureHeaders()` middleware (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, etc.).
- **Rate Limiting**: Sliding-window rate limiter on auth probes, signed upload creation, assignment submission, and exam start/submit.
- **Upload Validation**: Server validates bucket (`profile-images`, `learning-materials`, `assignment-attachments`, `submission-attachments`), max file size (2 MB avatar, 15 MB materials/attachments), and allowlisted MIME types (`application/pdf`, Office docs, PNG/JPEG/WEBP, ZIP for coding tasks).
- **Audit Logging**: Records actor, role, action, entity, metadata, and IP for user management, course assignments, explicit course access, grading, and settings changes.
