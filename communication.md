# Communication Module

- Module: `communication`
- Objects: `ParentAccount`, `Notification`, `CommunicationManager`
- Related: `portal.UserPortal`, `main.AdminPortal`, `student_management`

## Class: ParentAccount

### Constructor

- `__init__(parent_id: str, name: str, email: str, phone: str, password_hash: str, student_ids: List[str])`

### Methods

- `to_dict() -> Dict`

## Class: Notification

### Constructor

- `__init__(notification_id: str, recipient_id: str, subject: str, message: str, created_at: str, is_read: bool)`

### Methods

- `to_dict() -> Dict`

## Class: CommunicationManager

### Responsibilities

Manages parent accounts, authentication, password changes, and notifications.

### Public API (selected)

- Persistence: `save_data()`
- Password: `_hash_password(password: str) -> str`
- Parent accounts: `create_parent_account`, `get_parent`, `get_parent_by_email`, `list_parents`, `update_parent`, `add_student_to_parent`, `remove_student_from_parent`
- Auth: `parent_login(parent_id: str, password: str) -> Tuple[bool, str]`, `change_parent_password(parent_id: str, old_password: str, new_password: str)`
- Notifications: `send_notification`, `get_notification`, `get_parent_notifications`, `get_unread_notifications`, `mark_notification_read`, `list_notifications`
- Templates: `notify_parent_about_grades`, `notify_parent_about_attendance`, `notify_parent_about_fees`, `notify_parent_about_event`, `notify_parent_about_holiday`

### Interactions

- Parents linked to students in `StudentManager`.
- Portals render notification lists and parent actions.

## Usage Example

```
from communication import CommunicationManager
cm = CommunicationManager()
ok, msg = cm.create_parent_account("Parent A", "p@example.com", "+1122", "StrongP@ss1")
```

## See Also

- [Portal](portal.md)
- [Student Management](student_management.md)
- [Admin & Courses](main.md)
