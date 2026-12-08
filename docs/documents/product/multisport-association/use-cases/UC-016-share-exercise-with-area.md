# UC-016: Share an exercise with an area

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Coach("A-006: Coach")
systemBoundary app["Atletico Hub"]
  ShareExercise("UC-016: Share an exercise with an area (author only)")
  ReuseExercise("Reuse an area-shared exercise")
  CopyExercise("Copy and edit an exercise in own library")
  ProposeChange("Submit a change as a pull request")
  EditSharedExercise("Edit shared original (author only)")
  IntegrateChange("Integrate a proposed change (author only)")
  CreateVersion("Publish new version for new uses; existing plans retain theirs")
  RemoveExercise("Remove from area library (author only; existing uses retained)")
end
Coach -- ShareExercise
Coach -- ReuseExercise
Coach -- CopyExercise
Coach -- ProposeChange
Coach -- EditSharedExercise
Coach -- IntegrateChange
Coach -- RemoveExercise
CopyExercise ..> : extend ReuseExercise
ProposeChange ..> : extend ShareExercise
EditSharedExercise ..> : extend ShareExercise
IntegrateChange ..> : extend ProposeChange
RemoveExercise ..> : extend ShareExercise
EditSharedExercise ..> : include CreateVersion
IntegrateChange ..> : include CreateVersion
```

## Goal

Make a coach's exercise PDF reusable by teams in the same sports area.

## Actors

- A-006: Coach

## Main flow

1. A coach adds a PDF describing an exercise to the exercise library in their own format and style.
2. The coach who added the exercise publishes it to the sports-area library.
3. A coach from another team in that area can select the exercise for a training-plan slot.
4. The coach can copy the shared exercise into their own library and edit the copy; the shared original remains unchanged.

## Constraints

- The application does not impose a common PDF template or style.
- Only the coach who added an exercise can publish it to the sports-area library.
- Only the coach who published an exercise can delete it from the sports-area library.
- Area-level sharing makes the exercise reusable across teams in that area.
- Coaches from other teams cannot edit the shared original.
- Other coaches can submit proposed changes to the shared original as a pull request; only its author can integrate them.
- An edit or integrated proposal creates a new version. Training plans keep the version they selected; new plans use the latest version.
- Removing an exercise from the area library prevents new uses but preserves it in existing training plans.
