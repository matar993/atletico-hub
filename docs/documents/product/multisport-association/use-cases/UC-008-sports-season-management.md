# UC-008: Manage the association-wide sports season

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
systemBoundary app["Atletico Hub"]
  ManageSeason("UC-008: Manage the association-wide sports season")
  OpenSeason("Open the association-wide sports season")
  CloseSeason("Close the association-wide sports season")
end
Admin -- OpenSeason
Admin -- CloseSeason
OpenSeason --|> ManageSeason
CloseSeason --|> ManageSeason
```

## Goal

Allow an association administrator to explicitly open or close the single sports season shared by the whole association, marking the start or end of its activities.

## Actors

- A-001: Association administrator

## Preconditions

- To close a season, the association has one active sports season.
- To open a season, the association has no active sports season.

## Close a season

**Caution:** Closing a sports season is potentially destructive and must be handled carefully to avoid errors.

1. The association administrator selects the active association-wide sports season.
2. The administrator explicitly closes the season, marking the end of activities for the whole association.
3. Closing a season does not automatically open another one.
4. Closing the season expires team `ScopeAssociation` records for accounts without an active team-scoped staff profile. Associations remain active for accounts with `squad-manager`, `fixture-editor`, or `training-attendance-staff`; an assigned `squad-manager` or association administrator revokes the association when the last such profile is removed and no other valid reason for team access remains. Enrolling a participant ensures their team association under [UC-011: Enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md).

## Open a season

1. The association administrator enters a name for the season, such as `2026/27`.
2. The administrator explicitly opens the named season, marking the start of activities for the whole association.
3. The association now has one active sports season shared by all areas and teams.

## Consequences

- The roster for the new season may differ from the previous season because players can change.
- Applicable federation registrations must be renewed for the new season.
- The sports season is shared by all sports areas and teams; the association administrator opens or closes it once for the whole association.
- Opening and closing are explicit administrator actions, not automatic or driven by calendar dates.
- Closing the season expires team scope access for accounts without an active team-scoped staff profile; it does not automatically renew other team associations for the next season.
- Closing the season makes team and area budgets lapse. Each team and area cash fund then returns its whole cash balance to central cash; the transfer is recorded manually under [UC-023: Allocate sports-season budgets](UC-023-allocate-sports-season-budgets.md), so closing the season posts no ledger entry.

