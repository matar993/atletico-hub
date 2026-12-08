# UC-012: Consult association and team calendars

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor User("A-003: Signed-in application user")
systemBoundary app["Atletico Hub"]
  ConsultCalendars("UC-012: Consult association and team calendars")
  FilterCalendar("Filter calendar activities")
  SelectCalendarView("Select a calendar view")
  ApplyCalendarVisibility("Apply calendar scope visibility rules")
end
User -- ConsultCalendars
User -- FilterCalendar
User -- SelectCalendarView
FilterCalendar ..> : extend ConsultCalendars
SelectCalendarView ..> : extend ConsultCalendars
ConsultCalendars ..> : include ApplyCalendarVisibility
```

## Goal

Find sporting and non-sporting activities in the association calendar or in a specific team's calendar.

## Actors

- A-003: Signed-in application user

## Main flow

1. The user opens the general association calendar.
2. The system shows activities aggregated from teams, sports areas, extra-team groups, and the association.
3. The user may combine filters for sport or area, team, activity type, date range, and competition.
4. The user may view activities by day, week, month, sports season, or in a list.
5. The user may open a team's calendar to see that team's activities.
6. The user reviews calendar activities such as matches, training, assemblies, meetings, events, and parties.

## Visibility rules

- Association-wide, area-organized, and extra-team group events follow the calendar year.
- Team activities follow the sports season.
- Activities retain their actual dates. Team activities are associated with the applicable sports-season record; other listed scopes use the calendar year.
- Stacce turns and their attendance records appear only in the assigned team's calendar, not in the general calendar.
- Accounts with an active `ScopeAssociation` to an activity's owning scope see its private events. Public events appear in the general calendar and are visible to signed-in users across scopes.
- Team-scope association determines access to the team's calendar and private events; seasonal roster enrollment is separate and determines sports roles and participation.
- A parent or tutor linked to a minor receives team call-up communications as described in [UC-006](UC-006-authorize-minor-account.md), but does not inherit calendar visibility through that communication proxy.
- Training activities can be private. Assemblies and parties can start private and later become public; matches are public. The same visibility model applies to team, area, and association events.
- Only the squad-manager for a team, the area manager for an area, the assigned coordinator for an extra-team group, or an association administrator for association-wide activities can create or manage event visibility, including making an event public.

## Open points

- Event-detail fields are TBD.
