# Utilities Module Whitepaper

- Module: `utils`
- Purpose: Common helpers for persistence, validation, formatting, inputs, and math.

## Functions
- `ensure_data_dir() -> None`
  - Creates `data/` if missing.
- `save_to_pickle(file_path: str, data: Any) -> None`
  - Persist arbitrary data.
- `load_from_pickle(file_path: str) -> Any`
  - Load persisted data; returns `None` or defaults on missing files.
- `generate_id(id_prefix: str, existing_ids: Dict[str, Any]) -> str`
  - Generates unique ID string prefixed by `id_prefix`.
- `validate_password(password: str) -> Tuple[bool, str]`
  - Policy: length, uppercase, lowercase, numeric, special chars.
- `validate_section_format(section: str) -> bool`
  - Validates section format conventions.
- `paginate_list(items: List[Any], page: int, items_per_page: int = 9) -> Tuple[List[Any], int]`
  - Returns page slice and total pages.
- `get_year_name(year: int) -> str`
  - Converts numeric year to label string.
- `format_section_display(course: str, year: int, section: int) -> str`
  - Human-friendly section display.
- `calculate_activity_score(total_items: int, correct_answers: int) -> float`
  - Returns score percentage.
- `calculate_subject_grade(activities_scores: List[float], exam_scores: Dict[str, float], weight_activities: float, weight_exams: float) -> float`
  - Weighted aggregation.
- `get_gpa(subject_grades: Dict[str, float]) -> float`
  - Mean GPA across subjects.
- `clear_screen() -> None`
  - Clears console.
- `print_header(title: str) -> None`
  - Stylized header output.
- `print_section(title: str) -> None`
  - Stylized subsection.
- `safe_int_input(...) -> Optional[int]`
- `safe_string_input(...) -> Optional[str]`
- `safe_float_input(...) -> Optional[float]`
  - Defensive input parsing.
- `get_full_name() -> Optional[str]`
  - Prompts and validates name.
- `display_page(items: List[str], page: int, title: str = "") -> Tuple[int, Optional[int]]`
  - Paginated list display; returns navigation selection.

## Interactions
- Used across portals and managers for IO, persistence, and math.

## See Also
- [Auth](auth.md)
- [Admin & Courses](main.md)
