---
name: sdd-v
description: Spec-driven development with built-in verification. Plans features (requirements, design, tasks), establishes CLI control surfaces for agent observability, and executes with preflight checks and self-verification loops. Use when planning features, setting up agent control surfaces, executing tasks, or when the user mentions spec, plan, design, execute, go, preflight, or control surface.
---

# SDD — Spec-Driven Development with Verification

Methodology for AI-assisted feature development: plan what to build, ensure the agent can verify its work, then execute with self-proving loops.

## Principles

- **Spec-first**: Requirements → design → tasks, with human review between each.
- **Control surface as precondition**: CLI probes, test harnesses, and health checks are infrastructure — build them before features, maintain over time.
- **Every task proves itself**: Concrete `Verify:` command on each task. Not "check it works."
- **Untested code is dead code**: No verification path = not done.
- **Preflight fast-fails**: Check environment before execution. Don't waste work.

## Workflow Selection

| User intent | Reference |
|---|---|
| Plan / design / spec a feature | [references/plan.md](references/plan.md) |
| Set up / audit the control surface | [references/control.md](references/control.md) |
| Execute / implement / run tasks | [references/run.md](references/run.md) |
| Quick fix (< 3 files, no migrations, reversible) | Fast-track below |

If intent is unclear, ask: "Are you planning, setting up tooling, or ready to execute?"

## Artifacts

```
.specdev/
├── control-surface.md            # Project-wide CLI/test inventory
└── specs/<feature-name>/
    ├── requirements.md           # EARS-format requirements
    ├── design.md                 # Architecture and interfaces
    └── tasks.md                  # Verification-aware task list
```

## Task Format

All `tasks.md` files use this structure. This is the contract between plan and run.

```markdown
# Tasks: [Feature Name]

## Preconditions
- [ ] `<check command>` — <what it proves>

## Control Surface
| Action | Command |
|--------|---------|
| <what to observe> | `<command>` |

## Tasks

### 1.1 [Short description]
- **Action**: What to change
- **Context**: Files to read (minimal — only what this task needs)
- **Verify**: `<command>` → <expected result>
- **Handover**: No
```

Rules:
- Every task MUST have `Verify:` with a runnable command and expected outcome
- Preconditions are checked by the run workflow's preflight, not manually
- Control Surface is a per-feature subset of `.specdev/control-surface.md`
- Tasks are atomic: ~5-15 min of agent work each

## Handover Protocol

When a task requires human intervention (`Handover: Yes`), stop and output:

```
HANDOVER REQUIRED

Task: [description]
Prepared: [what's ready]
Risk: [why human needed]
Action: [specific instruction]

Reply "approved" to continue.
```

Triggers: destructive data ops, external system changes, visual/UX decisions, security changes, irreversible actions.

## Fast-Track

All conditions must be true: < 3 files, no migrations, no new dependencies, reversible.

1. Implement the change
2. Verify via CLI/tests
3. Report pass/fail

If too complex, recommend the full plan → run flow.
