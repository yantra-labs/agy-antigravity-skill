# agy-antigravity-skill

[![skills.sh](https://skills.sh/b/yantra-labs/agy-antigravity-skill)](https://skills.sh/yantra-labs/agy-antigravity-skill)

Agent Skill for installing, verifying, updating, troubleshooting, and delegating work to the `agy` Antigravity CLI from Hermes Agent, Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, Cursor, Cline, and other skills.sh-compatible tools.

## Install

List available skills:

```bash
npx skills add yantra-labs/agy-antigravity-skill --list
```

Install globally for common agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill -g -a hermes-agent -a claude-code -a opencode -a antigravity -y
```

Install into the current project:

```bash
npx skills add yantra-labs/agy-antigravity-skill -a claude-code -a opencode -a codex -y
```

Install for all detected agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill --all
```

## What it covers

- `agy` discovery and version checks
- PATH setup with `agy install`
- updates with `agy update`
- safe one-shot delegation with `agy -p`
- interactive handoff with `agy -i`
- conversation continuation
- workspace scoping with `--add-dir`
- sandbox and permission guidance
- logging with `--log-file`
- plugin management with `agy plugin`
- verification patterns for parent agents

## Skill format

This repository follows the open Agent Skills format used by https://www.skills.sh: a root `SKILL.md` file with YAML frontmatter containing `name` and `description`.

## Quick smoke test

```bash
command -v agy
agy --version
agy --help | sed -n '1,80p'
```

## License

MIT
