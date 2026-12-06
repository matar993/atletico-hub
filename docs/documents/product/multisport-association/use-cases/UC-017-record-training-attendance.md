# UC-017: Record training attendance

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Athlete("A-005: Athlete")
actor Coach("A-006: Coach with training-attendance-staff profile")
actor Manager("A-007: Manager with training-attendance-staff profile")
actor SquadManager("A-003: Signed-in user with squad-manager profile")
systemBoundary app["Atletico Hub"]
  RecordAttendance("UC-017: Record training attendance")
  ValidateAttendance("Verify entries and confirm the complete attendance list")
  EditValidatedEntry("Edit a validated entry without losing validation")
  ConfigureSelfReporting("Set self-reporting eligibility per youth player")
  ViewAttendance("View all team attendance records")
  ViewStatistics("View team attendance statistics")
end
Athlete -- RecordAttendance
Athlete -- ViewAttendance
Coach -- RecordAttendance
Manager -- RecordAttendance
SquadManager -- RecordAttendance
Coach -- ValidateAttendance
Manager -- ValidateAttendance
SquadManager -- ValidateAttendance
Coach -- EditValidatedEntry
Manager -- EditValidatedEntry
SquadManager -- EditValidatedEntry
Coach -- ConfigureSelfReporting
Manager -- ConfigureSelfReporting
SquadManager -- ConfigureSelfReporting
Coach -- ViewAttendance
Manager -- ViewAttendance
SquadManager -- ViewAttendance
Coach -- ViewStatistics
Manager -- ViewStatistics
SquadManager -- ViewStatistics
EditValidatedEntry ..> : extend RecordAttendance
```

## Goal

Let players report their own attendance or absence, then let team staff validate the session's attendance list and review attendance history.

## Actors

- A-003: Signed-in application user with the `squad-manager` profile
- A-005: Athlete
- A-006: Coach
- A-007: Manager

## Main flow

1. A player opens a training session belonging to their team.
2. The player records either attendance or absence for that session.
3. The player may add a reason for an absence.
4. A coach or manager with the team-scoped `training-attendance-staff` profile, or a `squad-manager`, verifies every entry and confirms the complete attendance list for the session, validating all entries.
5. A coach or manager with the team-scoped `training-attendance-staff` profile, or a `squad-manager`, may later change a validated entry without losing its validated status.

## Youth-team flow

1. A coach or manager with the team-scoped `training-attendance-staff` profile, or a `squad-manager`, decides for each youth player whether self-reporting is enabled and configures it.
2. A player with self-reporting enabled enters their attendance or absence and may add a reason.
3. At every session, a coach or manager with the team-scoped `training-attendance-staff` profile, or a `squad-manager`, records or verifies every youth player's attendance or absence, including entries already self-reported.

## Statistics

1. A coach or manager with the team-scoped `training-attendance-staff` profile, or a `squad-manager`, selects whether to view statistics for a player or the team.
2. The user selects a monthly, quarterly, annual, or custom period.
3. The system presents attendance, absence, and absence-reason statistics for the selected scope and period.

Quarterly and annual periods follow the sports season.

## Application permission profiles

- The team `squad-manager` assigns the `training-attendance-participant` profile to team athletes. It permits each athlete to report their own attendance or absence and view all training attendance records for the team. A youth athlete may self-report only when a coach or manager with the team-scoped `training-attendance-staff` profile, or the `squad-manager`, enables it.
- The team `squad-manager` assigns the `training-attendance-staff` profile to coaches and managers. It permits them to configure youth self-reporting per athlete, record or verify youth attendance, validate the complete attendance list, edit validated entries without losing validation, and view team attendance records and statistics.
- The `squad-manager` application profile automatically grants the same staff permissions within its team.

## Open points

- The age and readiness criteria used to enable self-reporting for youth teams are TBD.
- Exact statistical measures and display formats are TBD.
