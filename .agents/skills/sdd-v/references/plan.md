# Plan — Feature Specification

Create spec artifacts: requirements → design → tasks, and add `verification.md` when runtime-heavy proof needs its own matrix. Each phase produces a document, requires user approval, and must complete before the next begins.

## Getting Started

Pick a short kebab-case feature name (e.g., `user-auth`, `analytics-dashboard`).

If spec artifacts already exist for this feature, ask which phase to update (requirements / design / tasks) and read existing artifacts before making changes.

If new, start from Phase 1.

Do not announce the workflow phases to the user — just guide them through naturally.

## Phase 1: Requirements

**Output**: `.specdev/specs/<feature>/requirements.md`

1. Generate initial requirements from the user's description — produce a draft first, don't front-load questions
2. Format acceptance criteria in EARS syntax (Easy Approach to Requirements Syntax)
3. Consider edge cases, technical constraints, and success criteria
4. Present for review, iterate until explicitly approved

### Template

```markdown
# Requirements: [Feature Name]

## Overview
[1-2 paragraph summary of the feature and its purpose]

## Requirements

### R1: [Name]
**User Story**: As a [role], I want [feature], so that [benefit]

**Acceptance Criteria**:
1. WHEN [event] THEN [system] SHALL [response]
2. IF [precondition] THEN [system] SHALL [response]

### R2: [Name]
...
```

**Gate**: Ask "Do the requirements look good?" Do not proceed without explicit approval.

## Phase 2: Design

**Output**: `.specdev/specs/<feature>/design.md`

1. Read approved requirements
2. Explore the codebase for current architecture and patterns
3. Research if needed (APIs, libraries, approaches)
4. Produce the design document

### Template

```markdown
# Design: [Feature Name]

## Overview
## Architecture
## Data Models
## Components and Interfaces
## Error Handling
## Testing Strategy
## File Changes
## Open Questions
```

Include what's relevant, skip sections that don't apply. Use Mermaid for diagrams when helpful. Highlight design decisions and their rationale.

**Gate**: Ask "Does the design look good?" Do not proceed without explicit approval. Offer to revisit requirements if gaps emerge.

## Phase 3: Tasks

**Output**: `.specdev/specs/<feature>/tasks.md`

Optional output for runtime-heavy or multi-surface work: `.specdev/specs/<feature>/verification.md`

1. Read approved requirements and design
2. Read `.specdev/control-surface.md` if it exists
3. Decide whether run mode is ready or whether `control-audit` / `control-build` work is required first
4. Break design into atomic, verifiable tasks using the **task format from SKILL.md**

### Task Generation Rules

- **Atomic**: ~5-15 min of agent work per task
- **Incremental**: Each task builds on the previous — no orphaned code
- **Stateful**: Every task includes `Status` and `Evidence` fields so run mode can resume cleanly
- **Proof-classed**: Every task declares `Proof Class` as `structural`, `automated-behavioral`, `runtime`, or `migration`
- **Verifiable**: Every task has a `Verify:` line using the smallest proof that can actually prove the task
- **Code-only**: No deployment, user testing, documentation, or business process tasks
- **Requirement-traced**: Each task cites which requirements it satisfies (e.g., "R1.2, R3.1")
- **Test-integrated**: Write tests as part of implementation, not as separate tasks
- **Recipe-first**: Prefer shared proof recipes from `.specdev/control-surface.md` over long hand-built command chains

### Preconditions and Control Surface

Pull from `.specdev/control-surface.md` to populate the Preconditions and Control Surface sections in tasks.md. If the control surface doesn't cover what this feature needs:
- Note the gap explicitly and mark execution as blocked pending `control-audit` or `control-build`
- Recommend running the control workflow before execution
- Do not insert "update the control surface" as a normal implementation task unless the user explicitly wants control-surface work bundled into the feature

If the feature contains schema-dependent runtime behavior, add preconditions for migration parity and environment freshness. If the repo lacks those probes, call that out as a control-surface gap.

### Verification Commands

For each task, choose the most specific verification:

| Task type | Typical Verify |
|---|---|
| File creation | `ls <path>` + `python -m py_compile <path>` |
| Logic change | `pytest <test_file> -q` |
| API or integration change | Shared recipe or explicit probe + negative-path check |
| DB / schema change | Migration apply/check + schema probe command from control surface |
| UI or route change | Component test and, when user-visible behavior is the claim, runtime proof |

Use proof classes deliberately:
- `structural`: generated code, static wiring, file creation, compile-only shape checks
- `automated-behavioral`: targeted unit, widget, or integration tests
- `runtime`: live probes with happy, negative, and corner paths
- `migration`: migration parity, schema probe, freshness/restart if runtime depends on it

For runtime-heavy features, create `verification.md` and move the full proof matrix there. `tasks.md` should stay concise and reference the specific verification section.

**Gate**: Ask "Do the tasks look good?" Do not proceed without explicit approval.

## When Complete

Tell the user:
- Artifacts are in `.specdev/specs/<feature>/`
- To execute, use the **run** workflow
- If control-surface gaps or stale probes were identified, recommend running the **control** workflow first

This workflow produces planning artifacts only — do not start implementing.
