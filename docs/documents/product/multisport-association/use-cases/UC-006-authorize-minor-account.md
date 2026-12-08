# UC-006: Authorize a minor's account

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Tutor("A-004: Parent or tutor")
actor Admin("A-001: Association administrator")
actor SquadManager("A-003: Signed-in user with squad-manager profile")
actor AreaMember("A-011: Sports-area member")
systemBoundary app["Atletico Hub"]
  AuthorizeMinor("UC-006: Authorize a minor's account")
  RecordAuthorization("Record responsible-adult authorization")
  CreateLinkedAccounts("Create minor and responsible-adult accounts if needed")
  AssumeResponsibility("Assume responsibility when no parent or tutor exists")
  WaiveParentCard("Waive parent/tutor card requirement")
  IssueCard("UC-001: Issue a seasonal membership card")
end
Tutor -- AuthorizeMinor
Admin -- AuthorizeMinor
Tutor -- RecordAuthorization
Admin -- RecordAuthorization
Admin -- CreateLinkedAccounts
Admin -- IssueCard
SquadManager -- RecordAuthorization
SquadManager -- AssumeResponsibility
Admin -- WaiveParentCard
SquadManager -- WaiveParentCard
AreaMember -- WaiveParentCard
AuthorizeMinor ..> : include RecordAuthorization
AuthorizeMinor ..> : include CreateLinkedAccounts
AssumeResponsibility ..> : extend AuthorizeMinor
WaiveParentCard ..> : extend AuthorizeMinor
IssueCard ..> : extend AuthorizeMinor
```

## Goal

Allow a minor to use team athlete functions while linking the account to a responsible adult and keeping administrative permissions unavailable to the minor.

## Actors

- A-004: Parent or tutor
- A-001: Association administrator
- A-003: Signed-in user with the `squad-manager` profile
- A-011: Sports-area member

## Preconditions

- The minor participates in a team.
- The minor's account must link to a responsible adult: a parent or tutor when available, or a squad-manager who assumes responsibility when no parent or tutor exists.
- For a minor on a youth team, a current-season parent or tutor “fuori di testa” card is normally required; the requirement may be waived. A previous-season card does not qualify. See [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
- Before youth-team enrollment, the minor's seasonal fee must be paid or recorded as free under [UC-011: Enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md), independently of the parent or tutor card requirement.

## Main flow

1. The responsible adult submits the minor's registration form; the parent or tutor pays the current-season “fuori di testa” card fee when applicable.
2. The administrator records the parent or tutor's paid card when it is used to meet the requirement, as described in [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md).
3. The administrator records the authorization provided by the parent or tutor, or by the squad-manager who assumes responsibility.
4. The People context creates or reuses Person identities for the minor and responsible adult. Identity creates the minor's account linked to the minor's Person and links it to the responsible adult's account. If needed, Identity creates the responsible adult's account linked to that adult's Person.
5. After team-season eligibility and enrollment requirements are met, the minor can use the team's athlete functions without administrative permissions.

## Alternative flows

- If no parent or tutor exists, a squad-manager assumes responsibility for the minor and is linked to the minor's account. For a youth-team minor, the parent or tutor card requirement is waived.
- If a parent or tutor cannot provide a current card for a youth-team minor, a squad-manager, association administrator, or sports-area member may waive the requirement. Recording a reason is optional.

## Constraints

- The minor must always be linked to a responsible adult.
- The responsible adult must renew the authorization each sports season.
- While the minor has an active team-season roster entry, a linked parent or tutor account acts as a communication proxy for the minor's team, whether it is a youth or senior team: it receives call-up notifications and team mailing-list email without a team `ScopeAssociation`. This does not grant access to the team's private calendar or Stacce; team email still requires the adult's own current-season membership card.
- Before youth-team enrollment, the minor's seasonal fee must be paid or recorded as free under [UC-011: Enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md); this decision is independent of the parent or tutor card requirement.
