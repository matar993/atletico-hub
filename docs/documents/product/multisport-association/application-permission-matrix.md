# Application permission matrix

This matrix consolidates the application permissions stated in the multisport-association use cases. It describes the target product, not the current API contract or a complete implementation specification.

## Permission model

- Application profiles grant permissions within a scope: association, sports area, team, or extra-team group.
- A user may hold permissions in multiple scopes. In particular, a user may manage multiple teams or sports areas.
- Association membership, a membership card, team roles, and application permission profiles are distinct. A card or team role does not grant an application profile automatically.
- Accepting an invitation associates the account with the invitation's scope; it does not grant a profile. Association with a sports area automatically grants `area-member`.
- Profile identifiers use `kebab-case`, consistent with existing IDs such as `squad-manager` and `area-member`. The identifiers for the association administrator, area manager, and group coordinator are defined in [UC-007](use-cases/UC-007-assign-permission-profile.md).
- `TBD` marks a permission or identifier that the use cases leave unresolved.

## Profiles and scoped permissions

| Profile or role | Scope and assignment | Permissions |
|---|---|---|
| `association-admin` | Association-wide. | Issue membership cards; update member-register records; create and revoke invitations in any scope; assign association permissions, initial `squad-manager` profiles, and group coordinators; create parent and minor accounts; waive youth card requirements and record seasonal fees as free; manage area teams and confirm sports-space proposals; manage groups; open and close the association season; manage association-wide activities; set, approve, revise, and view all team and area budgets; manage central cash, decide funding requests, and review all statements; review and edit match data for any team, confirm fixture drafts, and correct standings; manage Stacce schedules; publish association announcements, moderate announcements in any scope, send email to all lists, and use AI and publish social content across scopes. |
| `fixture-import-operator` | Association-wide; assigned by `association-admin`. | Map source teams; review and assign unassigned imported fixture drafts; review and edit imported fixture and result data, including scraped values. Cannot confirm or publish drafts or correct standings; those actions remain with `association-admin`. |
| `area-manager` | Assigned sports area. | Manage area membership and assign area permissions; invite and maintain member-register entries in the area; manage area teams and approve requested team edits; open and close sports-space proposal periods and confirm proposals; manage youth federation registrations and area activities; manage area cash and statements, view the area budget, and request central funding; reassign area Stacce turns and change their end dates; publish and moderate announcements in the area; send email or social content only for the area. |
| `area-member` | Automatically assigned when an account is associated with a sports area. | Add or archive teams in the area; request team-detail changes for area-manager approval; submit sports-space proposals; waive a youth participant's parent/tutor card requirement or seasonal fee; reassign Stacce turns and change end dates within the area; request Stacce coverage within the area. |
| `squad-manager` | Assigned team. At least one is assigned when a team is created. | Enroll participants and assign team roles and team-scoped profiles; invite people and maintain member-register entries for the team; promote another team user to `squad-manager`, and demote or remove another holder only if one remains; manage the team calendar, call-ups, fixture drafts, and training-attendance staff functions; manage team cash and statements, view the team budget, and request central funding; manage team activities; publish and moderate team announcements; send email or social content only for the team; reassign the team's Stacce turns and change their end dates. Also has the youth eligibility exceptions listed for `area-member`. |
| `fixture-editor` | Team-scoped; assigned by that team's `squad-manager` to a coach. | Create or edit fixture drafts for the assigned team. It does not grant authority to confirm or publish drafts. |
| `training-attendance-staff` | Team-scoped; assigned by that team's `squad-manager` to a coach or manager. | Configure youth self-reporting; record or verify youth attendance; validate the session attendance list; edit validated entries; view team attendance records and statistics. The `squad-manager` has these staff permissions automatically for its team. |
| `training-attendance-participant` | Team-scoped; assigned by that team's `squad-manager` to an athlete. | Report the athlete's own training attendance or absence and view the team's training attendance records. Youth self-reporting is available only when team staff enables it; eligibility criteria are `TBD`. |
| `group-coordinator` | Assigned to an extra-team group by an association administrator. | Maintain the group's member list; invite users; manage group activities, visibility, and cancellation; publish and moderate announcements for the group. Whether coordinators may revoke or replace group invitations is `TBD`. |

## Permissions attached to domain roles or participation

