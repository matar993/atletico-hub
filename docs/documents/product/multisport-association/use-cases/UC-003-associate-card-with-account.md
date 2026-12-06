# UC-003: Associate a card with an account

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor User("A-003: Signed-in application user")
systemBoundary app["Atletico Hub"]
  AssociateCard("UC-003: Associate a card with an account")
  FindCard("Find a card by sports season and progressive number")
end
User -- AssociateCard
AssociateCard ..> : include FindCard
```

## Goal

Let a user link a card already entered by the association to their application account, so the app recognizes their current-season membership.

## Actors

- A-003: Signed-in application user

## Preconditions

- The association administrator has already entered the card through [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).

## Main flow

1. The user signs in to their application account.
2. The user opens the profile's membership-card association flow.
3. The user enters the sports season and progressive number printed on their card.
4. The system finds the corresponding card already in the association's register.
5. The system associates the card with the Person linked to the user's account.
6. If the card is for the current sports season, the system marks the account as currently registered as a member and stops showing the reminder to obtain a card.

## Alternative flow

- If the season and number do not identify a card, the system displays “Card not found,” leaves the account and membership status unchanged, and allows the user to retry.
- A user without an associated current-season card can still sign in and use the account. Payment and card entry are handled through [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
- The system marks that account as not currently registered as a member and reminds the user to obtain a current-season card.
- The user can return to their profile and associate the card later.
- If the card is from a previous season, the system does not associate it with the account. The card remains in the member-register history; the account remains active, is marked as not currently registered, and shows the reminder.
- If the card is already associated with an account, the system does not change the association and directs the user to contact the association administrator. It does not reveal the account identity; this conflict indicates an administrative error.

## Constraints

- Once a card is associated for a sports season, the association operation cannot be repeated for that card and season.
