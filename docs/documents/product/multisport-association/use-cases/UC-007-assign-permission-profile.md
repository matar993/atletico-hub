# UC-007: Assign an application permission profile

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor SquadManager("A-003: Signed-in user with squad-manager profile")
actor AreaManager("A-008: Sports-area manager")
systemBoundary app["Atletico Hub"]
  AssignProfile("UC-007: Assign an application permission profile")
  SelectUserAndScope("Select a system user and permission scope")
  SelectProfile("Select a predefined profile for that scope")
  GrantPermissions("Grant profile permissions within that scope")
  AssignTeamProfile("Assign a team-scoped profile")
  AssignAreaProfile("Assign an area-scoped profile")
  AssignAssociationProfile("Assign an association-scoped profile")
  AssignInitialSquadManager("Assign the initial squad-manager during team creation")
  ManageSquadManagers("Promote, demote, or remove a squad-manager")
  AssignGroupCoordinator("Assign a group coordinator")
end
Admin -- AssignAssociationProfile
Admin -- AssignInitialSquadManager
Admin -- AssignGroupCoordinator
SquadManager -- AssignTeamProfile
SquadManager -- ManageSquadManagers
AreaManager -- AssignAreaProfile
AreaManager -- AssignInitialSquadManager
AssignProfile ..> : include SelectUserAndScope
AssignProfile ..> : include SelectProfile
AssignProfile ..> : include GrantPermissions
AssignTeamProfile ..> : extend AssignProfile
AssignAreaProfile ..> : extend AssignProfile
AssignAssociationProfile ..> : extend AssignProfile
AssignInitialSquadManager ..> : extend AssignTeamProfile
ManageSquadManagers ..> : extend AssignTeamProfile
AssignGroupCoordinator ..> : extend AssignProfile
```

## Goal

Grant a system user application permissions for a team, sports area, extra-team group, or the association according to the responsible manager for that scope.

## Actors

- A-001: Association administrator
- A-003: Signed-in application user with the `squad-manager` profile
- A-008: Sports-area manager

## Main flow

1. The responsible manager selects a system user and the scope for the permissions.
2. The manager selects the predefined application permission profile for that scope.
3. The system grants the permissions defined by the profile within that scope.

## Business rules

- The association administrator profile is `association-admin`, the sports-area manager profile is `area-manager`, and the extra-team group coordinator profile is `group-coordinator`.
- At association scope, the `association-admin` assigns the `fixture-import-operator` profile for imported match-data review and editing; see [UC-020: Maintain match events and results](UC-020-maintain-match-events-and-results.md).
- A `squad-manager` assigned to a team enrolls participants in its sports-season roster and assigns team roles through [UC-011: Enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md).
- For team scope, only a `squad-manager` assigned to that team assigns team-scoped application permission profiles to system users associated with the team.
- The team-scoped `fixture-editor` profile permits an assigned coach to create or edit fixture drafts for that team; the assigned `squad-manager` grants it.
- The assigned `squad-manager` may request central funding for that team; see [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md).
- The `squad-manager` records cash activity and executed-transfer entries and prepares or manages the statement for its assigned team; see [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md).
- The `squad-manager` tracks and views the budget only for its assigned team; see [UC-023: Allocate sports-season budgets](UC-023-allocate-sports-season-budgets.md).
- The assigned `squad-manager` may publish announcements for its team without separate approval; see [UC-026: Coordinate internal communication](UC-026-coordinate-internal-communication.md).
- During team creation, a sports-area manager or association administrator assigns at least one `squad-manager`; they may assign the profile to themselves.
- After team creation, a user with the `squad-manager` profile can promote any system user associated with that team to `squad-manager`.
- A user with the `squad-manager` profile can demote or remove another `squad-manager` in that team, provided at least one `squad-manager` remains.
- When the last team-scoped staff profile is removed and the account has no other valid reason for team access, the assigned `squad-manager` or an association administrator revokes its team `ScopeAssociation`.
- For sports-area scope, the sports-area manager manages area membership and assigns area-scoped permissions.
- A sports-area manager may request central funding for that area; an association administrator decides the request, as described in [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md).
- A sports-area manager records cash activity and executed-transfer entries and prepares or manages the statement for that area, as described in [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md).
- A sports-area manager tracks and views the budget only for that area, as described in [UC-023: Allocate sports-season budgets](UC-023-allocate-sports-season-budgets.md).
- A sports-area manager may publish announcements for that area without separate approval, as described in [UC-026: Coordinate internal communication](UC-026-coordinate-internal-communication.md).
- For extra-team group scope, association administrators assign one or more group coordinators; coordinators manage the group's member list, invite users, and manage activities within that group.
- An assigned group coordinator may publish announcements for that group without separate approval, as described in [UC-026: Coordinate internal communication](UC-026-coordinate-internal-communication.md).
- When a system user is associated with a sports area, the system automatically assigns the `area-member` profile for that area. This profile permits the user to add or archive area teams, request changes to existing teams subject to area-manager approval, and submit sports-space proposals.
- The area manager opens and closes the sports-space proposal period. At closure, the area manager or an association administrator confirms the proposals.
- For association scope, association administrators assign association-scoped permissions, set, approve, track, and view budgets for all teams and areas, publish association-wide announcements without separate approval, record central-cash activity and executed-transfer entries, decide central-funding requests, review team and area statements, and use their existing permissions to confirm fixture drafts and manually correct standings, as described in [UC-020: Maintain match events and results](UC-020-maintain-match-events-and-results.md), [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md), [UC-023: Allocate sports-season budgets](UC-023-allocate-sports-season-budgets.md), and [UC-026: Coordinate internal communication](UC-026-coordinate-internal-communication.md).
- For Stacce, association administrators create and assign the seasonal schedule at association scope and may reassign any turn before it starts.
- Before a turn starts, area managers and `area-member` users may reassign turns within their area. A `squad-manager` may reassign a turn assigned to their team; moving it to another team requires agreement from both teams' squad-managers.
- During the season, a `squad-manager` may change the end date of a turn assigned to their team, and an `area-member` may change end dates within their area.
- Any user associated with the assigned team may request coverage. Any user associated with the assigned or covering team may record attendance. An `area-member` may request coverage within their area, and an association administrator may request coverage or record attendance for any team.
- A person may hold the `squad-manager` profile for any number of teams and act as area manager for any number of sports areas; there is no scope limit.
- Membership cards and team roles do not grant application permissions automatically.
- Profiles combine operational responsibilities and functional areas.
- `squad-manager` is an application profile that grants management of a team's calendar and call-ups, team-scoped fixture editing, and staff permissions for training attendance, including youth self-reporting configuration, youth attendance entry or verification, attendance-list validation, editing validated entries, and access to team attendance records and statistics; see [UC-017: Record training attendance](UC-017-record-training-attendance.md) and [UC-020: Maintain match events and results](UC-020-maintain-match-events-and-results.md).
