# Installation

One skill, one upload. Every skill is a standard Agent Skills package (`SKILL.md` + scripts + references + assets), stdlib-only Python 3.9+, no network calls — so it runs in sandboxed and offline environments.

General notes:

- Custom skills do **not** sync across vendor surfaces — install once per surface you use.
- `SKILL.md` frontmatter uses only the 6 spec fields, so uploads validate on Anthropic and OpenAI surfaces.
- Prefer the command line? `npx skills add <repo-url> --skill <skill-name>` (see the skills-CLI guide in the repo).

## Claude Code (local CLI)

Copy or symlink the skill folder into `.claude/skills/` (project) or `~/.claude/skills/` (personal). Live file-watch picks it up. Note: Cowork/cloud sessions do not read `~/.claude/skills`.

## claude.ai app

Customize > Skills > upload the skill ZIP. The ZIP root must be the skill folder, and code execution must be enabled.

## Claude Skills API

Upload `skill.zip` or multipart `files[]`. Limits: under 30 MB uncompressed, max 20 skills per request. Sandboxed, no network, no runtime installs.

## ChatGPT workspace skills

Business / Enterprise / Healthcare / Edu workspaces only, subject to admin settings (skills + uploading/installing must be enabled). Plugins sidebar > Skills tab > Upload from computer > select the skill ZIP. Uploads are scanned and may enter Needs Review / Blocked states. Full walkthrough: [[ChatGPT Setup|ChatGPT-Setup]].

## OpenAI Responses API

Multipart `files[]` or a ZIP with a single top-level folder; reference it with `skill_reference` in a hosted shell, or mount via `capability_directories` (max 32) in a local shell. Limits: ZIP ≤ 50 MB, ≤ 500 files per version, file ≤ 25 MB.

## Codex

`$CWD/.agents/skills` (plus parents up to root) or `$HOME/.agents/skills` (`/etc/codex/skills` for admins). Symlinks are followed.

## Cursor

`.agents/skills/` or `.cursor/skills/` (project), `~/.agents/skills/` or `~/.cursor/skills/` (user). Sync Skills for Cloud Agents syncs only `~/.cursor/skills`.

## Copilot

`.github/skills`, `.claude/skills`, or `.agents/skills` (project); `~/.copilot/skills` or `~/.agents/skills` (user). `gh skill` CLI (v2.90+, preview) can search, install, update, and publish.

## Verify the download

Release ZIPs ship with checksums:

```bash
cd dist && sha256sum -c SHA256SUMS
```
