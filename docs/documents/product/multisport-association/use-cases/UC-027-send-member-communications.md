# UC-027: Send member communications

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor Member("A-002: Member")
actor TeamManager("A-003: Signed-in application user with squad-manager profile")
actor AreaManager("A-008: Sports-area coordinator")
actor EmailProvider("A-013: Email delivery provider (TBD)")
systemBoundary app["Atletico Hub"]
  SendMemberCommunication("UC-027: Send member communications")
  SendWeeklyCalendar("Send weekly match-calendar email")
  SendOtherNotice("Send assembly or institutional email")
  ReviewCommunication("Review communication")
  SelectMailingList("Select mailing list within authorized scope")
  SendThroughProvider("Send email through the configured provider")
  PrepareWeeklyDraft("Prepare weekly match-calendar draft")
  MaintainMailingContacts("Maintain member mailing-list contact details")
  ManagePreferences("Manage email preferences by category")
  UnsubscribeCategory("Unsubscribe from an email category")
end
Admin -- MaintainMailingContacts
Admin -- SendMemberCommunication
AreaManager -- SendMemberCommunication
TeamManager -- SendMemberCommunication
Member -- ManagePreferences
Member -- UnsubscribeCategory
EmailProvider -- SendThroughProvider
SendWeeklyCalendar ..> : extend SendMemberCommunication
SendOtherNotice ..> : extend SendMemberCommunication
SendMemberCommunication ..> : include ReviewCommunication
SendMemberCommunication ..> : include SelectMailingList
SendMemberCommunication ..> : include SendThroughProvider
SendWeeklyCalendar ..> : include PrepareWeeklyDraft
UnsubscribeCategory ..> : extend ManagePreferences
```

> **Status**: The use case and its permission rules are selected. The app sends reviewed messages through an email provider; provider selection and delivery details remain `TBD`.

## Goal

Send members weekly match-calendar information, assembly notices, and other institutional communications.

## Actors

- A-001: Association administrator
- A-002: Member
- A-003: Signed-in application user with the `squad-manager` profile
- A-008: Sports-area coordinator acting as area manager
- A-013: Email delivery provider; provider selection remains TBD.

## Weekly match-calendar flow

1. The system prepares a match-calendar email draft automatically each week.
2. An operator reviews and may edit the draft; this review is the only approval required.
3. The operator selects an association-wide, team, or area mailing list within their authorized scope.
4. The operator sends the reviewed draft from the app through its configured email provider.

## Permissions and scope

- Association administrators can prepare and send emails to all mailing lists.
- Sports-area managers can prepare and send emails only to their own area's mailing list.
- `squad-manager` users can prepare and send emails only to their own team's mailing list.
- These permissions use existing profiles; no separate email permission profile is required.

## Assembly notices and other institutional communications

1. The operator prepares a communication for members.
2. The operator selects an association-wide, team, or area mailing list within their authorized scope.
3. The operator reviews and sends the communication from the app through its configured email provider; no separate approval is required.

## Lists, eligibility, and contact data

- The association maintains a general mailing list and separate lists for teams and sports areas.
- Only people with a membership card valid for the current sports season are eligible recipients.
- Association administrators maintain the contact details used by the mailing lists. People report corrections to the association.

## Preferences and opt-out

- Members can set email preferences by category: weekly match-calendar messages, assembly notices, and other institutional communications.
- Members can unsubscribe from any category; the choice applies to that category across the association-wide, team, and area lists.

## Open points

- The day and time when the weekly draft is prepared are TBD.
- The email delivery provider remains to be selected.
