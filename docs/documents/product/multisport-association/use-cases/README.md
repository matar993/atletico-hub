# Product use cases

Exhaustive inventory of use cases currently represented in the product analysis. It does not claim to cover future features that have not yet been discussed. Selected behavior is recorded in the use cases; unresolved behavior and permissions are marked `TBD`.

> **Source**: user-defined product goals and linked domain analysis
> **Owner**: TBD
> **Last update**: 2026-12-06
> **Scope**: user-facing and operational flows documented in the current product analysis
> **Markers**: TBD
> **Identifiers**: use case codes (`UC-nnn`) and actor codes (`A-nnn`) are stable and unique.

Each use-case page includes a UML use case diagram using Mermaid's native `usecase-beta` syntax (Mermaid 12.0+, currently beta). See [Mermaid use case syntax](https://mermaid.js.org/syntax/usecase.html).

## Actors

An actor is a person in a product or team role, or an external system, that interacts with the application. Application permission profiles are not actors. Recipients and participants represented only as data, and services or jobs internal to the application, are not separate actors.

| Code | Actor | Description |
|---|---|---|
| A-001 | Association administrator | Performs association-level duties, including managing central cash, setting, approving, tracking, and viewing budgets for all teams and areas, maintaining member mailing-list contact details, preparing and sending member emails to all mailing lists, publishing association-wide announcements without separate approval, approving or rejecting funding requests, reviewing statements for all teams and areas, assigning an initial `squad-manager` when a team is created, confirming draft match events before publication, correcting standings, assigning extra-team group coordinators, managing group membership, setting the Stacce schedule, reassigning any turn before it starts, requesting coverage, recording attendance, waiving youth-team parent or tutor card requirements, recording a youth-team minor's seasonal fee as free, and using AI across social content and publishing to official channels for any association scope. |
| A-002 | Member | Holds an association membership card; may or may not have an application account or a team role. |
| A-003 | Signed-in application user | Uses authenticated app functions; a user with the `squad-manager` profile can enroll participants, assign team roles and team-scoped permissions, manage their team's cash ledger and statement, track and view their team's budget, publish team announcements without separate approval, request central funding for their team, prepare and send member emails only to their own team's mailing list, use AI and publish social content only within their own team's scope without administrative review, create or edit fixture drafts for their team, reassign their team's Stacce turns before they start, change their team's turn end dates, record attendance for general team activities, and automatically receive staff permissions for training attendance, waive a youth-team parent or tutor card requirement, record a youth-team minor's seasonal fee as free, and assume responsibility for a minor without a parent or tutor. Any account associated with the assigned team may request Stacce coverage; accounts associated with assigned or covering teams may record turn attendance. |
| A-004 | Parent or tutor | Authorizes a minor participant's account; receives team call-up notifications and mailing-list email as a communication proxy while the minor has an active team-season roster entry; may also be a member or application user. |
| A-005 | Athlete | Participates in a team, reports training attendance or absence, and may be called up for a match. |
| A-006 | Coach | Manages sporting activities, prepares training plans, and, when assigned the team-scoped `fixture-editor` profile, can create or edit fixture drafts for their team. The coach also records attendance for general team activities and, when assigned the team-scoped `training-attendance-staff` profile, configures youth self-reporting, records or verifies youth attendance, validates training attendance, edits validated entries, views team attendance records and statistics, and creates call-ups. |
| A-007 | Manager | Handles team administration, records attendance for general team activities, and, when assigned the team-scoped training-attendance-staff profile, configures youth self-reporting, records or verifies youth attendance, validates training attendance, edits validated entries, and views team attendance records and statistics. |
| A-008 | Sports-area manager | Coordinates area activities, opens and closes sports-space proposal periods, confirms proposals, manages youth federation registrations, and organizes area events; manages the area's cash ledger and statement, tracks and views the area's budget, publishes area announcements without separate approval, can request central funding for the area, prepares and sends member emails only to their area's mailing list, uses AI and publishes social content only within their own area's scope without administrative review, reassigns Stacce turns within their area before they start, invites people, creates member-register entries, and records attendance for area activities. |
| A-009 | External fixture/results source | DashboardAtletico may provide fixture and result data; integration details are TBD. |
| A-010 | Adult who is not a member | Receives an authorized invitation to create a system account and may join its team or area scope without a membership card. |
| A-011 | Sports-area member | Is automatically assigned the `area-member` profile when associated with an area; can add or archive teams, request team edits subject to area-manager approval, submit sports-space proposals, reassign Stacce turns and change their end dates within their area, request coverage, waive a youth-team parent or tutor card requirement, and record a youth-team minor's seasonal fee as free. |
| A-012 | Extra-team group coordinator | Is assigned to an extra-team group by an association administrator, maintains its member list, manages events in that group's scope, including visibility and cancellation, publishes group announcements without separate approval, and records attendance for group activities. |
| A-013 | Email delivery provider | Delivers member emails sent by the app; the provider selection is TBD. |
| A-014 | Facebook | Receives posts published directly by the app; supported content details remain TBD. |
| A-015 | Instagram | Receives posts published directly by the app; supported content details remain TBD. |

