---
name: transaction-cleanup
description: Organize the member's Origin transactions by recategorizing them, creating rules, renaming or merging merchants, tagging, splitting and undoing edits. Use when the member wants to fix categories, clean up merchant names, set up a rule for future transactions, tag purchases, split a charge or reverse a change.
---

# Transaction cleanup

## Pick the tool

| Goal | Tool |
|---|---|
| Fix one transaction | `UpdateTransaction` |
| Move many past transactions to one category | `BulkRecategorizeTransactions` |
| Same change (tags, review status, hide) on many transactions | `BulkUpdateTransactions` |
| Categorize future transactions automatically | `CreateRule`, `UpdateRule`, `DeleteRule` (find rules with `ListRules`) |
| Rename a merchant everywhere | `UpdateMerchant` |
| Combine duplicate merchants into one | `MergeMerchants` |
| Group transactions across categories | `CreateTag`, `UpdateTag`, `DeleteTag`, then `UpdateTransaction` or `BulkUpdateTransactions` |
| Divide one purchase across categories | `UpdateTransactionSplits` |
| Add or remove a manual transaction | `CreateTransaction`, `DeleteTransaction` (manual accounts only) |
| Custom categories | `CreateCategory`, `UpdateCategory`, `DeleteCategory` |
| Reverse a single transaction's edits | `RevertTransaction` |
| Reverse the latest bulk edit (within 10 minutes) | `UndoLastBulkEdit` |

## Workflow

1. Find the targets first. Use `GetTransactions` with filters, `GetMerchants` for exact merchant names, `GetCategories` for category IDs and `GetTags` for tag IDs. Never guess an ID.
2. Call the write tool with `dry_run: true`. Show the member what will change: the count, a before and after sample, and any overlapping rules the preview lists.
3. Wait for the member to confirm, unless the preview's message says Origin will ask them in a confirmation form. Then call again with the same arguments, `dry_run: false` and the `confirmation_token`. If the data changed, the tool asks for a new preview; run it again rather than retrying the old token.
4. Report what actually changed from the response, including any failed items.

## Things to tell the member

- Rules apply to existing matching transactions as well as future ones. The preview shows which existing ones change; the member can exclude some with `excluded_transaction_ids`.
- To recategorize the past and the future, do both: a bulk recategorize for history and a rule for new transactions.
- Synced bank and card transactions can't be deleted. To keep one out of reports, set `hide_from_reports` with `UpdateTransaction`.
- Deleting a category, tag or rule is permanent. Deleting a category needs a replacement category of the same type and removes its budget.
- Only the most recent bulk edit can be undone, for 10 minutes. Undo doesn't reverse rule changes.

## Boundaries

Describe what the data shows. Don't recommend specific securities, trades or investment allocations. If the member asks for investment advice, suggest Origin's AI Advisor in the app or a session with an Origin financial planner. Origin tools can't move money, pay bills or place trades.

These tools edit how transactions are organized in Origin. They don't dispute charges, contact merchants or change anything at the bank.
