# UC-020: Maintain match events and results

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor User("A-003: Signed-in application user")
actor Coach("A-006: Coach")
actor Admin("A-001: Association administrator")
actor FixtureSource("A-009: External fixture/results source")
systemBoundary app["Atletico Hub"]
  MaintainMatchData("UC-020: Maintain match events and results")
  CreateMatchEvent("Automatically create a draft match event from fixture data")
  MapSourceTeam("Map a source team to a Hub team")
  CreateUnassignedEvent("Create an unassigned draft event for review")
  ReviewUnassignedEvent("Review and assign an unassigned event")
  CreateFixtureDraft("Create or edit a fixture draft")
  ConfirmFixtureDraft("Confirm and publish fixture data")
  MatchImportedResult("Match an imported result to an event")
  ReviewImport("Review an unmatched result or data conflict")
  EditMatchData("Review or edit imported match data")
  CalculateStandings("Calculate standings from match results")
  CorrectStandings("Manually correct standings")
end
User -- MaintainMatchData
User -- EditMatchData
User -- MapSourceTeam
User -- ReviewUnassignedEvent
User -- ReviewImport
User -- CreateFixtureDraft
Coach -- CreateFixtureDraft
Admin -- CreateFixtureDraft
Admin -- ConfirmFixtureDraft
Admin -- EditMatchData
Admin -- CorrectStandings
FixtureSource -- MaintainMatchData
FixtureSource -- CreateMatchEvent
FixtureSource -- CreateUnassignedEvent
FixtureSource -- MatchImportedResult
CreateMatchEvent ..> : extend MaintainMatchData
ConfirmFixtureDraft ..> : extend MaintainMatchData
MapSourceTeam ..> : extend MaintainMatchData
CreateUnassignedEvent ..> : extend CreateMatchEvent
ReviewUnassignedEvent ..> : extend CreateUnassignedEvent
CreateFixtureDraft ..> : extend MaintainMatchData
MatchImportedResult ..> : extend MaintainMatchData
ReviewImport ..> : extend MatchImportedResult
EditMatchData ..> : extend MaintainMatchData
MatchImportedResult ..> : include CalculateStandings
CorrectStandings ..> : extend CalculateStandings
```

## Goal

Own fixture information, results, and standings, and publish confirmed match events for projection into team calendars without losing the ability to correct scraped data manually.

## Actors

- A-001: Association administrator
- A-003: Signed-in application user
- A-006: Coach
- A-009: External fixture/results source

## Main flow

1. Fixture data is surfaced by DashboardAtletico.
2. The system checks whether the fixture's source team is mapped to a team in Atletico Hub.
3. If mapped, the system automatically creates a draft canonical match event associated with that team.
4. If not mapped, the system creates an unassigned draft event and flags it for review by a user with the `fixture-import-operator` profile.
5. For an unassigned event, a user with the `fixture-import-operator` profile maps the source team and assigns the event to the corresponding team.
6. An association administrator confirms each mapped draft; the published match event is projected into the team's calendar.
7. The match event carries its result.
8. A separate job imports results and matches each result to a match event.
9. If exactly one event matches, the system applies the imported result unless it conflicts with a manually corrected field.
10. If no unique event matches, the system does not apply the result and flags the record for review by a user with the `fixture-import-operator` profile.
11. A user with the `fixture-import-operator` profile can review and manually edit data acquired through scraping, including the result; manual fixture changes remain drafts until an association administrator confirms them.

## Fixture information

The source fixture may include the team, competition or category, date and time, home and away sides, venue, round or leg, score, source, and notes. These are fields in the current DashboardAtletico data.

## Team mapping

- A user with the `fixture-import-operator` profile maps each source team to its corresponding Atletico Hub team once.
- The system reuses that mapping for all fixtures from the source team and creates each match event as a draft associated with the mapped team.
- If no mapping exists, the system creates an unassigned draft event for review by a user with the `fixture-import-operator` profile; that user can map the source team and assign the event to the corresponding team.

## Manual fixture workflow

- The association-scoped `fixture-import-operator` profile permits source-team mapping and review or editing of imported fixture and result data. An `association-admin` assigns this profile; it does not permit confirming or publishing drafts or correcting standings.
- A coach with the team-scoped `fixture-editor` profile can create or edit fixture data for that team. The assigned `squad-manager` assigns this profile to the coach.
- The `squad-manager` profile itself permits its holder to create or edit fixture data for the assigned team.
- An association administrator uses existing association-scoped permissions to manage fixtures for any team, confirm drafts, and manually correct standings.
- Manually created or imported fixture events remain in draft until an association administrator confirms them.
- Edits to an existing fixture remain draft changes; the published event retains its current data until an association administrator confirms the changes.
- An unassigned draft event must be reviewed and assigned to a team before it can be confirmed and published to that team's calendar.

## Standings

- The system calculates standings from match results.
- Each competition uses its official scoring and tie-break rules; an association administrator configures these criteria for that competition.
- An association administrator can manually correct standings after calculation.
- Each later result-based recalculation replaces the standings, including any manual corrections; the administrator can correct them again afterward.

## Import matching and conflict resolution

- The system matches an imported result by source fixture ID when available.
- If no source fixture ID is available, the system uses an exact match on mapped team, competition or category, date and time, home and away teams, and round or leg.
- The system applies a result only when exactly one match event is found. Unmatched or ambiguous results are not applied and are sent for review by a user with the `fixture-import-operator` profile; new fixture records continue to create events automatically.
- A manually corrected field is protected from later imports. If an imported value differs, the manual value is retained and the difference is sent for review by a user with the `fixture-import-operator` profile.

## Alternative flow

- A user with the `fixture-import-operator` profile corrects scraped competition data manually instead of accepting the imported value unchanged.

## Constraints

- Fixture events are created automatically from surfaced fixture data as drafts; an association administrator confirms them before calendar publication.
- A user with the `fixture-import-operator` profile can manually edit data acquired through scraping.
- Competition data is authoritative for fixture schedules, published match events, manually corrected scores, and result provenance. Activities displays a projection of each published match event and does not independently create or edit its canonical competition data.
- Changes to schedules, results, and standings do not belong in the consultation-only Home.

