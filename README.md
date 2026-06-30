# Codex for Financial Services

Codex-ready reference plugins, skills, and data connector configs for common financial-services workflows: investment banking, equity research, private equity, wealth management, fund administration, and operations.

This fork keeps the original Claude plugin manifests for compatibility, but adds Codex-native plugin manifests and a Codex marketplace catalog so the same workflow content can be installed and used from Codex.

> [!IMPORTANT]
> Nothing in this repository constitutes investment, legal, tax, or accounting advice. These plugins draft analyst work product for review by a qualified professional. They do not make investment recommendations, execute transactions, bind risk, post to a ledger, or approve onboarding.

## What changed for Codex

- Added `.agents/plugins/marketplace.json` as the Codex marketplace catalog.
- Added `.codex-plugin/plugin.json` to every installable plugin directory.
- Added `AGENTS.md` with Codex-specific repository guidance.
- Kept `.claude-plugin` manifests as a legacy compatibility layer.
- Kept existing skills, commands, MCP configs, and cookbook references in place.

## Repository layout

```text
plugins/
  agent-plugins/               # Named workflow plugins with bundled skills
  vertical-plugins/            # Skill and connector bundles by financial-services vertical
  partner-built/               # Partner-authored data and analytics plugins
managed-agent-cookbooks/       # Legacy managed-agent examples retained as references
claude-for-msft-365-install/   # Legacy Microsoft 365 add-in provisioning reference
scripts/                       # Validation and synchronization helpers
```

## Codex marketplace

Codex marketplace catalog: `.agents/plugins/marketplace.json`

Installable plugin entries include:

| Plugin | What it does |
|---|---|
| financial-analysis | Core financial modeling and analysis tools: DCF, comps, LBO, 3-statement models, competitive analysis, and deck QC |
| investment-banking | Client and market insights, deck creation, financial analysis, and transaction management |
| equity-research | Earnings analysis, initiating coverage reports, and research workflows |
| private-equity | Deal sourcing, screening, diligence, IC memos, and portfolio monitoring |
| wealth-management | Client reviews, financial planning, portfolio analysis, and client reporting |
| fund-admin | GL reconciliation, break tracing, accruals, roll-forwards, variance commentary, and NAV tie-out |
| operations | KYC document parsing and rules-grid evaluation |
| pitch-agent | Comps, precedents, and LBO analysis through a branded pitch deck |
| market-researcher | Sector or theme research through industry overview, competitive landscape, peer comps, and ideas shortlist |
| earnings-reviewer | Earnings call and filings through model update and note draft |
| meeting-prep-agent | Briefing pack before client meetings |
| model-builder | DCF, LBO, 3-statement, and comps workflows |
| gl-reconciler | Finds breaks, traces root cause, and routes for sign-off |
| kyc-screener | Parses onboarding docs, runs rules, and flags gaps |
| valuation-reviewer | Ingests GP packages, runs valuation templates, and stages LP reporting |
| month-end-closer | Accruals, roll-forwards, and variance commentary |
| statement-auditor | Audits pre-generated LP statements before distribution |
| lseg | Bond RV, swap curves, FX carry, options vol, and macro-rates monitoring on LSEG data |
| spglobal | S&P Global financial data and analytics skills |
| claude-for-msft-365-install | Legacy Microsoft 365 add-in provisioning reference retained for migration work |

## Working with skills

- Source skills live in `plugins/vertical-plugins/<vertical>/skills/`.
- Agent plugins under `plugins/agent-plugins/<agent>/skills/` contain bundled copies of selected skills.
- When changing a source skill, synchronize bundled copies with `scripts/sync-agent-skills.py` if the local toolchain is available.
- MCP configs live in `.mcp.json` files inside the plugins that need connector access.

## Legacy content

Some directory and file names still include `claude` because they are retained compatibility and migration artifacts. Codex should use `.agents/plugins/marketplace.json`, `.codex-plugin/plugin.json`, `AGENTS.md`, and the `skills/` directories as the primary entry points.

## License

[Apache License 2.0](./LICENSE)
