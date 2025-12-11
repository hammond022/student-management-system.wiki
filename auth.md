# Auth Module Whitepaper

- Module: `auth`
- Primary Object: `AuthManager`
- Related: `utils`, `main.AdminPortal`, `portal.UserPortal`

## Responsibilities
`AuthManager` provides administrative authentication, password recovery, and credential management. It persists admin accounts to `data/admins.pkl`.

## Data Model
- Admin record: `{ username: str, password_hash: str }`
- Storage: Pickle via `utils.save_to_pickle` / `utils.load_from_pickle`

## Class: AuthManager
### Constructor
- `__init__()`
  - Loads existing admins from `data/admins.pkl` if present.

### Methods
- `_hash_password(password: str) -> str`
  - SHA-256 hashing; internal use only.
- `save_admins() -> None`
  - Persists admin list to storage.
- `admin_exists() -> bool`
  - Returns true if any admin account exists.
- `create_admin(username: str, password: str) -> Tuple[bool, str]`
  - Validates password via `utils.validate_password`.
  - Rejects duplicate username.
  - Creates and stores new admin.
- `admin_login(username: str, password: str) -> Tuple[bool, str]`
  - Verifies credentials against stored hash.
- `recover_password(username: str) -> Tuple[bool, str]`
  - Initiates recovery (implementation constrained by CLI context).
- `change_password(username: str, old_password: str, new_password: str) -> Tuple[bool, str]`
  - Validates old credentials and new password policy.

### Module-Level Functions
- `setup_first_admin() -> Tuple[bool, str]`
  - Interactive setup for first admin if none exists.
- `admin_login_prompt() -> Optional[str]`
  - Interactive admin login; returns username if successful.

## Invariants and Policies
- Password policy enforced by `utils.validate_password`.
- Passwords never stored in plaintext; only hashed values.

## Interactions
- Used by `main.AdminPortal.login` and settings menu for password changes.
- Utility functions handle persistence and ID generation.

## Usage Example
```
from auth import AuthManager
am = AuthManager()
success, msg = am.create_admin("admin", "StrongP@ssw0rd!")
assert success
ok, _ = am.admin_login("admin", "StrongP@ssw0rd!")
assert ok
```

## See Also
- [Utilities](utils.md)
- [Admin & Courses](main.md)
- [Portal](portal.md)
