# PR review checklist

Use this as a compact pass after reading the PR metadata and source-only diff.

## Scope

- [ ] What user or maintenance goal does the PR state?
- [ ] Which files are generated or lockfiles?
- [ ] What is the source-only diff size?
- [ ] Are dependency, migration, behavior, config, docs, and cleanup changes separated?

## Correctness

- [ ] Do changed APIs match all callers?
- [ ] Are new required variables supplied at every call site?
- [ ] Are empty, null, malformed, and unavailable responses handled intentionally?
- [ ] Are pagination and loading states mutually consistent?
- [ ] Are numeric, serialized, and decoded values interpreted correctly?
- [ ] Do configuration paths match the repository's actual directory layout?

## Upgrade risk

- [ ] Were removed compatibility shims fully replaced?
- [ ] Are ESM/CJS and browser/server boundaries safe?
- [ ] Were generated files regenerated with the intended package-manager/tool version?
- [ ] Do runtime engine and package-manager declarations match the documentation and CI?
- [ ] Are the relevant build, lint, typecheck, and test commands known and passing?

## Review quality

- [ ] Does each finding cite a path and line?
- [ ] Is the impact concrete rather than speculative?
- [ ] Is severity justified as blocking, minor, or simplification?
- [ ] Is the fix sketch minimal and actionable?
- [ ] Are unrelated cleanup recommendations clearly non-blocking?
- [ ] Was any posted GitHub review/comment verified by URL or ID?

## Stop conditions

Stop and report an evidence gap instead of guessing when:

- the base/head range cannot be established;
- the repository or PR is inaccessible;
- a suspected issue depends on an unavailable runtime or external service;
- the relevant caller/configuration context was not inspected;
- the check result is stale or belongs to a different commit.

Label the limitation and state the next concrete verification step.
