# UC-013: Create a non-match activity

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor Manager("A-003: Signed-in user with squad-manager profile")
actor Coordinator("A-008: Sports-area manager")
actor GroupCoordinator("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  CreateActivity("UC-013: Create a non-match activity")
  CreateTeamActivity("Create a team activity")
  CreateAreaActivity("Create a sports-area activity")
  CreateGroupActivity("Create an extra-team group activity")
  CreateAssociationActivity("Create an association-wide activity")
end
Manager -- CreateTeamActivity
Coordinator -- CreateAreaActivity
GroupCoordinator -- CreateGroupActivity
Admin -- CreateAssociationActivity
CreateTeamActivity --|> CreateActivity
CreateAreaActivity --|> CreateActivity
CreateGroupActivity --|> CreateActivity
CreateAssociationActivity --|> CreateActivity
```

## Goal

Schedule a sporting or non-sporting activity under the team, sports area, extra-team group, or association responsible for it.

## Actors

- A-001: Association administrator
- A-003: Signed-in application user with the `squad-manager` profile
- A-008: Sports-area manager
- A-012: Extra-team group coordinator assigned to the activity's group

## Main flow

1. The manager selects the activity's scope: team, sports area, extra-team group, or association.
2. If the activity belongs to an extra-team group, its assigned coordinator creates it from the group's context, which automatically sets the group as its scope.
3. The manager creates a calendar activity, such as training, an assembly, a meeting, an event, or a party.
4. The manager sets or changes the activity's visibility according to [UC-012: Consult association and team calendars](UC-012-consult-calendars.md).
5. The activity appears in its scope's calendar and, when public, in the general calendar aggregation.
6. If the activity is organized by an area, the association, or an extra-team group, it follows the calendar year; if it is a team activity, it follows the team's sports season.

## Constraints

- The squad-manager manages team activities; the area manager manages area activities; assigned group coordinators manage extra-team group activities; association administrators manage association-wide activities and the groups themselves.
- The association administrator assigns one or more coordinators to each extra-team group; those coordinators manage the group's activities.
- Only the squad-manager, area manager, group coordinator, or association administrator for their respective scope can create or manage private activities and change their visibility to public.
- Required event fields are title, activity type, start and end date and time, and location.
- When a scope manager cancels an event, the system notifies registered participants and marks the event as cancelled. A cancelled event leaves the calendars but stays in the history with its attendance records, meeting records, and links from training plans, announcements, and social posts.
- Attendance statistics exclude cancelled events.
- Match events are owned by the competition-data flow in [UC-020: Maintain match events and results](UC-020-maintain-match-events-and-results.md); the calendar shows a projection of the published match event.
- New imported or manually created match-event drafts are published to the team's calendar only after an association administrator confirms them. Changes to an existing published event do not affect its calendar data until confirmed; see [UC-020: Maintain match events and results](UC-020-maintain-match-events-and-results.md).
- A training plan can exist without a calendar event; see [UC-015: Prepare a training plan](UC-015-prepare-training-session.md).
- For a scheduled training activity, the activity is the calendar occurrence; its optional training plan is maintained separately through [UC-015: Prepare a training plan](UC-015-prepare-training-session.md).
