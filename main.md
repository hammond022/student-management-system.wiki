# Admin & Courses Module

- Module: `main`
- Objects: `CourseManager`, `AdminPortal`
- Related: `auth`, `student_management`, `teacher_management`, `fee_management`, `communication`, `utils`, `portal`

## Class: CourseManager

### Responsibilities

Manages courses, years, sections, and their subjects; detects scheduling conflicts.

### Public API (selected)

- `save_courses() -> None`
- `create_course(code: str, name: str, description: str = "") -> tuple`
- `create_section(course_code: str, year: int) -> tuple`
- `get_section(course_code: str, year: int, section_num: int) -> dict`
- `list_courses() -> list`
- `add_subject_to_section(course_code: str, year: int, section_num: int, subject: str) -> tuple`
- `add_subject_to_year(course_code: str, year: int, subject: str) -> tuple`
- `check_section_scheduling_conflict(course_code: str, year: int, section_num: int, day: str, start_time: str, end_time: str) -> tuple`

## Class: AdminPortal

### Responsibilities

Provides admin CLI to manage students, teachers, courses, fees, communications, settings, and reports.

### Auth & Session

- `login() -> bool`
- `change_admin_password()`

### Menus & Operations (selected)

- Students: `student_menu()`, `view_all_students_and_manage()`, `view_student_details_and_manage()`, CRUD and subject management, attendance, grades.
- Teachers: `teacher_menu()`, `view_and_manage_teachers()`, schedules, sections, subjects, payroll.
- Fees: `fee_menu()`, `manage_particulars()`, `manage_fee_structures()`, invoices, payments, summaries.
- Communication: `communication_menu()`, parents, notifications, bulk messages.
- Courses: `course_menu()`
- Reports: `financial_reports()`
- Settings: `settings_menu()`, `view_statistics()`
- Runtime: `run()`

### Interactions

- Central orchestrator that coordinates all managers and portals.
- Uses `AuthManager` for admin auth, `utils` for IO/persistence.

## Usage Example

```
from main import AdminPortal
ap = AdminPortal()
ap.run()
```

## See Also

- [Auth](auth.md)
- [Student Management](student_management.md)
- [Teacher Management](teacher_management.md)
- [Fee Management](fee_management.md)
- [Communication](communication.md)
- [Portal](portal.md)
- [Utilities](utils.md)
