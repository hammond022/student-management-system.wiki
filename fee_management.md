# Fee Management Module

- Module: `fee_management`
- Objects: `SubjectFee`, `Particular`, `FeeStructure`, `Invoice`, `Payment`, `WorkloadRate`, `Bonus`, `EarningsConfig`, `DeductionConfig`, `TeacherPayroll`, `FeeManager`
- Related: `main.AdminPortal`, `student_management`, `teacher_management`, `utils`

## Data Objects

- `SubjectFee(subject: str, amount: float)`
- `Particular(name: str, amount: float, description: str = "")`
- `Invoice(invoice_id: str, student_id: str, course_code: str, year: int, ...)`
- `Payment(payment_id: str, invoice_id: str, amount: float)`
- `WorkloadRate(subject: str, rate_per_day: float)`
- `Bonus(bonus_id: str, name: str, amount: float)`
- `EarningsConfig()`
- `DeductionConfig()`
- `TeacherPayroll(payroll_id: str, teacher_id: str, payout_period: str)`

## Class: FeeStructure

### Constructor

- `__init__(course_code: str, year: int)`

### Methods

- `add_subject_fee(subject: str, amount: float) -> Tuple[bool, str]`
- `add_particular(particular_name: str) -> Tuple[bool, str]`
- `remove_particular(particular_name: str) -> Tuple[bool, str]`
- `get_section_key() -> str`

## Class: FeeManager

### Responsibilities

Manages fee structures, invoice generation, payments, and teacher payroll.

### Public API (selected)

- Persistence: `save_data()`
- Particulars CRUD: `create_particular`, `get_particular`, `list_particulars`, `update_particular`, `delete_particular`
- Fee structures: `create_fee_structure`, `get_fee_structure`, `list_fee_structures`, `add_subject_fee_to_structure`, `add_particular_to_structure`, `remove_particular_from_structure`, `calculate_total_fee`, `get_fee_breakdown`, `delete_fee_structure`
- Invoices: `generate_invoices_for_section`, `get_invoice`, `get_student_invoices`, `get_section_invoices`, `list_invoices`, `update_invoice_status`
- Payments: `record_payment`, `get_payment`, `get_invoice_payments`, `list_payments`, `get_total_paid`
- Workloads: `set_workload_rate`, `get_workload_rate`, `list_workload_rates`
- Earnings & Deductions: `set_base_salary`, `set_overtime_rate`, `create_bonus`, `list_bonuses`, `delete_bonus`, `set_tax_rate`, `set_sss_rate`, `set_absence_deduction`
- Payroll: `create_teacher_payroll`, `get_teacher_payroll`, `get_teacher_payroll_by_period`, `get_teacher_all_payroll`, `list_all_payroll`, `calculate_payroll`, `finalize_payroll`, `get_payroll_breakdown`
- Reporting: `get_total_fees_collected`, `get_outstanding_fees`, `get_total_payroll_expenses`, `get_financial_summary`

### Interactions

- Consumes `CourseManager` section data and `StudentManager` rosters.
- Payroll influenced by `TeacherManager` schedules and workloads.
- Uses `utils` for persistence and ID generation.

## Usage Example

```
from fee_management import FeeManager
fm = FeeManager()
ok, fs = fm.create_fee_structure("BSCS", 1)
fm.add_subject_fee_to_structure("BSCS", 1, "Math 101", 1500.0)
```

## See Also

- [Admin & Courses](main.md)
- [Student Management](student_management.md)
- [Teacher Management](teacher_management.md)
- [Utilities](utils.md)
