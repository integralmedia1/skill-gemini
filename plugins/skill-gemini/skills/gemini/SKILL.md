---
name: gemini
description: Run Google Gemini CLI (gemini -p, gemini -r) to delegate code tasks. Use when the user asks to run Gemini, delegate to Gemini, get a second opinion from Gemini, or references Gemini CLI.
triggers:
  - gemini
  - delegate to gemini
  - ask gemini
  - gemini cli
  - second opinion
---

# Gemini CLI Skill

Delegate tasks to the **Google Gemini CLI** (`gemini`) for code analysis, refactoring, review, planning, and multi-model collaboration. Gemini runs as a separate AI agent with its own tool access, providing a genuine second opinion from a different model family.

## Preflight Check

Before first use in a session, verify the CLI is available:

```bash
gemini --version
```

If this fails, stop and inform the user that Gemini CLI is not installed. See https://github.com/google-gemini/gemini-cli for installation.

## Running a Task

### Step 1: Gather User Input

Use a single `AskUserQuestion` to collect:

1. **Model** (default: `gemini-3-flash-preview`)
   - `gemini-3-flash-preview` — fast, good for most tasks
   - `gemini-2.5-pro` — strongest reasoning, complex tasks
   - `gemini-2.5-flash` — balanced speed and quality
2. **Approval mode** (default: `yolo`)
   - `default` — prompts for approval on each action
   - `auto_edit` — auto-approves file edits, prompts for other tools
   - `yolo` — auto-approves all actions (recommended for delegation)
   - `plan` — read-only mode, no file modifications

If the user has already specified model and/or mode in their message, skip asking for those values.

### Step 2: Construct the Prompt

Write a clear, self-contained prompt for Gemini. Include:

- The specific task or question
- Relevant file paths or context
- Expected output format
- Any constraints

**Important:** The prompt must be self-contained. Gemini has no access to our conversation history.

### Step 3: Assemble and Execute Command

**Non-interactive (headless) mode — always use this for delegation:**

```bash
gemini -m <MODEL> --approval-mode <MODE> -o text -p "<PROMPT>" 2>/dev/null
```

**Key flags:**
- `-m` — model selection
- `--approval-mode` — controls tool approval behavior
- `-o text` — plain text output (cleanest for parsing)
- `-o json` — structured JSON output (when you need to parse results)
- `-o stream-json` — streaming JSON (for long-running tasks)
- `-p` — non-interactive/headless mode with prompt
- `2>/dev/null` — suppress debug/progress output to preserve context window

**For prompts containing special characters, use a heredoc:**

```bash
gemini -m <MODEL> --approval-mode <MODE> -o text -p "$(cat <<'PROMPT'
Your multi-line prompt here.
Can include "quotes" and $pecial characters safely.
PROMPT
)" 2>/dev/null
```

### Step 4: Resume Previous Sessions

To continue a previous Gemini session:

```bash
# Resume the most recent session
gemini -r latest -p "<FOLLOW_UP_PROMPT>" 2>/dev/null

# Resume a specific session by index
gemini -r <INDEX> -p "<FOLLOW_UP_PROMPT>" 2>/dev/null

# List available sessions first
gemini --list-sessions
```

When resuming, Gemini retains full context from the previous session including file changes and conversation history.

### Step 5: Report Results

After execution:
1. Capture and review the full output
2. Summarize key findings, suggestions, or changes
3. If Gemini made file changes, review them critically before accepting
4. Inform the user of the session state (can be resumed later)

### Step 6: Session State

Tell the user:
- The session is saved and can be resumed with `gemini -r latest`
- They can list all sessions with `gemini --list-sessions`

## Quick Reference

| Use Case | Approval Mode | Key Flags | Example |
|----------|--------------|-----------|---------|
| Code review (read-only) | `plan` | `-o text` | `gemini -m gemini-2.5-pro --approval-mode plan -o text -p "Review src/auth.ts for security issues"` |
| Refactoring | `yolo` | `-o text` | `gemini -m gemini-3-flash-preview --approval-mode yolo -o text -p "Refactor utils.py to reduce duplication"` |
| Bug investigation | `plan` | `-o text` | `gemini -m gemini-2.5-pro --approval-mode plan -o text -p "Investigate why tests in test_api.py fail"` |
| Code generation | `auto_edit` | `-o text` | `gemini -m gemini-3-flash-preview --approval-mode auto_edit -o text -p "Add input validation to handler.go"` |
| Architecture analysis | `plan` | `-o text` | `gemini -m gemini-2.5-pro --approval-mode plan -o text -p "Analyze the architecture of src/ and suggest improvements"` |
| Second opinion | `plan` | `-o text` | `gemini -m gemini-2.5-pro --approval-mode plan -o text -p "Review this approach: ..."` |

## Following Up

- Use `AskUserQuestion` to confirm next steps after presenting Gemini's output
- When resuming a session, Gemini retains full context — no need to repeat background
- For multi-step workflows, prefer resuming over starting new sessions

## Critical Evaluation Guidelines

- **Treat Gemini as a colleague, not an authority.** Evaluate its suggestions against your own knowledge.
- **Cross-model disagreements are valuable.** When Claude and Gemini disagree, investigate — the truth often emerges from examining both perspectives.
- **Verify claims independently.** If Gemini suggests an API exists or a pattern works, confirm it before implementing.
- **Different strengths.** Gemini may excel at different tasks. Use it where a fresh perspective adds the most value.
- **When you disagree:** State your position with evidence. Optionally resume the session to share your counterpoint and iterate.

## Error Handling

- If `gemini --version` fails → stop, report CLI not installed
- If execution fails with `MODEL_CAPACITY_EXHAUSTED` (429) → wait 30 seconds and retry, max 3 attempts
- If execution fails for other reasons → report the error, suggest alternatives
- Always suppress stderr with `2>/dev/null` unless the user specifically requests debug output (`-d` flag)
- For very long outputs, use `-o json` and parse the structured result instead of raw text
