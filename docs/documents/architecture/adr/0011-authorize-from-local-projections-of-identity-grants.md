# ADR-0011: Services authorize requests from local projections of Identity grants

**Date**: 2026-12-08
**Status**: proposed
**Deciders**: Atletico Hub project stakeholders

## Context

ADR-0009 proposes independently deployable services; requests reach them from the API proxy as RPC messages over a message broker. Today the monolith checks `can(account, permission)` in one process from roles mapped in code (ADR-0008). In the target, Identity owns `ProfileAssignment` and `ScopeAssociation` records, scoped to teams, areas, groups, or the association, and a person may hold profiles on many scopes. Identity also owns guardian links: the link from a minor's account to a responsible adult's account and the minor's seasonal `MinorAuthorization`; other contexts use them to send call-up notifications and team email to guardians acting as communication proxies. Many permissions also depend on facts owned by other contexts: roster roles, group coordinators, meeting participants. Season closure and revocations must end access without a redeploy or a new login. This ADR applies only to the target model and does not change the current monolith.

## Decision

The API proxy authenticates the session and propagates the caller's `AccountId` and `PersonId` in each RPC message in a form services can verify. Identity publishes events whenever a `ProfileAssignment` or `ScopeAssociation` is created, revoked, or expired, and whenever a guardian link or `MinorAuthorization` is created, changed, or ended; each service keeps a local projection of the grants it needs. The service that owns a resource decides every action on it, combining the projected grants with its own domain facts and the domain projections it already keeps, and returns the per-resource `permissions` flags that ADR-0008 introduced.

## Alternatives Considered

### Alternative 1: Grants as token claims
- **Pros**: No lookup per request; services need no projection.
- **Cons**: Tokens grow with the number of scoped profiles; revocations and season-closure expiry apply only when the token is renewed.
- **Why not**: Scoped profiles are numerous and access must end promptly on revocation or season closure.

### Alternative 2: Synchronous authorization call to Identity
- **Pros**: Grants are always current; one authorization implementation.
- **Cons**: Identity sits on the path of every request; its outage stops every service; extra latency per request over the broker.
- **Why not**: It couples the availability of every service to Identity, against the autonomy goal of ADR-0009.

### Alternative 3: Grants attached by the API proxy
- **Pros**: One integration point; services stay simple.
- **Cons**: The proxy needs domain knowledge of which grants each call needs; its cache has the same staleness as token claims; domain facts from other contexts still need projections.
- **Why not**: It moves authorization logic out of the owning service without removing staleness.

## Consequences

### Positive
- Services authorize without calling Identity and keep working during an Identity outage.
- Authorization stays with the owner of each resource, together with its domain rules, as in ADR-0008.
- Revocations, season-closure expiry, and ended guardian links reach services as events, without token renewal.

### Negative
- Every service implements and maintains a grant projection, including replay and rebuild.
- Grants are eventually consistent: a revoked grant can still allow an action until the event is applied.
- Identity's grant events become a shared contract that needs versioning.
- ADR-0008's single `can` function and static role mapping no longer apply in the target; each service owns its permission checks.

### Risks
- Stale grants after a revocation: monitor projection lag per service. Operations that need immediate revocation are `TBD`; they would need a synchronous check in a separate decision.
- A lost or misapplied event leaves a wrong grant: services must be able to rebuild their projection from Identity.
- Forged caller identity: services accept only identities the proxy has made verifiable; the verification mechanism is `TBD` with the RPC contract format.
