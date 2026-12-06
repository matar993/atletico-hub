# UC-018: Record general-activity attendance

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Participant("A-003: Signed-in participant or member of the activity's scope")
actor Admin("A-001: Association administrator")
actor Coach("A-006: Coach")
actor Manager("A-007: Manager")
actor AreaManager("A-008: Sports-area coordinator")
actor GroupCoordinator("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  RecordAttendance("UC-018: Record general-activity attendance")
  ViewAttendance("View attendance for an activity's scope")
end
Participant -- RecordAttendance
Participant -- ViewAttendance
Admin -- RecordAttendance
Coach -- RecordAttendance
Manager -- RecordAttendance
AreaManager -- RecordAttendance
GroupCoordinator -- RecordAttendance
```

## Goal

Keep attendance records for a general activity without treating them as match call-ups.

## Actors

- A-003: Signed-in application user participating in the activity or acting as its team `squad-manager`
- A-001: Association administrator responsible for an association-wide activity
- A-006: Coach recording attendance for a general team activity
- A-007: Manager recording attendance for a general team activity
- A-008: Sports-area coordinator acting as area manager for an area activity
- A-012: Extra-team group coordinator for a group activity

## Main flow

1. The participant or responsible scope manager opens the general activity.
2. The participant records their own presence or absence.
3. A reason may be provided for an absence.
4. For a team activity, the assigned `squad-manager`, coach, or manager may record a participant's presence or absence. For other scopes, the responsible scope manager may record it.
5. The record remains associated with the general activity and its participants.

## Constraints

- General activities use attendance records.
- Attendance at a general event does not create a match call-up.
- Every participant can self-report presence or absence.
- For team activities, the assigned `squad-manager`, coach, or manager can record presence or absence for participants. For other scopes, the responsible scope manager can do so.
- General-activity records can indicate presence or absence; an absence reason is optional.
- All members of the activity's scope can view its attendance records.
- Attendance records do not require validation.
- Attendance recording and viewing use existing scope roles and membership; no separate attendance profile is required.
