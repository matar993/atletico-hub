# ADR-0010: Model Person identity in a People bounded context

**Date**: 2026-12-06
**Status**: proposed
**Deciders**: Atletico Hub project stakeholders

## Context

Atletico Hub currently runs as a modular monolith; ADR-0009 proposes DDD and incremental service extraction but remains proposed. This ADR describes Person ownership only in that future target model and does not change domain ownership in the current monolith or accept ADR-0009. The target needs a Person identity independent of application accounts and member-register entries; accounts, team rosters, and register entries must reference one stable identity. A codice fiscale is required for a member-register entry but is not a global Person identifier.

## Decision

In the future target model, People owns stable Person identities, current anagraphical data and its change history, and communication contacts. Identity owns accounts, login email, and `ScopeAssociation` records; login email is not copied automatically to People communication contacts. Membership owns optional member-register entries, codice fiscale, register status, cards, and membership and season history. Invitations reference PersonId when known or create a Person on acceptance. A manual merge is blocked until Identity resolves duplicate accounts, Membership resolves duplicate register entries, Sports organization resolves duplicate roster entries for the same team and season and duplicate federation registrations for the same federation and season, and Activities and participation resolves duplicate attendance or call-up entries for the same activity or match. People then publishes `PersonMerged(canonicalPersonId, mergedPersonIds)`; Identity, Membership, Sports organization, Finance, and Activities and participation update their references, preserve their histories, and confirm completion to People. People is a bounded context, not a deployment decision.

## Alternatives Considered

### Alternative 1: Identity owns Person alongside accounts
- **Pros**: Keeps account and Person identity management in one context.
- **Cons**: Makes Persons without application accounts part of the identity-and-access domain.
- **Why not**: Persons can exist independently of accounts and membership.

### Alternative 2: Membership owns Person alongside the member register
- **Pros**: Keeps association identity and member-register data in one context.
- **Cons**: Persons without member-register entries would not belong to Membership.
- **Why not**: The product needs stable Person identities for non-members and people without a register entry.

## Consequences

### Positive
- Contexts share a stable PersonId without requiring every Person to have an account or codice fiscale.
- Account access and association membership remain distinct from Person identity.

### Negative
- Contexts must maintain references to PersonId across domain boundaries.
- Invitations or register entries without a known PersonId require explicit Person selection or creation rather than automatic matching.
- A merge can remain blocked until conflicting account, register, roster, federation-registration, attendance, or call-up records are resolved; each affected context must apply and confirm the `PersonMerged` event.

### Risks
- Invitations or register entries without a known PersonId can result in duplicate Person records.
- An association administrator verifies a suspected duplicate and coordinates pre-merge conflict resolution with the owning contexts. People retains a canonical PersonId and tracks confirmations that each affected context has redirected its references and preserved its histories.
- Use PersonId when it is known; do not infer identity from name, email, or codice fiscale.
