# Business Rules — School LMS V0

## BR-01: User Roles
- Hanya ada 3 role: `ADMIN`, `TEACHER`, `STUDENT`.
- Role berasal dari kolom `profiles.role` di database server, bukan dari input bebas frontend.

## BR-02: Subject vs Course Separation
- `Subject` adalah master katalog mata pelajaran (`subjects`).
- `Course` adalah penawaran pembelajaran spesifik untuk `(subjectId, classId, majorId, academicYearId, semesterId)` dengan satu guru pengampu (`teacherId`).
- Satu `Subject` dapat memiliki banyak guru dalam `subject_teachers` (teacher pool).
- Satu `Course` hanya memiliki tepat satu `teacherId`, dan `teacherId` **wajib** terdaftar dalam `subject_teachers` untuk `subjectId` tersebut. Aturan ini ditegakkan di layer aplikasi **dan** di database melalui composite foreign key `(subject_id, teacher_id) REFERENCES subject_teachers(subject_id, teacher_id)`.

## BR-03: Student Course Access
- Alur wajib murid: `Dashboard -> Subject -> Subject Detail -> Available Courses -> Access Course -> My Course -> Course Workspace`.
- Eligibility (memenuhi syarat kelas dan jurusan) TIDAK sama dengan enrollment (`student_course_accesses`).
- Course yang sesuai kelas dan jurusan murid tampil pada **Available Courses** di halaman Subject Detail, dan hanya masuk ke **My Course** setelah murid menekan **Access Course** secara eksplisit.
- Setiap akses eksplisit dan pembukaan workspace dicatat terpisah pada `course_access_logs`.

## BR-04: Learning Materials & Access Guard
- Guru hanya dapat mengelola materi pada Course yang ditugaskan kepadanya.
- Murid hanya dapat melihat materi berstatus `PUBLISHED` pada Course yang memiliki `student_course_accesses.status = 'ACTIVE'` dan `classId`/`majorId` murid masih sesuai dengan Course.

## BR-05: Assignments & Deadlines
- Pengumpulan tugas divalidasi terhadap `dueAt` dan `allowLate` di backend:
  - Jika `now <= dueAt`: status `SUBMITTED`.
  - Jika `now > dueAt` dan `allowLate == true`: status `LATE`.
  - Jika `now > dueAt` dan `allowLate == false`: ditolak dengan HTTP `400/422` (`DEADLINE_PASSED`).
- Murid hanya melihat `score` dan `feedback` setelah `isGradePublished == true`.

## BR-06: Exams & Objective Auto-Grading
- Murid hanya dapat memulai attempt saat `status == 'PUBLISHED'` dan `startAt <= now <= endAt`.
- `expiresAt = min(startedAt + durationMinutes, endAt)`.
- Penilaian objektif (`MULTIPLE_CHOICE`, `TRUE_FALSE`) dihitung otomatis di backend dalam transaksi Prisma saat submit (atau auto-finalize jika melewati `expiresAt`).
- Skor ujian hanya tampil ke murid setelah `isScorePublished == true` (atau sesuai kebijakan publikasi ujian).

## BR-07: Gradebook & KKM
- `assignmentAverage` dan `examAverage` disimpan dan ditampilkan **terpisah**.
- Tidak ada rumus bobot nilai akhir (`finalScore` berbobot) yang dikarang.
- Ambang ketuntasan KKM default adalah `75` (dapat dikonfigurasi per course/sistem oleh Admin).
