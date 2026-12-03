# Proposal

## Why

The current access-control contract gives each account exactly its role's fixed permissions, so it cannot express attribute-based decisions or individual exceptions. Database-backed policies managed by admins will allow access to depend on supported user and resource attributes while preserving current permissions as the default baseline.

## What Changes

- Replace fixed role permission sets with persisted attribute-based policies for each role.
- Allow ordered account-specific rules to run before role rules; the first matching rule decides, and no match denies access.
- Add admin UI and API operations to manage role policies and individual rules; reserve ACL administration for admins and keep at least one admin authorized.
- Add the `squad-manager` role with its selected baseline permissions.
- Remove all account-specific rules scoped to the old role when an account changes role.
- Preserve current role permissions during migration and continue evaluating permissions for each request and resource permission flag.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `access-control`: Replace fixed role-only permissions with database-backed ABAC policies, individual overrides, and policy administration.
- `user-roles`: Add `squad-manager` and remove old-role individual rules when an account changes role.

## Impact

- Affects `backend/src/atletico_hub/auth/permissions.py`, authorization dependencies, user services and routes, database models and migrations, and the Users frontend.
- Requires policy-management API and UI behavior, attribute catalog validation, and migration of current role permissions into persisted baseline policies.
- Retains named route permissions, API-side enforcement, permission flags, and existing permissions for accounts without individual rules.
- This is a project-wide authorization decision and contradicts accepted ADR-0008; proposed ADR-0009 records the replacement.
