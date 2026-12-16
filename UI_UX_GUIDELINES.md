# UI/UX Guidelines & Stitch Design Mapping — School LMS V0

## 1. Visual Identity (`school_lms_design_system.md`)
- **Theme**: Modern Educational SaaS Minimalism for **SMK Nusantara Digital**.
- **Palette**:
  - Primary: Navy Blue `#172554` (institutional authority, active navigation, headers)
  - Secondary: Blue `#2563EB` (primary interactive CTAs, active links, focus rings)
  - Accent: Indigo `#6366F1` (learning progress highlights)
  - Background `#F8FAFC`, Surface `#FFFFFF`, Outline `#E2E8F0` / `#CBD5E1`
  - Semantic: Success `#12883E`, Warning `#B36205`, Danger `#DC2626`
- **Typography**: `Inter` for UI/tables/forms + `Source Code Pro` for subject codes, NIS/NIP, and technical labels.
- **Layout**: Fixed 260px desktop sidebar (collapsible to 72px, mobile drawer) + 64px topbar with breadcrumb, search, notifications, and profile menu.

## 2. Antislop & Accessibility Standards
- Bahasa Indonesia yang alami dan konsisten tanpa karakter em dash (`—`) pada teks UI baru.
- Seluruh data view memiliki Empty State, Loading State, dan Error State nyata.
- Seluruh tombol/navigasi memiliki fungsi nyata (tanpa tombol role-switch palsu pada sidebar produksi).
- Tap target minimal 44px pada mobile, fokus keyboard terlihat jelas (`focus-visible`), dan kontras memenuhi WCAG AA.

## 3. Stitch Screen to Next.js Route Mapping (38 Screens)
- **Public & Auth**:
  - `landing_beranda_school_lms` -> `/`
  - `landing_program_kejuruan_alur_belajar` -> `/program`
  - `login_portal_murid` -> `/login/murid` (and `/login`)
  - `login_portal_guru` -> `/login/guru`
  - `login_portal_admin` -> `/login/admin`
- **Student (`/student/...`)**:
  - `murid_dashboard` -> `/student/dashboard`
  - `murid_subject` -> `/student/subjects`
  - `murid_detail_subject_course_tersedia` -> `/student/subjects/[subjectId]`
  - `murid_my_course` -> `/student/my-courses`
  - `murid_course_learning_workspace` -> `/student/courses/[courseId]`
  - `murid_tugas` -> `/student/assignments`
  - `murid_ujian` -> `/student/exams`
  - `murid_pengerjaan_ujian` -> `/student/exams/[examId]`
  - `murid_nilai` -> `/student/grades`
  - `murid_pengumuman` -> `/student/announcements`
  - `murid_kalender` -> `/student/calendar`
  - `murid_profil` -> `/student/profile`
- **Teacher (`/teacher/...`)**:
  - `guru_dashboard` -> `/teacher/dashboard`
  - `guru_katalog_subject` -> `/teacher/subjects`
  - `guru_katalog_course` -> `/teacher/catalog`
  - `guru_course_saya` -> `/teacher/courses`
  - `guru_detail_course` -> `/teacher/courses/[courseId]`
  - `guru_materi_progres_murid` -> `/teacher/materials`
  - `guru_tugas_penilaian` -> `/teacher/assignments`
  - `guru_ujian_bank_soal` -> `/teacher/exams`
  - `guru_buku_nilai_gradebook` -> `/teacher/gradebook`
  - `guru_pengumuman` -> `/teacher/announcements`
  - `guru_profil` -> `/teacher/profile`
- **Admin (`/admin/...`)**:
  - `admin_dashboard` -> `/admin/dashboard`
  - `admin_manajemen_pengguna` -> `/admin/users`
  - `admin_manajemen_murid` -> `/admin/students`
  - `admin_manajemen_guru` -> `/admin/teachers`
  - `admin_jurusan_kelas` -> `/admin/majors-classes`
  - `admin_tahun_ajaran` -> `/admin/academic-years`
  - `admin_subject_guru_subject` -> `/admin/subjects`
  - `admin_course_penugasan_guru` -> `/admin/courses`
  - `admin_monitoring_pembelajaran` -> `/admin/monitoring`
  - `admin_pengumuman_notifikasi` -> `/admin/announcements`
  - `admin_laporan_akademik` -> `/admin/reports`
  - `admin_pengaturan_sistem` -> `/admin/settings`
