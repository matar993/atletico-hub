# Cash management

Each team and sports area has its own cash fund and a spending budget for the sports season; association administrators set, approve, track, and view every budget. Squad-managers track and view their team's budget; area managers do so for their area. Budgets are single totals without category-level allocations. During-season revisions require a reason and remain in the budget history. At season end, unspent budget lapses instead of carrying over, and, when the season is closed, each team and area fund returns its whole cash balance to central cash as a manual transfer; see [UC-023](use-cases/UC-023-allocate-sports-season-budgets.md). Each team and area keeps a double-entry ledger for its income and expenses.

The association centrally maintains a double-entry ledger of categorized income and expenses, using the categories defined in [UC-022](use-cases/UC-022-manage-area-and-team-cash.md#central-income-and-expense-categories). A team or area may use its cash fund for its own expenses, including facilities, matches, and federation registrations, or transfer funds to the central cash fund. The central cash fund may also transfer money to a team's or area's cash fund. See [UC-022](use-cases/UC-022-manage-area-and-team-cash.md#transfers-between-cash-funds) for how transfers are recorded across ledgers, [UC-022](use-cases/UC-022-manage-area-and-team-cash.md#reconcile-and-request-funds) for funding requests, [UC-022](use-cases/UC-022-manage-area-and-team-cash.md#quarterly-statement-contents-and-calculations) for statement contents and calculations, and [UC-022](use-cases/UC-022-manage-area-and-team-cash.md#cash-permissions-and-scopes) for cash permissions. The central ledger may record expenses attributed to a specific team or area.

Each quarter, a financial statement for every team and area reconciles its accounts against the central cash fund. The central cash fund may request an additional statement whenever needed. If a team or area's cash fund is depleted, it may request a transfer from central cash when its allocated budget allows it.

Federation-registration funds may be managed at team, sports-area, or central association level.

Membership and sports-organization records do not post to Finance automatically. See [UC-022: Manage area and team cash](use-cases/UC-022-manage-area-and-team-cash.md) for recording actual receipts, payments, and their source references.

Finance does not reconcile membership-card records against ledger receipts or report missing or unmatched entries.
