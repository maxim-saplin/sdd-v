# Run — Execute with Preflight and Verification

Execute tasks from a spec with preflight checks and self-verification loops.

## Input

- Path to a `tasks.md` from the plan workflow
- Optionally, a specific task to start with

## Flow

### 1. Preflight

Run every session before executing any tasks.

1. Read `tasks.md` Preconditions section
2. Run each check command
3. Run Control Surface commands (verify the agent can observe the app)
4. Run baseline tests if listed

**All checks pass → GO. Any check fails → STOP:**

```
PREFLIGHT FAILED

Blockers:
1. `<command>` → <actual result> (expected: <expected>)

Resolve before execution can proceed.
```

Do NOT proceed past a failed preflight.

### 2. Execute

Find the first uncompleted task (`[ ]`) or the one specified by the user.

For each task:

1. **Read**: Action, Context files, Verify command, Handover flag
2. **Check Handover**: If Yes → prepare artifacts, output handover block (see SKILL.md), stop
3. **Implement**: Make the changes described in Action
4. **Verify**: Run the Verify command(s)
   - Pass → mark `[x]`, record result inline, continue
   - Fail → fix and retry (up to 3 attempts)
   - Still failing → stop, report failure
5. **Probe**: Between tasks, use Control Surface commands to check broader system health

#### Batch Mode (default)

Continue through tasks automatically. Stop on:
- Handover task reached
- Verification failure after retries
- All tasks complete
- System health degradation (Control Surface probe fails)

#### Interactive Mode (on user request)

Execute one task, verify, stop. Wait for user before continuing.

#### Recording Results

Update tasks.md after each task passes:

```markdown
- [x] 1.1 Create data models
  - **Verify**: `uv run python -m py_compile models.py` → Exit 0 ✓
  - **Verify**: `uv run pytest tests/test_models.py -q` → 3 passed ✓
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
- **Verify before marking done**: Never `[x]` without running Verify
- **Respect handovers**: Never skip, never assume approval
- **Stay in scope**: Only implement what the task specifies — note improvements but don't act on them

## Error Recovery

```
EXECUTION ISSUE

Task: [which]
Problem: [what happened]

Options:
1. [fix approach]
2. [alternative]
3. Skip and mark as blocked
```

Don't guess on ambiguous failures — ask.

## Session Management

**Starting**: Read tasks.md, report total/remaining count, begin with first uncompleted task.

**Resuming**: Read tasks.md, find first `[ ]`, run preflight, continue from there.

**Fast-track**: See SKILL.md fast-track protocol. Skip preflight and tasks.md — implement inline and verify.
