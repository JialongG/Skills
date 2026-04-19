---
name: repo-github-readiness
description: >
  Audits heterogeneous repositories, infers real core pipelines from code evidence,
  performs real structural migration when justified, aligns README with entrypoints
  and configs, fixes imports and engineering breakage, and prepares a GitHub-ready
  tree with explicit runtime-unverified assumptions. Use for repo cleanup, notebook
  to src migration, pipeline alignment, dependency and gitignore hygiene, or
  pre-publication hardening.
---

# Repository hardening for public GitHub

## When to use

- The tree mixes notebooks, ad-hoc scripts, and library code; ownership of the main path is unclear.
- README, configs, and runnable entrypoints disagree.
- There are broken imports, stale paths, missing dependencies, or placeholder core functions.
- The goal is a professional public repository: clear layout, honest docs, no secrets, minimal AI-style fluff.

## When not to use

- Legal or license compliance sign-off (only surface risks; user decides).
- Large-scale product redesign unrelated to correctness and publication hygiene.
- Operations the user must explicitly approve (force push, history rewrite, deletion of remote assets).

## Operating constraints

1. **Evidence before claims.** Treat README as a hypothesis; confirm against imports, scripts, configs, and call graphs.
2. **No fake verification.** If data, weights, GPUs, API keys, or paid services are required, label items `RuntimeUnverified` instead of claiming end-to-end success.
3. **Real migration only when triggered.** If structure is already coherent, prefer targeted fixes over moving files for appearance.
4. **No hollow scaffolding.** Do not add unused packages, empty modules, or duplicate “future” APIs without callers.

## Evidence-first core inference

Before editing, produce a short `CoreInference` block:

- **Primary artifacts**: list paths that define train/infer/serve (not folder names alone).
- **Data flow**: raw input to outputs, grounded in function calls and config keys.
- **Configuration sources**: files and env vars actually read by code.
- **Main vs secondary pipelines**: label experimental or legacy paths explicitly.

If README asserts a pipeline step with no implementation, record it under `PipelineGaps` before changing prose.

## Workflow (eight phases)

Each phase ends with the listed deliverable. Expand checklists in [checklists.md](checklists.md).

### Phase 1 — Discover and infer

Inventory entrypoints (`pyproject.toml` / `package.json` scripts, `Makefile`, `Dockerfile`, `scripts/`, CLIs), configs, notebooks, and the dominant source tree (`src/`, `lib/`, `app/`, etc.). Deliverable: **`CoreInference`**.

### Phase 2 — Migration necessity

Apply decision rules in [reference.md](reference.md#migration-triggers). Deliverable: **`MigrationDecision`** (migrate yes/no plus which triggers fired).

### Phase 3 — Structural migration (conditional)

If migrate: move code to the canonical tree, update imports and resource paths, centralize configs, demote notebooks to non-authoritative documentation. Deliverable: **`MigrationMap`** (old path to new path table).

### Phase 4 — Pipeline alignment

Close blocking gaps: `NotImplementedError`, empty bodies on critical paths, broken wiring, wrong normalization or IO contracts. Deliverable: **`PipelineGaps`** table with blocking vs deferred.

### Phase 5 — Engineering quality

Fix bugs, imports, paths, dependency declarations, `.gitignore`, duplicate or dead code, noisy logs. Deliverable: **`EngineeringFixes`** list grouped by category.

### Phase 6 — README and docs alignment

Rewrite README to match the repository: goals, pipelines, layout, install, run, config, limits, `RuntimeUnverified`. Deliverable: **`DocDelta`** (what changed and why).

### Phase 7 — Publication and AI-artifact cleanup

Scan for secrets, private absolute paths, tokens, internal URLs; apply rubric in [reference.md](reference.md#ai-artifact-cleanup). Deliverable: **`PublishGate`** (pass/fail with open items).

### Phase 8 — Final audit

Re-scan for stale paths, placeholders, and regressions. Deliverable: **`AuditReport`** using [templates/audit-report.md](templates/audit-report.md).

## Decision tables (summary)

| Condition | Action |
|-----------|--------|
| Core train/infer only in notebooks without importable modules | Migrate and modularize |
| README entry missing or wrong | Fix code or README; prefer fixing code if README is correct intent |
| Duplicate implementations with divergent behavior risk | Converge to one canonical path |
| No structural defect; only docs/deps | No migration; harden only |

Full trigger list: [reference.md](reference.md#migration-triggers).

## Repo-type adapters

Skim [reference.md](reference.md#repository-type-adapters) for ML, data engineering, web backends, frontends, and notebook-first research layouts.

## Final deliverables

1. Code and config changes applied in the workspace.
2. `AuditReport` filled from [templates/audit-report.md](templates/audit-report.md).
3. Explicit list of `RuntimeUnverified` items the user must run locally.

## Progressive disclosure

- [reference.md](reference.md) — migration logic, pipeline alignment, publish gate detail, adapters.
- [checklists.md](checklists.md) — per-phase checklists.
- [examples.md](examples.md) — concise good vs bad patterns.
- [templates/audit-report.md](templates/audit-report.md) — report skeleton.
- [templates/master-prompt-full.md](templates/master-prompt-full.md) — full master prompt for paste-in.

## Master prompt (compact)

Copy into the agent when starting a repo pass. For the long form, use [templates/master-prompt-full.md](templates/master-prompt-full.md).

```
You are executing the repo-github-readiness skill.

Rules:
- Infer the real core pipeline from code, configs, and entrypoints. README is secondary evidence.
- If structural triggers apply, perform REAL moves and fix imports, paths, configs, and README. No directory-only placeholders.
- Align README with actual behavior. No overstated “fully verified” claims without local runs.
- Mark anything that needs data, weights, GPU, keys, or external services as RuntimeUnverified.
- Remove AI-style fluff: emoji, assistant tone, empty template sections, placeholder marketing text.
- Delete or archive only with clear rationale.

Process:
1) Output CoreInference (entrypoints, configs, data flow, main vs secondary pipelines).
2) Output MigrationDecision with trigger IDs from reference.md.
3) If migrate: apply changes; output MigrationMap.
4) Output PipelineGaps; fix blocking items.
5) Output EngineeringFixes; fix deps, gitignore, imports, paths.
6) Output DocDelta; update README accordingly.
7) Output PublishGate; fix secrets and path leaks.
8) Re-scan; output AuditReport using templates/audit-report.md.

Stop when AuditReport is complete and remaining items are only RuntimeUnverified or user-owned decisions.
```
