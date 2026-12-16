# Architecture Decision Records (ADRs) — School LMS V0

## ADR-001: Three Independent Repositories Instead of Monorepo
- **Context**: Sistem memerlukan pemisahan jelas antara frontend (`school-lms-web`), API (`school-lms-api`), dan dokumentasi (`school-lms-docs`) tanpa struktur monorepo.
- **Options**: (1) Turborepo/pnpm monorepo; (2) Tiga repository Git independen dengan kontrak REST versi `/api/v1`.
- **Decision**: Menggunakan tiga repository Git independen dengan branch `develop` sebagai default integration branch.
- **Consequences**: Deployment Vercel frontend dan API terpisah bersih; perubahan kontrak API harus didokumentasikan di `API_SPECIFICATION.md` dan disinkronkan di validator Zod kedua repo.

## ADR-002: Composite Foreign Key for Course Teacher Pool Integrity
- **Context**: Guru pengampu sebuah Course wajib merupakan anggota teacher pool (`subject_teachers`) dari Subject terkait.
- **Options**: (1) Validasi hanya di service layer; (2) Validasi di service layer + composite foreign key `(subject_id, teacher_id) -> subject_teachers(subject_id, teacher_id)` di PostgreSQL.
- **Decision**: Memakai keduanya (service check untuk pesan error ramah + composite FK di PostgreSQL).
- **Consequences**: Integritas data dijamin pada level database meskipun ada operasi SQL langsung, dan penghapusan guru dari teacher pool dicegah (`ON DELETE RESTRICT`) selama guru masih mengampu course aktif.

## ADR-003: Separation of Eligibility, Explicit Access, and Access History
- **Context**: Murid yang memenuhi kriteria kelas dan jurusan tidak boleh otomatis masuk ke `My Course`.
- **Options**: (1) Auto-enroll berdasarkan kelas; (2) Filter eligibility dinamis pada Subject Detail + tabel `student_course_accesses` untuk akses eksplisit + `course_access_logs` untuk riwayat akses.
- **Decision**: Opsi 2.
- **Consequences**: Alur navigasi `Subject -> Subject Detail -> Available Courses -> Access Course -> My Course -> Course Workspace` terjaga akurat dan historis akses teraudit.

## ADR-004: Separate Assignment and Exam Averages in Gradebook
- **Context**: KKM default 75 tanpa rumus bobot nilai akhir yang dikarang di V0.
- **Options**: (1) Hitung nilai akhir berbobot 50/50; (2) Simpan dan tampilkan `assignmentAverage` dan `examAverage` terpisah dengan snapshot `kkm`.
- **Decision**: Opsi 2.
- **Consequences**: Konsisten dengan aturan bisnis V0 dan mudah diperluas bila sekolah menetapkan bobot resmi pada V1.

## ADR-005: Direct-to-Storage Signed URLs for File Uploads
- **Context**: Deployment API berbasis serverless memiliki batas ukuran payload request dan biaya bandwidth.
- **Options**: (1) Multipart upload melalui Hono API; (2) Hono API memvalidasi permission/MIME/ukuran lalu menerbitkan Supabase Storage signed upload URL.
- **Decision**: Opsi 2 dengan 4 private buckets (`profile-images`, `learning-materials`, `assignment-attachments`, `submission-attachments`).
- **Consequences**: Aman, hemat memori serverless, dan kompatibel dengan batas fungsi Vercel.
