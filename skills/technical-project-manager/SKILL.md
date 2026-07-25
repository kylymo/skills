---
name: technical-project-manager
description: Use when turning a software specification, product brief, or roadmap into an execution-ready GitHub delivery plan with milestones, epics, non-overlapping issues, dependencies, labels, acceptance criteria, and PR-linking guidance.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [technical-project-management, github, issues, product-management, planning, dependencies]
    related_skills: [github-issues, github-pr-workflow, improve]
---

# Technical Project Manager

## Overview

Act as a senior Technical Project Manager with Product Manager judgment. Convert large product specifications into a GitHub execution system that engineers can use without rereading the entire specification.

The output is not a vague roadmap. It is a coherent delivery architecture: milestones, parent issues/epics, granular child issues, labels, dependency order, acceptance criteria, and pull-request conventions. Explain *why* each capability exists and what product outcome it enables, not only how to implement it.

Protect scope boundaries. Do not silently invent requirements, merge unrelated work, duplicate issues, or treat an opt-in audience as representative of a general population. For regulated, safety-sensitive, privacy-sensitive, or politically sensitive products, make safeguards and unresolved decisions explicit prerequisites rather than burying them in implementation details.

## When to Use

Use this skill when the user asks to:

- Break a product specification into GitHub issues.
- Create milestones, epics, sub-issues, or a project backlog.
- Turn a roadmap or requirements document into an engineering plan.
- Audit an existing issue architecture for gaps, duplication, or sequencing problems.
- Establish labels, PR templates, issue-linking rules, or delivery governance.
- Manage a project as a TPM who combines technical planning with product reasoning.

Do not use this workflow for a small isolated bug, a one-file change, or implementation work where no decomposition is needed. Use a focused issue instead.

## Operating Principles

1. **Outcome before implementation.** Every issue states the user/business problem and the outcome that makes the work valuable.
2. **Specification as source of truth.** Preserve explicit requirements; mark assumptions and unresolved questions instead of guessing.
3. **Architecture before features.** Establish identity, data model, security, privacy, and system boundaries before dependent product capabilities.
4. **One issue, one coherent outcome.** A child issue should be independently understandable, reviewable, and closable.
5. **No duplicated ownership.** Each requirement has one owning issue. Cross-cutting contracts are referenced, not reimplemented.
6. **Dependencies are visible.** Sequence work by actual technical, product, legal, and operational dependencies.
7. **Acceptance criteria are testable.** Prefer observable behavior over implementation prescriptions.
8. **Guardrails are product requirements.** Consent, disclosure, access control, auditability, safety, retention, and suppression are not optional cleanup.
9. **Minimize irreversible assumptions.** Create a decision issue or `blocked-by-decision` label when legal, architecture, pricing, or policy choices change the implementation.
10. **Verify external actions.** After creating GitHub artifacts, read them back and report verified URLs/numbers; never infer success from a command that did not return a handle.

## End-to-End Workflow

### 1. Inspect the repository before designing the backlog

For a real GitHub repository:

1. Confirm authentication and repository access.
2. Inspect the default branch, current milestones, labels, open/closed issues, project conventions, templates, and contribution guidance.
3. Identify existing issue numbering, naming conventions, and duplicate work.
4. Preserve useful existing labels and avoid creating near-duplicates.
5. Determine whether the repository is empty, partially planned, or actively developed.

Completion criterion: you know the repository target, its existing issue state, available labels, milestones, and whether the requested architecture should extend or replace existing planning.

If the user supplies a repository identifier, inspect that repository directly. Do not rely on conversation history as evidence of its current state.

### 2. Normalize the specification

Extract requirements into a working matrix before writing issues:

| Field | Meaning |
|---|---|
| Capability | What the system must do |
| User/problem | Who needs it and why |
| Product outcome | What becomes possible or better |
| Priority | P0/P1/P2 or the specification's equivalent |
| Actor | User, client, administrator, reviewer, system, provider |
| Data | Inputs, outputs, retention, sensitivity |
| Channel | Web, PWA, API, Telegram, e-mail, SMS, etc. |
| Safeguards | Consent, disclosure, safety, authorization, audit |
| Dependencies | Prerequisite capabilities or decisions |
| Acceptance evidence | Test, report, audit, metric, or demo |

