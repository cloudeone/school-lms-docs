# RBAC Matrix — School LMS V0

All permissions are enforced server-side in `school-lms-api` after verifying the Supabase JWT and loading `profiles.role`.

| Capability | ADMIN | TEACHER | STUDENT |
|---|---|---|---|
| Manage Users, Roles, Academic Years, Semesters, Majors, Classes | Full CRUD | Read (filtered) | Read own class/major |
| Manage Subjects & Subject Teacher Pool (`subject_teachers`) | Full CRUD | Read catalog | Read catalog |
| Create/Assign Courses & Change Course Teacher | Full CRUD (pool-validated) | Read | Read eligible (`classId` & `majorId`) |
| Explicit `Access Course` & `My Course` | Denied (admin monitor only) | Denied | Own eligible courses only |
| Manage Learning Materials, Assignments, Exams | Read (monitoring) | Full CRUD on **assigned** courses (`course.teacherId === user.id`) | Read published on **accessed & eligible** courses |
| Submit Assignments & Take Exams | Denied | Denied | Own accessed & eligible courses only |
| Grade Assignments & Publish Scores | Read (monitoring) | Own assigned courses only | Read own published grades only |
| View Gradebook (`assignmentAverage`, `examAverage`) | Read (reports) | Own assigned courses | Own grades only |
| Send Announcements | School-wide / Role / Course | Assigned Courses only | Read only |
| System Settings & Audit Logs | Full | Denied | Denied |
