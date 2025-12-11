# Student Management System Wiki

**[→ System Overview](overview.md)**

This wiki documents the architecture, objects, and interfaces of the Student Management System. It provides formal, whitepaper-style descriptions of modules, classes, functions, and their relationships. Each page links to related components for navigability.

## Scope and Audience

- Audience: Developers, maintainers, and integrators.
- Scope: Core modules (`auth`, `portal`, `student_management`, `teacher_management`, `fee_management`, `communication`, `utils`, `main`).

## Module Pages

- [Auth](auth.md)
- [Portal](portal.md)
- [Student Management](student_management.md)
- [Teacher Management](teacher_management.md)
- [Fee Management](fee_management.md)
- [Communication](communication.md)
- [Utilities](utils.md)
- [Admin & Courses](main.md)

## Layman Summary

For a plain-language explanation of what each part does and how they fit together, see the [System Overview](overview.md).

## Object Index

For a per-object deep dive, visit the module pages above. Each object page includes:

- Purpose and responsibilities
- Public API (methods/functions)
- Inputs, outputs, and invariants
- Data model and persistence details
- Dependencies and interactions
- Usage examples
- Links to related objects

## Design Overview

- Authentication and authorization handled by `AuthManager` and `UserPortal`.
- Domain objects for students, teachers, schedules, fees, invoices, payroll, and communications.
- Persistence via pickle files in `data/` (see `utils.save_to_pickle` / `utils.load_from_pickle`).
- CLI-style portal flows in `main.AdminPortal` and `portal.UserPortal`.

## Conventions

- All IDs are strings; generation via `utils.generate_id`.
- Passwords hashed using SHA-256 where applicable.
- Data stored under `data/` with per-module files.
