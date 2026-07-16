# Handoff Plan Template

```markdown
# Plan NNN: <imperative title>

> Executor: follow every step and verification gate. Modify only listed files. Stop and report if a STOP condition occurs.

## Status
- Priority: P1 | P2 | P3
- Effort: S | M | L
- Risk: LOW | MED | HIGH
- Depends on: none or plan IDs
- Category: bug | security | perf | tests | tech-debt | migration | dx | docs | direction
- Planned at: commit `<short SHA>`, <date>

## Why this matters
<Concrete problem, impact, and expected improvement.>

## Current state
<List exact files, symbols, line references, short excerpts, conventions, and design constraints. Never include secrets.>

## Commands and expected results
| Purpose | Command | Expected result |
|---|---|---|
| Typecheck | `<exact command>` | exit 0 |
| Tests | `<exact command>` | all relevant tests pass |
| Lint | `<exact command>` | exit 0 |

## Scope
**In scope:**
- `<file>`

**Out of scope:**
- `<file or behavior>`

## Steps
### Step 1: <title>
<Precise change, symbols, and expected code shape.>

**Verify:** `<command>` → <expected result>

### Step 2: <title>
<Precise change.>

**Verify:** `<command>` → <expected result>

## Test plan
<List regression, edge-case, and integration tests; name an existing exemplar.>

## Done criteria
- [ ] Verification commands pass
- [ ] Regression tests exist and pass
- [ ] Only in-scope files changed
- [ ] Plan index status updated

## STOP conditions
- Current code differs materially from the evidence above.
- Verification fails twice or requires an out-of-scope change.
- A key assumption is false.

## Maintenance notes
<Future interactions, review concerns, and deferred follow-up.>
```

## Index shape

`plans/README.md` should include an execution-order/status table, dependency notes, and a short list of considered-but-rejected findings.