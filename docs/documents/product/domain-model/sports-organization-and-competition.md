# Sports organization and Competition data

Contexts that own the sports structure, seasonal rosters, and canonical match data.

## Sports organization

| Aggregate | Holds | Protects |
|---|---|---|
| `SportsSeason` | Name, status | One active season for the whole association; explicit open and close, never date-driven ([UC-008](../multisport-association/use-cases/UC-008-sports-season-management.md)) |
| `SportsArea` | Name, sports-space proposal period status | Current areas are football, volleyball, and basketball; the area manager opens and closes the proposal period ([UC-009](../multisport-association/use-cases/UC-009-coordinate-area-season.md)) |
| `Team` | Area, category (senior or youth), status, pending edit requests | Cannot be created without a `squad-manager`; area-member edits need area-manager approval; removal archives the team and keeps its history ([UC-009](../multisport-association/use-cases/UC-009-coordinate-area-season.md)) |
| `TeamSeasonRoster` | Team, season, `RosterEntry` items | Only the team's `squad-manager` enrolls; eligibility checked before enrollment; enrollment ensures a team `ScopeAssociation` ([UC-010](../multisport-association/use-cases/UC-010-check-team-assignment-eligibility.md), [UC-011](../multisport-association/use-cases/UC-011-enroll-athlete-in-team-season.md)) |
| `FederationRegistration` | `PersonId`, federation, season, cost | Links participant and federation, not a team; renewed each season ([UC-009](../multisport-association/use-cases/UC-009-coordinate-area-season.md), [UC-011](../multisport-association/use-cases/UC-011-enroll-athlete-in-team-season.md)) |
| `TournamentEntry` | Team, federation, tournament, cost | Cost recorded as a team expense in Finance ([UC-009](../multisport-association/use-cases/UC-009-coordinate-area-season.md)) |
| `SpaceProposal` | Team, field or court, training days and times, weekend match venues and times | Submitted only while the period is open; confirmed after closure by the area manager or an association administrator ([UC-009](../multisport-association/use-cases/UC-009-coordinate-area-season.md)) |

`RosterEntry` holds:

- `PersonId`, not an account; an active entry requires a linked account;
- combinable roles (athlete, coach, manager) with history;
- optional own card reference;
- for a youth-team minor: parent or tutor card reference or waiver, and seasonal fee paid or free.

Youth-team requirements apply only to youth teams; minors may also enroll in senior teams ([UC-010](../multisport-association/use-cases/UC-010-check-team-assignment-eligibility.md)). Account deletion closes active enrollments and keeps their history.

## Competition data

Competition data is authoritative for fixture schedules, published match events, manually corrected scores, and source provenance ([UC-020](../multisport-association/use-cases/UC-020-maintain-match-events-and-results.md)).

| Aggregate | Holds | Protects |
|---|---|---|
| `MatchEvent` | Team or unassigned, competition, date and time, sides, venue, round, result, source, draft changes | Drafts and draft changes publish only after association-administrator confirmation; an unassigned draft must be assigned before confirmation; manually corrected fields are protected from imports |
| `SourceTeamMapping` | Source team, Atletico Hub team | Mapped once by a `fixture-import-operator` and reused for every fixture |
| `ImportedResult` | Source fixture ID or match keys, values | Applied only when exactly one match event matches; otherwise sent for review |
| `Competition` | Scoring and tie-break rules | Configured by an association administrator |
| `Standings` | Competition, calculated table, manual corrections | Each recalculation replaces manual corrections |
| `ReviewItem` | Unassigned draft, unmatched or ambiguous result, or import conflict | Reviewed by a `fixture-import-operator` |

## Class diagram

```mermaid
classDiagram
  class SportsSeason {
    name
    status
  }
  class SportsArea
  class Team {
    category
    status
  }
  class TeamSeasonRoster
  class RosterEntry {
    PersonId
    roles
    seasonalFeeStatus
  }
  class FederationRegistration {
    PersonId
    federation
    cost
  }
  class TournamentEntry {
    federation
    tournament
    cost
  }
  class SpaceProposal
  class MatchEvent {
    status
    result
    source
  }
  class SourceTeamMapping
  class Competition {
    scoringRules
  }
  class Standings
  SportsArea "1" --> "0..*" Team
  Team "1" --> "0..*" TeamSeasonRoster
  TeamSeasonRoster --> "1" SportsSeason
  TeamSeasonRoster "1" *-- "0..*" RosterEntry
  FederationRegistration --> "1" SportsSeason
  TournamentEntry --> "1" Team
  SpaceProposal --> "1" Team
  MatchEvent --> "0..1" Team
  MatchEvent --> "1" Competition
  SourceTeamMapping --> "1" Team
  Standings --> "1" Competition
```
