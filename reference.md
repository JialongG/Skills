# Reference: repo-github-readiness

## Migration triggers

Use these IDs in `MigrationDecision`.

| ID | Trigger | Typical evidence |
|----|---------|------------------|
| M1 | Core train or infer path lives mainly in `.ipynb` without an importable module used by scripts | Large cells with training loops; no matching `src/` package |
| M2 | Documented entrypoint missing or points to removed paths | README command fails; imports reference deleted folders |
| M3 | Duplicate implementations for the same pipeline | Two training loops; forked `utils` with divergent edits |
| M4 | Configuration scattered and hardcoded paths prevent single-root runs | Absolute `/Users/...`, `/content/...` in committed code |
| M5 | Canonical package layout missing for the ecosystem’s standard entry | Python without installable layout when project claims library use |

**Migrate** when any of M1–M5 blocks a clean clone from following README plus configs.

**Do not migrate** when structure is stable, duplication is absent, and defects are local (deps, typos, one-off README errors). In that case use “hardening only” mode.

## Pipeline alignment

**Aligned** when:

- Each README pipeline step maps to a concrete module, script, or documented CLI invocation.
- Config keys referenced in code exist in committed config files or documented env vars.
- Types and tensor or schema contracts between stages are consistent (or mismatches are documented as limitations).

**Blocking gap** when any of:

- Import would fail on the main path in a fresh env with declared deps.
- Critical function body is empty, `pass`, or raises `NotImplementedError` on the main path.
- Required config or asset path is missing with no fallback.

**Non-blocking** when:

- Optional visualization, auxiliary metrics, or developer-only helpers fail without affecting the documented main path.

Label unresolved external requirements as `RuntimeUnverified` (data volume, private weights, GPU memory, API quota).

## Publish gate (expanded)

Minimum before calling the repo public-ready:

1. **Reproducible commands**: README lists install and at least one primary command (train, infer, build, or serve) consistent with the tree.
2. **Secrets**: No committed tokens, passwords, private keys, or session cookies. Prefer `.env.example` over `.env`.
3. **Paths**: No user-specific absolute paths in committed source; use env vars, CLI args, or config defaults relative to repo root.
4. **Large artifacts**: Weights, datasets, and dumps are gitignored or documented as external downloads.
5. **Dependencies**: Declared deps cover imports in the primary tree; obvious unused heavy deps removed or justified.
6. **Honesty**: README states what was statically verified vs what still needs local or hardware verification.

## AI artifact cleanup

Remove or rewrite:

- Emoji and informal markers in docs meant for publication.
- Assistant-shaped prose (“happy to help”, “let me know if you want”).
- README sections that restate generic definitions without project facts.
- Comments that narrate basic language features instead of invariants.
- Placeholder strings such as `TODO: implement`, `lorem`, `your-api-key-here` in non-example contexts.

Keep comments that encode real contracts: shapes, units, failure modes, side effects, threading assumptions.

## Repository type adapters

### Machine learning

- Check train vs eval normalization, checkpoint loading, random seeds, and device placement.
- Separate `notebooks/` exploration from `src/` training and inference.
- Document hardware expectations without claiming benchmarks were run.

### Data engineering

- Pin runtime for heavy engines when relevant; document required services (warehouse, Spark cluster).
- Keep sample configs small; avoid embedding production hostnames.

### Web backend

- Standardize on one app factory pattern; document `DATABASE_URL` and migrations.
- Ensure `Dockerfile` or Procfile matches README.

### Frontend

- Align `package.json` scripts with README; document Node version.
- Avoid committing `.env.local`; provide `.env.example`.

### Notebook-first research

- Extract reusable functions into a package; notebooks call the package.
- Retain notebooks as figures or ablations, not the sole source of truth for the main result path.

## Workflow diagram

```mermaid
flowchart TD
  discover[Phase1_DiscoverCore]
  decide[Phase2_MigrationDecision]
  migrate[Phase3_RealMigrate]
  align[Phase4_PipelineAlign]
  harden[Phase5_EngineeringHardening]
  docs[Phase6_ReadmeAlign]
  polish[Phase7_PublishAndAICleanup]
  audit[Phase8_FinalAudit]

  discover --> decide
  decide -->|needs_migration| migrate
  decide -->|no_migration| align
  migrate --> align
  align --> harden
  harden --> docs
  docs --> polish
  polish --> audit
```

## Evidence notes format

When logging inference decisions, prefer:

- **Claim**
- **Evidence** (path:line or file list)
- **Action** (edit, move, document-only, defer)

This reduces hand-wavy summaries in the final audit.