Domain roles may coexist on one person: athlete, manager, and coach can be held in the same team, with or without a current membership card. After team creation, only its assigned `squad-manager` manages the team roster, team roles, and team-scoped permissions; the profile also grants team-calendar, call-up, fixture-editing, and training-attendance staff permissions, allows promotion of any system user in the team to `squad-manager`, and allows demotion/removal of another holder provided at least one remains. A sports-area manager or association administrator assigns at least one `squad-manager` when a team is created. The `area-member` profile is assigned automatically when an account is associated with an area; other area-scoped and association-scoped profiles are assigned by the responsible manager. Association administrators assign extra-team group coordinators. Scope-specific invitations associate accounts to a team, area, or group on acceptance but do not assign profiles directly. Membership cards and team roles do not grant application permissions automatically. Each use case records authorization separately where known; unresolved profiles or scopes remain `TBD`.

## Complete use-case diagrams

The map is split into disjoint domain groups for readability and shows only the 28 macro use cases, one per UC code. It omits sub-cases and use-case-to-use-case relationships; consult each use-case page and the table below for detailed flows and dependencies.

### Membership and app access (UC-001 to UC-007)

```mermaid
usecase-beta
direction LR
actor A001("A-001: Association administrator")
actor A002("A-002: Member")
actor A003("A-003: Signed-in user with squad-manager profile")
actor A008("A-008: Sports-area manager")
actor A004("A-004: Parent or tutor")
actor A005("A-005: Athlete")
actor A011("A-011: Sports-area member")
actor A010("A-010: Adult who is not a member")
actor A012("A-012: Extra-team group coordinator")
systemBoundary app["Atletico Hub"]
  IssueCard("UC-001: Issue a seasonal membership card")
  MaintainRegister("UC-002: Maintain the member register")
  AssociateCard("UC-003: Associate a card with an account")
  UseBenefits("UC-004: Use membership benefits")
  InvitePerson("UC-005: Invite a person to create an account")
  AuthorizeMinor("UC-006: Authorize a minor's account")
  AssignProfile("UC-007: Assign an application permission profile")
end
A001 -- IssueCard
A002 -- IssueCard
A001 -- MaintainRegister
A003 -- MaintainRegister
A008 -- MaintainRegister
A003 -- AssociateCard
A002 -- UseBenefits
A001 -- InvitePerson
A003 -- InvitePerson
A002 -- InvitePerson
A008 -- InvitePerson
A010 -- InvitePerson
A012 -- InvitePerson
A004 -- AuthorizeMinor
A005 -- AuthorizeMinor
A001 -- AuthorizeMinor
A003 -- AuthorizeMinor
A011 -- AuthorizeMinor
A001 -- AssignProfile
A003 -- AssignProfile
A008 -- AssignProfile
```

### Seasons and team enrollment (UC-008 to UC-011, UC-021)

```mermaid
usecase-beta
direction LR
actor A001("A-001: Association administrator")
actor A003("A-003: Signed-in application user")
actor A008("A-008: Sports-area manager")
actor A011("A-011: Sports-area member")
systemBoundary app["Atletico Hub"]
  ManageSeason("UC-008: Manage the association-wide sports season")
  CoordinateSeason("UC-009: Coordinate an area season")
  CheckEligibility("UC-010: Check eligibility for team assignment")
  EnrollAthlete("UC-011: Enroll an athlete in a team season")
  ManageTurns("UC-021: Manage Stacce turns")
end
A001 -- ManageSeason
A001 -- CoordinateSeason
A003 -- CoordinateSeason
A008 -- CoordinateSeason
A011 -- CoordinateSeason
A003 -- CheckEligibility
A001 -- CheckEligibility
A011 -- CheckEligibility
A003 -- EnrollAthlete
A003 -- ManageTurns
A001 -- ManageTurns
A008 -- ManageTurns
A011 -- ManageTurns
```

### Calendars, activities, and Home (UC-012 to UC-014, UC-018, UC-024, UC-025)

