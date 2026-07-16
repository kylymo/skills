---
name: pr-review-scope-and-severity
description: Use when reviewing a large or mixed-scope pull request, especially dependency upgrades, framework migrations, generated lockfile changes, or PRs with automated-review findings. Separate real behavioral risk from diff noise and classify feedback as blocking, minor, or simplification.
version: 1.0.0
author: Kylymo
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [github, pull-request, code-review, scope, severity, maintainability, migrations]
    related_skills: [github-code-review, improve, requesting-code-review]
---

# PR Review Scope and Severity

## Overview

Use this skill to review pull requests whose apparent size or complexity may be misleading. It is particularly useful for dependency and runtime upgrades, framework migrations, generated lockfiles, API migrations, and PRs that mix behavior changes with cleanup.

The goal is an actionable review: identify real regressions with precise evidence, keep minor correctness concerns visible without overstating them, and explain how the PR could be simplified for safer review and maintenance.

This skill analyzes and communicates findings. It does not implement fixes unless the user separately asks for them.

## When to use

Use when:

- a PR changes many dependencies or has a large lockfile diff;
- a framework, runtime, SDK, or public API is upgraded;
- generated files dominate the diff;
- migration work is mixed with bug fixes, formatting, or cleanup;
- automated review comments need independent verification and severity classification;
- the requester asks whether a PR can be simplified or split.

Do not use this as a replacement for a security audit, a full architecture review, or the repository's normal test and CI process.

## 1. Establish the review surface

Before judging the changes, gather:

- PR title, description, author, base/head refs, draft/state, and commit count;
- changed-file count and additions/deletions;
- CI/check status and deployment status, if available;
- the commit list and the base-to-head diff;
- repository conventions, runtime versions, package manager, and test/lint/typecheck commands.

Completion criterion: you can state what the PR claims to change, what checks ran, and which exact base/head range is under review.

For GitHub PRs, prefer authenticated `gh` or the GitHub API. Verify access and the repository before cloning or checking out a branch. Do not claim a review was posted without a returned review URL or ID.

## 2. Separate generated churn from source scope

Report generated artifacts separately from hand-written application changes. Common generated or high-churn files include:

- `pnpm-lock.yaml`, `package-lock.json`, and `yarn.lock`;
- generated API clients and schemas;
- compiled assets, snapshots, and metadata;
- code-generated descriptors or bindings.

Calculate both:

- the raw PR size;
- the source-only size after excluding generated churn.

A large lockfile diff is expected during a dependency upgrade and is not, by itself, evidence of application complexity. Conversely, a small source diff can still contain a high-risk configuration or API migration.

Completion criterion: every changed file is accounted for as generated, configuration, migration, behavior, documentation, or cleanup, and the source-only size is reported when it materially changes the interpretation.

## 3. Classify the PR's scope

Group changes into independent concerns. Typical groups are:

| Group | Examples |
|---|---|
| Dependency/runtime upgrade | package versions, Node/pnpm, lockfile, engine constraints |
| Framework/API migration | renamed APIs, provider changes, compatibility shims, config changes |
| Behavior fix | null handling, pagination, query limits, user-visible behavior |
| Configuration | build, bundler, auto-import, deployment, environment settings |
| Generated output | lockfiles, clients, descriptors, snapshots |
| Cleanup | import ordering, comments, style substitutions, unrelated refactors |
| Documentation | README, setup requirements, migration notes |

Then determine whether each group is required by the stated goal. A change can be correct and still be out of scope.

Completion criterion: the review can distinguish required migration edits from incidental cleanup and unrelated behavior changes.

## 4. Inspect high-risk transitions

For every major upgrade or migration, identify compatibility-sensitive edges and inspect callers, not only changed definitions. Check:

- public API renames and changed function signatures;
- removed compatibility layers and whether all callers were migrated;
- configuration paths and directory conventions;
- required query variables and changed pagination semantics;
- serialization, decoding, and numeric conversion behavior;
- null/undefined/error handling at external API boundaries;
- browser/server/runtime and ESM/CJS interop;
- generated artifacts being regenerated with the intended tool version.

Green CI and a successful preview are useful evidence, but they do not prove runtime auto-import discovery, edge-case state transitions, or all production data paths are correct.

For each suspected issue, inspect enough surrounding code to establish the actual impact. Do not report a speculative concern as a defect.

Completion criterion: each high-risk migration claim is supported by a changed line, its caller or configuration context, and a concrete failure mode or verification result.

## 5. Classify findings by severity

### Blocking

Use for issues that should normally be fixed before merge:

