# UC-014: Manage extra-team groups

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor Coordinator("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  ManageGroups("UC-014: Manage extra-team groups")
  CreateOrEditGroup("Create or edit an extra-team group")
  AssignGroupCoordinators("Assign group coordinators")
  ArchiveGroup("Archive a group")
  DeleteGroup("Permanently delete a group")
  ManageGroupMembers("Maintain a group's member list")
  AddExistingMember("Add an existing user to a group")
  InviteGroupMember("Invite a new user to a group")
  RemoveGroupMember("Remove a user from a group")
  ManageGroupActivities("UC-013: Manage group activities")
  PublishGroupAnnouncements("UC-026: Publish group announcements")
end
Admin -- CreateOrEditGroup
Admin -- AssignGroupCoordinators
Admin -- ArchiveGroup
Admin -- DeleteGroup
Admin -- AddExistingMember
Admin -- InviteGroupMember
Admin -- RemoveGroupMember
Coordinator -- AddExistingMember
Coordinator -- InviteGroupMember
Coordinator -- RemoveGroupMember
Coordinator -- ManageGroupActivities
Coordinator -- PublishGroupAnnouncements
AddExistingMember ..> : extend ManageGroupMembers
InviteGroupMember ..> : extend ManageGroupMembers
RemoveGroupMember ..> : extend ManageGroupMembers
CreateOrEditGroup ..> : extend ManageGroups
AssignGroupCoordinators ..> : extend ManageGroups
ArchiveGroup ..> : extend ManageGroups
DeleteGroup ..> : extend ManageGroups
ManageGroupMembers ..> : extend ManageGroups
ManageGroupActivities ..> : extend ManageGroups
PublishGroupAnnouncements ..> : extend ManageGroups
```

## Goal

Coordinate users around a specific topic through groups outside the association's team structures.

## Actors

- A-001: Association administrator
- A-012: Extra-team group coordinator

## Main flow

1. The association administrator creates or manages an extra-team group, recording its name and assigning one or more coordinators.
2. Group coordinators and association administrators maintain the group's member list by adding existing users or inviting new users. New-user invitations follow [UC-005: Invite a person to create an account](UC-005-invite-member.md).
3. Group coordinators create and manage activities in the group's scope, as described in [UC-013: Create a non-match activity](UC-013-create-calendar-activity.md).
4. Group coordinators publish announcements for their group without separate approval, as described in [UC-026: Coordinate internal communication](UC-026-coordinate-internal-communication.md).
5. All group members receive notifications when a group activity is created, changed, or cancelled.
6. Public group activities appear in the general calendar aggregation.

## Constraints

- Association administrators create, edit, and archive extra-team groups.
- Archiving a group preserves the group, its events, and its history.
- Permanently deleting a group removes only the group; its events and history are preserved.
- Each group coordinates users around a specific topic; it has no teams, training plans, sports roster, or federation registrations.
- Each group has an explicit member list maintained by its coordinators and association administrators. Members may or may not belong to the association.
- Group coordinators manage events in their assigned group's scope, including event visibility and cancellation.
- When a user is added to a group, only that user is notified; when a user is removed, only that user is notified. Removing a member also revokes their group `ScopeAssociation`.
