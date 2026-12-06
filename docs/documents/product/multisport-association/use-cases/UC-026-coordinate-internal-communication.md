# UC-026: Coordinate internal communication

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor TeamManager("A-003: User with squad-manager profile")
actor AreaManager("A-008: Sports-area coordinator")
actor GroupCoordinator("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  CoordinateCommunication("UC-026: Coordinate internal communication (announcements only)")
  PublishAnnouncement("Publish a scoped announcement")
end
Admin -- PublishAnnouncement
TeamManager -- PublishAnnouncement
AreaManager -- PublishAnnouncement
GroupCoordinator -- PublishAnnouncement
PublishAnnouncement ..> : extend CoordinateCommunication
```

> **Status**: The announcement model, publishing scopes, moderation, retention, and notification rules are selected.

## Goal

Use scoped announcements for official communication while retaining all existing WhatsApp groups for informal or rapid coordination.

## Actors

- A-001: Association administrator
- A-003: User with the `squad-manager` profile
- A-008: Sports-area coordinator
- A-012: Extra-team group coordinator

## App-announcement flow

1. The responsible scope owner creates and publishes an announcement within its assigned scope.
2. The publisher links the announcement to a relevant calendar event when useful.
3. The app makes the announcement available to its scoped audience and sends an in-app notification to that audience.
4. All existing WhatsApp groups remain for informal or rapid coordination, including team, area, and additional groups. The responsible scope may decide to close a group later.

## Publishing permissions

- Association administrators publish association-wide announcements.
- Area managers publish announcements for their area.
- A `squad-manager` publishes announcements for its assigned team.
- A group coordinator publishes announcements for its assigned group.
- Each scope owner publishes directly without a separate approval step or announcement-specific permission profile.

## Excluded from the app

- In-app group conversations with scoped membership and message history are not part of the selected model.

## Replies, moderation, and retention

- Announcements do not accept replies or comments.
- The publisher may edit or withdraw their own announcement.
- The responsible scope owner may moderate any announcement in that scope; association administrators may moderate announcements in all scopes.
- Announcements remain visible until the responsible scope owner archives them. Archived announcements remain in the history without an expiration date.

## Notifications

- The app sends an in-app notification to all users in the announcement's scope when it is published.
- Edits and withdrawals do not send additional notifications.
- Announcement notifications are not sent by email.
