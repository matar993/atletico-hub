# ADR-0009: Use DDD and Clean Architecture across backend modules

**Date**: 2026-12-03
**Status**: proposed
**Deciders**: Project owner

## Context

Atletico Hub currently runs as a modular monolith with a React SPA, a Python/FastAPI API, and PostgreSQL. The product target covers a multisport association with distinct capabilities and shared workflows. Contributors should be able to own capabilities autonomously and choose suitable languages, databases, and technologies. A permanent monolith can enforce domain boundaries, but it does not provide independent service deployment or per-service technology choices.

ADR-0002 and ADR-0005 continue to define the stack of the current API service. ADR-0006 defines the current backend layer structure. The target architecture must preserve clear domain rules while allowing future services to evolve independently.

## Decision

Use Domain-Driven Design and Clean Architecture within each backend service. Evolve the system toward independently deployable microservices organized around cohesive business capabilities; each service owns its data and schema and may choose its language, framework, and database within shared interoperability and operational requirements. Extract services incrementally, not through a big-bang rewrite. On acceptance, this ADR supersedes ADR-0006; ADR-0002 and ADR-0005 remain applicable to the current API service.

## Alternatives Considered

### Alternative 1: Keep a modular monolith as the permanent target
- **Pros**: Fewer deployments and simpler transactions and operations.
- **Cons**: Capabilities cannot be deployed or choose technology independently.
- **Why not**: It does not meet the stated goal of autonomous contributor groups and per-service technology choices.

### Alternative 2: Create one service per sport or team
- **Pros**: Each sport or team could appear to own its system.
- **Cons**: Shared capabilities such as membership, governance, and association calendars would be duplicated or tightly coupled across services.
- **Why not**: Service boundaries should follow cohesive business capabilities, not mirror every sport or team.

## Consequences

### Positive
- Contributor groups can own service data, releases, and technology choices.
- Domain rules remain testable and independent of frameworks and persistence details.
- The system can migrate capability by capability while preserving existing behavior.

### Negative
- Network failures and distributed consistency replace some in-process interactions and transactions.
- Independent services require deployment, monitoring, backup, recovery, and integration-test capabilities.
- Technology diversity increases maintenance and support costs.

### Risks
- Premature boundaries can create chatty services and distributed workflows without useful autonomy. Define ownership and contracts first; extract a service only when its boundary and operational owner are clear.
- Shared rules can drift across services. Define interoperability, identity, security, and operational baselines without mandating one implementation stack.
