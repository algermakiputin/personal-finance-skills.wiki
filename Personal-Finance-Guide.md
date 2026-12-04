# Personal Finance Guide

The single front door for all 16 specialists: describe any money question in plain words and get walked through the right playbook — no need to install all 16 skills up front. Default tone is professional and calm.

## How to use it

1. Upload `personal-finance-guide.zip` once (see [[Installation]]).
2. Ask in plain words: "Pay off my cards", "Where did my money go last month", "Can I spend money right now".
3. The guide classifies your question with a deterministic keyword router, confirms when ambiguous, and walks you through that skill's condensed playbook.
4. For exact schedules or simulations, it names the one specialist skill to install and what to paste into it.

Optional prefixes force a hint (the classifier still decides): `debt:`, `budget:`, `save:`, `spend:`, `review:`.

## Logging spending

Say things like "Log ₱250 for lunch paid with my card" or "Save my spending: 250 for lunch". The guide confirms the parsed entry (amount, what, account, date, currency — asking for whatever is missing) and saves via the portable ledger first. A Hunter Vault connection is only ever offered afterwards as an optional second step — never the first or only way to save. Details: [[Saving and Ledger|Saving-and-Ledger]].

## What it won't do

- Guess when your question is ambiguous — it asks one clarifying question instead.
- Mix currencies in one total, treat a missing APR as zero, or present estimates as exact figures. Guide-direct figures are labeled ESTIMATE; exact math comes from a specialist skill's engine.
- Ask for account numbers, logins, or credentials of any kind.
