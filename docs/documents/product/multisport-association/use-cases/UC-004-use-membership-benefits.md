# UC-004: Use membership benefits

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Member("A-002: Member")
systemBoundary app["Atletico Hub"]
  UseBenefits("UC-004: Use membership benefits")
  CheckBarEligibility("Check current-season membership at the association bar")
end
Member -- UseBenefits
Member -- CheckBarEligibility
CheckBarEligibility ..> : extend UseBenefits
```

## Goal

Use the benefits associated with a current-season association membership card.

## Actors

- A-002: Member

## Preconditions

- The member holds a current-season card issued through [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).

## Main flow

1. The member holds a current membership card for the sports season.
2. The member uses the card to participate in plenary assemblies or non-sporting association activities.

## Association-bar check

1. At the association bar, the member scans its QR code with the app.
2. The app checks whether the member has a card valid for the current sports season and displays the eligibility result.

## Constraints

- Benefits depend on having a card valid for the current sports season; a previous-season card is not valid after the new season opens. See [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
- The in-app eligibility check applies only to the association bar; no app check is defined for assemblies or other non-sporting activities.
- Membership is recorded independently from team participation.
