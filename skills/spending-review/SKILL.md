---
name: spending-review
description: Analyze the member's spending, income and cash flow from their Origin account. Use when the member asks where their money went, which categories or merchants cost the most, how this month compares with last month, or how much income was left after expenses.
---

# Spending review

## Pick the tools

| Question | Tool |
|---|---|
| Top categories, change against a previous period | `GetSpendingByCategory` |
| Income, expenses and net cash flow by month, quarter or year | `GetCashFlow` |
| Specific purchases, a merchant's history, large charges | `GetTransactions` |
| Which merchants the member uses most | `GetMerchants` |
| Category and tag names for filters | `GetCategories`, `GetTags` |

## Read the numbers correctly

- Always use the totals the tools return. `GetTransactions` with `include_summary` on the first page gives `income_total` and `expenses_total` for the whole filtered range. `GetCashFlow` and `GetSpendingByCategory` return headline totals. Adding up rows yourself gives the wrong answer because of refunds, hidden transactions, splits and paging.
- `GetSpendingByCategory` returns the top 15 categories plus an Others bucket. Others is not a category, so leave it out when ranking. Category groups are subtotals, not categories.
- `GetSpendingByCategory` compares against the previous period of equal length by default. Pass `compare_start_date` and `compare_end_date` for a different comparison.
- In `GetCashFlow`, expenses are negative. Net cash flow is income plus signed expenses. A negative result is a shortfall.
- `GetCashFlow` buckets cover whole calendar periods, which can include dates outside the requested range. Mention this when the range doesn't start and end on period boundaries.
- `GetTransactions` amounts are signed: negative is money out. Follow `next_offset` for more pages. Use `total_count_only` when the member only wants a count.
- Ask for explicit dates when the member says "last month" near a month boundary, or state the dates you used.

## Presenting

Lead with the answer (the total, the top category, the change), then the supporting rows. Use the `formatted_*` values. State the date range.

## Boundaries

Describe what the data shows. Don't recommend specific securities, trades or investment allocations. If the member asks for investment advice, suggest Origin's AI Advisor in the app or a session with an Origin financial planner. Origin tools can't move money, pay bills or place trades.
