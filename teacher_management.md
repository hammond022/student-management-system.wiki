# Teacher Management Module

- Module: `teacher_management`
- Objects: `Teacher`, `Schedule`, `TeacherManager`
- Related: `main.CourseManager`, `portal.UserPortal`, `fee_management.TeacherPayroll`

## Class: Teacher

### Constructor

- `__init__(teacher_id: str, name: str, email: str, phone: str)`

### Methods

- `to_dict() -> Dict`

## Class: Schedule

### Constructor

- `__init__(subject: str, day: str, start_time: str, end_time: str, room: str)`

### Methods

- `to_dict() -> Dict`
- `overlaps_with(other: Schedule) -> bool`
  - Detects time conflicts.

## Class: TeacherManager

### Responsibilities

Manages teacher profiles, qualifications, subject assignments, section assignments, schedules, and leave requests.

### Public API (selected)

- `save_teachers() -> None`
- `create_teacher(name: str, email: str, phone: str) -> Tuple[bool, str]`
- `get_teacher(teacher_id: str) -> Optional[Teacher]`
- `list_teachers() -> List[Teacher]`
- `update_teacher(...) -> Tuple[bool, str]`
- `delete_teacher(teacher_id: str) -> Tuple[bool, str]`
- `add_qualification(teacher_id: str, qualification: str) -> Tuple[bool, str]`
- `get_qualifications(teacher_id: str) -> Optional[List[str]]`
- `add_subject(teacher_id: str, subject: str) -> Tuple[bool, str]`
- `get_subjects(teacher_id: str) -> Optional[List[str]]`
- `_ensure_section_initialized(teacher_id: str, section: str) -> Tuple[bool, str]`
- `unassign_section(teacher_id: str, section: str) -> Tuple[bool, str]`
- `get_sections(teacher_id: str) -> Optional[List[str]]`
- `check_teacher_scheduling_conflict(teacher_id: str, day: str, start_time: str, end_time: str) -> Tuple[bool, str]`
- `add_schedule(teacher_id: str, section: str, subject: str, day: str, start_time: str, end_time: str, room: str) -> Tuple[bool, str]`
- `get_schedules(teacher_id: str, section: str) -> Optional[List[Schedule]]`
- `remove_schedule(teacher_id: str, section: str, schedule_index: int) -> Tuple[bool, str]`
- `request_leave(teacher_id: str, date_from: str, date_to: str, reason: str) -> Tuple[bool, str]`
- `get_leave_requests(teacher_id: str) -> Optional[List[Dict]]`

### Interactions

- Coordinates with `main.CourseManager` for section/subject relationships.
- Feeds into `fee_management.TeacherPayroll` via workloads.
- Used by `portal.UserPortal` for teacher-facing menus.

## Usage Example

```
from teacher_management import TeacherManager
tm = TeacherManager()
ok, msg = tm.create_teacher("John Smith", "john@school.edu", "+123456789")
t = tm.list_teachers()[0]
tm.add_subject(t.teacher_id, "Math 101")
```

## See Also

- [Admin & Courses](main.md)
- [Fee Management](fee_management.md)
- [Portal](portal.md)
