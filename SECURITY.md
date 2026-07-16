# Security Policy

## Reporting a vulnerability

Please do not open a public issue for a security-sensitive report. Contact the repository owner privately through GitHub with:

- the affected skill and version or commit;
- a concise description of the concern;
- safe reproduction context that does not include secrets or harmful payloads;
- suggested remediation, if known.

Do not include credentials, tokens, private source code, or personal data in reports.

## Skill review expectations

All contributions should be reviewed as agent instructions. In particular, check for:

- requests to reveal or persist secrets;
- instructions to ignore higher-priority safety constraints;
- unrequested external publishing or communication;
- destructive filesystem or repository operations;
- hidden network, persistence, or installation behavior.
