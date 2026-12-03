# Spec Delta

## MODIFIED Requirements

### Requirement: Permissions of each role
Each API action SHALL be guarded by a named permission of form `resource:action`. Each role SHALL have an ordered policy of allow and deny rules. For accounts without matching individual rules, the role policy SHALL preserve the current permissions. The admin role policy SHALL also grant `users:manage_permissions`.

#### Scenario: Admin permissions
- **WHEN** the API checks the permissions of an account with role `admin` and no matching individual rule
- **THEN** it grants `squad:view`, `squad:view_email`, `squad:create`, `players:update`, `profile:update`, `invites:create`, `users:view`, `users:change_role` and `users:manage_permissions`

#### Scenario: Squad-manager permissions
- **WHEN** the API checks the permissions of an account with role `squad-manager` and no matching individual rule
- **THEN** it grants `squad:view`, `squad:view_email`, `squad:create`, `players:update`, `profile:update`, `invites:create`, `users:view` and `users:change_role`

#### Scenario: Player permissions
- **WHEN** the API checks the permissions of an account with role `player` and no matching individual rule
- **THEN** it grants only `squad:view` and `profile:update`

## ADDED Requirements

### Requirement: Ordered attribute policy evaluation
Each policy rule SHALL name a permission, an allow or deny effect, and optional predicates against supported user or resource attributes. All predicates in a rule SHALL match for that rule to match. For each permission, the API SHALL evaluate individual rules in configured order before role rules; the first matching rule at either level SHALL decide. If no rule matches, the API SHALL deny the permission.

#### Scenario: Individual rule overrides role policy
- **WHEN** an individual allow rule matches a permission denied by the account's role policy
- **THEN** the API allows the permission

#### Scenario: First matching rule decides
- **WHEN** two ordered rules at the same level match the same permission and the first rule allows it while the later rule denies it
- **THEN** the API allows the permission

#### Scenario: All rule predicates must match
- **WHEN** a policy rule has multiple attribute predicates and at least one predicate does not match
- **THEN** the API does not apply that rule and continues with the next ordered rule

#### Scenario: No matching policy rule
- **WHEN** no individual or role rule matches a permission
- **THEN** the API denies the permission

### Requirement: Supported policy attributes
Policy rules SHALL use only attributes and comparison operators exposed by the application's supported attribute catalog. The API SHALL reject a policy that names an unsupported attribute or operator without changing the saved policies.

#### Scenario: Unsupported attribute
- **WHEN** an administrator submits a policy rule using an attribute outside the supported catalog
- **THEN** the API rejects the policy and leaves the saved policies unchanged

### Requirement: Policy administration
A user with role `admin` and effective permission `users:manage_permissions` SHALL be able to create, inspect, update, delete and order role policies and individual account rules through the admin UI. Individual rules SHALL be scoped to the account's current role. The API SHALL enforce this permission on every policy-management route.

#### Scenario: Admin manages a role policy
- **WHEN** an authorized administrator changes the order of rules for a role in the admin UI
- **THEN** the UI shows the saved order and the API evaluates the rules in that order

#### Scenario: Player cannot manage policies
- **WHEN** a player attempts to change an access policy
- **THEN** the API answers 403 and changes no policy

### Requirement: ACL administration is reserved for admins
The API SHALL deny `users:manage_permissions` to every account whose role is not `admin`, and SHALL reject a policy change that would grant it to such an account.

#### Scenario: Policy cannot delegate ACL administration
- **WHEN** an administrator submits a policy granting `users:manage_permissions` to a `squad-manager` account
- **THEN** the API rejects the policy and leaves the saved policies unchanged

### Requirement: ACL administration remains available
The API SHALL reject a policy change that would leave no account with role `admin` authorized by its effective policies to manage ACLs, and SHALL leave the saved policies unchanged.

#### Scenario: Last ACL administrator loses permission
- **WHEN** an administrator submits a policy change that removes `users:manage_permissions` from the last authorized admin
- **THEN** the API rejects the change and the admin retains that permission

### Requirement: Policy changes apply on the next request
The API SHALL read the current policies for each request. A saved policy change SHALL affect the account's next request without ending its session.

#### Scenario: Updated policy takes effect
- **WHEN** an administrator saves a policy denying a permission to an account
- **THEN** the account's next request for that permission is denied

### Requirement: Navigation uses effective permissions
The current-user answer SHALL include effective permission flags for `users:view` and `users:manage_permissions`. The web app SHALL show the Users and ACL-administration navigation entries only when the corresponding flag is true.

#### Scenario: Squad manager sees Users navigation
- **WHEN** a `squad-manager` account requests its current-user answer
- **THEN** `users:view` is true and `users:manage_permissions` is false

#### Scenario: Player does not see Users navigation
- **WHEN** a `player` account requests its current-user answer
- **THEN** `users:view` and `users:manage_permissions` are both false
