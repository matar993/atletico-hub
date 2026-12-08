# UC-010: Check eligibility for team assignment

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor SquadManager("A-003: Signed-in user with squad-manager profile")
actor Admin("A-001: Association administrator")
actor AreaMember("A-011: Sports-area member")
systemBoundary app["Atletico Hub"]
  CheckEligibility("UC-010: Check eligibility for team assignment")
  CheckYouthRequirements("Check youth-specific requirements")
  WaiveParentCard("Waive parent/tutor card requirement")
  MarkSeasonalFeeFree("Record minor's seasonal fee as free")
end
SquadManager -- CheckEligibility
SquadManager -- WaiveParentCard
SquadManager -- MarkSeasonalFeeFree
Admin -- WaiveParentCard
Admin -- MarkSeasonalFeeFree
AreaMember -- WaiveParentCard
AreaMember -- MarkSeasonalFeeFree
CheckYouthRequirements ..> : extend CheckEligibility
WaiveParentCard ..> : extend CheckYouthRequirements
MarkSeasonalFeeFree ..> : extend CheckYouthRequirements
```

## Goal

Confirm that a person can be assigned to a team roster, including system users without a current membership card, while enforcing youth-specific requirements.

## Actors

- A-003: Signed-in application user with the `squad-manager` profile
- A-001: Association administrator
- A-011: Sports-area member

## Main flow

1. The squad-manager assigned to the team starts assigning a person to that team.
2. Before confirming the assignment, the system checks the applicable eligibility requirements.
3. An adult system user may be assigned without a current-season membership card or additional adult-specific eligibility requirements.
4. If the minor is being assigned to a youth team, the system checks that the seasonal fee is paid or has an authorized free status and, by default, that at least one parent or tutor has a current-season “fuori di testa” card.
5. If no parent or tutor exists, the squad-manager assumes responsibility for the minor and is linked to the minor's account as described in [UC-006: Authorize a minor's account](UC-006-authorize-minor-account.md).
6. For a youth-team assignment, the system allows the assignment to proceed after the fee is paid or marked free and the parent or tutor card is verified or its requirement is waived. A minor assigned to a senior team is not subject to these youth-specific requirements.

## Alternative flow

- At youth-team enrollment, a squad-manager, association administrator, or sports-area member may mark the minor's seasonal fee as free on a case-by-case basis. The system records the free status; recording a reason is optional. This decision is independent of the parent or tutor card requirement.
- If the parent or tutor card is missing for a minor assigned to a youth team, a squad-manager, association administrator, or sports-area member may waive that requirement; recording a reason is optional.
- If a youth-specific eligibility requirement remains unmet, the system identifies it and explains how to satisfy it. Waiving the parent or tutor card does not mark the seasonal fee as free.
- If the eligibility service is unavailable, the system displays a separate technical error, does not complete the assignment, and allows the user to retry.

## Constraints

- Assignment eligibility is checked by the API; the web app does not act as the eligibility authority.
- Only the `squad-manager` assigned to a team can assign a person to that team.
- A parent or tutor's current-season card is normally required for a minor on a youth team, but a squad-manager, association administrator, or sports-area member may waive that requirement; recording a reason is optional.
- A minor's seasonal fee on a youth team must be paid unless a squad-manager, association administrator, or sports-area member records a case-by-case free status at enrollment. This decision is independent of the parent or tutor card requirement.
- Minors assigned to senior teams are not subject to the youth-specific parent or tutor card and seasonal-fee requirements.
- A system user does not need a current membership card to join a team or sports area.
- A minor cannot hold a membership card. A previous-season parent or tutor card does not qualify. See [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
