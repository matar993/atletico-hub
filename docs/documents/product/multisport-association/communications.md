# Communications

Product analysis of internal and external communication for Atletico Hub.

## Current situation

Internal communication currently uses WhatsApp groups: one for each team, one for each sports area, and many additional groups. This fragmentation is inefficient, and some WhatsApp groups will need to remain.

External communication includes member mailing lists for weekly match calendars, assemblies, and institutional notices, plus the association's Facebook and Instagram channels.

The current app's Notifications page is a placeholder; the Home overview uses sample content.

## Internal communication proposals

These are proposals for discussion, not product decisions.

### Recommended starting point: app as the official communication hub

- Add scoped announcements for the association, sports areas, teams, and extra-team groups.
- Link relevant announcements to calendar events and deliver them through in-app notifications.
- Keep WhatsApp groups that still serve a purpose, especially for informal or rapid coordination.
- Use the app for official, searchable information without requiring every conversation to move out of WhatsApp.

This reduces dependence on fragmented groups while allowing existing groups to remain. It does not attempt to replace full chat in the first step.

### Alternative: in-app group conversations

Provide conversations scoped to the association, area, team, or group, with targeted membership and message history. This could replace more WhatsApp groups, but requires higher user adoption and decisions about moderation, access, and message retention.

## External communication proposals

- Maintain a member mailing list for weekly match calendars, assembly notices, and institutional communication.
- Treat Facebook and Instagram as external publication channels. The app could prepare shared content and record links to published posts; direct publishing integration can be evaluated later.
- Keep the member audience, message categories, publication permissions, email preferences, and opt-out rules to be defined.

## Decisions to resolve

- Which internal communication should use app announcements, and which WhatsApp groups should remain?
- Should internal app communication support replies or only announcements?
- Who may create and approve messages for association, area, team, and group audiences?
- How should member email lists be segmented, and how often should calendar messages be sent?
- Should Facebook and Instagram posts be prepared manually or published through an integration?

## Sources

- User-defined communication needs recorded in the project conversation.
- Current [Notifications page](../../../../frontend/src/notifications/NotificationsPage.tsx) and [Home overview specification](../../../../openspec/specs/home-overview/spec.md).