These rules are stated independently of a named application profile. They must not be interpreted as granting other profile permissions.

| Role or participation | Explicit permissions | Source |
|---|---|---|
| Coach | Prepare team training sessions and manage their own exercise library. Create, confirm, publish, and modify team call-ups. Record attendance for team activities. Fixture editing requires `fixture-editor` or `squad-manager`; training staff functions require `training-attendance-staff` or `squad-manager`. | [UC-015](use-cases/UC-015-prepare-training-session.md), [UC-017](use-cases/UC-017-record-training-attendance.md), [UC-018](use-cases/UC-018-record-general-activity-attendance.md), [UC-019](use-cases/UC-019-create-match-call-ups.md), [UC-020](use-cases/UC-020-maintain-match-events-and-results.md) |
| Coach who owns an exercise | Publish their exercise to the area library and delete the shared original they published. Other coaches may reuse or copy a shared exercise and propose changes; only its author integrates a proposal. | [UC-016](use-cases/UC-016-share-exercise-with-area.md) |
| Manager | Record attendance for team activities. Training attendance staff functions require `training-attendance-staff` or `squad-manager`. | [UC-017](use-cases/UC-017-record-training-attendance.md), [UC-018](use-cases/UC-018-record-general-activity-attendance.md) |
| Activity participant or member of an activity's scope | Self-report general-activity attendance; members of the scope can view its attendance records. A responsible scope manager may record attendance for participants. A meeting participant may create or edit that meeting's agenda, participant list, and minutes. A member of the assigned team may request Stacce coverage; a member of the assigned or covering team may record its attendance. | [UC-018](use-cases/UC-018-record-general-activity-attendance.md), [UC-021](use-cases/UC-021-manage-stacce-turns.md), [UC-024](use-cases/UC-024-record-assembly-or-meeting.md) |
| Member | Use benefits associated with a current-season card; associate their own current-season card with their account; set email preferences and unsubscribe by category. Email eligibility as a recipient requires a current-season membership card. | [UC-003](use-cases/UC-003-associate-card-with-account.md), [UC-004](use-cases/UC-004-use-membership-benefits.md), [UC-027](use-cases/UC-027-send-member-communications.md) |
| Parent or tutor | Provide and renew authorization for a minor's account each sports season. The association administrator records the authorization and creates the accounts. | [UC-006](use-cases/UC-006-authorize-minor-account.md) |

## Cross-cutting scope rules

- Signed-in users can consult public events across scopes. Private events are visible only to members of the owning scope; scope owners manage event visibility.
- Signed-in users can consult the authenticated Home and calendars. The use cases define no general anonymous-access permissions.
- Each scope manager manages only its own activities and records unless the association administrator has an explicit association-wide permission.
- A publisher may edit or withdraw their own announcement; a scope owner may moderate announcements in that scope, and association administrators may moderate across scopes.
- General-activity attendance, cash, budgets, announcements, member email, and social publishing reuse the existing scope roles; the use cases define no separate profiles for those functions.
- Every social post must pass the AI guideline check; non-compliant content is blocked until corrected and checked again. A human with publishing permission starts publication and approves AI-generated content; an AI agent cannot publish autonomously. Team and area publishers need no separate administrative review.
- An adult who is not an association member creates an account through an authorized invitation; self-registration is unavailable. Accepting a scoped invitation associates the account with that team, area, or group but grants no profile by itself; area association automatically assigns `area-member`, while other profiles are assigned afterward by the responsible manager. A current membership card is not required for team or area participation, and group participation does not require association membership. The use cases define no additional permissions based solely on non-member status. See [UC-002](use-cases/UC-002-maintain-member-register.md), [UC-005](use-cases/UC-005-invite-member.md), and [UC-007](use-cases/UC-007-assign-permission-profile.md).

## Open points and limits

- UC-026 to UC-028 are selected communication use cases. The email provider and weekly draft timing in UC-027, and the social-publishing guidelines in UC-028, remain `TBD`.
- This target-product matrix does not replace the current API authorization specification, which describes the existing `admin` and `player` roles: [access-control specification](../../../../openspec/specs/access-control/spec.md).

## Source coverage

This matrix consolidates [UC-001–UC-028](use-cases/README.md). The use-case pages remain authoritative for their detailed flows, conditions, and unresolved decisions.
