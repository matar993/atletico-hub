# UC-023: Allocate sports-season budgets

## Use-case diagram

```mermaid
usecase-beta
direction LR
actor Admin("A-001: Association administrator")
actor TeamManager("A-003: User with squad-manager profile")
actor AreaManager("A-008: Sports-area manager")
systemBoundary app["Atletico Hub"]
  AllocateBudget("UC-023: Allocate sports-season budgets")
  TrackAndViewBudget("Track and view budgets")
end
Admin -- AllocateBudget
Admin -- TrackAndViewBudget
TeamManager -- TrackAndViewBudget
AreaManager -- TrackAndViewBudget
```

## Goal

Record a spending budget for each team and sports area for the sports season.

## Actors

- A-001: Association administrator
- A-003: User with the `squad-manager` profile
- A-008: Sports-area manager

## Main flow

1. An association administrator selects a sports area or team and its sports season.
2. The association administrator sets and approves the spending budget allocated to that area or team.
3. The `squad-manager` tracks and views the budget, local expenses, and central expenses attributed to its team; the area manager does the same for their area. Association administrators track and view all budgets.
4. Budget use includes local expenses and central expenses attributed to the team or area, as described in [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md).
5. The allocated budget determines whether the area or team may request additional money from central cash when its cash fund is depleted.

## Constraints

- Each team and sports area has its own spending budget.
- Team and area budgets follow the sports season.
- Each budget is a single total amount, without category-level allocations.
- An association administrator may revise an approved budget during the season. Each revision requires a reason and remains in the budget history; expenses already recorded remain counted against the revised budget.
- At the end of the season, any unspent budget lapses and does not carry over to the next season.
- When an association administrator closes the sports season under [UC-008: Manage the association-wide sports season](UC-008-sports-season-management.md), each team and area cash fund returns its whole cash balance, including its own income, to central cash. The fund's manager records the outgoing transfer and an association administrator records the incoming transfer, as manual entries under [UC-022: Manage area and team cash](UC-022-manage-area-and-team-cash.md#transfers-between-cash-funds).
- The `squad-manager` tracks and views budgets only for its team; the area manager does so only for its area. Association administrators track and view budgets for all teams and areas. No separate budget permission profiles are defined.


