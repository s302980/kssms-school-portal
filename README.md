# KSSMS School Portal 2026

A starter full-stack school portal for Kakata Senior Secondary Model School.

## Stack
- Next.js App Router + TypeScript
- PostgreSQL + Prisma ORM
- bcrypt password hashing
- Signed, HTTP-only session cookie using `jose`
- Role-based access checks in API routes

## Important
This is a development starter, not a production-certified student information system. Before real student data is entered, deploy behind HTTPS, configure backups, test authorization with independent accounts, add rate limiting/2FA, and have school leadership approve data-retention and consent procedures. Never use the demo credentials in production.

## Setup
1. Install Node.js 20+ and PostgreSQL.
2. Extract this project and open a terminal in the folder.
3. Copy `.env.example` to `.env` and set a long random `SESSION_SECRET` (32+ characters) and your PostgreSQL URL.
4. Run:
   ```bash
   npm install
   npx prisma generate
   npx prisma migrate dev --name init
   npm run seed
   npm run dev
   ```
5. Open http://localhost:3000

Demo accounts after seeding:
- Admin: `admin@kssms.edu.lr` / `KSSMSdemo!2026`
- Teacher: `teacher@kssms.edu.lr` / `KSSMSdemo!2026`
- Student: `student@kssms.edu.lr` / `KSSMSdemo!2026`
- Parent: `parent@kssms.edu.lr` / `KSSMSdemo!2026`

Change these passwords immediately. Seed data is fictional.

## Features in this starter
- Unified login and role-aware dashboard routing
- Faculty/parent dual-role switcher
- Teacher grade entry limited to assigned classes/subjects
- Weighted grade calculation and letter-grade helper
- Parent report view limited to verified parent-child links
- Grade audit log
- Prisma relational schema for users, roles, classes, subjects, enrollments, grades, and parent links

## Production roadmap
- Email/SMS verification and password reset
- Optional authenticator-app two-factor authentication
- CSV import with validation and preview
- PDF report-card generation and school-approved signatures
- Attendance entry, timetable management, announcements
- Admin approval workflow for submitted term grades
- Audit-log viewer, backup/restore and retention policy
- Add CSRF protection, login throttling, security monitoring and automated tests
