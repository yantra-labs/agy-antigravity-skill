---
name: agy-antigravity-cli
description: Use this skill whenever an agent needs to install, verify, update, troubleshoot, or delegate work to the agy Antigravity CLI from Hermes Agent, Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, Cursor, Cline, or any skills.sh-compatible agent. Includes safe one-shot usage, interactive handoff, workspace scoping, sandboxing, plugin management, logs, and result verification.
---

# agy-antigravity-cli

Instructions for agents to use the `agy` Antigravity CLI safely and reliably from other agent tools.

This skill follows the skills.sh template shape: required YAML frontmatter with `name` and `description`, then clear usage instructions in Markdown. It intentionally avoids agent-specific frontmatter so it remains portable across Hermes Agent, Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, Cursor, Cline, and universal Agent Skills loaders.

## When to use

Use this skill when the user or parent agent asks to:

- Check whether `agy` or the Antigravity CLI is installed and usable.
- Install, configure PATH, or update `agy`.
- Run an Antigravity CLI task from Hermes Agent, Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, Cursor, Cline, or another agent.
- Delegate coding, refactoring, repository analysis, planning, plugin, or troubleshooting work to `agy`.
- Start an interactive `agy` handoff intentionally.
- Continue or resume an `agy` conversation.
- Manage `agy` plugins.
- Debug `agy` hangs, timeouts, permission prompts, logs, or workspace problems.

Do not use this skill for general shell tasks that do not involve `agy`. Do not run `agy` with broad write access in sensitive directories unless the user explicitly requests it and the workspace has been bounded.

## Instructions

1. Verify `agy` before using it.
2. Bound the workspace with absolute paths.
3. When the user delegates a task to an agy model, send the actual task and collect the model's answer. A one-shot review can run headlessly. Use the interactive terminal when the user wants to use the picker or continue the conversation there.
4. Use `agy -i` only for a real interactive handoff with a human or PTY-capable parent agent.
5. Use `--sandbox` for read-only exploration, planning, and review tasks.
6. Avoid `--dangerously-skip-permissions` unless the user explicitly approves it and the environment is disposable or otherwise safe.
7. Use `--log-file` for non-trivial runs.
8. Set `--print-timeout` long enough for the delegated task.
9. Verify files, tests, commits, PRs, plugin changes, or other side effects independently after `agy` returns.

## Select the model and reasoning effort

