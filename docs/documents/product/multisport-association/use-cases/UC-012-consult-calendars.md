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

- Association-wide and area-organized events follow the calendar year.
- Team activities follow the sports season.
- Stacce turns and their attendance records appear only in the assigned team's calendar, not in the general calendar.
- Members see all events belonging to their team, area, extra-team group, or association scope, including private events.
- Private events are visible only to members of their owning scope. Public events appear in the general calendar and are visible to signed-in users across scopes.
- Training activities can be private. Assemblies and parties can start private and later become public; matches are public. The same visibility model applies to team, area, and association events.
- Only the squad-manager for a team, the area manager for an area, the assigned coordinator for an extra-team group, or an association administrator for association-wide activities can create or manage event visibility, including making an event public.

## Open points

- Event-detail fields are TBD.
