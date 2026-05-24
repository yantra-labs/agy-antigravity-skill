---
name: agy-antigravity-cli
description: Use when an agent needs to install, verify, update, troubleshoot, or delegate work to the `agy` Antigravity CLI from Hermes Agent, Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, Cursor, Cline, or other skills.sh-compatible agent tools. Covers safe non-interactive `agy -p`, interactive handoff with `agy -i`, workspace scoping, sandbox/permission flags, plugin management, logging, update/install checks, and cross-agent orchestration patterns.
version: 1.0.0
author: Yantra Labs
license: MIT
metadata:
  hermes:
    tags: [agy, antigravity, cli, agents, delegation, skills-sh, hermes-agent, claude-code, opencode]
    related_skills: []
  agents:
    compatible: [hermes-agent, claude-code, opencode, codex, antigravity, gemini-cli, cursor, cline, universal]
---

# AGY Antigravity CLI Skill

## Overview

Use this skill to operate the `agy` command-line interface as a delegated AI coding agent. `agy` is a terminal entry point for Antigravity-style agent sessions. It can run a one-shot prompt, start an interactive prompt, resume conversations, manage plugins, configure PATH integration, and update itself.

The goal is to make `agy` useful from other agent tools without accidental hangs, unbounded workspace access, or unsafe permission settings. Prefer deterministic, non-interactive commands for automation. Use interactive mode only when a human or a PTY-capable parent agent is intentionally taking over the session.

This skill is designed for installation through the open skills ecosystem at https://www.skills.sh and works as a plain Agent Skill: a directory containing `SKILL.md` with YAML frontmatter.

## When to Use

Use this skill when the user or parent agent asks to:

- Check whether `agy` / Antigravity CLI is installed and usable.
- Install or update `agy` after the binary is already available.
- Run an Antigravity CLI task from another agent such as Hermes Agent, Claude Code, OpenCode, Codex, Gemini CLI, Cursor, Cline, or Antigravity itself.
- Delegate a coding, refactoring, research, plugin, or repository task to `agy`.
- Resume or continue a previous `agy` conversation.
- Manage `agy` plugins or import plugins from Gemini/Claude contexts.
- Configure shell PATH so `agy` is available in future terminals.
- Debug `agy` failures, log files, timeouts, permissions, or sandbox behavior.

Do not use this skill for general shell commands that do not involve `agy`. Do not run `agy` with broad write permissions in a sensitive repository unless the user explicitly requests it and you have bounded the workspace.

## Quick Reference

| Goal | Command |
| --- | --- |
| Locate binary | `command -v agy` |
| Check version | `agy --version` |
| Show help | `agy --help` or `agy help` |
| One-shot prompt | `agy -p "<task>"` |
| One-shot with timeout | `agy -p "<task>" --print-timeout 15m` |
| Interactive prompt | `agy -i "<initial task>"` |
| Continue latest conversation | `agy --continue` or `agy -c` |
| Resume by conversation ID | `agy --conversation <id>` |
| Add workspace directory | `agy --add-dir /absolute/path -p "<task>"` |
| Run sandboxed | `agy --sandbox -p "<task>"` |
| Write logs somewhere explicit | `agy --log-file /absolute/path/agy.log -p "<task>"` |
| Configure PATH | `agy install` |
| Update CLI | `agy update` |
| Plugin help | `agy plugin help` |
| List plugins | `agy plugin list` |
| Install plugin | `agy plugin install <target>` |
| Validate plugin | `agy plugin validate <path>` |

Observed CLI surface for `agy` 1.0.x:

```text
--add-dir                       Add a directory to the workspace (repeatable)
-c, --continue                  Continue the most recent conversation
--conversation                  Resume a previous conversation by ID
--dangerously-skip-permissions  Auto-approve all tool permission requests without prompting
-i, --prompt-interactive        Run an initial prompt interactively and continue the session
--log-file                      Override CLI log file path
-p, --print                     Run a single prompt non-interactively and print the response
--print-timeout                 Timeout for print mode wait (default 5m0s)
--prompt                        Alias for --print
--sandbox                       Run in a sandbox with terminal restrictions enabled

subcommands: changelog, help, install, plugin/plugins, update
```

## Safety Model

Treat `agy` as an autonomous agent with the ability to inspect and modify files depending on its permissions and workspace. Before delegating work:

1. Use absolute paths for all workspace directories.
2. Limit workspace scope with `--add-dir` when the task only needs specific repositories or folders.
3. Prefer `--sandbox` for exploration, review, planning, analysis, or tasks that should not write broadly.
4. Avoid `--dangerously-skip-permissions` by default. Only use it in disposable sandboxes, CI containers, or when the user explicitly asks for full automation and the workspace is safe.
5. Use `--log-file` for non-trivial runs so failures can be diagnosed later.
6. Set a realistic `--print-timeout` for one-shot work. The default is short for large coding tasks.
7. Verify results independently after `agy` finishes. Do not trust only the final text if files, commits, PRs, or external side effects matter.

