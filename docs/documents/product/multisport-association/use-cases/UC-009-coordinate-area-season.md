# UC-009: Coordinate an area season

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor Coordinator("A-008: Sports-area manager")
actor AreaMember("A-011: Sports-area member")
actor SquadManager("A-003: Signed-in user with squad-manager profile")
systemBoundary app["Atletico Hub"]
  CoordinateSeason("UC-009: Coordinate an area season")
  ManageTeams("Manage teams in the area")
  AddTeam("Add a team to the area")
  RequestTeamEdit("Request changes to an existing team")
  ArchiveTeam("Archive a team in the area")
  ApproveTeamEdit("Approve area-member team changes")
  CoordinateSpaces("Manage sports-space proposals")
  ManageProposalPeriod("Open or close the proposal period")
  ProposeSpaces("Submit sports-space proposals")
  ConfirmSpaces("Confirm sports-space proposals")
  ManageYouthRegistrations("Manage federation-specific youth registrations, rules, and costs")
  RegisterTeamTournament("Register a team in a tournament")
  OrganizeMeetings("Organize area meetings")
  OrganizeEvents("Organize area events and parties")
end
Admin -- ManageTeams
Admin -- ConfirmSpaces
Coordinator -- CoordinateSeason
Coordinator -- ManageTeams
Coordinator -- ApproveTeamEdit
Coordinator -- CoordinateSpaces
Coordinator -- ManageProposalPeriod
Coordinator -- ConfirmSpaces
Coordinator -- ManageYouthRegistrations
Coordinator -- RegisterTeamTournament
Coordinator -- OrganizeMeetings
Coordinator -- OrganizeEvents
SquadManager -- RegisterTeamTournament
AreaMember -- ManageTeams
AreaMember -- AddTeam
AreaMember -- RequestTeamEdit
AreaMember -- ArchiveTeam
AreaMember -- ProposeSpaces
ManageTeams ..> : extend CoordinateSeason
AddTeam ..> : extend ManageTeams
RequestTeamEdit ..> : extend ManageTeams
ArchiveTeam ..> : extend ManageTeams
ApproveTeamEdit ..> : extend ManageTeams
RequestTeamEdit ..> : include ApproveTeamEdit
CoordinateSpaces ..> : extend CoordinateSeason
ManageProposalPeriod ..> : extend CoordinateSpaces
ProposeSpaces ..> : extend CoordinateSpaces
ConfirmSpaces ..> : extend CoordinateSpaces
ManageYouthRegistrations ..> : extend CoordinateSeason
RegisterTeamTournament ..> : extend CoordinateSeason
OrganizeMeetings ..> : extend CoordinateSeason
OrganizeEvents ..> : extend CoordinateSeason
```

## Goal

Coordinate activities across senior and youth teams in one sports area during the association's active sports season, manage area teams and youth federation registrations, register teams in federation tournaments, and organize sports spaces, meetings, and area events.

## Actors

- A-003: Signed-in application user with the `squad-manager` profile
- A-001: Association administrator
- A-008: Sports-area manager
- A-011: Sports-area member

## Main flow

1. The area coordinates activities across its teams, which are grouped into senior and youth categories.
2. A system user associated with the sports area automatically receives the `area-member` profile and can add or archive teams in that area. The area manager and association administrator can also manage its teams.
3. An area member can request changes to an existing team's details; the area manager must approve those changes.
4. During team creation, the area manager or an association administrator assigns at least one `squad-manager`; without one, the team cannot be created.
5. Removing a team archives it and retains its rosters and history.
6. During the association's active sports season, the area coordinates team activities; association administrators manage the association-wide season through [UC-008: Sports season Management](UC-008-sports-season-management.md).
7. The area manager explicitly opens the sports-space proposal period using a control in the application; the period is not date-driven.
8. While the proposal period is open, area members submit proposed sports-space allocations and schedules for each team:
   - fields or courts;
   - training days and times;
   - venues and times for weekend matches.
9. When the area manager closes the proposal period using the application control, the area manager or an association administrator confirms the proposals.
10. The sports-area manager manages youth registrations by federation, including the applicable federation-specific rules and costs. Each registration links the participant and federation, not a team; exact amounts and requirements remain TBD. When a fund pays a registration cost, its manager records the actual expense in that fund through [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md), referencing the registration.
11. The squad-manager and sports-area manager manage each team's entry in a tournament organized by a federation. The entry records the federation, tournament, and associated cost, which is recorded as a team expense through [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md).
12. The area organizes meetings and may organize a party as an area activity.
13. The area manager decides case by case how to handle overlapping sports-space proposals. A sports space may be shared by multiple teams at the same time, usually by no more than two teams.

## Constraints

- The association has one active sports season shared by all areas and teams. Association administrators explicitly open or close it through [UC-008: Sports season Management](UC-008-sports-season-management.md), independently of calendar dates.
- Sports-area events and parties follow the calendar year, not the sports season.
- Extra-team group events follow the calendar year.
- Current sports areas are football, volleyball, and basketball.
