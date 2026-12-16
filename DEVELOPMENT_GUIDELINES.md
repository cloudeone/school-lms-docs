# Development Guidelines — School LMS V0

## 1. Repository & Branch Rules
- Tiga repository terpisah: `school-lms-web`, `school-lms-api`, `school-lms-docs`.
- Integration branch: `develop`. Tidak bekerja langsung di `develop` untuk implementasi fitur; gunakan `feat/...` atau `fix/...`.
- Gunakan Conventional Commits (`feat(scope): ...`, `fix(scope): ...`, `docs: ...`, `test: ...`, `chore: ...`).

## 2. Coding Standards
- Strict TypeScript (`strict: true`, hindari `any`).
- Validasi semua input API & form menggunakan Zod.
- Setiap mutasi penting di backend menggunakan `prisma.$transaction(...)` dan menulis `audit_logs`.
- Jalankan `npm run lint`, `npm run typecheck`, `npm run test`, dan `npm run build` sebelum menandai fase selesai.
