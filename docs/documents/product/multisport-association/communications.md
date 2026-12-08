# Communications

Product analysis of internal and external communication for Atletico Hub.

## Current situation

Internal communication currently uses WhatsApp groups: one for each team, one for each sports area, and many additional groups. This fragmentation is inefficient.

External communication includes member mailing lists for weekly match calendars, assemblies, and institutional notices, plus the association's Facebook and Instagram channels.

The current app's Notifications page is a placeholder; the Home overview uses sample content.

## Internal communication decision

The app is the official channel for scoped announcements to the association, sports areas, teams, and extra-team groups. In-app group conversations are not part of the selected model.

- Link relevant announcements to calendar events. Announcements are one-way, are moderated by scope owners, and stay in history after archival; the app notifies the scoped audience only when an announcement is published. See [UC-026](use-cases/UC-026-coordinate-internal-communication.md) for details.
- Retain all existing WhatsApp groups, including team, area, and additional groups, for informal or rapid coordination. The responsible scope may decide to close a group later.
- Association administrators, area managers, `squad-managers`, and group coordinators publish directly within their respective scopes, without separate approval; see [UC-026](use-cases/UC-026-coordinate-internal-communication.md).

### Excluded from the app

Group conversations scoped to the association, area, team, or group, with targeted membership and message history, are not part of the selected model.

## External communication

- Maintain an association-wide mailing list and separate team and area lists. Only current-season membership-card holders are eligible; team and area recipients also need an active `ScopeAssociation` to that scope, except a linked parent or tutor receiving team email as a proxy. Association administrators maintain communication contacts in People, separate from Identity's account email. See [UC-027](use-cases/UC-027-send-member-communications.md).
- For weekly match-calendar mail, prepare a draft automatically each week; an operator reviews and sends it. The draft's day and time remain TBD; see [UC-027](use-cases/UC-027-send-member-communications.md).
- Association administrators can use AI and publish across association scopes; area managers and `squad-managers` can use AI and publish only within their own scopes, without administrative review. This applies to AI-generated and non-AI content; AI-generated content requires human approval, while other content needs no separate approval. Posts may cover association news, events, sports updates, and promotional or awareness campaigns; links to relevant calendar events are optional. An AI agent checks social guidelines and blocks non-compliant content until corrected and checked again. The app does not store post links, and AI agents cannot publish autonomously. See [UC-028](use-cases/UC-028-publish-social-communication.md).
- Association administrators can send to all member mailing lists; area managers and `squad-managers` can send only within their own scope. The app uses a provider to be selected; members manage preferences and unsubscribe by category. See [UC-027](use-cases/UC-027-send-member-communications.md).

## Decisions to resolve

- Which day and time should the weekly match-calendar draft be prepared?
- Which email delivery provider should the app use?
- What are the association's social-publishing guidelines, and who maintains them?

## Sources

- User-defined communication needs recorded in the project conversation.
- Current [Notifications page](../../../../frontend/src/notifications/NotificationsPage.tsx) and [Home overview specification](../../../../openspec/specs/home-overview/spec.md).
