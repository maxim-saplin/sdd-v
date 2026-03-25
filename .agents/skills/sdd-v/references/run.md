# Run — Execute with Preflight, Trust Gates, and Verification

Execute tasks from a spec with preflight checks and self-verification loops.

## Input

- Path to a `tasks.md` from the plan workflow
- Optionally, the matching `verification.md` when present
- Optionally, a specific task to start with

## Flow

### 1. Preflight

Run every session before executing any tasks.

1. Read `tasks.md`, and `verification.md` if present
2. Identify the next task by `Status: todo` or `Status: in_progress`
3. Read the upcoming task's `Proof Class` and select the smallest proof family that can prove it
4. Run every command in the `Preconditions` section
5. Prefer shared recipe commands from the `Control Surface` section over assembling long ad hoc command chains
6. If any upcoming task uses `migration` proof, run migration-parity, schema, and freshness checks from the control surface before editing code
7. Run baseline tests or health probes if listed

**All checks pass → GO. Any check fails → STOP:**

```
PREFLIGHT FAILED

Blockers:
1. `<command>` → <actual result> (expected: <expected>)

Resolve before execution can proceed.
```

Do NOT proceed past a failed preflight. Late preflight, stale runtime, or missing migration parity means the environment is untrusted and execution must stop.

### 2. Execute

Find the first task with `Status: todo`, or resume a task marked `in_progress`, unless the user specified a particular task.

For each task:

1. **Mark in progress**: Update `Status` to `in_progress` before editing files
2. **Read**: Action, Context files, Proof Class, Verify command, Handover flag
3. **Check Handover**: If Yes → prepare artifacts, output handover block (see SKILL.md), stop
4. **Implement**: Make the changes described in Action
5. **Verify according to Proof Class**:
  - `structural` → exact static check, compile, or generated-symbol proof
  - `automated-behavioral` → targeted tests proving behavior
  - `runtime` → live proof, including happy path, negative path, and corner path when applicable
  - `migration` → migration apply/check, schema probe, and freshness or restart proof when runtime depends on the new schema
6. **Record evidence**:
  - Pass → set `Status` to `completed`, replace `Evidence` with the actual command results, continue
  - Fail → fix and retry (up to 3 attempts)
  - Still failing → set `Status` to `blocked`, record the blocker, stop
7. **Probe**: Between tasks, run the smallest listed health or freshness probe needed to confirm the environment remains trustworthy

Subagent rule: the main agent owns task selection, task-state updates, verification, and final evidence. Use subagents only for read-only exploration or one isolated subproblem. Do not batch multiple implementation tasks into a subagent and then mark them complete from summary text.

#### Batch Mode (default)

Continue through tasks automatically. Stop on:
- Handover task reached
- Verification failure after retries
- Task marked `blocked`
- All tasks complete
- System health degradation or freshness drift (Control Surface probe fails)

#### Interactive Mode (on user request)

Execute one task, verify, stop. Wait for user before continuing.

#### Recording Results

Update tasks.md after each task passes:

```markdown
### 1.1 Create data models
- **Status**: `completed`
- **Requirements**: R1, R2
- **Proof Class**: `automated-behavioral`
- **Action**: Create data models
- **Context**: `models.py`, `tests/test_models.py`
- **Verify**: `uv run pytest tests/test_models.py -q` → expected: 3 passed
- **Evidence**:
  - `uv run python -m py_compile models.py` → Exit 0
  - `uv run pytest tests/test_models.py -q` → 3 passed
- **Handover**: No
```

### 3. Summary

At session end:

```
Session Summary

Completed: N tasks
Remaining: M tasks
Blocked: K (reason)

Next: [what to do]
```

## Constraints

- **One task at a time**: Complete fully before starting the next (subtasks within a task can be done together)
- **Recipe-first**: If `tasks.md` or `.specdev/control-surface.md` provides a recipe, use it by default. Hand-built command chains need a reason.
- **Verify before marking done**: Never set `Status: completed` without running `Verify`
- **Respect handovers**: Never skip, never assume approval
- **No late trust repair**: If preflight, migration parity, or freshness checks were skipped or run late, stop and restore a trusted state before continuing
- **Stay in scope**: Only implement what the task specifies — note improvements but don't act on them

## Error Recovery

```
EXECUTION ISSUE

Task: [which]
Problem: [what happened]

Options:
1. [fix approach]
2. [alternative]
3. Stop and mark as blocked
```

Don't guess on ambiguous failures — ask.

## Session Management

**Starting**: Read tasks.md, report counts by status (`todo`, `in_progress`, `completed`, `blocked`), begin with the first `todo` task.

**Resuming**: Read tasks.md, resume any `in_progress` task if still valid; otherwise find the first `todo` task, rerun preflight, continue from there.

**Fast-track**: See SKILL.md fast-track protocol. Do not fast-track tasks that involve runtime proof, schema changes, auth, or cross-component integration.
