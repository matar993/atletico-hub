# UC-025: View the authenticated Home

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor User("A-003: Signed-in application user")
systemBoundary app["Atletico Hub"]
  ViewHome("UC-025: View the authenticated Home")
end
User -- ViewHome
```

## Goal

Give a signed-in user a personalized overview of sports and association activity relevant to their account or team.

## Actors

- A-003: Signed-in application user

## Main flow

1. The user opens the authenticated Home.
2. The Home shows the multi-sport consultation experience, including upcoming matches, recent results, team and fixture summaries, team performance, and standings.
3. The user filters sports information by sport, team, or free text.
4. The user opens a match center or recent result, follows source links, or views local weather where available.
5. The Home shows information scoped to the user's account or team, including relevant call-ups, attendance, and personal information.
6. The user follows a link to the relevant section to manage or review details.

## Constraints

- The Home is for consultation; changes to schedules, results, standings, and call-ups belong in authorized management areas.
- The target Home replaces the current public DashboardAtletico surface.
- The Home does not treat the public dashboard itself as an authenticated user experience.
- The current Home overview specification includes a notifications panel.

## Open points

- The exact panels and user-specific personalization are TBD.
- Which service provides each panel and how its data is combined are TBD.
- The source and behavior of notifications are TBD.
- The current Home specification and page contain sample content rather than real API data.
