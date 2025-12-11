# Student Management Module

- Module: `student_management`
- Objects: `Student`, `StudentManager`
- Related: `utils`, `main.AdminPortal`, `portal.UserPortal`, `communication`

## Class: Student

### Constructor

- `__init__(student_id: str, name: str, contact: str, section: str)`
  - Initializes base profile and section assignment.

### Methods

- `to_dict() -> Dict`
  - Serializes student attributes.

## Class: StudentManager

### Responsibilities

Manages student lifecycle: CRUD, enrollment, attendance, activities, exams, grades, and GPA.

### Constructor

- `__init__()`
  - Loads students and academic records from persistence.

### Persistence

- Files under `data/students.pkl`, `data/academics.pkl` (exact names per implementation).

### Public API

- `save_students() -> None`
- `create_student(name: str, contact: str, section: str) -> Tuple[bool, str]`
- `get_student(student_id: str) -> Optional[Student]`
- `get_students_by_section(section: str) -> List[Student]`
- `list_students() -> List[Student]`
- `update_student(student_id: str, name: Optional[str], contact: Optional[str], section: Optional[str]) -> Tuple[bool, str]`
- `delete_student(student_id: str) -> Tuple[bool, str]`
- `enroll_subject(student_id: str, subject_name: str) -> Tuple[bool, str]`
- `unenroll_subject(student_id: str, subject_name: str) -> Tuple[bool, str]`
- `exempt_subject(student_id: str, subject_name: str) -> Tuple[bool, str]`
- `unexempt_subject(student_id: str, subject_name: str) -> Tuple[bool, str]`
- `get_student_subjects(student_id: str) -> List[str]`
- `_ensure_subject_initialized(student_id: str, subject_name: str) -> Tuple[bool, str]`
- `mark_attendance(student_id: str, subject_name: str, date: str, status: str) -> Tuple[bool, str]`
- `get_attendance(student_id: str, subject_name: str) -> Optional[List[Tuple[str, str]]]`
- `get_attendance_summary(student_id: str, subject_name: str) -> Optional[Dict[str, int]]`
- `record_exam(student_id: str, subject_name: str, exam_name: str, score: float) -> Tuple[bool, str]`
- `get_exam_scores(student_id: str, subject_name: str) -> Optional[Dict[str, float]]`
- `add_activity(student_id: str, subject_name: str, total_items: int, correct_answers: int) -> Tuple[bool, str]`
- `get_activities(student_id: str, subject_name: str) -> Optional[List[Dict]]`
- `get_activity_average(student_id: str, subject_name: str) -> Optional[float]`
- `get_subject_grade(student_id: str, subject_name: str) -> Optional[float]`
- `get_subject_grades(student_id: str) -> Dict[str, float]`
- `get_gpa(student_id: str) -> Optional[float]`

### Interactions

- Uses `utils.calculate_activity_score`, `utils.calculate_subject_grade`, `utils.get_gpa`.
- Integrates with teacher schedules and portal flows for attendance and grading.

## Usage Example

```
from student_management import StudentManager
sm = StudentManager()
ok, msg = sm.create_student("Jane Doe", "jane@example.com", "BSCS-Y1-S1")
assert ok
student = sm.list_students()[0]
sm.enroll_subject(student.student_id, "Math 101")
```

## See Also

- [Teacher Management](teacher_management.md)
- [Portal](portal.md)
- [Utilities](utils.md)
- [Admin & Courses](main.md)
