# Activities and participation

## Activities and calendars

The association provides a shared calendar of sporting and non-sporting activities. An activity may belong to:

- a team;
- a sports area;
- an extra-team group; or
- the association itself.

Each team has a calendar of its own activities. The general calendar aggregates activities across teams, areas, groups, and the association. Users can combine filters for sport or area, team, activity type, date range, and competition. Calendars can be viewed by day, week, month, sports season, or as a list. Activity kinds include matches, training, assemblies, meetings, events, and parties. Sports areas often organize parties for their area. Match and scheduled training activities are calendar events. The system automatically creates draft match events from fixture data using an operator-configured source-team mapping; unmapped fixtures create unassigned drafts for review. An association administrator confirms new fixture drafts and pending changes before publication or update in the team's calendar. Separate jobs import results; matching and conflicts follow [UC-020: Maintain match events and results](use-cases/UC-020-maintain-match-events-and-results.md), and manually corrected fields take precedence over later imports.

Association-wide, area-organized, and extra-team group events follow the calendar year, not a team's sports season. Each activity retains its actual dates; team activities are associated with the applicable sports-season record, while these other scopes use the calendar year.

Calendar visibility follows the activity's owner scope: accounts associated with the owning scope see its private events, while public events appear in the general calendar. Scope managers control event visibility; see [UC-012: Consult association and team calendars](use-cases/UC-012-consult-calendars.md).

For required event fields and cancellation behavior, see [UC-013: Create a non-match activity](use-cases/UC-013-create-calendar-activity.md).

Extra-team groups coordinate users around a specific topic outside team structures. They have no teams, training plans, sports roster, or federation registrations; members may or may not belong to the association or have member-register entries. Association administrators create, edit, and archive groups and assign one or more coordinators; coordinators maintain the member list and manage events in the group's scope. See [UC-014: Manage extra-team groups](use-cases/UC-014-manage-extra-team-groups.md).

### Stacce duty turns

Stacce are weekly duty turns assigned to non-youth teams. Youth teams are excluded from the schedule. The association administrator creates the schedule and assigns turns at the start of the season. A turn may be reassigned to another eligible team before it starts; the new assignment starts with no attendance, and prior attendance is not transferred. During the turn, any account associated with the assigned team may request coverage directly, or an area member or administrator may request it for them; the application records the covering team and attendance without changing the weekly assignment. Squad-managers and area members can change end dates within their respective scopes. See [UC-021: Manage Stacce turns](use-cases/UC-021-manage-stacce-turns.md) for role permissions. The assigned team manages its attendance calendar for that turn. The turn and its attendance records appear only in that team's calendar, not in the general calendar.

Training plans and exercise-library requirements are described in [Training plans](training.md).

## Participation

Participation records follow the type of activity:

- Matches use call-ups for selected team participants. Each team must create a call-up list for every match event. The coach or an authorized user with the `squad-manager` profile can create and publish it; the list can be changed until the match starts, and publication or any later change notifies all active accounts with an active team `ScopeAssociation` and parents or tutors linked to active rostered minors on youth teams. A guardian's communication proxy does not grant calendar or Stacce access. No change history is retained; see [UC-019: Create match call-ups](use-cases/UC-019-create-match-call-ups.md).
- Training and general activities use attendance records. Training attendance belongs to the calendar activity occurrence; the training plan is optional and does not own attendance. See [UC-017: Record training attendance](use-cases/UC-017-record-training-attendance.md).
- General-activity attendance records can indicate presence or absence; an absence reason is optional.
- General event attendance does not create a match call-up.
- All participants can self-report presence or absence. For team activities, the assigned `squad-manager`, coach, or manager can record it for participants; other scopes use their responsible scope manager. All scope members can view records, and validation is not required.
- A federation-registered participant cannot appear in more than one match call-up on the same day for the same federation, whether their role is athlete, coach, or manager.

For each team training activity, each rostered athlete with the `training-attendance-participant` profile independently records attendance or absence and may provide a reason. A coach or manager with the team-scoped `training-attendance-staff` profile, or a user with the `squad-manager` profile, validates the attendance list; see [UC-017: Record training attendance](use-cases/UC-017-record-training-attendance.md) for validation and subsequent edits. Team-scope association alone does not grant training attendance access; the athlete must be rostered and have the participant profile.

For youth teams, a coach or manager with the team-scoped `training-attendance-staff` profile, or a user with the `squad-manager` profile, decides and configures self-reporting for each rostered player. Staff must record or verify each rostered player's attendance or absence at every training activity, including when a player has self-reported. The age and readiness criteria for enabling self-reporting remain TBD. Athletes can view all team training attendance records; coaches and managers with the team-scoped `training-attendance-staff` profile, and users with the `squad-manager` profile, can also view team attendance and statistics. See [UC-017: Record training attendance](use-cases/UC-017-record-training-attendance.md).

Coaches and managers with the team-scoped `training-attendance-staff` profile, and users with the `squad-manager` profile, can view statistics by player and team for attendance, absences, and reasons given. Statistics support monthly, quarterly, annual, and custom periods; quarterly and annual periods follow the sports season.

For match call-ups, reports provide each player's call-up total and the percentage of team match events for which they were called up. Reports support monthly, quarterly, annual, or custom periods following the sports season. The figures inform the coach, who decides the list; no rotation priority is prescribed. See [UC-019: Create match call-ups](use-cases/UC-019-create-match-call-ups.md).

Application permission profiles for training attendance are defined in [UC-017: Record training attendance](use-cases/UC-017-record-training-attendance.md).

## Assemblies and meetings

Assemblies and meetings remain informal processes. Their calendar entries follow [UC-013](use-cases/UC-013-create-calendar-activity.md); all meeting participants can create and edit the agenda, participant list, and minutes. The application notifies all participants when a meeting is created, changed, has minutes added or updated, or is cancelled. See [UC-024: Record an assembly or meeting](use-cases/UC-024-record-assembly-or-meeting.md).
