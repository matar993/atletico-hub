# UC-001: Issue a seasonal membership card

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
systemBoundary app["Atletico Hub"]
  IssueCard("UC-001: Issue a seasonal membership card")
  CreateMemberEntry("UC-002: Create member-register entry if missing")
end
Admin -- IssueCard
Admin -- CreateMemberEntry
CreateMemberEntry ..> : extend IssueCard
```

## Goal

Register a member's paid card for one sports season and give it that season's progressive number.

## Actors

- A-001: Association administrator

## Preconditions

- The member has paid the selected card fee outside the application.
- The card is being issued for a sports season.

## Main flow

1. The administrator identifies the person and ensures a member-register entry exists, creating one through [UC-002: Maintain the member register](UC-002-maintain-member-register.md) if needed.
2. The administrator enters the card after payment and records its type and current sports season.
3. The system assigns the next progressive number for that season.
4. The system records the card as valid for that sports season and links it to the person's existing entry.

## Card types

- Ordinary: EUR 20.
- “Fuori di testa”: EUR 50.
- Athlete: EUR 50.

## Business rules

- A card is issued only after its fee has been paid.
- A minor cannot hold a membership card.
- Membership is recorded per sports season. A member can have no team role, and membership may change between seasons.
- A person can have no more than one membership card per sports season.
- When a new sports season opens, cards from the previous season are no longer valid. Opening a season does not issue a new card automatically.

## Constraints

- The application does not process or validate the payment.
- Payment happens outside this flow.
- Entering the card does not create a cash-ledger entry. The actual paid membership fee is recorded manually as central-cash income through [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md).
- The system does not reconcile card entries against cash-ledger entries or report missing or unmatched membership-fee receipts.

## Outcome

The member has a card recorded for the selected sports season, with its season-specific progressive number.
