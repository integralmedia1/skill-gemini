# skill-gemini

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that delegates tasks to the [Google Gemini CLI](https://github.com/google-gemini/gemini-cli) for code analysis, refactoring, review, planning, and multi-model collaboration.

## Why?

Two models are better than one. Use Gemini as a second opinion, a code reviewer, or a parallel worker — all from within Claude Code. Different model families catch different things.

## Requirements

- [Gemini CLI](https://github.com/google-gemini/gemini-cli) installed and authenticated
- Verify: `gemini --version`

## Installation

### Plugin (recommended)

```
/plugin marketplace add skills-directory/skill-gemini
/plugin install skill-gemini@skill-gemini
```

### Manual

```bash
git clone https://github.com/skills-directory/skill-gemini.git
cp -r skill-gemini/plugins/skill-gemini/skills/gemini ~/.claude/skills/gemini
```

## Usage

Once installed, Claude Code automatically delegates to Gemini when you:

- Ask for a "second opinion" on code
- Say "ask gemini" or "delegate to gemini"
- Reference "gemini" in your prompt

### Example prompts

```
Ask gemini to review src/auth.ts for security issues
Get a second opinion on this refactoring approach
Delegate the test generation to gemini
Use gemini to analyze the project architecture
```

### Models

| Model | Best For |
|-------|----------|
| `gemini-3-flash-preview` | Fast tasks, code generation (default) |
| `gemini-2.5-pro` | Complex reasoning, architecture review |
| `gemini-2.5-flash` | Balanced speed and quality |

### Approval Modes

| Mode | Behavior |
|------|----------|
| `default` | Prompts for approval on each action |
| `auto_edit` | Auto-approves file edits only |
| `yolo` | Auto-approves everything (default for delegation) |
| `plan` | Read-only, no file modifications |

## Session Management

Gemini sessions persist and can be resumed:

```bash
# Resume most recent session
gemini -r latest

# List all sessions
gemini --list-sessions

# Resume specific session
gemini -r 3
```

## How It Works

The skill provides Claude Code with structured instructions for constructing and executing Gemini CLI commands. When triggered, Claude Code:

1. Selects model and approval mode based on the task
2. Constructs a self-contained prompt with relevant context
3. Executes `gemini -p` in non-interactive mode
4. Critically evaluates the output before presenting results
5. Preserves session state for follow-up

Stderr is suppressed by default (`2>/dev/null`) to keep the context window clean. Use the `-d` debug flag if you need verbose output.

## License

MIT
