---
name: net-worth-review
description: Review the member's net worth, assets, liabilities and investments from their Origin account. Use when the member asks how their net worth changed, what they own and owe, how their portfolio performed, or how their money is allocated.
---

# Net worth review

## Pick the tools

| Question | Tool |
|---|---|
| What do I own and owe right now? | `GetAccounts` |
| How did my net worth change over a period? | `GetNetWorthHistory` |
| How did my investments perform, and what do I hold? | `GetInvestments` |
| What are my Origin investing accounts worth? | `GetOriginInvestingAccounts` |
| Buys, sells, dividends, contributions | `GetInvestmentTransactions` |
| Is an account out of date? | `GetConnections` |

## Read the numbers correctly

- An account is an asset or a liability by its returned category, not by the sign of its balance. Negative liability balances are amounts owed.
- Use the `formatted_*` values from the response when showing money.
- Use the totals the tools return (`total_assets`, `total_liabilities`, `net_worth`, `summary`). Don't add up rows yourself.
- For a change over a period, call `GetNetWorthHistory` with explicit `start_date` and `end_date`. Report the first and last dated points, the signed change (last minus first) and `change_percentage`. If the first or last point falls on a different date than requested, say so. With fewer than two points, explain that the change can't be computed.
- Daily history must span less than 12 months. For longer ranges use `week` or `month`.
- `GetInvestments` reports two different numbers. `time_weighted_return` is investment performance without deposits and withdrawals. `balance_change` is the change in value and includes deposits, withdrawals and dividends. Name which one you are quoting.
- For couples, `ownership` selects all, member, partner or joint accounts. Default to all unless the member asks otherwise.
- Follow `next_offset` until `more_results` is false before saying a list is complete.

## If data looks wrong

Call `GetConnections`. If a connection needs attention, tell the member which institution to reconnect in the Origin app. Don't present stale balances as current.

## Boundaries

Describe what the data shows. Don't recommend specific securities, trades or investment allocations. If the member asks for investment advice, suggest Origin's AI Advisor in the app or a session with an Origin financial planner. Origin tools can't move money, pay bills or place trades.
