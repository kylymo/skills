# Upgrade and migration review notes

## High-risk transition map

For each upgraded package or framework, record:

| Area | Old contract | New contract | Callers/config checked | Verification |
|---|---|---|---|---|
| Runtime/package manager |  |  |  |  |
| Framework/module |  |  |  |  |
| SDK/API |  |  |  |  |
| Build/bundler |  |  |  |  |
| Generated tooling |  |  |  |  |

Do not assume a semver bump is behavior-free. Check release notes or repository migration guidance when a public API or major version changes.

## Useful GitHub commands

```bash
# Metadata and checks
gh pr view 123 --repo OWNER/REPO --json title,body,baseRefName,headRefName,headRefOid,commits,changedFiles,additions,deletions,state,isDraft
gh pr checks 123 --repo OWNER/REPO

# Scope
gh pr diff 123 --repo OWNER/REPO --name-only
gh api repos/OWNER/REPO/pulls/123/files --paginate \
  --jq '.[] | [.filename,.status,.additions,.deletions,.changes] | @tsv'

# Commit organization
gh api repos/OWNER/REPO/compare/BASE...HEAD \
  --jq '.commits[] | [.sha[0:8],.commit.message] | @tsv'

# Verify a posted review or comment
gh api repos/OWNER/REPO/pulls/123/reviews --paginate
gh api repos/OWNER/REPO/issues/123/comments --paginate
```

For large patches, save the diff locally and inspect source groups separately. Never treat a failed local package installation as a repository finding without distinguishing environment/toolchain failure from application failure.

## Typical split

When a PR contains all of these, recommend a split or explicit commit groups:

1. package manifest, engine, package-manager, and lockfile changes;
2. required framework/SDK migration;
3. application behavior changes and bug fixes;
4. formatting, import ordering, comments, and unrelated cleanup.

The recommendation is strongest when the groups have different owners, verification commands, rollback strategies, or production risk.

## Checks to mention in the final review

Report the checks that actually ran and their commit association. A successful deployment demonstrates that a deployment path completed; it does not prove all user flows, runtime discovery, external API error paths, or edge-case state transitions.