In an interactive terminal, start `agy` and enter `/model` at the agy prompt to open the picker. Use `/effort` to inspect or change the reasoning level for the selected model. From the host shell, `agy models` lists available model IDs. For a headless run, pass `--model` and `--effort` when the caller requests specific settings. Record the effective selection if the CLI reports it. Available models and effort levels depend on the account and CLI version. [CLI reference](https://antigravity.google/docs/cli/reference/) · [Effort command](https://antigravity.google/docs/cli/commands/effort/)

On Windows, `Get-Command agy -All` lists the binaries that PowerShell resolves. When investigating a version mismatch, compare `agy --version` with the path and signer returned by `Get-AuthenticodeSignature -LiteralPath (Get-Command agy).Source`.

## Verify an image review

Start in a directory containing the images to review. Put logs outside that directory, and ask agy to open each named image. For PDFs, render the relevant pages at a resolution where the details being reviewed are legible.

```sh
# Set MODEL and EFFORT to a supported pair for this installation.
agy --sandbox --model "$MODEL" --effort "$EFFORT" --print-timeout 5m \
  --log-file "../agy.log" --output-format stream-json \
  -p "Open sample.png with read_file. Describe the highlighted object." > "../events.jsonl"
```

In CLI 1.5.x, a completed image read appears as a `step_update` with `tool_name=read_file`, `state=DONE`, and the input path in `tool_info.parameters.Path`. Check each requested image and the terminal `result` event for `status=SUCCESS` and a nonempty `response`. For a blind test, compare the answer with a visual detail chosen before the run and omitted from the prompt.

On Windows, an initial login message can precede a successful silent sign-in. Wait for the final authentication outcome before retrying the task. The result's `duration_seconds` covers the reported run; total elapsed time can also include startup and shutdown.

## Quick reference

| Goal | Command |
| --- | --- |
| Locate binary | `command -v agy` |
| Check version | `agy --version` |
| Show help | `agy --help` or `agy help` |
| One-shot prompt | `agy -p "<task>"` |
| One-shot with timeout | `agy -p "<task>" --print-timeout 15m` |
| Start interactive UI | `agy`, then `/model` and `/effort` |
| Interactive prompt | `agy -i "<initial task>"` |
| Continue latest conversation | `agy --continue` or `agy -c` |
| Resume by conversation ID | `agy --conversation <id>` |
| Add workspace directory | `agy --add-dir /absolute/path -p "<task>"` |
| Run sandboxed | `agy --sandbox -p "<task>"` |
| Write logs | `agy --log-file /absolute/path/agy.log -p "<task>"` |
| Configure PATH | `agy install` |
| Update CLI | `agy update` |
| Plugin help | `agy plugin help` |
| List plugins | `agy plugin list` |
| Install plugin | `agy plugin install <target>` |
| Validate plugin | `agy plugin validate <path>` |

The following examples come from agy 1.0.x. Run `agy --help` for the flags supported by the installed release.

```text
--add-dir                       Add a directory to the workspace, repeatable
-c, --continue                  Continue the most recent conversation
--conversation                  Resume a previous conversation by ID
--dangerously-skip-permissions  Auto-approve all tool permission requests without prompting
-i, --prompt-interactive        Run an initial prompt interactively and continue the session
--log-file                      Override CLI log file path
-p, --print                     Run a single prompt non-interactively and print the response
--print-timeout                 Timeout for print mode wait, default 5m0s
--prompt                        Alias for --print
--sandbox                       Run in a sandbox with terminal restrictions enabled

subcommands: changelog, help, install, plugin/plugins, update
```

## Verify installation

Run safe discovery first:

```bash
command -v agy || true
agy --version 2>&1 || true
agy --help 2>&1 | sed -n '1,120p'
```

A healthy result should show a binary path and version, for example:

```text
/Users/example/.local/bin/agy
1.0.2
Usage of agy:
  --add-dir ...
```

If `agy` exists but is not in PATH:

```bash
"$HOME/.local/bin/agy" --version
"$HOME/.local/bin/agy" install
```

Then open a new shell or source the updated shell profile and verify again:

```bash
command -v agy
agy --version
```

## Install this skill with skills.sh

List available skills from this repository:

```bash
npx skills add yantra-labs/agy-antigravity-skill --list
```

Install globally for common agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill -g -a hermes-agent -a claude-code -a opencode -a antigravity -y
```

Install into the current project for selected agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill -a claude-code -a opencode -a codex -y
```

Install to all detected agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill --all
```

Common skills.sh target locations:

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

## Safe one-shot delegation

For a delegated one-shot task, `agy -p` prints the final answer and exits. Use the interactive workflow above for a requested model-picker session.

Basic pattern:

```bash
agy --add-dir /absolute/path/to/repo \
  --log-file /absolute/path/to/repo/.agy-run.log \
  --print-timeout 15m \
  -p "Inspect this repository and summarize the test strategy. Do not modify files."
```

For larger implementation tasks:

```bash
agy --add-dir /absolute/path/to/repo \
  --log-file /absolute/path/to/repo/.agy-implement.log \
  --print-timeout 30m \
  -p "Implement the requested change, keep changes minimal, run relevant tests, and summarize files changed."
```

For read-only review or planning, add `--sandbox`:

```bash
agy --sandbox --add-dir /absolute/path/to/repo \
  --print-timeout 10m \
  -p "Review the code for likely bugs. Do not change files. Return findings with file paths and line numbers."
```

## Delegation prompt template

Give `agy` a complete task packet:

```text
Task: <specific goal>
Repository: /absolute/path/to/repo
Constraints:
- Stay inside the repository unless explicitly told otherwise.
- Preserve existing style and public APIs unless necessary.
- Make the smallest useful change.
- Run the smallest relevant tests before finishing.
- If blocked, report the blocker and exact command/output.
Expected final response:
- Summary
- Files changed
- Tests run and results
- Remaining risks
```

This makes the delegated result easier for the parent agent to verify.

## Interactive handoff

Start with plain `agy` in a PTY to select settings before sending the task. If an initial task should be submitted immediately and the terminal should stay open, use `agy -i "<initial task>"`.

```bash
agy --add-dir /absolute/path/to/repo -i "Start by reading the repository and ask me before making changes."
```

Do not start `agy -i` in a plain non-PTY automation command. It can hang waiting for input.

## Continue or resume conversations

Continue the most recent conversation:

```bash
agy --continue
```

Continue with a new one-shot instruction:

```bash
agy --continue -p "Continue from the previous plan and run the next verification step."
```

Resume a known conversation:

```bash
agy --conversation <conversation-id>
```

Avoid continuing a stale conversation in the wrong repository. Prefer passing `--add-dir /absolute/path/to/repo` and including the repository path in the prompt.

## Plugin management

Use `agy plugin` for plugin lifecycle work:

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

Before installing or importing plugins:

- Prefer official or audited sources.
- Validate local plugin paths.
- Review generated files and permissions.
- Report exactly what was installed, enabled, disabled, or removed.

## Update and PATH configuration

Check current version and release notes:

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

## Parent-agent recipes

### Hermes Agent

Use a terminal call for quick checks and a tracked process for long work. Prefer foreground execution with a generous timeout for bounded one-shot tasks:

```bash
agy --add-dir /absolute/path/to/repo --print-timeout 20m -p "<task>"
```

If files changed, verify independently:

```bash
git -C /absolute/path/to/repo status --short
git -C /absolute/path/to/repo diff --stat
git -C /absolute/path/to/repo diff --check
```

### Claude Code, OpenCode, Codex, and similar coding agents

Keep `agy` as a bounded subprocess and make the handoff explicit:

```bash
agy --add-dir "$PWD" --print-timeout 30m -p "
You are being delegated a bounded subtask by another coding agent.
Goal: <goal>
Rules: stay inside this repository, make minimal changes, run relevant tests, summarize exact files changed.
"
```

After `agy` finishes, inspect diffs and run verification yourself. Do not blindly commit `agy` output.

### CI or disposable sandbox

Only in disposable environments, fully automated permissions may be acceptable:

```bash
agy --dangerously-skip-permissions --add-dir "$PWD" --print-timeout 45m -p "<task>"
```

Prefer container isolation or a temporary worktree. Never use this flag casually on a user's home directory.

## Troubleshooting

### `agy: command not found`

```bash
ls -la "$HOME/.local/bin/agy" 2>/dev/null || true
"$HOME/.local/bin/agy" --version
"$HOME/.local/bin/agy" install
```

Then open a new shell and retry:

```bash
command -v agy
agy --version
```

### One-shot task times out

Increase `--print-timeout`, narrow the workspace, and break the task into smaller steps:

```bash
agy --add-dir /absolute/path/to/repo --print-timeout 30m -p "<smaller task>"
```

For very large work, ask `agy` to produce a plan first, then run separate implementation prompts.

### Command hangs

Likely causes:

- `-i` was used in a non-interactive shell.
- `agy` is waiting for permission approval.
- The prompt is too broad and still running.

Fixes:

- Use `-p` instead of `-i` for automation.
- Use a PTY only when intentionally interactive.
- Use `--sandbox` for read-only exploration.
- Use logs via `--log-file`.
- Avoid `--dangerously-skip-permissions` except in safe automation contexts.

### Wrong repository or stale context

Do not rely on implicit current directory for important tasks. Pass `--add-dir /absolute/path/to/repo` and include the repository path in the prompt.

### Plugin errors

```bash
agy plugin list
agy plugin validate /absolute/path/to/plugin
agy plugin help
```

Disable suspicious or broken plugins before retrying:

```bash
agy plugin disable <name>
```

## Verification checklist

After using `agy`, the parent agent should verify:

- [ ] `agy` path and version are known when setup was part of the task.
- [ ] Workspace was bounded with `--add-dir` for repository work.
- [ ] Interactive mode was avoided unless a PTY or human handoff was intended.
- [ ] Logs were written for non-trivial runs.
- [ ] Files changed by `agy` were inspected with `git status` and `git diff`.
- [ ] Relevant tests or validation commands were run independently when code changed.
- [ ] External side effects such as commits, PRs, plugin installs, or updates were explicitly reported.

## Examples

Review a repository without changes:

```bash
agy --sandbox --add-dir /Users/example/project \
  --print-timeout 10m \
  -p "Review this repository for risky TODOs and likely bugs. Do not modify files. Return a prioritized list with file paths."
```

Delegate a small implementation:

```bash
agy --add-dir /Users/example/project \
  --log-file /Users/example/project/.agy-task.log \
  --print-timeout 25m \
  -p "Implement input validation for the settings parser. Keep changes minimal. Run parser tests. Final response: summary, files changed, tests run."
```

Install this skill for multiple agents:

```bash
npx skills add yantra-labs/agy-antigravity-skill \
  -g \
  -a hermes-agent \
  -a claude-code \
  -a opencode \
  -a antigravity \
  -y
```
