# Product boundaries

- The target is a system of independently deployable services organized around owned business capabilities; the migration path is described in [Microservices evolution](../microservices-evolution/README.md).
- Internal and external communication needs and proposals are described in [Communications](communications.md).
- Federation registration is maintained internally, without integration with federation applications.
- Scraped competition data, including results, remains manually editable by an operator. External result collection is distinct from storing an individual's federation registration.
- Membership payments happen outside the app; an administrator enters the card after payment, and the app does not process or validate payments.
- Business eligibility and access rules are enforced by the API, not duplicated as authority in the web app.
- Association administrators explicitly assign predefined application permission profiles combining operational responsibilities and functional areas, scoped to a team or the association. Membership and team roles do not grant permissions automatically.

## Open product decisions

- Which other specific permissions make up each mixed profile?
- Is central area management of youth federation registrations confirmed for volleyball and basketball?
- Which sport- or federation-specific fields and rules should extend the generic registration record?
- Which account- and team-specific panels or personalization should be added over time?
