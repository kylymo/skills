# Audit Playbook

Use only evidence from the repository. Do not provide exploit instructions or secret values.

## Correctness
Look for swallowed errors, race conditions, missing awaits or cleanup, null handling, boundary conditions, impossible states, idempotency issues, resource leaks, and unsafe type escapes.

## Security
Look for credential exposure, injection boundaries, path traversal, missing authorization or request validation, insecure file uploads, unsafe CORS/cookies/headers, sensitive logs, and reachable high-severity dependency advisories. Describe defensive remediation only.

## Performance
Look for N+1 queries, repeated scans, unbounded payloads, missing pagination or caching, render waterfalls, missing indexes supported by schema evidence, and avoidable synchronous work.

## Tests
Identify critical paths without meaningful coverage, high-churn untested modules, weak assertions, flaky patterns, missing integration coverage, and absent one-command verification.

## Architecture and technical debt
Look for duplication, layering violations, circular dependencies, dead code, god modules, inconsistent patterns, and abstractions that do not match usage.

## Dependencies and migrations
Check major-version/EOL risk, deprecated APIs, abandoned critical dependencies, duplicates, and manifest-lockfile drift. Estimate blast radius.

## Developer experience
Check setup instructions, typecheck/lint/format/test scripts, CI feedback loops, required environment documentation, and actionable errors.

## Documentation
Report only stale or missing documentation with concrete maintenance cost, especially for public APIs and important decisions.

## Direction
Suggest only repository-grounded product or feature directions. Use TODOs, stated promises, unfinished work, asymmetries, existing extension points, and repeated user workflows as evidence. Include trade-offs and coarse effort.

## Finding format

```markdown
### [CATEGORY-NN] Short title
- Evidence: `path/file:line` — concrete observation.
- Impact: concrete user or operational consequence.
- Effort: S / M / L.
- Risk: LOW / MED / HIGH, with reason.
- Confidence: HIGH / MED / LOW.
- Fix sketch: concise defensive approach.
```

Prioritize impact divided by effort, discounted by confidence and fix risk. Verification baselines and high-confidence security findings receive priority.