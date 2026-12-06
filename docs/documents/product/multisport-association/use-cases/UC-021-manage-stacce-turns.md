# UC-021: Manage Stacce turns

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor User("A-003: Signed-in user acting in the role required for the turn action")
actor Admin("A-001: Association administrator")
actor AreaCoordinator("A-008: Sports-area manager")
actor AreaMember("A-011: Sports-area member")
systemBoundary app["Atletico Hub"]
  ManageTurns("UC-021: Manage Stacce turns")
  CreateSchedule("Create and assign the seasonal Stacce schedule")
  ReassignTurn("Reassign a turn as assigned squad-manager or area representative")
  ChangeEndDate("Change a turn's end date as assigned squad-manager or area member")
  RequestCoverage("Request coverage as assigned-team member, area member, or administrator")
  RecordCoverage("Record coverage as assigned/covering-team member or administrator")
end
Admin -- CreateSchedule
Admin -- ReassignTurn
AreaCoordinator -- ReassignTurn
AreaMember -- ReassignTurn
User -- ReassignTurn
User -- ChangeEndDate
AreaMember -- ChangeEndDate
User -- RequestCoverage
Admin -- RequestCoverage
AreaMember -- RequestCoverage
User -- RecordCoverage
Admin -- RecordCoverage
CreateSchedule ..> : extend ManageTurns
ReassignTurn ..> : extend ManageTurns
ChangeEndDate ..> : extend ManageTurns
RequestCoverage ..> : extend ManageTurns
RecordCoverage ..> : extend ManageTurns
```

## Goal

Schedule a team's weekly Stacce duty turn and record the team's attendance for that turn.

## Actors

- A-001: Association administrator
- A-003: Signed-in application user
- A-008: Sports-area manager
- A-011: Sports-area member

## Main flow

1. At the start of the sports season, the association administrator creates the Stacce schedule and assigns weekly turns to teams.
2. Each turn has a start date and an end date.
3. Before a turn starts, its assignment may be changed:
   - The association administrator can reassign any turn.
   - The sports-area manager or a sports-area member can reassign turns within their area.
   - A squad-manager can reassign a turn assigned to their team; moving it to another team requires agreement from both teams' squad-managers.
   - The new assignment starts with no attendance; prior attendance is not transferred.
4. During the season, the assigned team's squad-manager or a sports-area member in that area may change the turn's end date.
5. If the assigned team cannot cover a day during the turn, any account associated with that team may request help from another team. A sports-area member may request it within their area, and an association administrator may request it for any team.
6. The application records the covering team and attendance for the covered day; this does not reassign the weekly turn. Any account associated with the assigned or covering team, or an association administrator, may record attendance.
7. The assigned team manages its attendance calendar for the turn.

## Visibility rules

- Youth teams are excluded from Stacce schedules and are never assigned a Stacce turn.
- The turn and its attendance records appear in the assigned team's calendar.
- They do not appear in the general calendar.
- Team-scope association, not seasonal roster enrollment, determines who may request coverage or record turn attendance.