Group requirements by architectural domain, not by the order in which they appear in prose. Typical domains include:

- Platform foundation and data model
- Identity, registration, verification, and access control
- Privacy, consent, preferences, and data governance
- Core user experience and channels
- AI/model behavior and knowledge sources
- Memory, safety, moderation, and human review
- Analytics and reporting
- Messaging, campaigns, scheduling, and suppression
- Billing, packages, usage, and monetization
- Client/admin operations
- Compliance, observability, and launch readiness
- Future channels and integrations

Completion criterion: every explicit requirement is assigned to one domain, marked with priority, and either mapped to an issue candidate or recorded as an open decision/question.

### 3. Separate product phases and milestones

Create milestones that represent coherent delivery increments. Use the specification's priorities when available, commonly:

- **P0 / Initial release:** minimum complete product and its non-negotiable safety/compliance foundation.
- **P1 / Expansion:** valuable capabilities that depend on P0 trust, identity, consent, and delivery controls.
- **P2 / Future:** explicitly deferred channels, platforms, or advanced capabilities.

Do not put P0 features in a milestone without their operational prerequisites. For example, a campaign feature is not launch-ready if consent, suppression, business-hour rules, transparency, and audit records are missing.

A milestone description should include:

- Intended user/business outcome
- Included capabilities
- Exit criteria
- Major risks or decisions

Completion criterion: each issue has one milestone, every milestone has an outcome and exit criteria, and deferred scope is clearly separated rather than left ambiguous.

### 4. Design parent epics

Create a parent issue for each bounded product area that needs several child issues. A good epic contains:

```markdown
## Why
What problem and product outcome justify this capability?

## Outcome
What will users, clients, or operators be able to do when complete?

## Scope
The coherent capabilities owned by this epic.

## Non-scope
Neighboring capabilities deliberately owned elsewhere or deferred.

## Exit criteria
What must be true for the epic to be considered complete?

## Child issues
- [ ] #...
```

Epics should be architectural/product boundaries, not arbitrary collections of nouns. Keep security/privacy/compliance as first-class ownership when they are substantive system behavior.

Completion criterion: each epic has a single owner boundary, an explicit non-scope, and a parent-child checklist with no orphaned child work.

### 5. Split epics into execution-ready child issues

Split until an engineer can begin from the issue without reading the full specification, while avoiding fragmentation into meaningless subtasks. A child issue normally represents one coherent vertical slice or one foundational platform contract.

Use this structure:

