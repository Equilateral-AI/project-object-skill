# Project/Object Skill

An [agent skill](https://skills.sh) that gives AI coding agents persistent session memory and standards injection. Works across Claude Code, Cursor, Codex CLI, Windsurf, and any agent that supports the skills.sh specification.

## What It Does

- **Session memory**: Persists decisions, patterns, corrections, and notes between AI coding sessions
- **Standards injection**: Loads YAML coding standards and enforces them during sessions
- **Cross-platform**: Syncs context to any AI coding tool

## Installation

### Via skills.sh

```bash
npx skills add Equilateral-AI/project-object-skill
```

### Manual

Copy `SKILL.md` to your agent's skills directory:
- Claude Code: `~/.claude/skills/`
- Cursor: `.cursor/skills/`

## How It Works

1. **Session start**: Agent reads `~/.project-object/{project}/context.md` and any `.standards/yaml/*.yaml` files
2. **During session**: Agent follows established context and enforces standards
3. **Session end**: Agent harvests new decisions, patterns, and corrections from the conversation

## Automated Setup (Optional)

For automatic harvesting with Claude Code hooks:

```bash
npm install -g @equilateral_ai/project-object
project-object init
```

## Standards

To add standards injection, create a directory in your project for reviewed YAML rule files. No package installation is required:

```bash
mkdir -p .standards/yaml
```

Add files using the [Standards Schema Reference](references/STANDARDS-SCHEMA.md), or review and copy applicable YAML files from the [Open Core standards library](https://github.com/Equilateral-AI/equilateral-agents-open-core/tree/main/.standards/yaml).

### Community Standards

Battle-tested patterns contributed by the community. Add them to your project and submit your own via PR:

```bash
git submodule add https://github.com/Equilateral-AI/EquilateralAgents-Community-Standards .standards-community
```

Includes patterns, real-world examples, workflow patterns, and integration guides -- all in YAML format. See the [Community Standards repo](https://github.com/Equilateral-AI/EquilateralAgents-Community-Standards) for contribution guidelines.

See [references/STANDARDS-SCHEMA.md](references/STANDARDS-SCHEMA.md) for the YAML schema.

## The Learning Loop

This skill provides static session memory and standards. For adaptive learning that automatically promotes corrections to behavioral rules, see [MindMeld](https://mindmeld.dev).

## Related

- [@equilateral_ai/project-object](https://github.com/Equilateral-AI/project-object) - The npm package with Claude Code hooks
- [Open Core standards library](https://github.com/Equilateral-AI/equilateral-agents-open-core/tree/main/.standards/yaml) - Curated YAML rules
- [Community Standards](https://github.com/Equilateral-AI/EquilateralAgents-Community-Standards) - Community-contributed patterns (PRs welcome)
- [MindMeld](https://mindmeld.dev) - Adaptive learning loop for AI agents

## License

MIT
