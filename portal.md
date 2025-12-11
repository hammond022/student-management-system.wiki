# User Portal Module

- Module: `portal`
- Objects: `UserAccount`, `UserPortal`
- Related: `auth.AuthManager`, `student_management.StudentManager`, `teacher_management.TeacherManager`, `fee_management.FeeManager`, `communication.CommunicationManager`, `utils`

## Class: UserAccount

### Constructor

- `__init__(user_id: str, user_type: str, password_hash: str)`

### Static Methods

- `hash_password(password: str) -> str`

## Class: UserPortal

### Responsibilities

Interactive CLI for Student/Teacher/Parent roles: authentication, viewing and updating data, and triggering actions.

### Lifecycle

- `__init__()` -> loads accounts
- `_load_accounts()` / `_save_accounts()`
- `show_auth_menu()` / `show_role_selection()`

### Auth & Accounts

- `create_account()`
- `_create_student_account()`
- `_create_teacher_account()`
- `_create_parent_account()`
- `login() -> bool`

### Student Portal

- `student_main_menu()`
- `student_view_info()`
- `student_view_grades()`
- `student_view_attendance()`
- `student_change_password()`

### Teacher Portal

- `teacher_main_menu()`
- `teacher_view_schedule()`
- `teacher_input_grades()`
- `teacher_input_attendance()`
- `teacher_change_password()`

### Parent Portal

- `parent_main_menu()`
- `parent_view_child_info()`
- `parent_view_academics()`
- `parent_view_fee_balance()`
- `parent_view_notifications()`
- `parent_request_meeting()`
- `parent_send_message()`
- `parent_change_password()`

### Runtime

- `run()` -> orchestrates portal based on role selection.
- `_run_role_portal()` / `_run_student_portal()` / `_run_teacher_portal()` / `_run_parent_portal()`

### Interactions

- Aggregates managers: `StudentManager`, `TeacherManager`, `FeeManager`, `CommunicationManager`.
- Uses `AuthManager` policies for password hashing where applicable.
- Utility functions for IO and formatting.

## See Also

- [Auth](auth.md)
- [Student Management](student_management.md)
- [Teacher Management](teacher_management.md)
- [Fee Management](fee_management.md)
- [Communication](communication.md)
- [Admin & Courses](main.md)
