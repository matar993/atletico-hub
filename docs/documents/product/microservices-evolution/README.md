# Microservices evolution

Analysis of a gradual path from the current application to independently owned services for the multisport association.

> **Source**: product owner's direction; current repository architecture; multisport product analysis
> **Owner**: TBD
> **Last update**: 2026-12-06
> **Scope**: target service autonomy, candidate boundaries, migration path, and operating costs
> **Markers**: TO REVIEW

The target architecture is microservices. Contributor groups should own capabilities autonomously and choose suitable languages, databases, and technologies. A central operations group manages deployments and runtime operations. This is a target and migration approach, not a selection of service technologies, hosting infrastructure, or message broker.

Revised [ADR-0009](../../architecture/adr/0009-use-ddd-and-clean-architecture-across-backend-modules.md) proposes this direction and remains `proposed`. ADR-0006 remains accepted until ADR-0009 is accepted and supersedes it.

| Node | When to read it |
|---|---|
| [Service boundaries](service-boundaries.md) | You need candidate service capabilities or current system context |
| [Autonomy and interoperability](autonomy-and-interoperability.md) | You need ownership, contracts, proxy, or consistency rules |
| [Migration and prerequisites](migration-and-prerequisites.md) | You need implementation sequence, trade-offs, or open operational decisions |
