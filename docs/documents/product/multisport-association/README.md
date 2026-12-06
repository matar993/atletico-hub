# Multisport association

High-level analysis of the target product and domain for Atletico Hub.

> **Source**: user-defined product goals and linked domain analysis
> **Owner**: TBD
> **Last update**: 2026-12-06
> **Scope**: high-level product and domain analysis for the multisport association
> **Markers**: TBD

The current authenticated app centers on one squad, while the separate `DashboardAtletico` repository publishes a dashboard for several sports and association activities. The target is a shared platform for the whole multisport association, including member administration, team operations, training, finance, communication, and community activities. This analysis records product scope and domain concepts; it is not an implementation specification or a commitment to deliver every capability in one release. Detailed behavior and acceptance criteria belong in OpenSpec changes when a capability is ready.

The current application is a React web app, a FastAPI API, and a PostgreSQL database; its behavior is described in [ARCHITECTURE.md](../../../../ARCHITECTURE.md). The product direction is independently owned microservices so contributors can work autonomously and choose technologies per service; see [Microservices evolution](../microservices-evolution/README.md). Revised [ADR-0009](../../architecture/adr/0009-use-ddd-and-clean-architecture-across-backend-modules.md) proposes this direction and remains `proposed`; on acceptance it supersedes ADR-0006. ADR-0002 and ADR-0005 continue to govern the current API service.

| Node | When to read it |
|---|---|
| [Dashboard and authenticated Home](dashboard-and-home.md) | You need the current dashboard context or the target signed-in Home |
| [Membership and roles](membership-and-roles.md) | You need membership, cards, accounts, or team roles |
| [Application permission matrix](application-permission-matrix.md) | You need permissions by application profile, role, or scope |
| [Teams and sports areas](teams-and-sports-areas.md) | You need areas, teams, seasons, registrations, or sports-space coordination |
| [Cash management](cash-management.md) | You need team, area, or central budgets and cash records |
| [Activities and participation](activities-and-participation.md) | You need calendar, match call-up, attendance, or assembly behavior |
| [Training plans](training.md) | You need the exercise library or team training-plan behavior |
| [Communications](communications.md) | You need internal or external communication needs and proposals |
| [Product boundaries](product-boundaries.md) | You need system boundaries or unresolved product decisions |
| [Use cases](use-cases/README.md) | You need user goals and the main flows through the product |
