# Tasks

## 1. Policy Persistence and Migration

- [ ] 1.1 Add SQLAlchemy models and Alembic migration for ordered role rules, predicates, and the approved role baselines; verify migration and backfill with `docker compose run --rm -e MIGRATE_DB=false api pytest tests/integration/auth/test_policy_repository.py`.
- [ ] 1.2 Add repository operations for role and account-scoped rules; verify persistence and ordering with `docker compose run --rm -e MIGRATE_DB=false api pytest tests/integration/auth/test_policy_repository.py`.

## 2. Policy Evaluation

- [ ] 2.1 Implement the typed attribute catalog and evaluator with account-before-role first-match ordering, AND predicates, resource attributes, and default deny; verify with `docker compose run --rm -e MIGRATE_DB=false api pytest tests/unit/auth/test_policy_evaluator.py`.
- [ ] 2.2 Use the evaluator for route guards, resource flags, and current-user navigation flags while preserving authentication and validation order; update `ARCHITECTURE.md`; verify with `docker compose run --rm -e MIGRATE_DB=false api pytest tests/system/auth/test_dependencies.py tests/system/auth/test_router.py tests/system/players/test_router.py`.

## 3. Policy Management API

- [ ] 3.1 Add protected API operations to inspect, create, update, delete and order role and account rules; reject unsupported attributes, operators, and values; verify with `docker compose run --rm -e MIGRATE_DB=false api pytest tests/system/auth/test_policy_router.py` and regenerate types with `make ui-gen-api`.
- [ ] 3.2 Make policy writes atomic, restrict `users:manage_permissions` to admins, and prevent edits that remove the last ACL administrator; verify rejection and concurrent-update cases with `docker compose run --rm -e MIGRATE_DB=false api pytest tests/system/auth/test_policy_router.py`.

## 4. Role Changes and Permission Flags

- [ ] 4.1 Add `squad-manager` with its approved permissions and update role assignment; delete all individual rules when an account changes role in the same transaction; verify with `docker compose run --rm -e MIGRATE_DB=false api pytest tests/system/users/test_router.py`.
- [ ] 4.2 Show Users and ACL navigation from effective server flags and expose Users to authorized roles; verify frontend behavior with `make ui-checks`.

## 5. Web Interface and Documentation

- [ ] 5.1 Add the ordered policy editor for role and account rules, and update the Users page and navigation to use effective permission flags; verify with `make ui-checks`.
- [ ] 5.2 Update the user guide for policy administration and verify browser flows with `make ui-e2e`.

## 6. Integration Verification

- [ ] 6.1 Run `make validate`, `make test`, `make ui-checks` and `make ui-e2e`; verify all commands pass after the implementation groups are complete.