## Installation and Discovery via skills.sh

This repository is compatible with the skills.sh CLI because it contains a root `SKILL.md` with required `name` and `description` frontmatter.

Install globally for common agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill -g -a hermes-agent -a claude-code -a opencode -a antigravity -y
```

Install into the current project for selected agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill -a claude-code -a opencode -a codex -y
```

List skills in the repository without installing:

```bash
npx skills add yantra-labs/agy-antigravity-skill --list
```

Install to all detected agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill --all
```

Agent install locations used by skills.sh include:

| Agent | `--agent` | Project location | Global location |
| --- | --- | --- | --- |
| Hermes Agent | `hermes-agent` | `.hermes/skills/` | `~/.hermes/skills/` |
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |
| Codex | `codex` | `.agents/skills/` | `~/.codex/skills/` |
| Antigravity | `antigravity` | `.agents/skills/` | `~/.gemini/antigravity/skills/` |
| Gemini CLI | `gemini-cli` | `.agents/skills/` | `~/.gemini/skills/` |
| Cursor | `cursor` | `.agents/skills/` | `~/.cursor/skills/` |
| Cline | `cline` | `.agents/skills/` | `~/.agents/skills/` |
| Universal / Amp / Replit | `universal`, `amp`, `replit` | `.agents/skills/` | `~/.config/agents/skills/` |

## Verify `agy` Availability

Run safe discovery before attempting work:

```bash
command -v agy || true
agy --version 2>&1 || true
agy --help 2>&1 | sed -n '1,120p'
```

A healthy result should show a binary path and version. Example:

```text
/Users/example/.local/bin/agy
1.0.2
Usage of agy:
  --add-dir ...
```

If `agy` is missing but expected to exist, inspect common user-local paths and shell startup files:

```bash
printf 'SHELL=%s\nHOME=%s\nPATH=%s\n' "$SHELL" "$HOME" "$PATH"
ls -la "$HOME/.local/bin/agy" 2>/dev/null || true
ls -la "$HOME/.local/bin" 2>/dev/null || true
```

If the binary exists but PATH cannot find it, run:

```bash
"$HOME/.local/bin/agy" install
```

or add the directory to the shell profile in the style used by the host environment.

## Running One-Shot Tasks

Use `agy -p` for automation from other agents. It prints the response and exits.

Basic pattern:

```bash
agy --add-dir /absolute/path/to/repo \
  --log-file /absolute/path/to/repo/.agy-run.log \
  -p "Inspect this repository and summarize the test strategy. Do not modify files."
```

For larger tasks, increase the print timeout:

```bash
agy --add-dir /absolute/path/to/repo \
  --print-timeout 30m \
  --log-file /absolute/path/to/repo/.agy-implement.log \
  -p "Implement the requested change, run relevant tests, and summarize files changed."
```

For review or planning tasks, prefer sandbox mode:

```bash
agy --sandbox --add-dir /absolute/path/to/repo \
  -p "Review the code for likely bugs. Do not change files. Return findings with file paths and line numbers."
