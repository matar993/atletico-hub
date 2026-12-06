# UC-019: Create match call-ups

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor SquadManager("A-003: Signed-in user with squad-manager profile")
actor Coach("A-006: Coach")
systemBoundary app["Atletico Hub"]
  CreateCallUps("UC-019: Create match call-ups")
  ConfirmCallUp("Confirm and publish the call-up")
  ModifyCallUp("Add or remove players before match start")
  NotifyScopeAccounts("Notify active accounts associated with the team scope")
  ViewCallUpStatistics("View player call-up totals and frequency")
end
SquadManager -- CreateCallUps
SquadManager -- ConfirmCallUp
SquadManager -- ModifyCallUp
Coach -- CreateCallUps
Coach -- ConfirmCallUp
Coach -- ModifyCallUp
SquadManager -- ViewCallUpStatistics
Coach -- ViewCallUpStatistics
CreateCallUps ..> : include ConfirmCallUp
ConfirmCallUp ..> : include NotifyScopeAccounts
ModifyCallUp ..> : extend CreateCallUps
ModifyCallUp ..> : include NotifyScopeAccounts
```

## Goal

Record each team's selected players for a specific match event and provide call-up statistics to inform the coach's selection decisions.

## Actors

- A-003: Signed-in user with the `squad-manager` profile
- A-006: Coach

## Preconditions

- A match event exists on the team calendar.
- Each selected player has an athlete role in that team's active-season roster.
- The user is signed in to the application.

## Authorization

- The team's coach may create, confirm, and publish its call-up list.
- Another signed-in user may create, confirm, and publish it only with the `squad-manager` application profile assigned for that team.
- The `squad-manager` profile is an application permission, not an actor or team role.

## Main flow

1. The coach or authorized user opens the team's match event.
2. The user creates a call-up list for that match by selecting players from the team.
3. The coach or authorized user confirms and publishes the call-up.
4. The system notifies all active accounts with a team `ScopeAssociation` when the call-up is published. It also notifies the linked parents or tutors of active rostered minors on youth teams.
5. If a player has a last-minute absence, the coach or authorized user may add or remove players until the match starts; the system sends the same notifications after each change.
6. The team views each player's call-up total and frequency for a selected reporting period.
7. The coach reviews the statistics when making call-up decisions.

## Constraints

- Each team must create a call-up list for every match event.
- Only players enrolled as athletes in that team's active-season roster can be called up.
- Only the team's coach or a user authorized by the assigned `squad-manager` profile may create, confirm, publish, or modify call-ups.
- The published call-up may be modified until the match starts; after the match starts, the player list is locked.
- The system does not retain a history of changes to the call-up.
- Publishing the call-up and each later change notify active accounts with an active team `ScopeAssociation`, whether or not each account holder is in the seasonal roster.
- Parents or tutors linked to active rostered minors on youth teams receive call-up notifications through the communication proxy in [UC-006](UC-006-authorize-minor-account.md); they do not need a team `ScopeAssociation`.

## Statistics

- Total call-ups count the match events whose call-up list includes the player.
- Call-up frequency is the percentage of team match events in the selected period whose call-up list includes the player: the player's call-up total divided by all team match events in the period, multiplied by 100.
- Reports support monthly, quarterly, annual, or custom periods, following the sports season.

Call-up totals and frequency are informational. The coach determines each call-up list; the product prescribes no priority or equalization rule.
