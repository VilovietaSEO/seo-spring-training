---
name: meta:agent
allowed-tools: Read, Write, Bash
description: When the user wants to create a new Claude Code sub-agent type definition file
argument-hint: "<agent-name> [description]"
---

# /meta:agent

Creates a new agent type definition file following agent anatomy. Agent definitions live in `~/.claude/agents/`.

## Variables

AGENT_NAME: $1
DESCRIPTION: $2
AGENTS_DIR: /Users/vilovieta/Desktop/bn/.claude/agents
ANATOMY_DOC: /Users/vilovieta/Desktop/bn/.claude/skills/meta/reference/agent-anatomy.md
AGENT_TEMPLATE: /Users/vilovieta/Desktop/bn/.claude/skills/meta/templates/agent.md

## Instructions

- AGENT_NAME must be kebab-case.
- Agent body has exactly 4 sections: Purpose, Instructions, Workflow, Report. No others.
- The Workflow section describes how a caller constructs the agent brief — specifically the 5-section CONTEXT_BLOCK format the agent expects to receive.
- Every agent ends with `Status: COMPLETE` or `Status: NEEDS_MORE_CONTEXT` — document this in the agent definition.
- Do not include slash commands or skill invocations in agent definitions — agents have no access to those.

## Workflow

1. Read ANATOMY_DOC in full.

2. Check if an agent at `{AGENTS_DIR}/{AGENT_NAME}.md` already exists:
   ```bash
   ls "{AGENTS_DIR}/{AGENT_NAME}.md" 2>/dev/null
   ```
   If it exists: show content and ask whether to overwrite.

3. Read AGENT_TEMPLATE.

4. Populate the template:
   - Frontmatter: `name`, `description` (one-line trigger condition for when orchestrators should spawn this agent), `tools` (minimum set this agent needs)
   - **Purpose** section: what this agent type specializes in, what it does NOT do
   - **Instructions** section: invariants — read-only constraint, output format, status terminator, never-do rules
   - **Workflow** section: the 5-section CONTEXT_BLOCK format callers must provide, plus what the agent does with each section
   - **Report** section: the exact output format (file written + Status: COMPLETE)

5. Write to `{AGENTS_DIR}/{AGENT_NAME}.md`.

## Report

- Created: {AGENTS_DIR}/{AGENT_NAME}.md
- Agent type name: {AGENT_NAME}
- Tools declared: {tools list}
- Anatomy check: 4 sections only, Status terminator documented
