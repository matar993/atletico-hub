# UC-022: Manage area and team cash

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor TeamManager("A-003: User with squad-manager profile")
actor AreaManager("A-008: Sports-area manager")
systemBoundary app["Atletico Hub"]
  ManageCash("UC-022: Manage area and team cash")
  RequestFunds("Request central funding")
  ReviewFundingRequest("Approve or reject funding request")
  RecordCashActivity("Record cash activity")
  RecordTransferEntry("Record own entry for an executed transfer")
  PrepareStatement("Prepare a scoped cash statement")
  ReviewStatements("Review area and team statements")
end
Admin -- ManageCash
TeamManager -- ManageCash
AreaManager -- ManageCash
Admin -- RecordCashActivity
TeamManager -- RecordCashActivity
AreaManager -- RecordCashActivity
Admin -- RecordTransferEntry
TeamManager -- RecordTransferEntry
AreaManager -- RecordTransferEntry
TeamManager -- PrepareStatement
AreaManager -- PrepareStatement
Admin -- ReviewStatements
TeamManager -- RequestFunds
AreaManager -- RequestFunds
Admin -- ReviewFundingRequest
RequestFunds ..> : extend ManageCash
ReviewFundingRequest ..> : extend RequestFunds
RecordCashActivity ..> : extend ManageCash
RecordTransferEntry ..> : extend ManageCash
PrepareStatement ..> : extend ManageCash
ReviewStatements ..> : extend ManageCash
```

## Goal

Track income, expenditure, transfers, and spending budgets for areas and teams, and reconcile their books with the central association's cash records.

## Actors

- A-001: Association administrator
- A-003: Signed-in application user
- A-008: Sports-area manager

## Main flows

### Record cash activity

1. The area or team records its own income and expenses in its double-entry ledger.
2. The area or team may pay its own expenses from its cash fund, including facilities, matches, and federation registrations.
3. When a fund pays a participant's federation-registration fee, it records the expense against the relevant federation and participant, separately from team tournament-entry costs.
4. The team records its tournament-entry cost as a team expense; the cost depends on the organizing federation and tournament.
5. The area or team may transfer cash to the central fund.
6. Central cash records categorized income and expenses in the central double-entry ledger.
7. Central cash may transfer money to an area or team cash fund.
8. Central cash may record an expense directly and attribute it to a particular area or team.

### Reconcile and request funds

1. Every quarter, each area and team prepares a statement of its cash activity against central cash.
2. Central cash may request an additional statement whenever needed.
3. If a team's or area's cash fund is depleted and its allocated budget allows it, the assigned `squad-manager` or area manager may request funds from central cash.
4. An association administrator approves or rejects the request; a rejection includes a reason.
5. Approval authorizes the transfer but does not create ledger entries. After the transfer is executed, linked entries are recorded in both ledgers.

## Quarterly statement contents and calculations

- Each quarterly statement, and any additional statement requested by central cash, reports the local opening and closing balances, income, expenses, transfers received and sent, central expenses attributed to the area or team, and the allocated, used, and remaining sports-season budget.
- The closing local cash balance equals the opening local cash balance plus local income and transfers received, minus local expenses and transfers sent.
- Budget used equals local expenses plus central expenses attributed to the area or team during the sports season. The remaining budget equals the allocated sports-season budget minus budget used.
- Central expenses attributed to an area or team are shown separately; they do not change its local cash balance but count toward its budget used.
- The statement compares linked transfer entries in the central and local ledgers. It reports unmatched entries or amounts without correcting them automatically.

## Central income and expense categories

- Central income categories are membership fees, donations and contributions, sponsorships, fundraising and events, and other income.
- Central expense categories are administration and services, facilities, insurance and affiliations, sports equipment, activities and travel, contributions to teams and sports areas, taxes and bank fees, and other expenses.
- Transfers between central cash and team or area cash funds are recorded separately from income and expenses.
- Membership-card receipts are recorded as central-cash income after payment, with a reference to the person and card. A card entry in UC-001 does not create a ledger entry automatically.
- A paid youth-team minor's seasonal fee is recorded manually as income in the cash fund that receives it, with a reference to the participant and sports season. A fee recorded as free in UC-011 creates no ledger entry.
- When a fund pays a federation-registration fee, it records the actual payment manually as an expense, with a reference to the registration. Recording or renewing a registration in UC-009 or UC-011 does not create a ledger entry automatically.
- Cash records reflect actual receipts, payments, and executed transfers; UC-001, UC-009, and UC-011 do not process payments or post ledger entries automatically.
- Finance does not reconcile issued membership cards against cash-ledger receipts or report cards without receipts or receipts without linked cards.

## Transfers between cash funds

- A transfer between central cash and a team or area cash fund creates linked entries in both ledgers: an outgoing transfer in the source ledger and an incoming transfer in the destination ledger.
- Both entries are classified as transfers, not income or expenses.

## Cash permissions and scopes

- The assigned `squad-manager` records cash activity and executed-transfer entries and prepares or manages the statement only for its team's cash fund.
- The area manager records cash activity and executed-transfer entries and prepares or manages the statement only for the area's cash fund.
- Association administrators record central-cash activity and executed-transfer entries, approve or reject funding requests, and review statements for all teams and areas.
- Each responsible scope records only its own entry for an executed transfer. No separate finance-only profiles are defined.

## Constraints

- Team and area spending budgets follow the sports season.
- Federation-registration funds may be managed at team, area, or central level.
- Areas and teams each maintain their own cash fund; the association maintains central cash.

