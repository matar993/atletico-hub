# UC-005: Invite a person to create an account

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor SquadManager("A-003: Signed-in application user")
actor Member("A-002: Member invited to create an account")
actor AreaManager("A-008: Sports-area manager")
actor NonMemberAdult("A-010: Adult who is not a member")
actor GroupCoordinator("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  InvitePerson("UC-005: Invite a person to create an account")
  GenerateInvitation("Generate a single-use invitation link")
  AcceptInvitation("Accept an invitation")
  CreateAccount("Create a system account")
  ResolvePerson("Link an existing Person or create a new Person")
  AssociateInvitationScope("Associate the account with the invitation scope")
  RevokeOrReplaceInvitation("Revoke or replace an invitation")
  RevokeTeamScopeAssociation("Revoke a team scope association")
  RevokeAreaScopeAssociation("Revoke an area scope association")
  RevokeGroupScopeAssociation("Revoke an extra-team group scope association")
end
Admin -- InvitePerson
SquadManager -- InvitePerson
AreaManager -- InvitePerson
GroupCoordinator -- InvitePerson
Member -- AcceptInvitation
NonMemberAdult -- AcceptInvitation
Admin -- RevokeOrReplaceInvitation
SquadManager -- RevokeOrReplaceInvitation
AreaManager -- RevokeOrReplaceInvitation
Admin -- RevokeTeamScopeAssociation
SquadManager -- RevokeTeamScopeAssociation
AreaManager -- RevokeAreaScopeAssociation
GroupCoordinator -- RevokeGroupScopeAssociation
InvitePerson ..> : include GenerateInvitation
AcceptInvitation ..> : extend InvitePerson
AcceptInvitation ..> : include CreateAccount
CreateAccount ..> : include ResolvePerson
AssociateInvitationScope ..> : extend AcceptInvitation
RevokeOrReplaceInvitation ..> : extend InvitePerson
```

## Goal

Allow an association administrator or a scope manager to invite a person to create a system account, optionally associating them with a team, sports area, or extra-team group, and manage the resulting scope association.

## Actors

Inviters:

- A-001: Association administrator
- A-003: Signed-in application user with the `squad-manager` profile
- A-008: Sports-area manager
- A-012: Extra-team group coordinator

Invitees:

- A-002: Member invited to create an account
- A-010: Adult who is not a member, invited to create an account

## Main flow

1. An association administrator, sports-area manager, user with the `squad-manager` profile, or group coordinator selects an existing Person by stable identity if known, or identifies an invitee who has no Person record yet.
2. The inviter selects an area, team, or extra-team group scope when inviting on behalf of a scope; the invitation carries that scope as context.
3. The inviter shares the invitation link with the person.
4. The person accepts the invitation and creates a system account. If the invitation references an existing Person identity, the account links to it; otherwise, the People context creates a Person identity and links the account to it.
5. If the invitation carries a team, area, or extra-team group scope, the system creates a `ScopeAssociation` linking the account to that scope on acceptance. For a group invitation, the account is also added to the group's member list.
6. When the person is added to a team or area, an authorized administrator or scope manager can create or reuse their member-register entry without requiring a card, as described in [UC-002: Maintain the member register](UC-002-maintain-member-register.md). Account creation and group membership do not require a member-register entry.
7. When the account is associated with a sports area, the system automatically assigns the `area-member` profile. Any other application permission profile is assigned after account creation as described in [UC-007: Assign an application permission profile](UC-007-assign-permission-profile.md); the invitation itself does not assign a profile.
8. The invitation can be used once and expires 30 days after it is generated.

## Replace or revoke an invitation

- Association administrators can revoke or replace any invitation. Sports-area managers can revoke or replace invitations for their own area; users with the `squad-manager` profile can do so for their own team.
- Generating a new link invalidates the previous link; only the most recently generated link remains valid for that person.

## Scope

- Association administrators can create invitations without a scope or for any extra-team group. Sports-area managers can invite people into their own area; users with the `squad-manager` profile can invite people into their own team; group coordinators can invite people into their assigned group.
- For a team or area invitation, acceptance automatically associates the account with that scope without requiring a current membership card.
- For an extra-team group invitation, acceptance adds the account to the group's member list. Association membership and a current membership card are not required for group participation.
- A `ScopeAssociation` links an application account to a team, sports area, or extra-team group and grants access to that scope; it does not enroll the account in a sports-season roster.
- The assigned `squad-manager` or an association administrator revokes a team `ScopeAssociation` when the person no longer has a team role, active staff profile, or other valid reason for access. A sports-area manager or group coordinator revokes associations within their own scope when the relationship ends.
- Team `ScopeAssociation` records expire when the association administrator closes the sports season, except for accounts with an active team-scoped staff profile, as described in [UC-008: Manage the association-wide sports season](UC-008-sports-season-management.md). Area and group associations have no calendar-year expiry; their scope owner revokes them when the relationship ends.
- The invitation itself does not grant an application permission profile. Area association automatically assigns the `area-member` profile; other profiles are assigned after acceptance by the responsible manager.
- Team-scope association establishes the person's team access independently of enrollment in a sports-season roster; roster roles and sports participation follow [UC-011: Enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md).
- Every application account is linked to a Person. Invitations for an existing Person carry its stable identity; the system does not match or merge Persons automatically by name, email, or codice fiscale.
- A Person can exist without a member-register entry, membership card, or association membership. A codice fiscale is required only when creating a member-register entry.
- Self-registration is not available. Adults create accounts through an authorized invitation; the administrator creates the parent and minor accounts together under [UC-006: Authorize a minor's account](UC-006-authorize-minor-account.md).
- Association membership and membership cards remain separate from application-account creation and team, area, or group participation.

## Open points

- Whether group coordinators can revoke or replace group-scoped invitations is TBD.