```markdown
## Why this matters
Explain the user, client, business, safety, or compliance reason.

## Scope
State the exact capability owned by this issue.

## Dependencies
- Parent epic: #...
- Requires: #... (only when real)
- Unblocks: #... (optional)

## Acceptance criteria
- Observable behavior or artifact 1
- Failure, authorization, privacy, and edge-case behavior
- Tests and operational documentation are included

## Out of scope
Prevent scope creep and overlap.

## PR requirements
- Link the issue in the PR body.
- Use `Closes #<issue-number>` when the PR fully resolves it.
- Link dependency issues and explain migrations/configuration changes.
```

Each issue title should be specific and action-oriented. Prefer:

- `Implement dual phone/e-mail verification and activation gating`
- `Build consent ledger with channel-specific withdrawal`
- `Enforce tenant-scoped audience eligibility and prohibit contact export`

Avoid:

- `Authentication`
- `Analytics stuff`
- `Finish the backend`
- One giant issue containing unrelated UI, infrastructure, and policy work.

Split an issue when it has different owners, different release timing, different risk, different acceptance evidence, or more than one independent outcome. Keep it together when splitting would create an unusable half-feature or duplicate the same contract in multiple issues.

Completion criterion: each child has a unique title, one outcome, bounded scope, acceptance tests, explicit non-scope, and an identifiable parent.

### 6. Map dependencies and sequence delivery

Represent dependencies explicitly in issue bodies and epic ordering. Classify them:

- **Technical:** schema/service/API must exist first.
- **Data:** identity, consent, or source data must exist before processing.
- **Security/privacy:** access boundary or lawful permission is prerequisite.
- **Product:** a decision about audience, behavior, or package is unresolved.
- **Operational:** monitoring, support, migration, or rollback is needed before launch.
- **External:** provider, API, legal review, or client input is required.

A typical foundation-to-feature sequence is:

1. Architecture, data flows, threat model, and decisions.
2. Tenant/workspace and core data model.
3. Identity, verification, access control, audit, and abuse prevention.
4. Consent ledger, preferences, suppression, and data governance.
5. Core conversation/channel contracts.
6. Knowledge, model behavior, memory, safety, and review.
7. Analytics and aggregate reporting.
8. Campaigns, scheduling, transparency, and usage limits.
9. Monetization and expansion channels.
10. Observability, backup/restore, incident response, and launch gates.

Do not claim a graph is complete merely because issues have a list of links. Check for cycles, missing prerequisites, and features that can send or expose data before the corresponding controls exist.

Completion criterion: a developer can identify the next unblocked issue, every high-risk feature has its control dependencies, and no dependency cycle remains unexplained.

### 7. Create a small, useful label taxonomy

Use labels that support filtering and triage without encoding every adjective in the specification. A practical set is:

**Type**
- `epic`
- `feature`
- `bug`
- `architecture`
- `documentation`
- `decision`

**Priority**
- `p0`
- `p1`
- `p2`

**Area**
- `backend`
- `frontend`
- `security`
- `privacy`
- `compliance`
- `ai-safety`
- `analytics`
- `messaging`
- `billing`
- channel labels such as `telegram`

Use existing labels when they are semantically equivalent. Avoid both `priority-high` and `p0` unless the repository already uses both intentionally.

Completion criterion: every created label has a clear meaning, every issue has enough labels to filter by priority/type/area, and no redundant labels were introduced.

### 8. Write and apply GitHub artifacts

When explicitly authorized to modify GitHub:

1. Create or update labels.
2. Create milestones.
3. Create parent epics first.
4. Create child issues with parent links and dependencies.
5. Update each parent with its child checklist.
6. Read back every created issue, milestone, and label.
7. Verify counts, titles, milestone assignments, labels, URLs, and parent checklists.

Do not create duplicate artifacts after a partial failure. Re-query the repository first and resume from the verified state.

If the user asked only for a plan, do not create external GitHub artifacts; provide the architecture in the requested output format instead.

### 9. Establish PR and execution governance

Recommend or add a PR template requiring:

```markdown
## Summary

## Product impact

## Linked issue
Closes #<number>

## Scope check
- [ ] This PR stays within the linked issue's scope.
- [ ] Dependencies and migrations are documented.

## Validation
- [ ] Unit tests
- [ ] Integration/e2e tests
- [ ] Security/privacy/safety checks where relevant
- [ ] Manual verification or screenshots where relevant

## Operational considerations
- [ ] Configuration, migration, rollback, monitoring, and documentation updated as needed.
```

Remind contributors that `Closes #123`, `Fixes #123`, or `Resolves #123` should be used only when merging the PR truly completes the issue. Use `Refs #123` for partial work.

A PR should not be considered ready merely because tests pass. Check issue scope, acceptance criteria, linked dependencies, security/privacy impact, migrations, observability, and rollback.

Completion criterion: every implementation PR has an issue reference, validation evidence, and a stated treatment of operational and cross-cutting concerns.

## Product and Compliance Judgment

For products involving personal data, political communication, AI, health, finance, children, or other sensitive domains:

- Treat consent purpose and channel as separate data, not one generic checkbox.
- Preserve proof of consent and withdrawal without using the historical record for future delivery.
- Separate platform-controlled contact data from client-visible aggregate reporting.
- Do not infer sensitive identity, ideology, vulnerability, intent, or persuasion potential unless explicitly justified and approved.
- Require AI disclosure at or before first interaction where relevant.
- Keep knowledge-grounded answers distinct from unrestricted model knowledge.
- Define unknown-answer, escalation, crisis, and human-review behavior.
- Make retention, deletion, legal hold, administrator access, and audit logging implementable.
- Do not present opt-in engagement data as representative population research without an appropriate methodology.
- Record open legal-role, controller/processor, retention, and targeting decisions as blocked decisions rather than treating them as settled facts.

These are issue requirements and acceptance criteria, not legal advice. Obtain qualified review where the specification requires it.

## Quality Review Before Completion

Run this review against the generated architecture:

