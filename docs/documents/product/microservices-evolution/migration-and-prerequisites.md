# Migration and prerequisites

## Gradual migration

1. **Accept the architecture direction.** Review and accept revised ADR-0009 before implementation. Define the role of Clean Architecture inside each service and retain ADR-0002 and ADR-0005 for the current API service.
2. **Define boundaries and ownership.** Map use cases, data ownership, service owners, API contracts, and cross-service rules. Keep domain boundaries meaningful even while code still runs in one process.
3. **Prepare the operating platform.** Provide independent build, test, deploy, configuration, secret handling, health checks, logs, metrics, tracing, database backups, and schema-migration procedures. Define operational procedures for the databases selected by service teams. Choose the hosting and deployment platform once the available hardware is known and before extracting multiple services. Set availability, recovery, and support targets before the first production release.
4. **Extract incrementally.** Select the first capability using low coupling, clear ownership, and a useful independent release as criteria. Put a stable contract in front of it, move its data ownership, and redirect callers. Do not select the first service solely because it is easy to rename or package.
5. **Verify and cut over.** Compare old and new behavior and data, define rollback conditions, then remove the legacy path only after the new service is proven. Breaking changes to current APIs are allowed when the server and its clients are updated together. Future RPC service contracts must remain compatible; breaking changes require versioning or gradual consumer migration.
6. **Repeat by capability.** Extract additional services when their ownership and operational value are clear. Replace the public PWA with the authenticated Hub dashboard, moving its full consultation experience and keeping data changes in authorized management areas.

The current modular structure can serve as an intermediate step for discovering boundaries and isolating business rules. It is not the final deployment target under this direction.

## Trade-offs and prerequisites

Microservices can let contributor groups develop capabilities and select technologies independently. Central operations must support the resulting runtime and database diversity. The architecture also adds network failures, distributed data consistency, API versioning, deployment coordination, operational monitoring, backup and recovery work, and integration testing.

Independent databases reduce direct coupling but make cross-capability reports and workflows more complex. Eventual consistency may be necessary for some projections, but eligibility rules need clearly defined validation and user-visible outcomes. A shared login experience also requires consistent identity propagation and permission checks across services.

Technology choice should be autonomous within the service boundary, not arbitrary across the system. Shared contracts and baseline operational requirements are needed so that independently developed services can interoperate and be supported.

## Decisions still required

- Which contributor groups own each service capability?
- What deployment hardware will be available, and which platform can support the required runtimes and databases?
- Which message broker, RPC contract format, and shared conventions will services use?
- Which workflows beyond team eligibility require immediate consistency?
- Which reports and freshness or consistency requirements should the reporting projection support?
- Which availability, recovery, and support targets should be set before the first production release?
