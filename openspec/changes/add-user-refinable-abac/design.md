# Design

## Context

See [proposal.md](proposal.md) for the motivation and [the access-control and user-roles deltas](specs/) for the behavior contract. Today, `auth.permissions` maps roles to fixed permission sets, `require()` enforces them, and the Users page assigns `admin` or `player`. SQLAlchemy models and Alembic migrations are the database conventions. The project-wide decision is recorded in [ADR-0009](../../../docs/documents/architecture/adr/0009-database-backed-abac-policies-with-role-defaults-and-ordered-user-overrides.md), proposed to supersede ADR-0008.

## Goals / Non-Goals

**Goals:**
- Use one evaluator for route authorization, resource permission flags, and navigation flags.
- Store ordered role policies and role-scoped account rules in Postgres.
- Support the fixed initial roles `admin`, `squad-manager` and `player`.
- Make rule ordering and attribute choices explicit in the admin UI.

**Non-Goals:**
- Add arbitrary policy expressions, user-defined attributes, or dynamic role creation.
- Add an external authorization engine.
- Change session lifetime, route authentication, CSRF checks, or request-validation ordering.

## Decisions

### Policy representation and evaluation

Represent each rule with a role scope, optional account scope, permission, effect, order, and typed predicates. An account rule is valid only for the account's current role. Store predicates as structured records; validate attribute names, operators, and values against a code-owned catalog before saving. The catalog defines how each supported user or resource attribute is resolved and which typed comparisons it supports. Missing attributes do not match. Predicates within a rule combine with AND.

Evaluate matching account rules in configured order, then role rules in configured order. The first matching rule decides; no match denies. Keep the existing named `Permission` catalogue and make the policy evaluator the only source for `require()`, resource flags, and the current-user navigation flags. Route checks retain the current session, permission, and body-validation order. Resource-aware checks receive only attributes explicitly supplied by the owning service.

An alternative was deny-overrides evaluation across all matching rules. First-match semantics were selected to meet the requested firewall model and make the order visible and editable.

### Persistence and management

Add SQLAlchemy models and repositories in the existing auth feature for ordered policy rules and their predicates. Keep policy evaluation and validation in auth; expose policy-management routes from the auth feature, protected by `users:manage_permissions`. The users feature remains responsible for role changes and deletes all individual rules for the account in the same transaction as the role change.

Keep the role names as a code-defined enum for this change. Persist policy contents, not role definitions or attribute definitions. Restrict `users:manage_permissions` to role `admin`; serialize policy writes and check the resulting policy state transactionally so at least one admin retains that permission.

An external policy engine was considered but rejected: a finite typed catalog, ordered rules, and the current small role set do not justify another dependency or expression language.

### Admin interface

Add an access-policy page for editing ordered role rules and account-specific rules, with controls generated from the supported attribute catalog. Keep account role assignment in the Users page, make it available to users with effective `users:view`, and show navigation entries from the server-provided current-user permission flags rather than hard-coded roles.

### Migration and compatibility

Add an Alembic migration for policy storage and seed unconditional role rules matching current admin and player permissions. Seed `users:manage_permissions` only for `admin`. Seed `squad-manager` with `squad:view`, `squad:view_email`, `squad:create`, `players:update`, `profile:update`, `invites:create`, `users:view` and `users:change_role`. No existing account changes role during migration.

Policy writes take effect on the next request. Do not cache policies across requests; load the applicable role and account rules through the request's database session.

## Risks / Trade-offs

- First-match ordering can produce surprising access decisions → Show rule order clearly, validate rules before saving, and test order changes.
- Concurrent policy edits could remove the last ACL administrator → Serialize policy mutations and validate the post-change state in the same transaction.
- Per-request policy reads add database work → Fetch applicable ordered rules together and evaluate them in memory for that request.
- A failed migration rollback could discard custom policy data → Back up before downgrade; allow downgrade only after accounts return to `admin` or `player` and custom policy rules are removed.

## Migration Plan

1. Apply the schema and data migration before deploying code that reads policies.
2. Deploy the evaluator, policy-management API and UI, and current-user flags. Existing accounts retain their roles and effective permissions.
3. Configure `squad-manager` policies before assigning that role to an account.
4. For rollback, first remove individual policy rules and return `squad-manager` accounts to `admin` or `player`, then deploy the prior code and downgrade the migration. Restore a database backup if custom policy data must be retained.
