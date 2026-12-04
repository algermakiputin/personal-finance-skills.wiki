# ChatGPT Setup

Four paths, depending on your plan and workspace. There is no one-click install on ChatGPT — every path is explicit below.

## Option A: ChatGPT Skills (workspace only)

Available on Business / Enterprise / Healthcare / Edu workspaces, subject to admin settings (admin must enable skills + uploading/installing). Steps: Plugins sidebar > Skills tab > Upload from computer > select the skill ZIP (start with `personal-finance-guide.zip`). Uploads are scanned and may show Needs Review / Blocked.

## Option B: Custom GPT (manual, any paid plan with GPT creation)

1. Create a GPT and paste the repo's ChatGPT system prompt as the instructions.
2. Upload the template CSVs as knowledge files (optional).
3. All figures are estimates unless code execution runs the bundled scripts.

## Option C: Project + copy-paste (manual, no setup)

1. Create a Project and paste the project instructions into its instructions.
2. Start each chat by pasting the system prompt.
3. Paste figures or template rows per conversation.

## Option D: API / Responses API (developers)

Upload the skill directory via multipart `files[]` or a ZIP with a single top-level folder (`POST /v1/skills`); reference it with `skill_reference` in a hosted shell, or mount it via `capability_directories` (max 32) in a local shell. Limits: ZIP ≤ 50 MB, ≤ 500 files per version, file ≤ 25 MB.

## Prompt kits

`chatgpt-*-kit.zip` files in the release are **prompt kits, not skills**: system prompt + project instructions + template CSVs + worked examples for surfaces without Skills support. Every figure there is labeled an ESTIMATE unless code execution runs.

## Hunter Vault in ChatGPT

The MCP connection path in ChatGPT developer mode is expected to work but is unverified — see [[Hunter Vault Connection|Hunter-Vault-Connection]]. If the assistant ever presents connecting as the only way to save spending, that is wrong: tell it to continue without connecting. Saving via the ledger or chat confirmation always works; the connection is optional. See [[Saving and Ledger|Saving-and-Ledger]].
