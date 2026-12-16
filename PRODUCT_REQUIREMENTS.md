# Product Requirements Document (PRD) — School LMS V0

## 1. Product Vision
School LMS V0 adalah sistem manajemen pembelajaran digital untuk **SMK Nusantara Digital** yang mendukung operasional pembelajaran harian antara **Admin**, **Teacher (Guru)**, dan **Student (Murid)** dengan struktur akademik yang konsisten, kontrol akses berbasis server, dan alur pembelajaran terarah.

## 2. Target Users
1. **Admin**: mengelola pengguna, tahun ajaran, semester, jurusan, kelas, katalog subject, teacher pool subject, penawaran course, penugasan guru pengampu, pengumuman sekolah, monitoring pembelajaran, laporan akademik, dan konfigurasi sistem.
2. **Teacher (Guru)**: mengelola course yang ditugaskan kepadanya, materi pembelajaran, tugas dan penilaian, ujian objektif dan bank soal, pengumuman course, serta memantau progres dan gradebook murid.
3. **Student (Murid)**: menjelajahi katalog subject, melihat course yang tersedia sesuai kelas dan jurusan, melakukan akses eksplisit ke course (`Access Course` -> `My Course`), mempelajari materi, mengumpulkan tugas, mengikuti ujian terjadwal, serta melihat nilai dan pengumuman.

## 3. Core Flows
- **Student Course Access Flow**:
  `Dashboard -> Subject -> Subject Detail -> Available Courses -> Access Course -> My Course -> Course Workspace`
- **Academic Setup Flow (Admin)**:
  `Academic Year -> Semester -> Major -> Class -> Users (Teacher/Student) -> Subject -> Subject Teacher Pool -> Course Assignment`
- **Teaching & Assessment Flow (Teacher)**:
  `Course Saya -> Detail Course -> Materi / Tugas / Ujian / Buku Nilai (Gradebook)`

## 4. V0 Scope & Non-Goals
- **In Scope**: Autentikasi Supabase, RBAC server-side, manajemen akademik penuh, materi + upload file Supabase Storage, tugas + pengumpulan + feedback + nilai, ujian objektif berdurasi + auto-grading, gradebook terpisah (`assignmentAverage` & `examAverage`, KKM default 75), notifikasi/pengumuman, audit log.
- **Out of Scope V0**: Anti-cheat invasif (webcam/lockdown browser), formula nilai akhir berbobot kustom, integrasi pembayaran/billing, aplikasi mobile native.
