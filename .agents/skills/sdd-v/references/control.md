# Control — Control Surface Setup and Maintenance

Establish and maintain the CLI control surface: probes, test harnesses, health checks, and scripts that enable agent self-verification during execution.

## When to Use

| Trigger | Example |
|---|---|
| New project or component | "Set up control surface for the analytics dashboard" |
| Execution gap | Agent couldn't verify DB state during a run |
| New technology added | "We added gRPC — update control surface" |
| Periodic audit | "Is the control surface still current?" |

## Output

`.specdev/control-surface.md` — project-level inventory, created or updated in place.

## Process

### 1. Audit

Scan the project for existing observability:

- **Tests**: Find `test_*`, `*_test.*`, `smoke_test.*` files
- **CLI tools**: Check `tools/`, `scripts/`, `bin/` directories
- **Health endpoints**: Look for `/health`, `/healthz`, `/status` in app code
- **DB probes**: Query utilities, migration validators, schema checkers
- **CI workflows**: `.github/workflows/` for test and build commands
- **Existing inventory**: Read `.specdev/control-surface.md` if it exists

### 2. Gap Analysis

For each component/layer, check agent capabilities:

| Can the agent... | If No → Gap |
|---|---|
| Check if the app is running? | Need health or process check |
| Observe application state? | Need state probe or observer test |
| Verify database contents/schema? | Need DB probe script |
| Run fast smoke tests? | Need smoke test harness |
| Verify UI rendering? | Need widget tests or browser automation |
| Reset to clean state? | Need reset script or test fixture |
| Seed test data? | Need seeding tool |

### 3. Build or Backlog

For each gap:
- **Build now** if it blocks upcoming work
- **Backlog** in the Gaps section if not immediately needed

Prefer simple, single-purpose tools:
- Python CLI: `tools/probe.py db-ping`, `tools/probe.py schema-check`
- Shell wrapper: `scripts/check-services.sh`
- Test-as-probe: `flutter test test/observer_test.dart`

### 4. Document

Create or update `.specdev/control-surface.md`:

```markdown
# Control Surface

## State Observation
| What | Command | Status |
|------|---------|--------|
| App health | `curl -s localhost:8501/healthz` | Available |
| DB connectivity | `uv run python tools/probe.py db-ping` | Available |
| Schema validity | `uv run python tools/validate_schemas.py` | TO CREATE |

## Mutation / Control
| What | Command | Status |
|------|---------|--------|
| Run unit tests | `uv run pytest tests/ -q` | Available |
| Seed test data | `uv run python tools/seed_data.py` | TO CREATE |

## Test Harnesses
| Scope | Command | Coverage |
|-------|---------|----------|
| Unit | `uv run pytest tests/ -q` | Core logic |
| Smoke | `flutter test test/smoke_test.dart` | UI flows |

## Gaps
- [ ] [Description of what's missing and why it matters]
```

## Maintenance

When updating an existing control surface:
- Verify each entry still works (run the command)
- Add entries for new components
- Remove or mark deprecated entries
- Update "TO CREATE" items that have been built
