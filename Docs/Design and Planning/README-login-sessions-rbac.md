# Implement login, sessions and role-based access

**Status:** In Progress

## Description

Support administrator/health authority, hospital staff, doctor, health worker and citizen/public roles. Enforce least-privilege access on protected pages and actions.

## Roles

- Administrator / Health Authority
- Hospital Staff
- Doctor
- Health Worker
- Citizen / Public
- null

## Scope

- Login (authentication)
- Session handling
- Role-based access control (RBAC)
- Least-privilege enforcement on protected pages and actions

## Notes

- Each role should only be able to reach the pages and perform the actions it needs.
- Unauthenticated or unauthorized requests to protected pages must be denied.
