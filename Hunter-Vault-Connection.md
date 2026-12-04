# Hunter Vault Connection

Hunter Vault can act as an **optional** data provider through its MCP server: synced budgets, debts, goals, bills, and balances — plus optional expense/income logging with your approval. Everything works without it. Installing a skill never connects anything.

## Requirements

- A Hunter Vault account with **cloud sync on** (device-only data never leaves your phone, so the server can't see it).
- A host that supports remote MCP servers with OAuth login.
- MCP endpoint: `https://mcp.huntervault.app/mcp` (Streamable HTTP). The `/health` URL only checks liveness — it is not the connection.

## Connecting

**Claude (custom connector)** — the verified path: add a custom connector with the server URL above, sign in when prompted, approve the consent screen. Default scopes are `read write`; you can reconnect with `read` only for a read-only setup — write tools then refuse cleanly. Test with "What are my account balances?" and expect a freshness note with the answer.

**ChatGPT (developer mode)** — same URL and OAuth flow are expected to work, but this path is unverified. Do not treat ChatGPT connection steps as confirmed.

**Other MCP clients** — any client supporting Streamable HTTP + OAuth 2.0 (DCR + PKCE) should work with the `/mcp` URL and discovery at `/.well-known/oauth-authorization-server`.

## What the connection can do

Reads (need `read` scope): account summary, net worth, spending summary, budget progress (rows carry no currency — the skill confirms it with you before any math), debt summary, goal progress, upcoming bills.

Writes (need `write` scope **plus** your explicit confirmation of the exact entry, plus a post-write re-read): `log_expense`, `log_income`. Both are idempotent — retries reuse the echoed entry key instead of duplicating.

There are no transfer, budget, debt-payment, goal, edit, or delete tools — the skills say so and use the portable ledger for those. See [[Saving and Ledger|Saving-and-Ledger]].

## Freshness and privacy

Connected figures reflect synced cloud data only: device-only rows are invisible, months/days are UTC, lists truncate at 50 rows, and no tool reports the last sync time — so reports always carry an explicit freshness note and never claim cloud rows equal your device state.

Read-only by default, per-call data minimization, no credentials or raw tool dumps in logs or files. The skills stay generic and free: Hunter Vault is the maintainer and one optional provider, never a requirement.

## Disconnecting

Disconnect in the host (remove/disable the connector) to stop all access immediately; the skills keep working in portable/stateless mode with no changes needed. To revoke tokens server-side as well, sign out of the Hunter Vault connection where the host manages it. Note: pasted chat history may still show figures from the session — clear or export the chat per your host's retention controls if that matters.
