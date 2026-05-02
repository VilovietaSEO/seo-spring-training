---
name: meta:skill
allowed-tools: Read, Write, Bash, Glob, Grep
description: When the user wants to create or substantially revise a multi-phase skill (orchestrator with agents, reference dir, templates dir, synthesis step)
argument-hint: "<skill-name> [description]"
---

# /meta:skill

Scaffolds a complete skill directory following the 7 principles. Produces a runnable skill with skill.md, reference/, and templates/ populated with starters.

## Variables

SKILL_NAME: $1
DESCRIPTION: $2
SKILLS_BASE: /Users/vilovieta/Desktop/bn/.claude/skills
SKILL_DIR: /Users/vilovieta/Desktop/bn/.claude/skills/$1
ANATOMY_DOC: /Users/vilovieta/Desktop/bn/.claude/skills/meta/reference/skill-anatomy.md
SKILL_TEMPLATE: /Users/vilovieta/Desktop/bn/.claude/skills/meta/templates/skill.md
ARCHITECTURE_2_SKILL: /Users/vilovieta/Desktop/bn/.claude/skills/architecture-2/skill.md

## Instructions

- SKILL_NAME must be kebab-case. Stop if it contains spaces or uppercase letters.
- Never overwrite an existing skill.md without explicit user confirmation. Check first.
- Reference docs teach agents domain knowledge — they must be substantive, not stubs.
- Every template must use `{{PLACEHOLDER}}` syntax for substitutable values.
- The synthesis phase output must include a `manifest:` section listing all output paths.
- Every agent brief must have all 5 CONTEXT_BLOCK sections — missing one causes hook rejection.

## Workflow

1. Read ANATOMY_DOC in full. Internalize all 7 principles before proceeding.

2. Read ARCHITECTURE_2_SKILL as the quality exemplar — pay attention to how phases are numbered, how agent briefs are structured, how CONTEXT_BLOCK is built, and how the manifest section works.

3. Check if SKILL_DIR already exists:
   ```bash
   ls "{SKILL_DIR}" 2>/dev/null
   ```
   If it exists: list what's there and ask the user which files to overwrite.

4. Create the directory structure:
   ```bash
   mkdir -p "{SKILL_DIR}/reference"
   mkdir -p "{SKILL_DIR}/templates"
   ```

5. Read SKILL_TEMPLATE. Substitute all `{{PLACEHOLDERS}}`:
   - `{{SKILL_NAME}}` → SKILL_NAME
   - `{{DESCRIPTION}}` → DESCRIPTION (or a placeholder if not provided)
   - `{{SKILL_DIR}}` → SKILL_DIR
   - `{{OUTPUT_BASE}}` → `~/Desktop/Claude_Logs/{SKILL_NAME}/`

6. Write the populated template to `{SKILL_DIR}/skill.md`.

7. Write `{SKILL_DIR}/reference/overview.md` — a starter reference doc explaining what this skill is responsible for, its domain, and key rules. Leave substantive placeholder content the user can fill in.

8. Write `{SKILL_DIR}/templates/inventory.md` — a starter inventory agent template with all 5 CONTEXT_BLOCK sections as `{{PLACEHOLDER}}` blocks, plus a Workflow section with grep/read steps and a `Status: COMPLETE` terminator.

9. Write `{SKILL_DIR}/templates/synthesize.md` — a starter synthesis agent template that reads all inventory outputs listed in `{{INVENTORY_FILES}}` and writes `{{OUTPUT_PATH}}` (a snapshot.yaml with manifest section).

10. Print a summary of all files written.

## Report

- Skill directory: {SKILL_DIR}
- Files created: skill.md, reference/overview.md, templates/inventory.md, templates/synthesize.md
- 7 principles checklist:
  - [ ] Multiple phases (numbered)
  - [ ] reference/ and templates/ dirs created
  - [ ] Phase 1 is inventory/scouting
  - [ ] Synthesis phase present with manifest
  - [ ] Each phase declares parallel or sequential
  - [ ] Agent types and templates named per phase
  - [ ] Final deliverable named
- Next: fill in reference/overview.md with domain knowledge, then run the skill
