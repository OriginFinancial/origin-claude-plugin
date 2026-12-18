# Origin Financial for Claude

Connect your [Origin](https://useorigin.com/) account to Claude and ask questions about your finances. See how your net worth has changed, compare spending across categories, check your budget, review recurring bills and subscriptions, and explore your investments. You can also organize transactions: recategorize them, create rules, rename merchants, add tags and split purchases. Claude is designed to show you a preview and ask you to confirm before saving.

## What's included

- **Origin connector**: the Origin MCP server at `https://mcp.useorigin.com/mcp`. You sign in with your Origin account the first time Claude uses it.
- **Skills** that teach Claude how to work with your Origin data:
  - `net-worth-review`: net worth, assets, liabilities and investment performance
  - `spending-review`: spending by category, merchants and cash flow
  - `budget-check`: budget status, overspending and budget changes
  - `transaction-cleanup`: categories, rules, merchants, tags, splits and undo
  - `recurring-review`: bills, subscriptions and recurring income

## Install

In Claude, find Origin Financial in the directory and install it. In Claude Code, run:

```
/plugin install origin-financial --marketplace OriginFinancial/origin-claude-plugin
```

Then run `/mcp`, select **origin-financial** and choose **Authenticate** to sign in with your Origin account.

## Requirements

An Origin plan that includes MCP Connector. Sign up at [useorigin.com](https://useorigin.com/).

## Try asking

- "How has my net worth changed over the past six months?"
- "Which categories accounted for most of my spending last month?"
- "How much is left in my budget this month?"
- "What subscriptions am I paying for?"
- "Move every Costco charge since January into Groceries."

## What it can't do

Origin's tools for Claude can't move money, pay bills, place trades or cancel subscriptions with a provider. Edits change how your data is organized in Origin only.

## Privacy and support

- Privacy policy: https://useorigin.com/legal/privacy-policy#connected-ai-tools
- Terms of Use: https://useorigin.com/legal/terms-conditions
- Connected AI Tools Terms: https://useorigin.com/legal/terms-conditions#connected-ai-tools
- Help: https://support.useorigin.com/hc/en-us/articles/51216715110925
- Support: hereforyou@useorigin.com

To disconnect, revoke Claude in Origin under Settings › MCP Connector. Removing the connector in Claude alone doesn't revoke Origin's access.

## About Origin

Investment advisory services are offered through Origin Investment Advisory LLC, an SEC-registered investment adviser. Origin is not affiliated with Anthropic.

## License

The plugin's files are licensed under the [Apache License 2.0](LICENSE). This license covers only the files in this repository. Use of the Origin service, including the Origin connector, is governed by Origin's Terms of Use, including Section 19A (Connected AI Tools). Origin and the Origin logo are trademarks of Blend Financial Inc. d/b/a Origin Financial and are not licensed under the Apache License.
