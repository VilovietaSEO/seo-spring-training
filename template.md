---
name: meta:template
allowed-tools: Read, Write, Bash, Glob
description: When the user wants to add or update an agent brief template within an existing skill's templates/ directory
argument-hint: "<skill-name> <template-name> [phase-number] [agent-type]"
---

# /meta:template

Adds or updates one agent brief template in an existing skill's `templates/` directory. Templates are `.md` files with `{{PLACEHOLDER}}` variables — they are read by the skill orchestrator, populated, and sent as agent briefs.

## Variables

SKILL_NAME: $1
TEMPLATE_NAME: $2
PHASE: $3
AGENT_TYPE: $4
SKILLS_BASE: /Users/vilovieta/Desktop/bn/.claude/skills
SKILL_DIR: /Users/vilovieta/Desktop/bn/.claude/skills/$1
TARGET: /Users/vilovieta/Desktop/bn/.claude/skills/$1/templates/$2.md
ANATOMY_DOC: /Users/vilovieta/Desktop/bn/.claude/skills/meta/reference/skill-anatomy.md

## Instructions

- The host skill (SKILL_DIR) must exist before adding templates. Stop if it doesn't.
- Template files use `{{PLACEHOLDER}}` syntax only — no hardcoded paths.
- Every template must include all 5 CONTEXT_BLOCK sections as `{{PLACEHOLDER}}` blocks.
- Templates must end with a `Status: COMPLETE` / `Status: NEEDS_MORE_CONTEXT` section.
- Phase number (PHASE) anchors where in the skill this template is used — include it in the template's header comment.

## Workflow

1. Verify the skill exists:
   ```bash
   ls "{SKILL_DIR}/skill.md" 2>/dev/null
   ```
   If not found: stop — "Skill '{SKILL_NAME}' does not exist at {SKILL_DIR}. Create it first with /meta:skill."

2. Read ANATOMY_DOC. Focus on the CONTEXT_BLOCK 5-section format and the template substitution variables.

3. Read the skill's `skill.md` to understand what phases exist and which templates are already declared.

4. Check if TARGET already exists:
   ```bash
   ls "{TARGET}" 2>/dev/null
   ```
   If it exists: show content and ask whether to overwrite.

5. Write the template with:
   ```markdown
   <!-- Phase {PHASE} template — spawned by {SKILL_NAME}/skill.md as {AGENT_TYPE} agent -->

   ## System Identity
   {{SYSTEM_IDENTITY}}

   ## Architecture Context
   {{ARCHITECTURE_CONTEXT}}

   ## Constraints
   {{CONSTRAINTS}}

   ## Current State
   {{CURRENT_STATE}}

   ## Context for Your Job

   You are running {TEMPLATE_NAME} for {{FEATURE_NAME}} at {{CODEBASE_PATH}}.

   [Describe what this agent reads, what it checks, what it writes]

   Write output to: {{OUTPUT_PATH}}

   Format:
   [Describe expected output structure]

   End with: Status: COMPLETE
   ```

6. Update `{SKILL_DIR}/skill.md` to reference the new template in the correct phase — show the user the line to add, but do not auto-edit skill.md.

## Report

- Created: {TARGET}
- Host skill: {SKILL_NAME}
- Phase: {PHASE}
- Agent type: {AGENT_TYPE}
- Add to skill.md at Phase {PHASE}: reference `templates/{TEMPLATE_NAME}.md`
