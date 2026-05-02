---
name: meta:command
allowed-tools: Read, Write, Bash
description: When the user wants to create a single-purpose command (.md file) that does one thing and produces one output
argument-hint: "<command-name> [parent-namespace] [description]"
---

# /meta:command

Creates a single-purpose command file following command anatomy. Writes to the correct location based on the optional parent namespace.

## Variables

COMMAND_NAME: $1
NAMESPACE: $2
DESCRIPTION: $3
COMMANDS_BASE: /Users/vilovieta/Desktop/bn/.claude/commands
ANATOMY_DOC: /Users/vilovieta/Desktop/bn/.claude/skills/meta/reference/command-anatomy.md
COMMAND_TEMPLATE: /Users/vilovieta/Desktop/bn/.claude/skills/meta/templates/command.md

## Instructions

- COMMAND_NAME must be kebab-case.
- If NAMESPACE is provided, output goes to `{COMMANDS_BASE}/{NAMESPACE}/{COMMAND_NAME}.md`.
- If NAMESPACE is empty, output goes to `{COMMANDS_BASE}/{COMMAND_NAME}.md`.
- A command must NOT have a Phases section. If the user describes something multi-phase, redirect to `/meta:skill`.
- `allowed-tools` frontmatter must be the minimum set only.
- The Workflow section must be numbered sequential steps — no agent spawning.

## Workflow

1. Read ANATOMY_DOC in full.

2. Check if a command at the target path already exists:
   ```bash
   ls "{TARGET_PATH}" 2>/dev/null
   ```
   If it exists: show the current content and ask whether to overwrite.

3. Read COMMAND_TEMPLATE.

4. Assess whether the user's description fits a command or a skill:
   - If the description mentions multiple phases, parallel agents, or reference folders → stop and say "This sounds like a skill. Use `/meta:skill` instead."
   - Otherwise proceed.

5. Populate the template with:
   - Frontmatter: `allowed-tools` (infer minimum from described workflow), `description` (trigger condition, not summary), `argument-hint` if COMMAND_NAME takes args
   - Title: `# /{NAMESPACE}:{COMMAND_NAME}` or `# /{COMMAND_NAME}` if no namespace
   - One-sentence purpose statement
   - Variables section with `$1`, `$2` etc. plus any static paths
   - Instructions: 3-5 invariants (hard rules, not steps)
   - Workflow: numbered steps to produce the output
   - Report: what was produced and where

6. Write the populated command to the target path.

## Report

- Created: {target path}
- Invoked as: `/{namespace}:{command-name}` or `/{command-name}`
- Anatomy check: no phases section, minimum tools, trigger-condition description
