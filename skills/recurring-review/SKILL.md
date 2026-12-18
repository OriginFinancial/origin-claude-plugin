---
name: recurring-review
description: Review and manage the member's recurring bills, subscriptions and income in Origin. Use when the member asks what subscriptions they pay for, what bills are coming up, their monthly recurring costs, or wants to add, edit, pause or stop tracking a recurring item.
---

# Recurring review

## Reading

Call `GetRecurring`.

- By default it lists streams in the upcoming window. For a full subscription audit, also set `include_inactive: true`. Add `include_pending: true` to include suggestions still awaiting review.
- `summary.recurring_monthly_obligation_total` is the active monthly recurring expense, shown as a negative number. It excludes income, transfers and card payments. Use it for "how much do I pay each month".
- Bucket totals cover every occurrence in the window, not just the current page. Follow `next_offset` until `more_results` is false before listing everything.
- Stream status is active, pending, inactive, possible_inactive or early_detection. Call out possible_inactive streams; they may have been cancelled.
- To show a stream's recent charges, call `GetTransactions` with the merchant name.

## Changing

| Request | Tool |
|---|---|
| Mark a transaction as recurring | `CreateRecurring` |
| Change amount, frequency, dates, category or type; confirm a suggestion; pause | `UpdateRecurring` (`status: active` or `inactive`) |
| Stop tracking it | `DeleteRecurring` |
| Restore what Origin originally detected | `RevertRecurring` |

Always preview with `dry_run: true`, show the member the change, and confirm with the `confirmation_token` only after they agree, unless the preview's message says Origin will ask them in a confirmation form. Prefer `inactive` over delete when the member may want the stream back.

## Boundaries

Describe what the data shows. Don't recommend specific securities, trades or investment allocations. If the member asks for investment advice, suggest Origin's AI Advisor in the app or a session with an Origin financial planner. Origin tools can't move money, pay bills or place trades.

Updating or deleting a recurring item only changes tracking in Origin. It doesn't cancel the service or stop the charge. When the member wants to cancel a subscription, tell them to cancel with the provider, and offer to mark the stream inactive afterwards.
