# For Developers

## Repo layout

```text
skills/               17 skill packages (SKILL.md + scripts/references/assets)
packages/finance-core/  the engine (stdlib only, JSON in/out)
templates/            CSV templates + field guides (one per topic)
prompts/              ChatGPT / Claude prompt kits and install alternatives
examples/             worked conversations (synthetic data) + sample workspace
evaluations/          activation matrix + per-skill scenarios + rubrics
docs/                 research, compatibility, architecture, methodology, install guides
tooling/              validator, engine-vendoring build, reproducible packager
tests/                unit + packaging tests (stdlib unittest)
dist/                 release ZIPs + manifest.json + SHA256SUMS (built, verified)
```

## Architecture

The LLM plans and explains; `finance_core` computes. Calculators never touch the network, and skill scripts never open MCP connections — the host platform owns authorized connections and hands tool result text to the offline parsers. Money is `Decimal` everywhere (float input rejected); mixed currencies raise instead of converting silently.

## Verify before you trust

```bash
python3 -m unittest discover -s tests
python3 tooling/validation/validate.py --run-cli --strict
python3 tooling/build/vendor.py check-deps --root .
python3 tooling/packaging/package.py --version <next>
```

The validator enforces frontmatter shape, skill structure, no network imports, no secrets, and byte-identical vendored engine copies. Builds are reproducible (fixed mtime, sorted entries).

## Contributing

Small, tested, Decimal-only changes welcome — see CONTRIBUTING.md in the repo. Never commit real financial data; eval fixtures stay fictional.

## Release artifacts

Every release publishes one ZIP per skill, the all-skills bundle, one prompt kit per topic skill, templates, `manifest.json`, and `SHA256SUMS` — all built by the packager, never hand-assembled. The website links to GitHub Releases and never re-hosts different bytes.
