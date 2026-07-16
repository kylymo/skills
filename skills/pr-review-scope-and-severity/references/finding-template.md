# Finding template

Use one block per finding. Keep the wording self-contained.

```markdown
### [Blocking | Minor correctness | Simplification]

**`path/to/file.ts:123` — short title**

**Evidence:** Describe the changed code and the relevant surrounding context.

**Impact:** Explain the concrete failure mode, maintenance cost, or review risk.

**Confidence:** HIGH / MEDIUM / LOW. State what was verified and what remains uncertain.

**Suggested action:** Give the smallest safe fix or the exact split/removal recommendation.
```

## Severity examples

### Blocking

> **`nuxt.config.ts:158` — Pinia scans a directory that does not contain the stores.** The repository stores are under `app/stores`, but the new `storesDirs` value targets root-level `stores`. This can break auto-import discovery at runtime. Restore the repository's actual store glob and run the typecheck/build.

### Minor correctness

> **`useInfiniteQuery.ts:73` — empty Apollo data leaves `hasMoreData` true.** The early return skips the state update, so infinite-scroll consumers can continue to advertise more data after an unusable response. Set the exhausted state explicitly or route the response through the error state.

### Simplification

> **Import-only edits across several files — isolate unrelated formatting noise.** These changes do not appear required by the migration and obscure the behavioral diff. Remove them or move them to a separate formatting commit.

Avoid words such as “possibly broken” without evidence. If confidence is low, describe the missing verification instead of presenting a hypothesis as a defect.
