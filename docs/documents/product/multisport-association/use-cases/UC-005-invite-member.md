# UC-005: Invite a person to create an account

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor SquadManager("A-003: Signed-in application user")
actor Member("A-002: Member invited to create an account")
actor AreaManager("A-008: Sports-area coordinator")
actor NonMemberAdult("A-010: Adult who is not a member")
actor GroupCoordinator("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  InvitePerson("UC-005: Invite a person to create an account")
  GenerateInvitation("Generate a single-use invitation link")
  AcceptInvitation("Accept an invitation")
  CreateAccount("Create a system account")
  AssociateInvitationScope("Associate the account with the invitation scope")
  RevokeOrReplaceInvitation("Revoke or replace an invitation")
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
InvitePerson ..> : include GenerateInvitation
AcceptInvitation ..> : extend InvitePerson
AcceptInvitation ..> : include CreateAccount
AssociateInvitationScope ..> : extend AcceptInvitation
RevokeOrReplaceInvitation ..> : extend InvitePerson
```

## Goal

Allow an association administrator or a scope manager to invite a person to create a system account, optionally associating them with a team, sports area, or extra-team group.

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

1. An association administrator, sports-area manager, user with the `squad-manager` profile, or group coordinator selects a person to invite.
2. The inviter selects an area, team, or extra-team group scope when inviting on behalf of a scope; the invitation carries that scope as context.
3. The inviter shares the invitation link with the person.
4. The person accepts the invitation and creates a system account.
5. If the invitation carries a team, area, or extra-team group scope, the system automatically associates the account with that scope on acceptance. For a group invitation, the account is added to the group's member list.
6. When the person is added to a team or area, an authorized administrator or scope manager can create or reuse their member-register entry without requiring a card, as described in [UC-002: Maintain the member register](UC-002-maintain-member-register.md).
7. When the account is associated with a sports area, the system automatically assigns the `area-member` profile. Any other application permission profile is assigned after account creation as described in [UC-007: Assign an application permission profile](UC-007-assign-permission-profile.md); the invitation itself does not assign a profile.
8. The invitation can be used once and expires 30 days after it is generated.

## Replace or revoke an invitation

- Association administrators can revoke or replace any invitation. Sports-area managers can revoke or replace invitations for their own area; users with the `squad-manager` profile can do so for their own team.
- Generating a new link invalidates the previous link; only the most recently generated link remains valid for that person.

## Scope

- Association administrators can create invitations without a scope or for any extra-team group. Sports-area managers can invite people into their own area; users with the `squad-manager` profile can invite people into their own team; group coordinators can invite people into their assigned group.
- For a team or area invitation, acceptance automatically associates the account with that scope without requiring a current membership card.
- For an extra-team group invitation, acceptance adds the account to the group's member list. Association membership and a current membership card are not required for group participation.
- The invitation itself does not grant an application permission profile. Area association automatically assigns the `area-member` profile; other profiles are assigned after acceptance by the responsible manager.
- Self-registration is not available. Adults create accounts through an authorized invitation; the administrator creates the parent and minor accounts together under [UC-006: Authorize a minor's account](UC-006-authorize-minor-account.md).
- Association membership and membership cards remain separate from application-account creation and team, area, or group participation.

## Open points

- Whether group coordinators can revoke or replace group-scoped invitations is TBD.

