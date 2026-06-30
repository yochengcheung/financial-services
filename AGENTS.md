# Financial Services Plugins for Codex

This repository contains Codex-ready financial services plugins, skills, MCP connector configs, and reference agent workflows for investment banking, equity research, private equity, wealth management, fund administration, and operations.

## Codex plugin layout

- `.agents/plugins/marketplace.json` is the Codex marketplace catalog for this repository.
- Each installable plugin has `.codex-plugin/plugin.json` in its own plugin directory.
- Skills live under `skills/*/SKILL.md` and should remain the source of workflow-specific instructions.
- MCP connector configs live in `.mcp.json` files inside the plugins that need them.
- Legacy `.claude-plugin` manifests are preserved for compatibility, but Codex should prefer `.codex-plugin` manifests.

## Repository structure

```text
plugins/
  agent-plugins/               # Workflow-level plugins with bundled skills
  vertical-plugins/            # Source skill bundles by financial-services vertical
  partner-built/               # Partner data and analytics plugins
managed-agent-cookbooks/       # Legacy managed-agent examples retained as references
claude-for-msft-365-install/   # Legacy Microsoft 365 add-in provisioning reference
scripts/                       # Validation and synchronization helpers
```

## Editing rules for Codex

- Edit source skills in `plugins/vertical-plugins/<vertical>/skills/` first.
- If an agent bundles a copy of a vertical skill, keep the copy synchronized with `scripts/sync-agent-skills.py`.
- Keep `.codex-plugin/plugin.json` metadata aligned with plugin capabilities when adding skills or MCP configs.
- Do not remove legacy `.claude-plugin` files unless the repository intentionally drops backward compatibility.
- Run repository checks before publishing changes when the local toolchain is available.

## Safety boundary

Nothing in this repository is investment, legal, tax, or accounting advice. All generated analyst work product must be reviewed and approved by a qualified professional before use.
