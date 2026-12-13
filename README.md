# FinKeel for AI assistants

Connect the AI assistant you already use to your own FinKeel figures. The connection is
**read-only**: your assistant can read totals FinKeel has already computed and, only if you
allow it, individual records. It cannot add, change or delete anything, send anything, or move
money.

FinKeel is a tracking and estimation tool. It does not give tax, investment or legal advice,
and it does not prepare or file tax returns.

## What your assistant can read

| Tool | What it returns | Accounts |
|---|---|---|
| `finkeel_get_ledger_summary` | Income, expenses and net cash flow for a date range you name | Personal and Business |
| `finkeel_get_audit_readiness` | How many expenses of $75 or more have a receipt attached | Business only |

When a period has no entries yet, FinKeel says so instead of showing $0.

### Optional item-level access

Three further choices on the approval screen let your assistant read individual records. Each is
separate, none is pre-selected, and each works for Personal and Business accounts.

| Choice | What it returns |
|---|---|
| Transactions (`transactions:read`) | Individual transactions in a date range: date, amount, merchant name, category, source and links to a receipt or transfer |
| Receipt items (`receipts:items:read`) | Receipt line items: description, quantity, unit price, line total, tax, discounts and category, with store, date and receipt totals |
| Accounts and balances (`accounts:read`) | Accounts, debts and statements with recorded balances, at most the last four digits, reconciliation status and saved net worth history |

The connection does not send your notes, the bank transaction description field, card numbers,
full account or loan numbers, bank-connection or email identifiers, receipt images, raw receipt
text or statement PDF links. Merchant names, receipt line descriptions and account names are sent
as recorded and are not redacted.

The approval screen lists a choice only when your assistant asks for it. The Gemini CLI and Cursor
packages here ask only for totals and receipt coverage.

## How the connection works

- **You approve it on FinKeel's own page.** Your assistant opens `https://finkeel.app/oauth/connect`
  in your browser. You sign in there and choose the permissions; nothing is pre-selected. Your
  FinKeel password never goes to the assistant.
- **One mode per connection.** A connection sees either your Personal or your Business account,
  whichever you signed in with. To use the other one, connect again.
- **You can disconnect at any time** in FinKeel, Settings, Connections. A connection also lapses
  after 30 days without use, and after 90 days at most.
- **Limits.** Each connection allows 30 successful reads in five minutes and 60 in an hour.
  There is also a shared limit of 120 successful reads per hour across all connections for one login.
  If a read hits a limit, wait five minutes and try once. If it still fails due to the limit,
  pause for an hour.
- **No secrets in this repository.** Every package here is a public sign-in client (OAuth 2.1 with
  PKCE). Your assistant keeps its own sign-in token in its own credential store.

Once anything is returned to your assistant, your assistant's own terms govern what happens to it.

## Install

The connector address is the same everywhere: `https://mcp.finkeel.app`.

### Claude Code

```
/plugin marketplace add arctave/finkeel-ai
/plugin install finkeel@finkeel
```

Then run `/mcp`, pick the FinKeel server and choose **Authenticate**. The plugin adds two guided
walkthroughs: `/finkeel:monthly-close` and `/finkeel:review-uncategorized-items`.

### Gemini CLI

```
gemini extensions install https://github.com/arctave/finkeel-ai
```

Then run `/mcp auth finkeel` inside the CLI and sign in in your browser.

### Google Antigravity

```
agy plugin install https://github.com/arctave/finkeel-ai
```

Antigravity opens your browser for the FinKeel sign-in the first time the server connects.

### Cursor

Open [cursor/INSTALL.md](cursor/INSTALL.md) for a one-click install link, or copy
[cursor/mcp.json](cursor/mcp.json) into `~/.cursor/mcp.json`. Then go to Cursor Settings,
Tools & MCP, and choose **Connect** next to FinKeel.

### Claude, ChatGPT, Grok and other chat apps

Add FinKeel as a connector in the app's connector settings, using the address
`https://mcp.finkeel.app`. Step-by-step help: <https://finkeel.app/help>.

## Example questions

- "Using FinKeel, summarize my income, expenses and net cash flow for this year so far."
- "In FinKeel, what were my total expenses last month?"
- "Business: how many of my FinKeel expenses of $75 or more have a receipt attached?"

## Remove

Uninstall the package in your assistant, then disconnect in FinKeel, Settings, Connections.

## Support and policies

- Help: <https://finkeel.app/help> · Support: support@finkeel.app
- Privacy: <https://finkeel.app/privacy> · Terms: <https://finkeel.app/terms>

An account is required. FinKeel's tax and bank features cover the United States.
