# Spec Delta

## MODIFIED Requirements

### Requirement: List accounts
A user with `users:view` SHALL see every account: first name and last name of its player, email and role, sorted by last name and first name. Each account SHALL carry a flag that says whether the user may change its role.

#### Scenario: Admin lists accounts
- **WHEN** an admin asks for the list of accounts
- **THEN** the API answers every account with name, email, role and the flag to change the role

#### Scenario: Squad manager lists accounts
- **WHEN** a user with role `squad-manager` asks for the list of accounts
- **THEN** the API answers every account with name, email, role and the flag to change the role

#### Scenario: Player cannot list accounts
- **WHEN** a user with role `player` asks for the list of accounts
- **THEN** the API answers 403

### Requirement: Change the role of an account
A user with `users:change_role` SHALL be able to set the role of any account, their own included, to `admin`, `squad-manager` or `player`. The role SHALL change only through this action. Each account-specific policy rule SHALL be scoped to the account's current role. When the role changes, the API SHALL delete all individual rules for that account in the same transaction as the role change.

#### Scenario: Admin promotes a player
- **WHEN** an admin sets the role of a player's account to `admin`
- **THEN** the account has role `admin`, and its next request has the admin permissions

#### Scenario: Admin assigns squad-manager
- **WHEN** an authorized user sets an account's role to `squad-manager`
- **THEN** the account has role `squad-manager`, and its next request has the squad-manager permissions

#### Scenario: Role change removes individual rules
- **WHEN** an account changes from `admin` to `squad-manager` after receiving individual allow and deny rules
- **THEN** the role change succeeds and all individual rules for that account are deleted

#### Scenario: Admin demotes themselves
- **WHEN** one of two admins sets their own role to `player`
- **THEN** the API accepts it, deletes that account's individual rules, and its next request has only the player permissions

#### Scenario: Unknown account
- **WHEN** an admin changes the role of an account that does not exist
- **THEN** the API answers 404

### Requirement: Users page
The Utenti page SHALL be available to users with `users:view` and list every account with name, email and role. It SHALL offer a choice of `admin`, `squad-manager` or `player` on each account whose flag allows it. After a change the page SHALL show the new role. When the API refuses the change, the page SHALL show its message and keep the old role.

#### Scenario: Admin promotes from the page
- **WHEN** an admin opens Utenti and sets the role of "Luca Bianchi" to admin
- **THEN** the page shows "Luca Bianchi" with role admin

#### Scenario: Admin assigns squad-manager from the page
- **WHEN** an authorized user sets "Luca Bianchi" to squad-manager on Utenti
- **THEN** the page shows "Luca Bianchi" with role squad-manager

#### Scenario: Squad manager opens the Users page
- **WHEN** a user with role `squad-manager` opens Utenti
- **THEN** the page lists every account and offers role choices allowed by its permission flags

#### Scenario: Last admin refused on the page
- **WHEN** the only admin sets their own role to player on Utenti
- **THEN** the page shows "Serve almeno un admin" and their role stays admin
