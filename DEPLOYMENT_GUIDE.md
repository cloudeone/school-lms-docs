# Deployment Guide — School LMS V0

## 1. Supabase Setup
- Project ID: `yxdwfqdjgcblonlrltlg` (`school-lms-v0`, region `ap-southeast-1`).
- URL: `https://yxdwfqdjgcblonlrltlg.supabase.co`
- Terapkan migrasi SQL di `school-lms-api/prisma/migrations/` (atau melalui Supabase CLI / MCP `apply_migration`).
- Storage Buckets (Private): `profile-images`, `learning-materials`, `assignment-attachments`, `submission-attachments`.
- Auth Redirect URLs: tambahkan domain production Vercel (`https://<web-domain>/auth/callback` dan `/reset-password`).

## 2. Backend Deployment (`school-lms-api` on Vercel)
- **Vercel Project**: `school-lms-api` (`prj_QS5DqWNoWQWrfX2xHmZcAXIxAzp2`, region `sin1`, framework `hono`).
- **Live Production URL**: `https://school-lms-api-five.vercel.app`
- **Environment Variables Terpasang**: `DATABASE_URL` (pooler `aws-1-ap-southeast-1.pooler.supabase.com:6543`), `DIRECT_URL`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `CORS_ORIGINS`.

## 3. Frontend Deployment (`school-lms-web` on Vercel)
- **Vercel Project**: `school-lms-web` (`prj_ABgdXno4NBldE6q9tgtSp5C81xon`, region `sin1`, framework `nextjs`).
- **Live Production URL**: `https://school-lms-web-kappa.vercel.app` (custom domain `lmssmart.com` / `www.lmssmart.com` menunggu DNS GoDaddy diarahkan ke Vercel).
- **Environment Variables Terpasang**: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_API_URL=https://school-lms-api-five.vercel.app`.

## 4. Post-Deploy Smoke Checks
1. `GET <API_URL>/health` mengembalikan `200 OK` dan status DB sehat.
2. Login masing-masing role (Admin, Teacher, Student) di `<WEB_URL>`.
3. Verifikasi alur Student: `Subject -> Subject Detail -> Access Course -> My Course -> Course Workspace`.
4. Verifikasi upload & signed download file di Supabase Storage.
