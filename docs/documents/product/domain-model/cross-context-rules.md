# Cross-context rules

References, projections, and workflows that span more than one bounded context. Contexts never read or write another context's data directly; they exchange stable identifiers or projections ([Autonomy and interoperability](../microservices-evolution/autonomy-and-interoperability.md)).

## References

| Identifier | Owner | Referenced by |
|---|---|---|
| `PersonId` | People | Identity (`Account`), Membership (`MemberRegisterEntry`), Sports organization (`RosterEntry`, `FederationRegistration`), Finance (`SourceReference`), Activities and participation (attendance and call-up entries) |
| Account | Identity | Activities and participation (scope visibility), Communications (publisher, sender); other account references are `TBD` |
| Team, area, season | Sports organization | Identity (scopes), Activities and participation, Finance, Communications, Competition data (team mapping) |
| Match event | Competition data | Activities and participation (calendar projection used by call-ups) |
| Training activity | Activities and participation | Training (optional plan link) |

## Projections

- Activities and participation keeps a read-only projection of published match events for calendar queries and call-ups.
- Activities and participation keeps projections of active roster entries, team-scoped participant and staff profiles, and guardian links for call-up notifications.
- Communications resolves recipients from current-season cards (Membership), active scope associations and proxy links (Identity), and contacts (People).
- Sports organization checks youth eligibility against current-season parent or tutor cards from Membership; if Membership is unavailable, enrollment is not completed ([UC-010](../multisport-association/use-cases/UC-010-check-team-assignment-eligibility.md)).

## Season closure

When an association administrator closes the sports season ([UC-008](../multisport-association/use-cases/UC-008-sports-season-management.md)):

1. Identity expires team `ScopeAssociation` records, except for accounts with an active team-scoped staff profile.
2. Activities and participation ends training-attendance eligibility; participant profiles are not revoked.
3. Team and area budgets lapse. At the end of the season, each team and area fund returns its whole cash balance to central cash; fund managers and an association administrator record the transfer manually, so season closure posts no entry ([UC-023](../multisport-association/use-cases/UC-023-allocate-sports-season-budgets.md)).

## Person merge

An association administrator verifies a suspected duplicate and requests a manual merge in People ([UC-002](../multisport-association/use-cases/UC-002-maintain-member-register.md)):

1. The owning contexts resolve conflicts first. Identity resolves two accounts, Membership resolves two register entries, Sports organization resolves duplicate roster entries for the same team and season and duplicate federation registrations for the same federation and season, and Activities and participation resolves duplicate attendance or call-up entries for the same activity or match. Duplicates are never collapsed automatically.
2. People keeps one canonical `PersonId` and publishes `PersonMerged(canonicalPersonId, mergedPersonIds)`.
3. Identity, Membership, Sports organization, Finance, and Activities and participation redirect their references, keep their histories, and confirm to People.
4. People marks the merge complete after every context confirms.

## Open model questions

- Whether a Person may have more than one account is not stated. The merge rule blocks two accounts on merged Persons, which implies at most one; the rule is `TBD`.
- Which context owns `MinorAuthorization` is `TBD`; this model places it in Identity because it links accounts.
- Whether Communications and Training reference only accounts, or also `PersonId`, is `TBD`. A context that holds `PersonId` must also apply and confirm `PersonMerged`. Email preferences are the likely case.
- Minors may enroll in senior teams, and senior teams take Stacce turns. Whether a minor with a team association may take part in Stacce is `TBD`.
- Whether Stacce belongs in Activities and participation or in a distinct context is `TBD`.
