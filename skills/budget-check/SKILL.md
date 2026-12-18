---
name: budget-check
description: Check and adjust the member's monthly budget in Origin. Use when the member asks how much budget is left, which categories went over, how spending tracks against plan, or wants to change or move a budgeted amount.
---

# Budget check

## Reading the budget

Call `GetBudget` with `include_actuals: true`. Pass `start_date` and `end_date` for the months in question (up to 12 months; dates snap to the first of the month).

- A month with no budget is omitted from the response. Tell the member there is no budget for that month, which is different from "nothing went over".
- `planned_amount` is the plan before rollover. `remaining_amount` includes rollover. A line is over budget when `remaining_amount` is negative; the overspend is its magnitude.
- `status` says whether posted spending is over, under or on plan. `projected_*` fields add upcoming reviewed recurring bills; say "projected" when you use them.
- At the month level, `remaining_amount` is unallocated budget, while `projected_remaining_amount` is what's left of the spending budget. Don't mix them up.
- `unbudgeted_actual_amount` is spending in categories without a budget line. Mention it when it's material.

## Changing the budget

| Request | Tool |
|---|---|
| Set a category or group to an amount | `SetBudgetAmount` |
| Move money from one line to another in the same month | `MoveBudgetAmount` |

- Use the line `GetBudget` shows. If a category's group has a group budget, change the group, and vice versa.
- Amounts are whole dollars. Only expense categories and groups have budgets.
- Always call with `dry_run: true` first, show the member the before and after, and wait for their confirmation, unless the preview's message says Origin will ask them in a confirmation form. Then call again with the same arguments, `dry_run: false` and the `confirmation_token`.
- `SetBudgetAmount` can lower the savings target if planned spending exceeds income minus savings. When the preview shows this, point it out.
- If a call returns a "not confirmed" error, call `GetBudget` for that month before retrying. Each confirmed `MoveBudgetAmount` moves the amount again.

## Boundaries

Describe what the data shows. Don't recommend specific securities, trades or investment allocations. If the member asks for investment advice, suggest Origin's AI Advisor in the app or a session with an Origin financial planner. Origin tools can't move money, pay bills or place trades.

A budget change only edits the plan in Origin. It doesn't move money between bank accounts. Say so if the member asks to "move money" between accounts.
