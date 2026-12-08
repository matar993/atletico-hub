# Training plans

Product analysis of the exercise library and team training plans.

## Exercise library

- Coaches can add PDF files describing exercises to the library.
- Coaches may use their own document format and style; the application does not require a shared template.
- The coach who added an exercise can share and delete it at sports-area level, edit the shared original, and integrate proposed changes from other coaches. Those coaches can reuse it, copy it into their own library, or submit a pull request with changes. Edits create new versions; existing training plans keep their selected version, and removing an exercise from the area library prevents new uses without affecting existing plans.

## Training plans

- The application allows a team to create a training plan with a total duration, such as two hours.
- The total duration is divided into time slots; the coach enters each slot's duration in minutes, and the slot durations must sum to the plan total.
- Each slot has a title, an optional description, and may include an exercise from the library.
- A training plan can exist and be edited without a calendar event, or it can link to a calendar activity of kind training.
- Attendance belongs to the scheduled calendar activity, not the optional training plan; see [UC-017: Record training attendance](use-cases/UC-017-record-training-attendance.md).
- Each team has a dedicated training area.

Access and editing permissions for area-shared exercises remain TBD.

## Sources

- User-defined training requirements recorded in the project conversation.
- Existing training analysis in [Activities and participation](activities-and-participation.md).
