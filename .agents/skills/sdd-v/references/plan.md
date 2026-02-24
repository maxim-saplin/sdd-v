# Plan — Feature Specification

Create spec artifacts: requirements → design → tasks. Each phase produces a document, requires user approval, and must complete before the next begins.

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

1. Read approved requirements and design
2. Read `.specdev/control-surface.md` if it exists
3. Break design into atomic, verifiable tasks using the **task format from SKILL.md**

### Task Generation Rules

- **Atomic**: ~5-15 min of agent work per task
- **Incremental**: Each task builds on the previous — no orphaned code
- **Verifiable**: Every task has a `Verify:` line using control surface commands or standard checks
- **Code-only**: No deployment, user testing, documentation, or business process tasks
- **Requirement-traced**: Each task cites which requirements it satisfies (e.g., "R1.2, R3.1")
- **Test-integrated**: Write tests as part of implementation, not as separate tasks

### Preconditions and Control Surface

Pull from `.specdev/control-surface.md` to populate the Preconditions and Control Surface sections in tasks.md. If the control surface doesn't cover what this feature needs:
- Note the gap in the tasks
- Recommend running the control workflow before execution, or include control surface creation as early tasks

### Verification Commands

For each task, choose the most specific verification:

| Task type | Typical Verify |
|---|---|
| File creation | `ls <path>` + `python -m py_compile <path>` |
| Logic change | `pytest <test_file> -q` |
| API change | `curl -s <endpoint>` + response check |
| DB change | DB probe command from control surface |
| UI change | Widget test or browser check + `Handover: Yes` |

**Gate**: Ask "Do the tasks look good?" Do not proceed without explicit approval.

## When Complete

Tell the user:
- Artifacts are in `.specdev/specs/<feature>/`
- To execute, use the **run** workflow
- If control surface gaps were identified, recommend running the **control** workflow first

This workflow produces planning artifacts only — do not start implementing.
