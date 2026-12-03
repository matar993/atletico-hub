# ADR-0009: Database-backed ABAC policies with role defaults and ordered user overrides

**Date**: 2026-12-03
**Status**: proposed
**Deciders**: Project owner

## Context

ADR-0008 assigns each role a fixed permission set in code. The access-control specification requires users to have exactly their role’s permissions, so it cannot express attribute-based decisions or individual exceptions. The new model stores policies in the database, supports `admin`, `squad-manager` and `player`, and lets admins manage policies through the UI while preserving the current role permissions as the baseline.

## Decision

Use database-backed role policies and individual account rules with a finite, typed attribute catalog. Evaluate individual rules scoped to the current role in configured order before role rules; the first matching rule decides, all predicates in a rule must match, and no match denies access. Delete all individual rules for an account when its role changes. Restrict `users:manage_permissions` to admins and prevent policy changes from leaving no admin able to manage ACLs. This decision supersedes ADR-0008 when accepted.

## Alternatives Considered

### Alternative 1: Keep static RBAC and add code-based user exceptions
- **Pros**: Small change to the current permission check.
- **Cons**: Policy changes require deployments and cannot be managed through persisted rules in the admin UI.
- **Why not**: It does not satisfy the requested ABAC and policy-management behavior.

### Alternative 2: Deny-overrides evaluation for all matching rules
- **Pros**: A matching denial cannot be undone by a later grant.
- **Cons**: Rule order has no effect, which prevents administrators from using first-match firewall semantics.
- **Why not**: Ordered first-match rules were selected for policy evaluation.

### Alternative 3: Use an external policy engine
- **Pros**: Established policy evaluation and expression tooling.
- **Cons**: Adds a dependency and another policy language to operate.
- **Why not**: A finite typed catalog and ordered database rules meet the scope without an external engine.

## Consequences

### Positive
- Admins can manage role policies and individual exceptions without code deployments.
- Policies can consider supported user and resource attributes while preserving current permissions by default.
- The new `squad-manager` role can manage squad and user actions without ACL-administration permission.

### Negative
- Policy storage, migrations, evaluation, administration UI, and permission flags require coordinated changes.
- Database-backed evaluation adds runtime and operational complexity.

### Risks
- A rule-ordering mistake can grant or deny access unexpectedly; the UI must make order visible and policy changes must be validated.
- An ACL change could lock out administrators; reject changes that leave no admin able to manage ACLs.
