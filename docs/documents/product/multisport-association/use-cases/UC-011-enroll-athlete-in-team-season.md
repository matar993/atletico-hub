# UC-011: Enroll an athlete in a team season

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor SquadManager("A-003: Signed-in user with squad-manager profile")
actor Coordinator("A-008: Sports-area manager")
actor Admin("A-001: Association administrator")
actor AreaMember("A-011: Sports-area member")
systemBoundary app["Atletico Hub"]
  EnrollAthlete("UC-011: Enroll an athlete in a team season")
  CheckEligibility("UC-010: Check eligibility for team assignment")
  EnsureTeamScopeAssociation("Ensure the account is associated with the team scope")
  RecordFederationRegistration("Record a federation registration")
  MarkSeasonalFeeFree("Record minor's seasonal fee as free")
  WaiveParentCard("Waive parent/tutor card requirement")
end
SquadManager -- EnrollAthlete
SquadManager -- MarkSeasonalFeeFree
SquadManager -- WaiveParentCard
Coordinator -- RecordFederationRegistration
Admin -- MarkSeasonalFeeFree
Admin -- WaiveParentCard
AreaMember -- MarkSeasonalFeeFree
AreaMember -- WaiveParentCard
EnrollAthlete ..> : include CheckEligibility
EnrollAthlete ..> : include EnsureTeamScopeAssociation
RecordFederationRegistration ..> : extend EnrollAthlete
MarkSeasonalFeeFree ..> : extend EnrollAthlete
WaiveParentCard ..> : extend CheckEligibility
```

## Goal

Add a participant to a team's roster for the association's current sports season, assign their combinable team roles, and record the participant's applicable federation registration. A system user does not need a current membership card to participate.

## Actors

- A-003: Signed-in application user with the `squad-manager` profile
- A-008: Sports-area manager
- A-001: Association administrator
- A-011: Sports-area member

## Main flow

1. The squad-manager assigned to the team selects a Person linked to an application account during the association's active sports season.
2. If a minor enrolling in a youth team has an unpaid seasonal fee, a squad-manager, association administrator, or sports-area member may mark it as free on a case-by-case basis. The system records the free status; recording a reason is optional. This decision is independent of the parent or tutor card requirement.
3. The system checks assignment eligibility, including youth-specific requirements, as described in [UC-010: Check eligibility for team assignment](UC-010-check-team-assignment-eligibility.md).
4. If the eligibility check succeeds, the system ensures the account has a `ScopeAssociation` with the team, creating one if needed.
5. The squad-manager adds a roster entry for the Person to the team's active-season roster.
6. The squad-manager assigns one or more applicable team roles, such as athlete, coach, or manager.
7. The squad-manager assigns team-scoped application permission profiles as described in [UC-007: Assign an application permission profile](UC-007-assign-permission-profile.md).
8. Where required, the sports-area manager checks the applicable federation-specific requirements and records or renews the person's registration for the association's active season, including its federation-specific cost.

## Youth-team requirements

- A minor participating in a youth team normally needs at least one parent or tutor with a “fuori di testa” membership card valid for the current sports season; a previous-season card does not qualify. A squad-manager, association administrator, or sports-area member may waive this requirement; recording a reason is optional. See [UC-010: Check eligibility for team assignment](UC-010-check-team-assignment-eligibility.md) and [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
- A youth-team minor's seasonal fee is paid unless a squad-manager, association administrator, or sports-area member records a case-by-case free status at enrollment. Recording a reason is optional.
- When a youth-team minor's seasonal fee is paid, the cash fund that receives it records the actual receipt through [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md), referencing the participant and sports season. A fee recorded as free creates no cash receipt.
- Whether a youth-team fee is paid or free is independent of the parent or tutor card requirement.
- The youth-team seasonal fee is separate from the parent's or tutor's membership-card fee.
- These eligibility requirements apply uniformly across sports and team roles.
- The parent or tutor card and seasonal-fee requirements in this section apply only to youth teams; minors on senior teams are not subject to these youth-specific requirements.
- Each sport defines its own youth age categories; their names and age ranges are TBD.
- The sports area centrally manages federation registrations for youth athletes across sports.
- Federation-registration records are maintained internally; integration with federation applications is not part of the current target.
- Federation-registration rules and costs are specific to the applicable federation.
- When a fund pays a federation-registration fee, it records the actual payment as an expense through [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md), referencing the registration.
- The roster supports adult and minor system users, whether or not they hold a current membership card; the parent or tutor card requirement may be waived.
- Minors may be enrolled in youth or senior teams. Youth-specific eligibility requirements apply as described in UC-010; a linked parent or tutor acts as a communication proxy for any team with an active rostered minor.

## Membership-card references

- A roster entry may reference the participant's own association card when one exists; this link is optional.
- Each roster entry references the participant's stable Person identity, not the application account. An active roster entry requires a linked application account.
- For a minor on a youth team, the roster entry links the parent or tutor card used to meet the eligibility requirement. When the requirement is waived, no parent or tutor card reference is required.
- If no parent or tutor exists, a squad-manager assumes responsibility for the minor and is linked to the minor's account as described in [UC-006: Authorize a minor's account](UC-006-authorize-minor-account.md).

## Role combinations

- A person can be an athlete, manager, and coach at the same time within the same team; adults have no additional role-specific eligibility requirements.
- Team roles and application permission profiles are separate; membership or team roles do not automatically grant application permissions.
- A participant can be enrolled in multiple team rosters during the same season. The squad-manager assigned to each destination team can enroll the participant without removing them from another team.
- Role changes update the active team-role assignments and retain a history of prior assignments.
- Deleting the participant's application account closes each active team-season roster enrollment but retains the roster entries and their histories.
- Only the squad-manager assigned to a team can enroll participants in its seasonal roster, assign team roles, and assign team-scoped application permission profiles through [UC-007: Assign an application permission profile](UC-007-assign-permission-profile.md).
- Invitation acceptance can associate a system account with a team scope without a membership card; seasonal roster enrollment and sports roles remain this use case's concern.
- A team-scope-associated account is not a seasonal roster participant until enrolled in that team's active-season roster.
- Every roster enrollment ensures that the account is associated with the team scope. A pre-existing `ScopeAssociation` is not required.
- When a participant leaves the active roster and has no other valid reason for team access, the assigned `squad-manager` or association administrator revokes the team `ScopeAssociation` unless the account still has an active team-scoped staff profile.
- Coach and manager roles assigned through the seasonal roster do not by themselves preserve a team `ScopeAssociation` after season closure; an active team-scoped staff profile is required.
- At season closure, team `ScopeAssociation` records expire unless the account has an active `squad-manager`, `fixture-editor`, or `training-attendance-staff` profile, as described in [UC-008: Manage the association-wide sports season](UC-008-sports-season-management.md). A new roster enrollment ensures an association for that participant in the next season.

## Open points

- The exact federation-specific registration amounts and requirements are TBD.
