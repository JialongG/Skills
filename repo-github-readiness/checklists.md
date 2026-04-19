# Phase checklists

## Phase 1 — Discover and infer

- [ ] Enumerate executable entrypoints across the stack the repo actually uses.
- [ ] List configuration files and environment variables read by code (grep for `os.environ`, `getenv`, config loaders).
- [ ] Classify each notebook: exploratory vs carries train/infer logic.
- [ ] Sketch data and control flow for the main pipeline with file citations.
- [ ] Note legacy or duplicate trees (`project/` vs `src/`, old package names).

## Phase 2 — Migration necessity

- [ ] Evaluate M1–M5 from [reference.md](reference.md#migration-triggers).
- [ ] Record migrate vs harden-only with explicit trigger IDs or “none”.
- [ ] If borderline, prefer smallest change that restores a single authoritative path.

## Phase 3 — Structural migration

- [ ] Apply moves; avoid leaving duplicate canonical implementations.
- [ ] Update all imports and string-based path references.
- [ ] Add or fix package markers only where the toolchain requires them.
- [ ] Point scripts and configs at new module locations.
- [ ] Move notebooks to `notebooks/` if they are not the library surface.

## Phase 4 — Pipeline alignment

- [ ] Search for `NotImplementedError`, empty critical bodies, and broken abstract overrides.
- [ ] Resolve blocking gaps with minimal implementations or by narrowing README claims.
- [ ] Tag external runtime dependencies as `RuntimeUnverified`.

## Phase 5 — Engineering quality

- [ ] Fix broken imports and circular dependencies on the main path.
- [ ] Align `requirements.txt`, `pyproject.toml`, `environment.yml`, or lockfiles with imports.
- [ ] Extend `.gitignore` for caches, checkpoints, datasets, local env files.
- [ ] Remove or archive generated logs and tmp outputs not meant for git.

## Phase 6 — README and docs alignment

- [ ] Document real install steps for the chosen tool (pip, poetry, npm, etc.).
- [ ] Document primary commands and expected inputs/outputs.
- [ ] State limitations and unverified items explicitly.

## Phase 7 — Publication and AI-artifact cleanup

- [ ] Scan for secrets and private URLs; rotate credentials if any were exposed (user action).
- [ ] Remove emoji and assistant-tone prose from user-facing docs.
- [ ] Replace placeholder sections with factual content or delete them.

## Phase 8 — Final audit

- [ ] Re-run structural searches for old paths and stale module names.
- [ ] Re-read README against the tree one last time.
- [ ] Complete [templates/audit-report.md](templates/audit-report.md).
