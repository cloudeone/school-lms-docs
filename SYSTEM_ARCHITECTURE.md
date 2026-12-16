# System Architecture — School LMS V0

## 1. Repository Topology (Three Independent Repositories)
- `school-lms-web`: Next.js App Router frontend (React, TypeScript, Tailwind CSS, shadcn/ui, Lucide Icons, RHF, Zod).
- `school-lms-api`: Node.js + Hono REST API (TypeScript, Prisma ORM, Zod, structured logging, rate limiting).
- `school-lms-docs`: Central engineering documentation.

## 2. Runtime Architecture
```
[Browser / Next.js SSR (school-lms-web)]
   |-- Supabase Auth SDK (Login, Session Cookie / JWT)
   |-- Direct Signed Upload/Download --> [Supabase Storage (Private Buckets)]
   '-- HTTPS REST + Bearer JWT -------> [Hono API (school-lms-api)]
                                            |-- Verify JWT (Supabase Auth / JWKS)
                                            |-- Lookup profiles.role (PostgreSQL)
                                            |-- Enforce RBAC & Business Rules
                                            '-- Prisma ORM --> [Supabase PostgreSQL]
```

## 3. Key Architectural Principles
1. **Strict Repository Independence**: Tidak menggunakan monorepo. Kontrak API didefinisikan di `API_SPECIFICATION.md` dengan versioning prefix `/api/v1` serta skema Zod terstruktur di masing-masing repo.
2. **Server-Authoritative Security**: Frontend hanya menggunakan anon key Supabase untuk autentikasi sesi. Seluruh otorisasi bisnis dieksekusi di `school-lms-api` dengan service-level DB access dan JWT verification.
3. **Direct-to-Storage Uploads**: Backend menerbitkan signed upload URL setelah validasi permission, MIME type, dan ukuran file; file biner tidak melewati API body.
4. **Serverless Readiness**: Hono API diekspor dalam bentuk kompatibel Node.js server lokal dan Vercel Serverless Function (`api/index.ts` + `vercel.json`).
