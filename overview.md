# System Overview

This section explains each part of the Student Management System in plain language, focusing on what it does and why it matters.

## What Are the Modules?

Think of modules as parts of the system, each handling a specific job. Here’s what each one does:

- Auth

  - Purpose: Handles the admin login and password management.
  - Why it matters: Keeps the system secure so only authorized people can make changes.
  - Key actions: Create admin, log in, change password.

- Portal

  - Purpose: The main menu and screens for Students, Teachers, and Parents.
  - Why it matters: It’s how people use the system — view grades, attendance, schedules, and messages.
  - Key actions: Log in, navigate role-specific menus, view and update info.

- Student Management

  - Purpose: Stores student details and tracks their academic activity.
  - Why it matters: Organizes a student’s subjects, attendance, activities, exams, grades, and GPA.
  - Key actions: Add/update students, enroll in subjects, record attendance and grades.

- Teacher Management

  - Purpose: Manages teacher profiles and their teaching schedules.
  - Why it matters: Ensures teachers have the right classes, subjects, and times, without conflicts.
  - Key actions: Add/update teachers, assign sections/subjects, create schedules, track leave.

- Fee Management

  - Purpose: Handles tuition fees, invoices, payments, and teacher payroll.
  - Why it matters: Keeps finances organized — how much to pay, how much has been paid, and teacher earnings.
  - Key actions: Define fees, generate invoices, record payments, calculate payroll.

- Communication

  - Purpose: Manages parent accounts and sends messages/notifications to them.
  - Why it matters: Keeps parents informed about grades, attendance, fees, events, and holidays.
  - Key actions: Create parent accounts, send notifications, mark as read.

- Utilities

  - Purpose: Common helpers for saving data, formatting, input handling, and calculations.
  - Why it matters: The toolkit that makes everything else work smoothly (e.g., saving files, calculating grades/GPA).
  - Key actions: Save/load data, generate IDs, validate passwords, calculate grades.

- Admin & Courses (Main)
  - Purpose: The admin control center and course/section management.
  - Why it matters: Lets admins manage everything in one place — students, teachers, courses, fees, and reports.
  - Key actions: Manage menus, create courses/sections, view reports, change admin password.

## How They Work Together

- Admin uses Auth to log in, then the Admin Portal from Main to manage everything.
- Students, Teachers, and Parents use the Portal to see their information.
- Student and Teacher modules handle people and schedules; Fee Management handles money; Communication keeps parents informed.
- Utilities support all modules with saving/loading data and helpful tools.

## Common Real-World Flows

- Enrollment and Billing

  1. Admin creates a course and section.
  2. Student is added and enrolled in subjects.
  3. Fee structure defines costs; invoices are generated.
  4. Payments are recorded; outstanding balances tracked.

- Classroom Management

  1. Teacher is added and assigned sections/subjects.
  2. Schedules are created and checked for conflicts.
  3. Attendance and grades are recorded for students.

- Parent Communication
  1. Parent account is created and linked to a student.
  2. Notifications sent about grades, attendance, fees, events, and holidays.

## Where Data Is Stored

- All information is saved in files under the `data/` folder (using simple file storage). This avoids the need for a database and keeps the system easy to run.

## If You’re New, Start Here

- Admin: Set up the first admin and log in.
- Create courses and sections.
- Add students and teachers.
- Configure fees, generate invoices, and record payments.
- Link parents and send notifications.

For detailed technical documentation, see the other modules:

- [Auth](auth.md) · [Portal](portal.md) · [Student Management](student_management.md) · [Teacher Management](teacher_management.md) · [Fee Management](fee_management.md) · [Communication](communication.md) · [Utilities](utils.md) · [Admin & Courses](main.md)
