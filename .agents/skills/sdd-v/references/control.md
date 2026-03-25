# Control — Audit and Build Verification Infrastructure

Audit and maintain the CLI control surface: probes, test harnesses, health checks, freshness checks, and scripts that enable trustworthy execution.

## When to Use

| Trigger | Example |
|---|---|
| Audit existing observability | "Is the control surface still current?" |
| Build missing proof tooling | "Set up control surface for the analytics dashboard" |
| Execution gap | Agent couldn't verify DB state during a run |
| New technology added | "We added gRPC — update control surface" |
| Periodic freshness check | "Before we run this spec, confirm the control surface is still valid" |

## Output

`.specdev/control-surface.md` — repo-level proof catalog and recipe index, created or updated in place.

This file is not a per-feature implementation checklist. Its job is to tell run mode what can be proven locally, how to prove it, and what is currently stale or missing.

## Process

### 1. Audit

Scan the project for existing observability and reusable proof recipes:

- **Tests**: Find `test_*`, `*_test.*`, `smoke_test.*` files
- **CLI tools**: Check `tools/`, `scripts/`, `bin/` directories
- **Recipe wrappers**: Look for shared shell commands that already bundle verification steps
- **Health endpoints**: Look for `/health`, `/healthz`, `/status` in app code
- **DB probes**: Query utilities, migration validators, schema checkers, freshness or rebuild helpers
- **CI workflows**: `.github/workflows/` for test and build commands
- **Existing inventory**: Read `.specdev/control-surface.md` if it exists

### 2. Validate Freshness

For commands already listed in `.specdev/control-surface.md`, run them and record whether they are:
- **Available**: works now and is suitable for run mode
- **Stale**: exists but does not prove current code/runtime state
- **Missing**: needed but not present

If the control surface is stale, stop feature execution and fix it here first.

### 3. Gap Analysis

For each component/layer, check agent capabilities:

| Can the agent... | If No → Gap |
|---|---|
| Check if the app is running? | Need health or process check |
| Observe application state? | Need state probe or observer test |
| Verify database contents/schema? | Need DB probe script |
| Verify migration parity before runtime tests? | Need migration-current/head probe |
| Run fast smoke tests? | Need smoke test harness |
| Verify UI rendering? | Need widget tests or browser automation |
| Reset to clean state? | Need reset script or test fixture |
| Seed test data? | Need seeding tool |
| Detect stale containers or build outputs? | Need freshness or rebuild script |

### 4. Build or Backlog

For each gap:
- **Build now** if it blocks upcoming work
- **Backlog** in the Gaps section if not immediately needed

Prefer simple, single-purpose tools:
- Python CLI: `tools/probe.py db-ping`, `tools/probe.py schema-check`
- Shell wrapper: `scripts/check-services.sh`
- Test-as-probe: `flutter test test/observer_test.dart`

Promote repeated command chains into repo-level recipes when they are reused across tasks or features.

### 5. Document

Create or update `.specdev/control-surface.md`:

```markdown
# Control Surface

## Recipes
| What | Command | Status |
|------|---------|--------|
| Full QA | `bash scripts/qa-full.sh` | Available |
| Route E2E | `bash scripts/e2e-route.sh /example` | Available |

## Trust Gates
| What | Command | Status |
|------|---------|--------|
| Migration parity | `uv run python tools/db_probe.py migration-check` | Available |
| Runtime freshness | `bash scripts/stack-freshness.sh` | TO CREATE |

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

If a feature needs extensive happy-path, negative-path, and corner-path runtime proofs, keep the repo inventory concise and put the feature-specific matrix in `.specdev/specs/<feature>/verification.md`.

## Maintenance

When updating an existing control surface:
- Verify each entry still works (run the command)
- Mark stale or misleading entries explicitly instead of leaving them as implied truth
- Prefer recipes over long duplicated command lists
- Add entries for new components
- Add migration-parity and freshness checks for schema-dependent components
- Remove or mark deprecated entries
- Update "TO CREATE" items that have been built

Do not mix feature implementation into control-surface work. If feature execution is blocked by missing observability, repair the control surface first and then return to run mode.
