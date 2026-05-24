# agy-antigravity-skill

[![skills.sh](https://skills.sh/b/yantra-labs/agy-antigravity-skill)](https://skills.sh/yantra-labs/agy-antigravity-skill)

A skills.sh-compatible Agent Skill for using the `agy` Antigravity CLI safely from Hermes Agent, Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, Cursor, Cline, and other agent tools.

The repository uses the standard template-skill shape:

```text
agy-antigravity-skill/
└── SKILL.md
```

`SKILL.md` contains only the required portable frontmatter fields (`name`, `description`) plus Markdown instructions, matching the format created by `npx skills init template-skill`.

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
- conversation continuation and resume
- workspace scoping with `--add-dir`
- sandbox and permission guidance
- logging with `--log-file`
- plugin management with `agy plugin`
- verification patterns for parent agents

## Quick smoke test

```bash
command -v agy
agy --version
agy --help | sed -n '1,80p'
```

## Validate this skill

```bash
npx skills add . --list
```

Expected result: one skill named `agy-antigravity-cli`.

## License

MIT
