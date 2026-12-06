# Domain model

Bounded contexts, aggregates, invariants, and cross-context references derived from the product use cases.

> **Source**: [use cases](../multisport-association/use-cases/README.md) and product analysis in [Multisport association](../multisport-association/README.md); [ADR-0010](../../architecture/adr/0010-person-identity-in-people-context.md)
> **Owner**: TBD
> **Last update**: 2026-12-06
> **Scope**: target domain model of the multisport association platform; not the current implementation
> **Markers**: TBD, TO REVIEW

This model describes the target architecture proposed by [ADR-0009](../../architecture/adr/0009-use-ddd-and-clean-architecture-across-backend-modules.md) and [ADR-0010](../../architecture/adr/0010-person-identity-in-people-context.md); both remain `proposed`. It does not change the current monolith. A bounded context is a model and ownership boundary, not a deployment decision; candidate services are described in [Service boundaries](../microservices-evolution/service-boundaries.md).

Aggregate boundaries are derived from the use cases and are `TO REVIEW`. Business rules keep their single home in the linked use cases; this model names the rules that each aggregate must protect.

## Shared concepts

| Concept | Owner | Meaning |
|---|---|---|
| Person | People | Stable identity of a human being, referenced by `PersonId` in every context. Exists without an account or member-register entry. |
| Account | Identity | Application access, always linked to one Person. |
| SportsSeason | Sports organization | The single association-wide season, opened and closed explicitly by an association administrator ([UC-008](../multisport-association/use-cases/UC-008-sports-season-management.md)). |
| Scope | Owner of each scope | Association, SportsArea, Team, or ExtraTeamGroup. Scopes frame permissions, calendars, cash funds, announcements, and mailing lists. |
| Time frame | Each context | Team activities and budgets belong to a SportsSeason. Association, area, and extra-team group activities follow the calendar year. Activities keep their actual dates. |

The model distinguishes three relationships between a person and a team:

| Relationship | Owner | Grants |
|---|---|---|
| `ScopeAssociation` | Identity | Team scope access: private calendar, Stacce, announcements, call-up notifications, team mailing list with a current card |
| `RosterEntry` | Sports organization | Sports roles and sports participation: call-ups, training attendance with the participant profile |
| `MemberRegisterEntry` and `MembershipCard` | Membership | Association membership: benefits, mailing-list eligibility, youth eligibility through a parent or tutor card |

## Context map

```mermaid
flowchart LR
  People
  Identity
  Membership
  SportsOrg[Sports organization]
  Competition[Competition data]
  Activities[Activities and groups]
  AssocActivities[Association activities]
  Training
  Participation
  Finance
  Communications

  Identity -- PersonId --> People
  Membership -- PersonId --> People
  SportsOrg -- PersonId --> People
  SportsOrg -- ensures team ScopeAssociation --> Identity
  SportsOrg -- reads current cards --> Membership
  Competition -- team mapping --> SportsOrg
  Activities -- published match projection --> Competition
  AssocActivities -- calendar entry --> Activities
  Training -- optional link to training activity --> Activities
  Participation -- roster projection --> SportsOrg
  Participation -- profile projection --> Identity
  Participation -- training activity --> Activities
  Participation -- published match --> Competition
  Finance -- source references --> Membership
  Finance -- source references --> SportsOrg
  Communications -- scope and card projections --> Identity
  Communications -- contacts --> People
  Communications -- current cards --> Membership
```

Arrows point from the consuming context to the context that owns the referenced data.

| Node | When to read it |
|---|---|
| [People, Identity, and Membership](people-identity-membership.md) | You need Person identity, accounts, scope access, profiles, minors, or member cards |
| [Sports organization and Competition data](sports-organization-and-competition.md) | You need areas, teams, seasons, rosters, federation registrations, match events, or standings |
| [Activities, Training, and Participation](activities-training-participation.md) | You need calendar activities, groups, Stacce, meetings, training plans, attendance, or call-ups |
| [Finance and Communications](finance-and-communications.md) | You need cash funds, ledgers, budgets, statements, announcements, member email, or social posts |
| [Cross-context rules](cross-context-rules.md) | You need references, projections, season closure effects, Person merge, or open model questions |
