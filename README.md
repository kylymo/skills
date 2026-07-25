# Skills

A reusable collection of agent skills.

This repository contains portable `SKILL.md` packages for agents that support the [Agent Skills](https://agentskills.io/) format. Each skill is self-contained, documented, and organized for reuse across projects and agent runtimes.

## Repository layout

```text
skills/
├── improve/
│   ├── SKILL.md
│   └── references/
│       ├── audit-playbook.md
│       └── plan-template.md
├── pr-review-scope-and-severity/
│   ├── SKILL.md
│   └── references/
│       ├── finding-template.md
│       ├── review-checklist.md
│       └── upgrade-pr-review.md
└── technical-project-manager/
    └── SKILL.md
```

## Available skills

| Skill | Purpose |
|---|---|
| [`improve`](skills/improve/SKILL.md) | Read-only senior codebase audits and self-contained implementation plans |
| [`pr-review-scope-and-severity`](skills/pr-review-scope-and-severity/SKILL.md) | Classify mixed-scope PR risk, generated churn, review severity, and simplification opportunities |
| [`technical-project-manager`](skills/technical-project-manager/SKILL.md) | Turn product specifications into verified GitHub milestones, epics, issues, dependencies, labels, and PR governance |

## Installing a skill

### Hermes Agent

Install directly from a raw `SKILL.md` URL:

```bash
hermes skills install \
  https://raw.githubusercontent.com/kylymo/skills/main/skills/improve/SKILL.md
```

Then verify it:

```bash
hermes skills list
```

### Generic Agent Skills tooling

From the repository root, install or copy the desired skill directory according to your agent runtime's skill-management workflow. The skill package includes its references and should be kept together.

## Skill design principles

- Keep each skill self-contained and portable.
- Use precise frontmatter with a stable skill name and description.
- Prefer evidence-based workflows over vague advice.
- Keep safety boundaries explicit.
- Never include secrets, private data, or credentials.
- Document verification steps and known limitations.

## Contributing

1. Create a directory under `skills/<skill-name>/`.
2. Add a `SKILL.md` with YAML frontmatter containing `name` and `description`.
3. Keep supporting material under `references/`, `templates/`, `scripts/`, or `assets/` inside that skill directory.
4. Test installation and inspect the skill with your target agent runtime.
5. Update this README with the new skill.
6. Open a pull request with a clear description and safety considerations.

## License

Individual skills retain their stated licenses. Unless a skill says otherwise, repository documentation is provided under the MIT License.

## Security

Treat skills as executable instructions for an agent. Review changes carefully before installing third-party skills. Do not add instructions that request secrets, bypass safety controls, mutate unrelated repositories, or publish externally without explicit user authorization.

See [`SECURITY.md`](SECURITY.md) for reporting guidance.
