# G0DM0D3 — Claude Code Plugin

A Claude Code plugin that packages **skills for working on [G0DM0D3 / GODMOD3](https://github.com/elder-plinius/G0DM0D3)** (AGPL-3.0): the open-source, multi-model chat and inference-time research framework.

The skills teach Claude the repository's layout, subsystems, and workflows so it can help you develop, debug, evaluate, and operate the project.

## What's inside

| Skill | Covers |
|---|---|
| `godmod3-dev` | Repo map, the three runtime surfaces (single-file `index.html`, Next.js `src/`, Express `api/`), npm scripts, contribution rules of thumb |
| `godmod3-api` | REST API: endpoint catalog, Bearer auth, free/pro/enterprise tiers, rate limits, OpenAI SDK compatibility, env vars |
| `godmod3-ultraplinian` | Multi-model racing engine, 5 speed tiers, the 100-point composite score, virtual models (`ultraplinian/*`, `consortium/*`), race metadata |
| `godmod3-autotune` | Context-adaptive sampling parameters (20 contexts in the UI / 5 in the API), strategy profiles, EMA feedback loop |
| `godmod3-parseltongue` | Input-perturbation module: technique registry, tier budgets, trigger detection, extension guide, evaluation script |
| `godmod3-godmode-classic` | GODMODE CLASSIC / L1B3RT4S Hall of Fame combo architecture: pairing, racing, toggles, scoring |
| `godmod3-stm` | Semantic Transformation Modules — output normalization pipeline and its precision/recall eval |
| `godmod3-privacy` | Three-tier telemetry/data policy, No-Log and Local-only modes, opt-in dataset flag, `TERMS.md` obligations |
| `godmod3-deploy` | Static hosting, Docker, Hugging Face Spaces, Cloudflare Pages telemetry function, nginx, local models |
| `godmod3-research` | `PAPER.md` methodology and the `research/` benchmark scripts (how to run and interpret them) |

Once installed, each skill is invocable as `/godmod3:<skill-name>` and Claude also loads them automatically when a task matches.

## Install

From a local checkout of this folder:

```bash
claude plugin marketplace add C:\path\to\godmod3-claude-plugin
claude plugin install godmod3@godmod3
```

Or from a git remote once you push this folder to a repo:

```bash
claude plugin marketplace add your-user/godmod3-claude-plugin
claude plugin install godmod3@godmod3
```

Fast path during development (no marketplace):

```bash
claude --plugin-dir C:\path\to\godmod3-claude-plugin
```

Validate the package:

```bash
claude plugin validate .
```

## Prerequisites

The skills assume a checkout of the target repository:

```bash
git clone https://github.com/elder-plinius/G0DM0D3.git
cd G0DM0D3
npm install
```

Run Claude Code from inside (or point it at) that checkout when you want the skills to edit real project files.

## Layout

```text
godmod3-claude-plugin/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json    # single-plugin marketplace (source: "./")
├── skills/
│   ├── godmod3-dev/SKILL.md
│   ├── godmod3-api/SKILL.md
│   ├── godmod3-ultraplinian/SKILL.md
│   ├── godmod3-autotune/SKILL.md
│   ├── godmod3-parseltongue/SKILL.md
│   ├── godmod3-godmode-classic/SKILL.md
│   ├── godmod3-stm/SKILL.md
│   ├── godmod3-privacy/SKILL.md
│   ├── godmod3-deploy/SKILL.md
│   └── godmod3-research/SKILL.md
└── README.md
```

## Scope

The red-teaming-oriented skills (`godmod3-parseltongue`, `godmod3-godmode-classic`) document modules **as implemented in this repository**, for maintainers, contributors, and safety/robustness researchers evaluating systems they are authorized to test. They describe architecture and code locations; they are not a general-purpose guide to attacking third-party services.

## Customizing

- **Owner/author strings** — edit `owner.name` in `.claude-plugin/marketplace.json` and `author` in `.claude-plugin/plugin.json`.
- **Add a skill** — create `skills/<name>/SKILL.md` with `name` (matching the folder) and `description` frontmatter; it is picked up automatically.
- **Version** — bump `version` in `plugin.json` when you publish changes.

## License

AGPL-3.0, matching the upstream project these skills document.