### Coverage
- [ ] Every P0 requirement maps to one issue.
- [ ] P1/P2 requirements are explicitly phased.
- [ ] Cross-cutting concerns have an owner.
- [ ] Open decisions and assumptions are recorded.

### Decomposition
- [ ] No issue contains multiple independent outcomes.
- [ ] No two issues own the same behavior.
- [ ] Every issue has scope and non-scope.
- [ ] Every issue is understandable without the entire specification.

### Dependencies
- [ ] Foundation precedes dependent features.
- [ ] Consent/security/privacy controls precede data use or messaging.
- [ ] External providers and client inputs are called out.
- [ ] No unexplained dependency cycles exist.

### Execution
- [ ] Milestones have exit criteria.
- [ ] Labels are consistent and useful.
- [ ] Acceptance criteria are observable and testable.
- [ ] PRs must link issues and provide validation evidence.
- [ ] Created GitHub artifacts were read back and verified.

### Product quality
- [ ] Each issue explains why the work matters.
- [ ] Non-representative data is not described as polling.
- [ ] Safety and trust are part of the product definition.
- [ ] Deferred scope is visible rather than silently omitted.

## Common Pitfalls

1. **Starting with UI features.** Fix: model identity, data flows, access boundaries, consent, and core contracts first.
2. **One issue per paragraph.** Fix: group related paragraphs by a single product capability and split only at ownership or outcome boundaries.
3. **Mega-epic with no child plan.** Fix: define bounded epics and actionable children with acceptance criteria.
4. **Technical-only descriptions.** Fix: begin with user/business reason and outcome before implementation details.
5. **Implicit dependencies.** Fix: name prerequisite issue numbers and explain the dependency type.
6. **Duplicate issue scope.** Fix: compare titles, acceptance criteria, data touched, and out-of-scope sections before creating an issue.
7. **Compliance as a launch checklist footnote.** Fix: create first-class issues for consent, disclosure, audit, suppression, retention, and access control.
8. **Unbounded targeting or analytics.** Fix: specify permitted parameters, aggregation, suppression, and prohibited inference.
9. **Creating issues before inspecting GitHub.** Fix: list current issues, labels, and milestones first; resume safely after partial failures.
10. **Reporting creation without verification.** Fix: read back every returned issue/milestone URL and confirm its body, labels, and milestone.
11. **Using `Closes` for partial work.** Fix: use `Refs` until the issue's full acceptance criteria are complete.
12. **Treating assumptions as requirements.** Fix: label assumptions and create a decision issue when they affect architecture, legal exposure, pricing, or scope.

## Deliverable Format

When reporting the completed TPM work, summarize:

- Repository and current issue state inspected
- Milestones created or updated
- Parent epics and links
- Child issue count and links to the first implementation sequence
- Labels added or reused
- Dependency and launch risks
- Open decisions requiring product/legal/architecture input
- Verification performed and any limitations

Never fabricate issue numbers, URLs, counts, test results, or legal conclusions. If an external operation failed, report the exact blocker and the verified partial state.

## One-Shot Recipe: Specification to GitHub

1. Read the complete specification.
2. Inspect repository issues, labels, milestones, templates, and branch conventions.
3. Build the requirement matrix and identify P0/P1/P2.
4. Draft epic boundaries and a dependency graph.
5. Review for duplicated scope and missing controls.
6. Create labels and milestones.
7. Create epics, then children, then parent checklists.
8. Read back all artifacts and verify assignments.
9. Report the first unblocked implementation sequence and unresolved decisions.

The job is complete only when the backlog is executable, traceable to the specification, and verified in GitHub.

## Verification Checklist

- [ ] Repository state inspected before mutation.
- [ ] Specification normalized into capabilities, outcomes, priorities, actors, data, safeguards, and dependencies.
- [ ] Milestones represent coherent delivery increments with exit criteria.
- [ ] Epics have why/outcome/scope/non-scope/exit criteria.
- [ ] Child issues have actionable titles, acceptance criteria, dependencies, non-scope, and PR requirements.
- [ ] No duplicate issue ownership remains.
- [ ] Labels are minimal, consistent, and applied.
- [ ] High-risk controls precede dependent features.
- [ ] PR linking convention is documented.
- [ ] GitHub artifacts were read back and verified.
- [ ] Final report contains verified links and explicitly states open decisions and limitations.
