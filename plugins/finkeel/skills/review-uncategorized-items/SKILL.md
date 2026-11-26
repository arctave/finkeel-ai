---
name: review-uncategorized-items
description: Hand-off walkthrough for uncategorized or undocumented items. The FinKeel connection cannot list individual transactions, so this checks what it can (receipt coverage on Business connections, whether the period has entries) and points the user to FinKeel to categorize the rows. Use when the user asks to review uncategorized items, clean up categories, or find missing receipts.
---

# Review uncategorized items (read-only hand-off)

## Be upfront first

The FinKeel connection returns totals and counts only. It does NOT expose transaction rows, merchant names or categories, so you cannot see which items are uncategorized and you must not claim to. Say this in the first sentence of your reply. Categorizing happens inside FinKeel, by the person; nothing in this connection edits a record.

Use observational wording only. Do not tell the user what to deduct, claim or file.

## What you can check

Tools (read-only):
- `finkeel_get_ledger_summary` - confirms the period has entries and gives its totals.
- `finkeel_get_audit_readiness` - Business connections only: expenses of $75 or more, how many have a receipt, how many do not.

## Steps

1. **Pick the period.** Use the period the user names, or the current calendar year to date if none. Say which you used.
2. **Confirm there is data.** Call `finkeel_get_ledger_summary` for the period. If it returns `status: "insufficient_data"`, say FinKeel has no entries for that period yet and stop; do not present $0.
3. **Business connections.** Call `finkeel_get_audit_readiness`. Report the counts as returned: expenses at or above the threshold, with a receipt, without a receipt. If the tool is not available (Personal connection), say receipt coverage is a Business-connection figure and move on.
4. **Hand off to FinKeel.** Tell the user where the rows live: in FinKeel, Transactions has the review view where each uncategorized entry can be categorized, and the receipt vault is where a missing receipt is attached. Describe the steps; do not claim to have performed them.
5. **Offer a re-check.** After the user has worked through the rows in FinKeel, offer to re-run step 3 so they can see the counts change.

## Honesty rules

- Never invent items, counts or merchants. Only counts returned by the tool may be stated.
- Do not ask the user to paste transactions, statements or account numbers into the chat.
- If a call fails with an unavailable or rate-limit message, relay it and stop; do not guess a cause or loop.
- A receipt count describes documentation on file. It says nothing about whether an expense is deductible; for that, point to a qualified tax professional.
