# People, Identity, and Membership

Contexts that own who a person is, how they access the application, and whether they are an association member.

## People

People owns the stable Person identity, current anagraphical data and its change history, and communication contacts. See [ADR-0010](../../architecture/adr/0010-person-identity-in-people-context.md) and [UC-002](../multisport-association/use-cases/UC-002-maintain-member-register.md).

| Aggregate | Holds | Protects |
|---|---|---|
| `Person` | `PersonId`, anagraphical data with change history, communication contacts | One canonical identity after a merge; no automatic matching or merging by name, email, or codice fiscale |
| `PersonMerge` | Canonical `PersonId`, merged `PersonId`s, confirmation status per context | Blocked while conflicts remain unresolved; complete only after every affected context confirms |

- People creates a Person on invitation acceptance when the invitation carries no `PersonId` ([UC-005](../multisport-association/use-cases/UC-005-invite-member.md)), during member-register entry creation ([UC-002](../multisport-association/use-cases/UC-002-maintain-member-register.md)), and during minor authorization ([UC-006](../multisport-association/use-cases/UC-006-authorize-minor-account.md)).
- Communication contacts are separate from Identity's login email, which is not copied automatically.
- The merge flow is described in [Cross-context rules](cross-context-rules.md#person-merge).

## Identity

Identity owns accounts, login email, invitations, scope associations, permission profiles, and minor authorizations.

| Aggregate | Holds | Protects |
|---|---|---|
| `Account` | `PersonId`, login email, link to responsible adult account for a minor | Exactly one Person per account; a minor account is always linked to a responsible adult |
| `Invitation` | Inviter, optional `PersonId`, optional scope, expiry | Single use; expires 30 days after generation; only the latest link per invitee is valid ([UC-005](../multisport-association/use-cases/UC-005-invite-member.md)) |
| `ScopeAssociation` | Account, scope (team, area, or group), status | Team associations expire at season closure unless the account holds an active team-scoped staff profile; area and group associations end only on revocation ([UC-005](../multisport-association/use-cases/UC-005-invite-member.md), [UC-008](../multisport-association/use-cases/UC-008-sports-season-management.md)) |
| `ProfileAssignment` | Account, profile, scope | At least one `squad-manager` per team; `area-member` assigned automatically on area association; invitations assign no profile ([UC-007](../multisport-association/use-cases/UC-007-assign-permission-profile.md)) |
| `MinorAuthorization` (owner `TBD`) | Minor account, responsible adult, sports season, parent or tutor card reference or waiver | Renewed each sports season; card requirement applies only to youth teams ([UC-006](../multisport-association/use-cases/UC-006-authorize-minor-account.md)) |

- Team-scoped staff profiles are `squad-manager`, `fixture-editor`, and `training-attendance-staff`. Coach and manager roster roles do not preserve a team association at season closure.
- Profiles and their scopes are listed in the [application permission matrix](../multisport-association/application-permission-matrix.md).
- A linked parent or tutor acts as a communication proxy for any team with an active rostered minor. The proxy grants call-up notifications and team email, not calendar or Stacce access ([UC-006](../multisport-association/use-cases/UC-006-authorize-minor-account.md)).

## Membership

Membership owns the optional member register, codice fiscale, register status, cards, and membership and season history.

| Aggregate | Holds | Protects |
|---|---|---|
| `MemberRegisterEntry` | `PersonId`, codice fiscale, account-existence status, membership history | At most one entry per Person; codice fiscale required and unique in the register; retained indefinitely ([UC-002](../multisport-association/use-cases/UC-002-maintain-member-register.md)) |
| `MembershipCard` | Entry, sports season, card type, progressive number, linked account | One card per Person per season; progressive number per season; no card for a minor; valid only in its season ([UC-001](../multisport-association/use-cases/UC-001-issue-seasonal-membership-card.md)); associated with an account once per card and season ([UC-003](../multisport-association/use-cases/UC-003-associate-card-with-account.md)) |

- Card types are Ordinary, “Fuori di testa”, and Athlete.
- Card issuance records no payment and posts no ledger entry; Finance records the receipt manually ([UC-022](../multisport-association/use-cases/UC-022-manage-area-and-team-cash.md)).
- The association-bar eligibility check reads the current-season card ([UC-004](../multisport-association/use-cases/UC-004-use-membership-benefits.md)).

## Class diagram

```mermaid
classDiagram
  class Person {
    PersonId
    anagraphicalData
    contacts
  }
  class Account {
    loginEmail
  }
  class Invitation {
    scope
    expiresAt
  }
  class ScopeAssociation {
    scope
    status
  }
  class ProfileAssignment {
    profile
    scope
  }
  class MinorAuthorization {
    season
    cardRequirementWaived
  }
  class MemberRegisterEntry {
    codiceFiscale
    accountStatus
  }
  class MembershipCard {
    season
    type
    progressiveNumber
  }
  Account --> "1" Person : accounts per Person TBD
  Account "0..*" --> "0..1" Account : responsible adult
  Invitation --> "0..1" Person
  ScopeAssociation "0..*" --> "1" Account
  ProfileAssignment "0..*" --> "1" Account
  MinorAuthorization --> "1" Account : minor
  MinorAuthorization --> "0..1" MembershipCard : parent or tutor card
  MemberRegisterEntry "0..1" --> "1" Person
  MembershipCard "0..*" --> "1" MemberRegisterEntry
  MembershipCard --> "0..1" Account : associated
```