```

### Prompting Pattern for Reliable Delegation

Give `agy` a complete task packet:

```text
Task: <specific goal>
Repository: /absolute/path/to/repo
Constraints:
- Do not modify files outside the repository.
- Preserve existing style and public APIs unless necessary.
- Run the smallest relevant tests before finishing.
- If blocked, explain the blocker and the exact command/output.
Expected final response:
- Summary
- Files changed
- Tests run and results
- Remaining risks
```

This reduces ambiguity and makes the result easier for the parent agent to verify.

## Interactive Handoff

Use `agy -i` only when the parent runtime supports a real interactive terminal / PTY or a human wants to continue manually.

```bash
agy --add-dir /absolute/path/to/repo -i "Start by reading the repository and asking me before making changes."
```

In automated agents, do not start `agy -i` in a plain non-PTY command because it can hang waiting for input. If the host supports background processes, mark it as interactive/PTY and document how to stop it.

## Continuing Conversations

Continue the most recent conversation:

```bash
agy --continue
```

Continue and provide a new instruction in one-shot mode if supported by the runtime:

```bash
agy --continue -p "Continue from the previous plan and run the next verification step."
```

Resume a known conversation:

```bash
agy --conversation <conversation-id>
```

If conversation IDs are not known, inspect the log file location or use `--continue` carefully. Avoid continuing a stale conversation in the wrong repository.

## Plugin Management

`agy plugin` manages imported and marketplace plugins.

```bash
agy plugin help
agy plugin list
agy plugin install <target>
agy plugin uninstall <name>
agy plugin enable <name>
agy plugin disable <name>
agy plugin validate /absolute/path/to/plugin
agy plugin import gemini
agy plugin import claude
agy plugin link <marketplace> <target>
```

Before installing or importing plugins, consider supply-chain risk:

- Prefer official or audited plugin sources.
- Validate local plugin paths with `agy plugin validate`.
- Review plugin permissions and generated files before enabling in sensitive projects.
- Record what was installed in the final response.

## Updating and PATH Configuration

Check current version:

```bash
agy --version
agy changelog
```

Update:

```bash
agy update
```

Configure shell PATH and aliases:

```bash
agy install
```

Optional install flags:

```bash
agy install --dir /custom/bin/directory
agy install --skip-aliases
agy install --skip-path
```

After install or update, verify in a fresh shell if possible:

```bash
command -v agy
agy --version
```

## Cross-Agent Recipes

### Hermes Agent

Use a normal terminal tool call for quick checks and a tracked background process for long work. Prefer foreground with a generous timeout for bounded one-shot tasks.

```bash
agy --add-dir /absolute/path/to/repo --print-timeout 20m -p "<task>"
```

If the run changes files, verify with:

```bash
git -C /absolute/path/to/repo status --short
git -C /absolute/path/to/repo diff --stat
git -C /absolute/path/to/repo diff --check
```

### Claude Code / OpenCode / Codex

When invoking from another coding agent, keep `agy` as a subprocess and make the handoff explicit:

```bash
agy --add-dir "$PWD" --print-timeout 30m -p "
You are being delegated a bounded subtask by another coding agent.
Goal: <goal>
Rules: stay inside this repository, make minimal changes, run relevant tests, summarize exact files changed.
"
```

After it finishes, the parent agent should inspect diffs and run its own verification. Do not blindly commit `agy` output.

### CI or Disposable Sandbox

Only in disposable environments, fully automated permissions may be acceptable:

```bash
agy --dangerously-skip-permissions --add-dir "$PWD" --print-timeout 45m -p "<task>"
```

Prefer combining this with container isolation or a temporary worktree. Never use this flag casually on a user's home directory.

## Troubleshooting

### `agy: command not found`

1. Check whether the binary exists:

```bash
ls -la "$HOME/.local/bin/agy" 2>/dev/null || true
```

2. If it exists, run it by absolute path:

```bash
"$HOME/.local/bin/agy" --version
```

3. Configure PATH:

```bash
"$HOME/.local/bin/agy" install
```

4. Open a new shell or source the updated shell profile.

### One-shot task times out

Increase `--print-timeout` and narrow the scope:

```bash
agy --add-dir /absolute/path/to/repo --print-timeout 30m -p "<smaller task>"
```

For very large work, ask `agy` to produce a plan first, then run separate implementation tasks.

### Command hangs

Likely causes:

- You used `-i` in a non-interactive shell.
- `agy` is waiting for permission approval.
- The prompt is too broad and still running.

Fixes:

- Use `-p` instead of `-i` for automation.
- Use a PTY when intentionally interactive.
- Use `--sandbox` for read-only exploration.
- Avoid `--dangerously-skip-permissions` except in safe automation contexts.
- Inspect the log path if `--log-file` was set.

### Wrong repository or stale context

Do not rely on implicit current directory for important tasks. Pass `--add-dir /absolute/path/to/repo` and include the repository path in the prompt.

### Plugin errors

Run:

```bash
agy plugin list
agy plugin validate /absolute/path/to/plugin
agy plugin help
```

Disable suspicious or broken plugins before retrying:

```bash
agy plugin disable <name>
```

## Verification Checklist

After using `agy`, verify the outcome from the parent agent:

- [ ] `agy` command path and version are known when setup was part of the task.
- [ ] Workspace was bounded with `--add-dir` for repository work.
- [ ] Interactive mode was avoided unless a PTY/human handoff was intended.
- [ ] Logs were written for non-trivial runs.
- [ ] Files changed by `agy` were inspected with `git status` and `git diff`.
- [ ] Tests or validation commands were run independently when code changed.
- [ ] External side effects such as commits, PRs, plugin installs, or updates were explicitly reported.

## Examples

### Example: ask `agy` to review a repo without changes

```bash
agy --sandbox --add-dir /Users/example/project \
  --print-timeout 10m \
  -p "Review this repository for risky TODOs and likely bugs. Do not modify files. Return a prioritized list with file paths."
```

### Example: delegate a small implementation

```bash
agy --add-dir /Users/example/project \
  --log-file /Users/example/project/.agy-task.log \
  --print-timeout 25m \
  -p "Implement input validation for the settings parser. Keep changes minimal. Run the parser tests. Final response: summary, files changed, tests run."
```

### Example: install this skill for multiple agents

```bash
npx skills add yantra-labs/agy-antigravity-skill \
  -g \
  -a hermes-agent \
  -a claude-code \
  -a opencode \
  -a antigravity \
  -y
```
