# Software Requirements Specification (SRS) — School LMS V0

## 1. Functional Requirements
- **FR-01 Auth & Session**: Login, logout, session refresh, password reset via Supabase Auth; backend memverifikasi JWT dan mengambil role dari tabel `profiles`.
- **FR-02 Academic Master**: CRUD Academic Year, Semester, Major, Class, Subject, Teacher Pool (`subject_teachers`), dan Course dengan validasi relasional ketat.
- **FR-03 Student Explicit Access**: Murid melihat Subject, melihat Course yang cocok dengan `classId` dan `majorId` miliknya, lalu melakukan akses eksplisit yang mencatat `student_course_accesses` dan `course_access_logs`.
- **FR-04 Materials**: Guru membuat/edit/publish/arsip materi beserta lampiran file di Supabase Storage private bucket (`learning-materials`). Murid dapat menandai materi selesai (`material_progress`).
- **FR-05 Assignments**: Guru membuat tugas dengan deadline, max score, kebijakan keterlambatan, dan lampiran. Murid mengirim jawaban teks/lampiran dengan validasi deadline backend; guru menilai dan mempublikasikan nilai + feedback.
- **FR-06 Exams**: Guru membuat ujian berjadwal (`startAt`, `endAt`, `durationMinutes`), soal objektif (`MULTIPLE_CHOICE`, `TRUE_FALSE`), dan opsi jawaban. Murid memulai attempt, menyimpan jawaban, dan sistem menilai objektif secara otomatis saat submit/timeout.
- **FR-07 Gradebook**: Menghitung `assignmentAverage` dan `examAverage` secara terpisah berdasarkan item yang nilainya sudah dipublikasikan dan membandingkan terhadap KKM course (default 75).

## 2. Non-Functional Requirements
- **Security**: Zero trust terhadap role/userId dari client; validasi Zod di seluruh endpoint; CORS terbatas; secure headers; rate limit pada endpoint auth, upload sign, submit tugas/ujian; audit log pada mutasi penting.
- **Performance & Serverless Compatibility**: Prisma menggunakan pooled connection (`DATABASE_URL`) untuk runtime serverless dan `DIRECT_URL` untuk migrasi; pagination pada daftar besar.
- **Accessibility & UX**: WCAG AA contrast, navigasi keyboard penuh, tap target minimal 44px pada mobile, empty/loading/error states pada seluruh tampilan data.
