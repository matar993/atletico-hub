# UC-015: Prepare a training plan

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Coach("A-006: Coach")
systemBoundary app["Atletico Hub"]
  PrepareTrainingPlan("UC-015: Prepare a training plan")
  DefinePlanSlots("Divide the training plan into titled time slots")
  ManageExerciseLibrary("Manage the exercise library")
  AttachExercise("Attach an exercise to a training-plan slot")
  ShareExercise("UC-016: Share an exercise with an area")
  LinkCalendarActivity("Link the training plan to a team calendar activity")
end
Coach -- PrepareTrainingPlan
Coach -- DefinePlanSlots
Coach -- ManageExerciseLibrary
Coach -- AttachExercise
Coach -- ShareExercise
Coach -- LinkCalendarActivity
PrepareTrainingPlan ..> : include DefinePlanSlots
AttachExercise ..> : extend PrepareTrainingPlan
ShareExercise ..> : extend ManageExerciseLibrary
LinkCalendarActivity ..> : extend PrepareTrainingPlan
```

## Goal

Build a team training plan with a defined total duration, split it into titled time slots, and optionally attach exercises from the library.

## Actors

- A-006: Coach

## Main flow

1. The coach creates a training plan for the team and enters its total duration, for example two hours.
2. The coach divides the training plan into time slots.
3. For each slot, the coach enters a title and duration in minutes.
4. For each slot, the coach may enter a description.
5. For each slot, the coach may attach an exercise already in the library.
6. The coach may link the training plan to a training activity on the team's calendar.

## Constraints

- The sum of the slot durations must equal the training plan's total duration.

## Exercise library

- The coach can add an exercise as a PDF describing the exercise.
- Each coach can keep their own document format and style; no common template is required.
- The coach who added an exercise can publish it to the sports area, making it reusable beyond its originating team.
- Coaches from other teams can reuse an area-shared exercise or copy it into their own library and edit the copy; they cannot edit the shared original.
- Only the coach who published the shared original can delete it from the area library.
- Other coaches can propose changes to the shared original as a pull request; only its author can integrate the proposal.
- An edit or integrated proposal creates a new version. Training plans keep the version they selected; new plans use the latest version.
- Removing an exercise from the area library prevents new uses but preserves it in existing training plans.

## Alternative flow

- The training plan can exist and be edited without a calendar event. The plan itself does not own attendance records.
