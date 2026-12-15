# Deployment Guide — School LMS V0

## 1. Supabase Setup
- Project ID: `yxdwfqdjgcblonlrltlg` (`school-lms-v0`, region `ap-southeast-1`).
- URL: `https://yxdwfqdjgcblonlrltlg.supabase.co`
- Terapkan migrasi SQL di `school-lms-api/prisma/migrations/` (atau melalui Supabase CLI / MCP `apply_migration`).
- Storage Buckets (Private): `profile-images`, `learning-materials`, `assignment-attachments`, `submission-attachments`.
- Auth Redirect URLs: tambahkan domain production Vercel (`https://<web-domain>/auth/callback` dan `/reset-password`).

## 2. Backend Deployment (`school-lms-api` on Vercel)
Environment variables yang diperlukan di Vercel project API:
- `DATABASE_URL` (Supabase Transaction Pooler port 6543, `?pgbouncer=true&connection_limit=1`)
- `DIRECT_URL` (Supabase Direct PostgreSQL port 5432)
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `CORS_ORIGINS` (URL frontend Vercel + `http://localhost:3000`)
- `NODE_ENV=production`

## 3. Frontend Deployment (`school-lms-web` on Vercel)
Environment variables yang diperlukan di Vercel project Web:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `NEXT_PUBLIC_API_URL` (URL production `school-lms-api`)

## 4. Post-Deploy Smoke Checks
1. `GET <API_URL>/health` mengembalikan `200 OK` dan status DB sehat.
2. Login masing-masing role (Admin, Teacher, Student) di `<WEB_URL>`.
3. Verifikasi alur Student: `Subject -> Subject Detail -> Access Course -> My Course -> Course Workspace`.
4. Verifikasi upload & signed download file di Supabase Storage.