```mermaid
usecase-beta
direction LR
actor A001("A-001: Association administrator")
actor A003("A-003: Signed-in application user")
actor A008("A-008: Sports-area manager")
actor A012("A-012: Extra-team group coordinator")
actor A006("A-006: Coach")
actor A007("A-007: Manager")
systemBoundary app["Atletico Hub"]
  ConsultCalendars("UC-012: Consult association and team calendars")
  CreateActivity("UC-013: Create a non-match activity")
  ManageGroups("UC-014: Manage extra-team groups")
  RecordActivityAttendance("UC-018: Record general-activity attendance")
  RecordAssembly("UC-024: Record an assembly or meeting")
  ViewHome("UC-025: View the authenticated Home")
end
A003 -- ConsultCalendars
A003 -- CreateActivity
A012 -- CreateActivity
A008 -- CreateActivity
A001 -- CreateActivity
A001 -- ManageGroups
A012 -- ManageGroups
A003 -- RecordActivityAttendance
A001 -- RecordActivityAttendance
A006 -- RecordActivityAttendance
A007 -- RecordActivityAttendance
A008 -- RecordActivityAttendance
A012 -- RecordActivityAttendance
A003 -- RecordAssembly
A001 -- RecordAssembly
A008 -- RecordAssembly
A012 -- RecordAssembly
A003 -- ViewHome
```

### Training plans and attendance (UC-015 to UC-017)

```mermaid
usecase-beta
direction LR
actor A005("A-005: Athlete")
actor A006("A-006: Coach")
actor A007("A-007: Manager")
actor A003("A-003: Signed-in application user")
systemBoundary app["Atletico Hub"]
  PrepareSession("UC-015: Prepare a training plan")
  ShareExercise("UC-016: Share an exercise with an area")
  RecordTrainingAttendance("UC-017: Record training attendance")
end
A006 -- PrepareSession
A006 -- ShareExercise
A005 -- RecordTrainingAttendance
A003 -- RecordTrainingAttendance
A006 -- RecordTrainingAttendance
A007 -- RecordTrainingAttendance
```

### Match operations (UC-019 to UC-020)

```mermaid
usecase-beta
direction LR
actor A003("A-003: Signed-in application user")
actor A006("A-006: Coach")
actor A009("A-009: External fixture/results source")
systemBoundary app["Atletico Hub"]
  CreateCallUps("UC-019: Create match call-ups")
  MaintainMatchData("UC-020: Maintain match events and results")
end
A003 -- CreateCallUps
A006 -- CreateCallUps
A003 -- MaintainMatchData
A009 -- MaintainMatchData
```

### Cash and budgets (UC-022 to UC-023)

```mermaid
usecase-beta
direction LR
actor A001("A-001: Association administrator")
actor A003("A-003: User with squad-manager profile")
actor A008("A-008: Sports-area manager")
systemBoundary app["Atletico Hub"]
  ManageCash("UC-022: Manage area and team cash")
  AllocateBudget("UC-023: Allocate sports-season budgets")
end
A001 -- ManageCash
A003 -- ManageCash
A008 -- ManageCash
A001 -- AllocateBudget
```

### Communication flows (UC-026 to UC-028)

```mermaid
usecase-beta
direction LR
actor A001("A-001: Association administrator")
actor A002("A-002: Member")
actor A003("A-003: Signed-in application user")
actor A008("A-008: Sports-area manager")
actor A012("A-012: Extra-team group coordinator")
actor A013("A-013: Email delivery provider (TBD)")
actor A014("A-014: Facebook")
actor A015("A-015: Instagram")
systemBoundary app["Atletico Hub"]
  CoordinateCommunication("UC-026: Coordinate internal communication")
  SendMemberCommunication("UC-027: Send member communications")
  PublishSocialCommunication("UC-028: Publish social communication")
end
A001 -- CoordinateCommunication
A003 -- CoordinateCommunication
A008 -- CoordinateCommunication
A012 -- CoordinateCommunication
A003 -- SendMemberCommunication
A001 -- SendMemberCommunication
A002 -- SendMemberCommunication
A008 -- SendMemberCommunication
A013 -- SendMemberCommunication
A001 -- PublishSocialCommunication
A003 -- PublishSocialCommunication
A008 -- PublishSocialCommunication
A014 -- PublishSocialCommunication
A015 -- PublishSocialCommunication
```

