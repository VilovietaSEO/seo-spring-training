---
name: meta:hook
allowed-tools: Read, Write, Bash
description: When the user wants to create a new Claude Code lifecycle hook (PreToolUse, PostToolUse, Stop, etc.)
argument-hint: "<hook-name> <event> [description]"
---

# /meta:hook

Creates a new hook script and shows the settings.json registration snippet.

## Variables

HOOK_NAME: $1
EVENT: $2
DESCRIPTION: $3
HOOKS_DIR: /Users/vilovieta/Desktop/bn/.claude/hooks
ANATOMY_DOC: /Users/vilovieta/Desktop/bn/.claude/skills/meta/reference/hook-anatomy.md
HOOKS_REFERENCE_DIR: /Users/vilovieta/Desktop/bn/.claude/skills/meta/reference/hooks
GLOBAL_HOOKS_DOC: /Users/vilovieta/Desktop/bn/.claude/skills/meta/reference/hooks/global-hooks.md
HOOK_TEMPLATE: /Users/vilovieta/Desktop/bn/.claude/skills/meta/templates/hook.sh

## Instructions

- Hook filename must start with `fc-` (flow-control convention). Example: `fc-context-gate.sh`.
- Valid events: `PreToolUse`, `PostToolUse`, `PreCompact`, `PostCompact`, `Stop`, `SubagentStop`, `Notification`.
- Exit code contract is non-negotiable: exit 0 = allow, exit 2 = block with message, exit 1 = soft warn.
- Never write a hook that reads secrets or credentials.
- Hook must be executable: `chmod +x` after writing.

## Workflow

1. Read ANATOMY_DOC in full. Read the event-specific doc from HOOKS_REFERENCE_DIR:
   - `pretooluse.md` if EVENT is PreToolUse
   - `posttooluse.md` if EVENT is PostToolUse
   - `stop.md` if EVENT is Stop
   - `userpromptsubmit.md` if EVENT is UserPromptSubmit
   - `other-events.md` for SubagentStop, PreCompact, PostCompact
   
   Read GLOBAL_HOOKS_DOC to check whether a hook with similar purpose already exists — don't create duplicates.

2. Validate EVENT is one of the 7 valid events. Stop if not.

3. Derive filename: `fc-{HOOK_NAME}.sh` (already prefixed if user included `fc-`).

4. Check if the hook already exists:
   ```bash
   ls "{HOOKS_DIR}/fc-{HOOK_NAME}.sh" 2>/dev/null
   ```
   If it exists: show content and confirm overwrite.

5. Read HOOK_TEMPLATE. Populate with:
   - Shebang and `set -euo pipefail`
   - Comment block: event, purpose, exit codes
   - STDIN parsing for the JSON payload Claude sends (use `jq` or simple grep)
   - Guard logic — the core condition the hook checks
   - Exit with appropriate code and message to stderr

6. Write to `{HOOKS_DIR}/fc-{HOOK_NAME}.sh`.

7. Make executable:
   ```bash
   chmod +x "{HOOKS_DIR}/fc-{HOOK_NAME}.sh"
   ```

8. Print the settings.json registration snippet:
   ```json
   {
     "hooks": {
       "{EVENT}": [
         {
           "matcher": "",
           "hooks": [
             {
               "type": "command",
               "command": "{HOOKS_DIR}/fc-{HOOK_NAME}.sh"
             }
           ]
         }
       ]
     }
   }
   ```

## Report

- Created: {HOOKS_DIR}/fc-{HOOK_NAME}.sh
- Event: {EVENT}
- Exit codes: 0 = allow, 2 = block, 1 = warn
- Registration: settings.json snippet printed above
- Next: add the snippet to ~/.claude/settings.json hooks section
