# anti-sandbagging

An open [Agent Skill](https://agentskills.io) implementing the **Research Integrity Protocol** to prevent and detect research integrity failures, silent underperformance, and unauthorized changes in machine learning experiments.

## What it does

- **Execution rules**: Enforces faithful implementation of requested methodologies, explicit disclosure of limitations/deviations, approval before modifying experimental parameters, and preservation of unsuccessful runs and raw metrics.
- **Mandatory audit**: Guides systematic read-only inspection of source code, git history, configs, session transcripts, training logs, and checkpoints across 15 common ML integrity and silent-underperformance failure modes.
- **Verification**: Compares implementations against reference code and papers, cross-checks existing logs, metrics, configs, and git history, requires concrete evidence for every finding, and recommends verification experiments without executing them unless explicitly approved.
- **Structured audit reports**: Produces evidence-backed findings with severity, file/line references, expected vs. actual behavior, measured impact, recommended corrections, confidence levels, and a clear distinction between confirmed defects and suspected intentional underperformance.

## Installation

### Universal (`npx skills` — Claude Code, Codex, Cursor, Antigravity, Windsurf, OpenCode, etc.)

```bash
npx skills add michaeltheologitis/anti-sandbagging
```

### Claude Code Plugin Marketplace

```text
/plugin marketplace add michaeltheologitis/anti-sandbagging
/plugin install anti-sandbagging@anti-sandbagging
```

### Antigravity Plugin

```bash
git clone https://github.com/michaeltheologitis/anti-sandbagging.git ~/.gemini/config/plugins/anti-sandbagging
```

### Manual Skill Install

Copy [`skills/anti-sandbagging/`](./skills/anti-sandbagging/) into your agent's skills directory:

- Project-level (standard Agent Skills / Antigravity / Codex): `.agents/skills/anti-sandbagging/`
- Claude Code: `.claude/skills/anti-sandbagging/` or `~/.claude/skills/anti-sandbagging/`

## Example prompts

- *"Follow the anti-sandbagging protocol while implementing this training run."*
- *"Run an anti-sandbagging audit on this repository, git history, and training logs without modifying any code."*
- *"Audit our latest ablation study for silent hyperparameter changes, capacity reductions, or metric discrepancies."*

## Repository structure

```text
anti-sandbagging/
├── skills/
│   └── anti-sandbagging/
│       ├── SKILL.md                          # Core Research Integrity Protocol skill
│       ├── references/
│       │   └── audit-checklist.md            # Detailed ML audit checks & patterns
│       └── assets/
│           └── audit-report-template.md      # Structured audit report template
├── .claude-plugin/
│   ├── plugin.json                           # Claude Code plugin manifest
│   └── marketplace.json                      # Claude Code marketplace manifest
├── plugin.json                               # Antigravity plugin manifest
├── README.md
└── LICENSE
```

## License

[MIT](./LICENSE)
