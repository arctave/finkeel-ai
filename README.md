# FinKeel for AI assistants

Connect the AI assistant you already use to your own FinKeel figures. The connection is
**read-only**: your assistant can read totals FinKeel has already computed, and it cannot add,
change or delete anything, send anything, or move money.

FinKeel is a tracking and estimation tool. It does not give tax, investment or legal advice,
and it does not prepare or file tax returns.

## What your assistant can read

| Tool | What it returns | Accounts |
|---|---|---|
| `finkeel_get_ledger_summary` | Income, expenses and net cash flow for a date range you name | Personal and Business |
| `finkeel_get_audit_readiness` | How many expenses of $75 or more have a receipt attached | Business only |

When a period has no entries yet, FinKeel says so instead of showing $0.

## How the connection works

- **You approve it on FinKeel's own page.** Your assistant opens `https://finkeel.app/oauth/connect`
  in your browser. You sign in there and choose the permissions; nothing is pre-selected. Your
  FinKeel password never goes to the assistant.
- **One mode per connection.** A connection sees either your Personal or your Business account,
  whichever you signed in with. To use the other one, connect again.
- **You can disconnect at any time** in FinKeel, Settings, Connections. A connection also lapses
  after 30 days without use, and after 90 days at most.
- **Limits.** 60 reads per hour per connection.
- **No secrets in this repository.** Every package here is a public sign-in client (OAuth 2.1 with
  PKCE). Your assistant keeps its own sign-in token in its own credential store.

Once a figure is returned to your assistant, your assistant's own terms govern what happens to it.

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
