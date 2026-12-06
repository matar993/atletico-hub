# UC-015: Prepare a training session

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Coach("A-006: Coach")
systemBoundary app["Atletico Hub"]
  PrepareSession("UC-015: Prepare a training session")
  DefineSessionSlots("Divide the session into titled time slots")
  ManageExerciseLibrary("Manage the exercise library")
  AttachExercise("Attach an exercise to a session slot")
  ShareExercise("UC-016: Share an exercise with an area")
  LinkCalendarActivity("Link the session to a team calendar activity")
end
Coach -- PrepareSession
Coach -- DefineSessionSlots
Coach -- ManageExerciseLibrary
Coach -- AttachExercise
Coach -- ShareExercise
Coach -- LinkCalendarActivity
PrepareSession ..> : include DefineSessionSlots
AttachExercise ..> : extend PrepareSession
ShareExercise ..> : extend ManageExerciseLibrary
LinkCalendarActivity ..> : extend PrepareSession
```

## Goal

Build a team training session with a defined total duration, split it into titled time slots, and optionally attach exercises from the library.

## Actors

- A-006: Coach

## Main flow

1. The coach creates a session for the team and enters its total duration, for example two hours.
2. The coach divides the session into time slots.
3. For each slot, the coach enters a title and duration in minutes.
4. For each slot, the coach may enter a description.
5. For each slot, the coach may attach an exercise already in the library.
6. The coach may link the session to a training activity on the team's calendar.

## Constraints

- The sum of the slot durations must equal the session's total duration.

## Exercise library

- The coach can add an exercise as a PDF describing the exercise.
- Each coach can keep their own document format and style; no common template is required.
- The coach who added an exercise can publish it to the sports area, making it reusable beyond its originating team.
- Coaches from other teams can reuse an area-shared exercise or copy it into their own library and edit the copy; they cannot edit the shared original.
- Only the coach who published the shared original can delete it from the area library.
- Other coaches can propose changes to the shared original as a pull request; only its author can integrate the proposal.
- An edit or integrated proposal creates a new version. Sessions keep the version they selected; new sessions use the latest version.
- Removing an exercise from the area library prevents new uses but preserves it in existing sessions.

## Alternative flow

- The session can exist and be edited without a calendar event.