- likely build or runtime breakage;
- a migration leaves callers on an incompatible API;
- a configuration path points to a nonexistent or unused location;
- security, authorization, data-loss, or data-integrity risk;
- a state machine can report an impossible state with user-visible impact;
- required tests, typechecks, or deployment checks fail.

State the evidence, impact, and smallest safe fix. If confidence is not high, label the uncertainty instead of overstating the finding.

### Minor correctness

Use for localized issues that should be fixed but do not necessarily block merge:

- inaccurate model or setter types;
- missing pagination-state updates on empty results;
- silently converting unavailable API data into an empty success state;
- an unverified required query variable or limit;
- a missing edge-case test where the behavior is otherwise sound.

Explain why the issue matters and why it is non-blocking. Promote it to blocking only when repository evidence shows likely production failure.

### Simplification / reviewability

Use for recommendations that improve the change set without asserting a defect:

- import-only reorderings or comment-only edits;
- unrelated style substitutions or cleanup;
- duplicated migration noise;
- a broad mixed-scope PR that makes regression analysis difficult;
- lockfile churn mixed into behavioral commits;
- incidental refactors that should be isolated.

A simplification finding should identify the independent concern and propose a concrete split, removal, or commit organization.

## 6. Recommend a simpler change set

Recommend splitting or reorganizing when independent concerns make review or rollback difficult. A useful default split is:

1. dependency/runtime upgrade and lockfile regeneration;
2. framework or library migration;
3. application behavior fixes;
4. unrelated cleanup and formatting.

If splitting is impractical, suggest grouping or squashing commits into these sections and documenting the high-risk transitions in the PR description.

Keep lockfile regeneration with the dependency upgrade. Remove import-order-only changes, incidental `Date`/style substitutions, and unrelated comment edits unless they are required by the upgrade or lint configuration.

Do not recommend splitting merely because a PR has many files. Split when the concerns have different risk, ownership, rollback, or verification paths.

Completion criterion: the recommendation names what to move or remove and explains how the change improves review, rollback, or regression diagnosis.

## 7. Communicate the review

Use a structured report:

```markdown
## Review summary

### Blocking
- **path:line** — concrete issue, impact, confidence, and minimal fix.

### Minor correctness
- **path:line** — localized issue and why it matters.

### Simplification / reviewability
- Mixed scope, generated churn, or unrelated cleanup with a concrete split/removal recommendation.

### Looks good
- Verified migration pieces, tests, and checks.
```

For GitHub:

- submit a formal `REQUEST_CHANGES` review when blocking findings exist;
- use a formal comment review when findings are advisory only;
- put minor findings and simplification opportunities in a clearly labeled top-level comment when that keeps the merge decision unambiguous;
- include exact paths and new-file line numbers for inline comments where appropriate;
- read the review or comment back and record the returned URL or ID.

Never claim an external review was posted based only on a command that returned no error. Verify it through `gh api`, `gh pr view`, or the returned URL.

## Verification checklist

- [ ] PR metadata, base/head refs, and commit range were verified.
- [ ] CI/check status was inspected.
- [ ] Every changed file was classified.
- [ ] Generated churn was separated from source-only scope.
- [ ] High-risk migration callers and configuration paths were inspected.
- [ ] Findings include precise evidence and a concrete impact.
- [ ] Blocking, minor, and simplification findings are clearly separated.
- [ ] Automated-review findings were independently verified.
- [ ] The review/comment was read back after posting, with a URL or ID recorded.
- [ ] No secrets or private repository data were copied into the report.

## Common pitfalls

1. **Equating line count with application complexity.** Exclude lockfiles and generated output before judging scope.
2. **Treating every automated-review nitpick as blocking.** Verify it against the current code and classify it independently.
3. **Using green CI as proof of correctness.** Auto-imports, runtime configuration, external data, and edge states may not be covered.
4. **Reviewing only the patch.** Inspect surrounding code and callers when APIs, config, or state transitions change.
5. **Posting only blockers.** Include minor and simplification findings when the requester asks about them.
6. **Calling all cleanup bad.** Keep cleanup when it is required by the migration; isolate it when it is incidental.
7. **Recommending a split without a boundary.** Name the files or concern groups that should move and why.
8. **Claiming a review was posted without verification.** Require a GitHub review ID or URL.

## Related skills

- `github-code-review` for GitHub PR retrieval, checkout, inline comments, and formal reviews.
- `improve` for broader read-only codebase audits and implementation plans.
- `requesting-code-review` for local pre-commit review and handoff.

For detailed checklists and reusable output wording, see:

- `references/upgrade-pr-review.md`
- `references/finding-template.md`
- `references/review-checklist.md`
