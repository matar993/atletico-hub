# Activities and participation, and Training

Contexts that own scheduled activities, informal meetings, attendance, call-ups, and training plans.

## Activities and participation

One context owns calendar activities, assembly and meeting records, and every attendance record: general activities, Stacce turns, and training. It also owns match call-ups, which reference its own projection of published match events.

| Aggregate | Holds | Protects |
|---|---|---|
| `Activity` | Scope, type, title, start and end, location, visibility, season (team activities only) | Only the scope owner creates, cancels, and changes visibility; cancellation notifies participants and marks the activity cancelled, keeping it and its linked records in the history; statistics exclude cancelled activities ([UC-012](../multisport-association/use-cases/UC-012-consult-calendars.md), [UC-013](../multisport-association/use-cases/UC-013-create-calendar-activity.md)) |
| `MatchCalendarEntry` | Projection of a published `MatchEvent` | Read-only; the context does not create or edit canonical match data ([UC-020](../multisport-association/use-cases/UC-020-maintain-match-events-and-results.md)) |
| `GeneralAttendance` | Activity, participant, presence or absence, optional reason | Self-report or scope-manager entry; no validation ([UC-018](../multisport-association/use-cases/UC-018-record-general-activity-attendance.md)) |
| `ExtraTeamGroup` | Name, coordinators, member list, status | Managed by association administrators; members need no membership; archiving keeps events and history ([UC-014](../multisport-association/use-cases/UC-014-manage-extra-team-groups.md)) |
| `TrainingAttendance` | Training `Activity`, `PersonId` entries, self-report flags, validation status | Requires an active-season roster entry and the `training-attendance-participant` profile; staff validate the list; validated entries stay validated after edits; youth staff record or verify every entry ([UC-017](../multisport-association/use-cases/UC-017-record-training-attendance.md)) |
| `CallUp` | `MatchCalendarEntry`, team, selected athletes, status | Only athletes on the active-season roster; created by the team's coach or a `squad-manager`; locked at match start; no change history ([UC-019](../multisport-association/use-cases/UC-019-create-match-call-ups.md)) |
| `MeetingRecord` | Calendar activity, agenda, participant list, minutes | Any participant edits agenda, participants, and minutes; changes notify all participants ([UC-024](../multisport-association/use-cases/UC-024-record-assembly-or-meeting.md)) |
| `StacceSchedule` and `Turn` | Season, team, start and end, coverage, attendance | Youth teams are never assigned a turn; reassignment only before the turn starts and without attendance transfer; coverage does not reassign the turn ([UC-021](../multisport-association/use-cases/UC-021-manage-stacce-turns.md)) |

- Private activities are visible to accounts with an active `ScopeAssociation` to the owning scope; public activities appear in the general calendar.
- Stacce turns and their attendance appear only in the assigned team's calendar.
- The context checks roster and profile through projections; season closure ends attendance eligibility without revoking the profile.
- Call-up notifications go to accounts with an active team `ScopeAssociation` and to parent or tutor proxies of active rostered minors.
- Attendance and call-up statistics use monthly, quarterly, annual, and custom periods; quarters and years follow the sports season.
- Whether Stacce belongs in Activities and participation or in a distinct context is `TBD` ([Service boundaries](../microservices-evolution/service-boundaries.md)).

## Training

| Aggregate | Holds | Protects |
|---|---|---|
| `Exercise` | Author coach, PDF, versions, area-shared status, change proposals | Only the author shares, deletes, edits the shared original, or integrates proposals; each edit creates a version; removal blocks only new uses ([UC-016](../multisport-association/use-cases/UC-016-share-exercise-with-area.md)) |
| `TrainingPlan` | Team, total duration, time slots, optional link to a training `Activity` | Slot durations sum to the total; each slot keeps its selected exercise version; the plan owns no attendance ([UC-015](../multisport-association/use-cases/UC-015-prepare-training-session.md)) |

## Class diagram

```mermaid
classDiagram
  class Activity {
    scope
    type
    visibility
    start
    end
  }
  class MatchCalendarEntry
  class GeneralAttendance {
    presence
    reason
  }
  class ExtraTeamGroup {
    status
  }
  class Turn {
    start
    end
  }
  class Coverage
  class MeetingRecord {
    agenda
    minutes
  }
  class Exercise {
    shared
  }
  class ExerciseVersion
  class TrainingPlan {
    totalDuration
  }
  class TimeSlot {
    title
    minutes
  }
  class TrainingAttendance {
    validated
  }
  class CallUp {
    status
  }
  Activity "1" --> "0..*" GeneralAttendance
  Activity --> "0..1" ExtraTeamGroup : group scope
  Turn "1" --> "0..*" Coverage
  MeetingRecord --> "1" Activity
  Exercise "1" *-- "1..*" ExerciseVersion
  TrainingPlan "1" *-- "1..*" TimeSlot
  TimeSlot --> "0..1" ExerciseVersion
  TrainingPlan --> "0..1" Activity : training activity
  TrainingAttendance --> "1" Activity
  CallUp --> "1" MatchCalendarEntry : published match
```
