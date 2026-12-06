# Product boundaries

- The target is a system of independently deployable services organized around owned business capabilities; the migration path is described in [Microservices evolution](../microservices-evolution/README.md).
- Internal and external communication needs and proposals are described in [Communications](communications.md).
- Federation registration is maintained internally, without integration with federation applications.
- Scraped competition data, including results, remains manually editable by an operator. External result collection is distinct from storing an individual's federation registration.
- Membership payments happen outside the app; an administrator enters the card after payment, and the app does not process or validate payments.
- Membership-card status is separate from application-account access and team or area participation; invited system users may join a team or area before receiving a card. See [UC-005](use-cases/UC-005-invite-member.md) and [UC-010](use-cases/UC-010-check-team-assignment-eligibility.md).
- Business eligibility and access rules are enforced by the API, not duplicated as authority in the web app.
- During team creation, a sports-area manager or association administrator assigns at least one initial `squad-manager`; afterward, the `squad-manager` manages the team roster and permissions, can promote any team user to the profile, or demote/remove another holder, provided at least one remains. Only the assigned `squad-manager` enrolls participants and assigns team roles and team-scoped profiles after creation. The `area-member` profile is assigned automatically when an account is associated with an area; sports-area managers assign other area-scoped profiles, and association administrators assign association-scoped profiles. Membership and team roles do not grant permissions automatically; see [UC-007](use-cases/UC-007-assign-permission-profile.md), [UC-011](use-cases/UC-011-enroll-athlete-in-team-season.md), and [Teams and sports areas](teams-and-sports-areas.md).

## Open product decisions

- Which other specific permissions make up each mixed profile?
- Is central area management of youth federation registrations confirmed for volleyball and basketball?
- Which sport- or federation-specific fields and rules should extend the generic registration record?
- Which account- and team-specific panels or personalization should be added over time?
