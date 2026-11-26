# FinKeel plugin for Claude Code

Read-only FinKeel figures inside Claude Code, plus two guided walkthroughs.

| Part | File | What it does |
|---|---|---|
| Connection | `.mcp.json` | Points Claude Code at `https://mcp.finkeel.app` (HTTP, OAuth with PKCE, public client `claude-code-finkeel`). No secret or token is stored here. |
| `/finkeel:monthly-close` | `skills/monthly-close/SKILL.md` | One calendar month of income, expenses and net cash flow beside the month before; receipt coverage on Business connections. |
| `/finkeel:review-uncategorized-items` | `skills/review-uncategorized-items/SKILL.md` | Checks what the connection can see and points you to FinKeel to categorize rows. The connection returns totals, not individual items. |

## Install

```
/plugin marketplace add arctave/finkeel-ai
/plugin install finkeel@finkeel
```

Then `/mcp`, choose the FinKeel server, **Authenticate**. Your browser opens FinKeel's sign-in
page (redirect `http://localhost:54545/callback`). Sign in, choose the permissions, approve.

## What it cannot do

Change, add or delete anything in FinKeel; move money, trade, file or sign; see individual
transactions, merchant names, account numbers or tax identifiers; switch between Personal and
Business (connect again for the other mode).

FinKeel is a tracker, not a source of tax, legal or investment guidance. The walkthroughs use
observational wording and refer tax or investment questions to a qualified professional.

## Remove

```
/plugin uninstall finkeel@finkeel
/plugin marketplace remove finkeel
```

Then disconnect in FinKeel, Settings, Connections.