| Use case | Depends on | When to read it |
|---|---|---|
| [UC-001: Issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md) | [UC-002](UC-002-maintain-member-register.md) (person entry, if missing) | You need the flow for entering a paid membership card |
| [UC-002: Maintain the member register](UC-002-maintain-member-register.md) | — | You need member-register entries, including records created before a card |
| [UC-003: Associate a card with an account](UC-003-associate-card-with-account.md) | [UC-001](UC-001-issue-seasonal-membership-card.md) | You need the flow for linking an existing card to an app account |
| [UC-004: Use membership benefits](UC-004-use-membership-benefits.md) | [UC-001](UC-001-issue-seasonal-membership-card.md) | You need the benefits associated with a current-season card |
| [UC-005: Invite a person to create an account](UC-005-invite-member.md) | — | You need invitation creation, scope, expiry, or revocation rules |
| [UC-006: Authorize a minor's account](UC-006-authorize-minor-account.md) | [UC-001](UC-001-issue-seasonal-membership-card.md) (parent/tutor card unless waived); [UC-011](UC-011-enroll-athlete-in-team-season.md) (youth-team participation) | You need minor-account authorization, card exceptions, or responsible-adult linking |
| [UC-007: Assign an application permission profile](UC-007-assign-permission-profile.md) | — | You need to grant team-, area-, group-, or association-scoped app permissions |
| [UC-008: Manage the association-wide sports season](UC-008-sports-season-management.md) | — | You need the separate administrator actions to close or open a named season |
| [UC-009: Coordinate an area season](UC-009-coordinate-area-season.md) | — | You need area-level team, federation-registration, tournament, and sports-space coordination |
| [UC-010: Check eligibility for team assignment](UC-010-check-team-assignment-eligibility.md) | [UC-001](UC-001-issue-seasonal-membership-card.md) (parent/tutor card unless waived) | You need eligibility checks, card exceptions, or seasonal-fee exemptions |
| [UC-011: Enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md) | [UC-008](UC-008-sports-season-management.md) (active season); [UC-010](UC-010-check-team-assignment-eligibility.md) (eligibility check) | You need roster, card references, seasonal-fee exemptions, or federation registration |
| [UC-012: Consult association and team calendars](UC-012-consult-calendars.md) | — | You need calendar filters, views, visibility rules, or a team's activity calendar |
| [UC-013: Create a non-match activity](UC-013-create-calendar-activity.md) | [UC-014](UC-014-manage-extra-team-groups.md) (only for an extra-team group activity) | You need event fields, scope permissions, cancellation, or group ownership |
| [UC-014: Manage extra-team groups](UC-014-manage-extra-team-groups.md) | — | You need group administration, membership, invitations, or notifications |
| [UC-015: Prepare a training plan](UC-015-prepare-training-session.md) | — | You need to compose a training plan or manage the exercise library |
| [UC-016: Share an exercise with an area](UC-016-share-exercise-with-area.md) | — | You need area exercise sharing, copying, proposals, versioning, or removal rules |
| [UC-017: Record training attendance](UC-017-record-training-attendance.md) | [UC-013](UC-013-create-calendar-activity.md) (training activity); [UC-015](UC-015-prepare-training-session.md) (optional linked training plan) | You need reporting, access permissions, attendance visibility, or statistics |
| [UC-018: Record general-activity attendance](UC-018-record-general-activity-attendance.md) | [UC-013](UC-013-create-calendar-activity.md) (activity) | You need general-activity attendance, viewing, or self-report rules |
| [UC-019: Create match call-ups](UC-019-create-match-call-ups.md) | [UC-020](UC-020-maintain-match-events-and-results.md) (match event) | You need call-up creation, changes, notifications, statistics, or coach rotation guidance |
| [UC-020: Maintain match events and results](UC-020-maintain-match-events-and-results.md) | — | You need fixture drafts, administrator confirmation, standings, matching, or conflict handling |
| [UC-021: Manage Stacce turns](UC-021-manage-stacce-turns.md) | [UC-008](UC-008-sports-season-management.md) (new season) | You need schedule permissions, turn changes, coverage requests, or attendance |
| [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md) | [UC-023](UC-023-allocate-sports-season-budgets.md) (funding request only) | You need federation fees, tournament costs, transfers, statements, or funding requests |
| [UC-023: Allocate sports-season budgets](UC-023-allocate-sports-season-budgets.md) | — | You need to record spending budgets for areas and teams |
| [UC-024: Record an assembly or meeting](UC-024-record-assembly-or-meeting.md) | [UC-013](UC-013-create-calendar-activity.md) (calendar entry) | You need meeting-record permissions or participant notifications |
| [UC-025: View the authenticated Home](UC-025-view-authenticated-home.md) | — | You need the signed-in sports overview and personal panels |
| [UC-026: Coordinate internal communication](UC-026-coordinate-internal-communication.md) | — | You need the announcement-only model, retained WhatsApp groups, or publishing rules |
| [UC-027: Send member communications](UC-027-send-member-communications.md) | — | You need email flows, sender scopes, mailing lists, or preferences |
| [UC-028: Publish social communication](UC-028-publish-social-communication.md) | — | You need AI-assisted posts, content types, event links, or social permissions |

UC-026 to UC-028 document selected communication flows. For UC-026, the selected channel is scoped app announcements only; in-app conversations are out of scope. The email provider and weekly draft timing in UC-027, and the social-publishing guidelines in UC-028, remain `TBD`; see [Communications](../communications.md).

## Coverage of the product analysis

| Product-analysis node | Use cases or coverage treatment |
|---|---|
| [Dashboard and authenticated Home](../dashboard-and-home.md) | [UC-025: View the authenticated Home](UC-025-view-authenticated-home.md), [UC-012: consult calendars](UC-012-consult-calendars.md), [UC-020: maintain match events and results](UC-020-maintain-match-events-and-results.md), [UC-021: manage Stacce turns](UC-021-manage-stacce-turns.md), [UC-024: record an assembly or meeting](UC-024-record-assembly-or-meeting.md) |
| [Membership and roles](../membership-and-roles.md) | [UC-002: Maintain the member register](UC-002-maintain-member-register.md), [UC-001: issue a seasonal membership card](UC-001-issue-seasonal-membership-card.md), [UC-003: associate a card with an account](UC-003-associate-card-with-account.md), [UC-004: use membership benefits](UC-004-use-membership-benefits.md), [UC-005: invite a person to create an account](UC-005-invite-member.md), [UC-006: authorize a minor's account](UC-006-authorize-minor-account.md), [UC-007: assign an application permission profile](UC-007-assign-permission-profile.md), [UC-010: check eligibility for team assignment](UC-010-check-team-assignment-eligibility.md), [UC-011: enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md) |
| [Teams and sports areas](../teams-and-sports-areas.md) | [UC-008: Manage the association-wide sports season](UC-008-sports-season-management.md), [UC-009: coordinate an area season](UC-009-coordinate-area-season.md), [UC-011: enroll an athlete in a team season](UC-011-enroll-athlete-in-team-season.md), [UC-010: check eligibility for team assignment](UC-010-check-team-assignment-eligibility.md). Read for the shared season, team creation and archiving, edit approval, and sports-space proposals. |
| [Cash management](../cash-management.md) | [UC-023: Allocate sports-season budgets](UC-023-allocate-sports-season-budgets.md), [UC-022: manage area and team cash](UC-022-manage-area-and-team-cash.md) |
| [Activities and participation](../activities-and-participation.md) | [UC-012: Consult calendars](UC-012-consult-calendars.md), [UC-013: create a non-match activity](UC-013-create-calendar-activity.md), [UC-014: manage extra-team groups](UC-014-manage-extra-team-groups.md), [UC-017: record training attendance](UC-017-record-training-attendance.md), [UC-018: record general-activity attendance](UC-018-record-general-activity-attendance.md), [UC-019: create match call-ups](UC-019-create-match-call-ups.md), [UC-020: maintain match events and results](UC-020-maintain-match-events-and-results.md), [UC-021: manage Stacce turns](UC-021-manage-stacce-turns.md), [UC-024: record an assembly or meeting](UC-024-record-assembly-or-meeting.md) |
| [Training plans](../training.md) | [UC-015: Prepare a training plan](UC-015-prepare-training-session.md), [UC-016: share an exercise with an area](UC-016-share-exercise-with-area.md), [UC-017: record training attendance](UC-017-record-training-attendance.md) |
| [Communications](../communications.md) | [UC-026: Coordinate internal communication](UC-026-coordinate-internal-communication.md), [UC-027: send member communications](UC-027-send-member-communications.md), [UC-028: publish social communication](UC-028-publish-social-communication.md). These selected flows retain unresolved provider, timing, and guideline details. |
| [Product boundaries](../product-boundaries.md) | Constraints are included in [UC-010: team-assignment eligibility](UC-010-check-team-assignment-eligibility.md), [UC-001: membership-card issuance](UC-001-issue-seasonal-membership-card.md), [UC-007: permission-profile assignment](UC-007-assign-permission-profile.md), [UC-011: team enrollment](UC-011-enroll-athlete-in-team-season.md), and [UC-020: match-data maintenance](UC-020-maintain-match-events-and-results.md); no separate user goal is specified for the remaining architecture and integration boundaries. |

[Microservices evolution](../../microservices-evolution/README.md) defines architecture and service-ownership constraints rather than additional product user goals. These constraints do not create standalone use cases.
