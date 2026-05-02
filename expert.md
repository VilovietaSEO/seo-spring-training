---
name: meta:expert
allowed-tools: Read, Write, Bash, Glob, Grep
description: When the user wants to create an expertise.yaml mental model for a feature, or run self-improve on an existing one
argument-hint: "<feature-name> <codebase-path> [focus-area]"
---

# /meta:expert

Creates or updates an expertise.yaml mental model for a feature. The expert file is consumed by `/expert` agents as their live mental model during build and test runs.

## Variables

FEATURE_NAME: $1
CODEBASE_PATH: $2
FOCUS_AREA: $3
EXPERTS_DIR: /Users/vilovieta/.claude/commands
EXPERTISE_FILE: /Users/vilovieta/.claude/commands/{FEATURE_NAME}-thorbit-phoenix-expert/expertise.yaml
SNAPSHOT_GLOB: ~/Desktop/Claude_Logs/adw-audit/thorbit-phoenix/*/snapshot/adw-snapshot.yaml
MAX_LINES: 1000

## Instructions

- expertise.yaml must be valid YAML. Run `python3 -c "import yaml; yaml.safe_load(open(...))"` before reporting complete.
- Every file listed in core_files must exist on disk — verify with ls/glob before writing.
- No duplicate YAML keys at the same level — YAML silently drops earlier duplicates.
- Line limit is MAX_LINES — trim verbose prose in note fields first, never trim file:line facts or closes_over values.
- The expert covers the FULL feature: every source file = one entry, organized by responsibility subsection.

## Workflow

1. Check if EXPERTISE_FILE already exists:
   ```bash
   ls "{EXPERTISE_FILE}" 2>/dev/null
   ```
   If it exists: this is a self-improve run. Jump to step 4.
   If it doesn't: this is a create run. Continue to step 2.

2. Scan the feature source files to build an initial picture:
   ```bash
   find "{CODEBASE_PATH}/src" -type f -name "*.ts" -o -name "*.tsx" | grep -i "{FEATURE_NAME}" | sort
   ```
   Also check for components, services, hooks, and types related to FEATURE_NAME.

3. Check for a recent ADW snapshot:
   ```bash
   ls {SNAPSHOT_GLOB} 2>/dev/null | sort | tail -1
   ```
   If found: read it as the primary source of truth for schemas, enums, types, structures, classes, entry points, and violations.

4. Build or update expertise.yaml with these top-level keys:
   - `feature`: name, codebase, description
   - `core_files`: list with file, lines, purpose for each
   - `primary_endpoints`: routes with method, schema, guarded, response_type
   - `type_contracts`: enums, schemas, interfaces, classes — with closes_over, call_sites, note
   - `data_structures`: DB rows, DTOs, domain models
   - `ui_components`: subsections by responsibility (shell, message_rendering, etc.)
   - `key_patterns`: architectural patterns worth knowing
   - `known_issues`: violations from snapshot or direct observation

5. Enforce line limit:
   ```bash
   wc -l "{EXPERTISE_FILE}"
   ```
   If over MAX_LINES: trim verbose prose in note fields first.

6. Validate YAML:
   ```bash
   python3 -c "import yaml; yaml.safe_load(open('{EXPERTISE_FILE}'))" && echo "VALID"
   ```

## Report

- Expertise file: {EXPERTISE_FILE}
- Source files covered: N
- Snapshot used: yes (path) / no (manual scan)
- Sections: feature, core_files (N entries), primary_endpoints (N), type_contracts (N), ui_components (N subsections with N total entries)
- Line count: N
- YAML valid: yes/no
