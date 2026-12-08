# Finance and Communications

Contexts that own money records and outbound communication.

## Finance

Finance records actual receipts, payments, and executed transfers manually. Source records in Membership and Sports organization post no entries automatically, and Finance does not reconcile cards against receipts ([UC-022](../multisport-association/use-cases/UC-022-manage-area-and-team-cash.md)).

| Aggregate | Holds | Protects |
|---|---|---|
| `CashFund` | Scope (team, area, or central), double-entry ledger | Each scope records only its own entries; central income and expense use the fixed categories |
| `LedgerEntry` | Fund, kind (income, expense, or transfer), category, amount, optional `SourceReference` | Transfers are neither income nor expense; a transfer creates linked entries in both ledgers after execution |
| `AttributedCentralExpense` | Central entry, attributed team or area | Counts toward the attributed budget without changing its local cash balance |
| `Budget` | Team or area, season, single total amount, revision history | Each revision needs a reason; unspent budget lapses at season end; at season closure, each team and area fund returns its whole cash balance to central cash as a manual transfer ([UC-023](../multisport-association/use-cases/UC-023-allocate-sports-season-budgets.md)) |
| `FundingRequest` | Requesting team or area, amount, decision, rejection reason | Allowed only when the fund is depleted and the budget allows it; approval creates no ledger entry |
| `Statement` | Fund, period, calculated balances and budget figures, unmatched transfers | Quarterly or on central request; reports unmatched transfers without correcting them |

`SourceReference` points to:

- a membership card and Person, for a card receipt in central cash;
- a participant and sports season, for a youth seasonal fee in the receiving fund;
- a federation registration, for a registration fee in the paying fund.

## Communications

| Aggregate | Holds | Protects |
|---|---|---|
| `Announcement` | Scope, publisher, optional calendar activity link, status | Published only by the scope owner without approval; no replies; edit or withdraw by the publisher; moderation by scope owner or association administrator; notification only on publication ([UC-026](../multisport-association/use-cases/UC-026-coordinate-internal-communication.md)) |
| `MailingList` | Scope (association, area, or team) | Recipients need a current-season card; area and team recipients also need an active `ScopeAssociation`; a parent or tutor proxy receives team email with their own current card ([UC-027](../multisport-association/use-cases/UC-027-send-member-communications.md)) |
| `EmailMessage` | Category, list, draft content, sender | Weekly match-calendar draft prepared automatically; operator review is the only approval; sender limited to own scope |
| `EmailPreference` | Recipient, category, subscribed | Unsubscribe applies to the category across all lists |
| `SocialPost` and `Campaign` | Scope, content, AI-generated flag, guideline-check result, approval | Blocked until the AI guideline check passes; AI content needs human approval; a human starts publication; no post link stored ([UC-028](../multisport-association/use-cases/UC-028-publish-social-communication.md)) |

- Mailing contacts come from People, not from Identity's login email.
- The email provider, weekly draft timing, and social guidelines are `TBD`.
- In-app notifications are sent by several contexts; their source and behavior on the Home are `TBD` ([UC-025](../multisport-association/use-cases/UC-025-view-authenticated-home.md)).

## Class diagram

```mermaid
classDiagram
  class CashFund {
    scope
  }
  class LedgerEntry {
    kind
    category
    amount
  }
  class SourceReference
  class Budget {
    season
    amount
  }
  class BudgetRevision {
    reason
  }
  class FundingRequest {
    decision
  }
  class Statement {
    period
  }
  class Announcement {
    scope
    status
  }
  class MailingList {
    scope
  }
  class EmailMessage {
    category
  }
  class EmailPreference {
    category
    subscribed
  }
  class SocialPost {
    aiGenerated
    guidelineCheck
  }
  class Campaign
  CashFund "1" *-- "0..*" LedgerEntry
  LedgerEntry --> "0..1" SourceReference
  LedgerEntry --> "0..1" LedgerEntry : linked transfer
  Budget "1" *-- "0..*" BudgetRevision
  FundingRequest --> "1" CashFund
  Statement --> "1" CashFund
  EmailMessage --> "1" MailingList
  Campaign "1" *-- "1..*" SocialPost
```
