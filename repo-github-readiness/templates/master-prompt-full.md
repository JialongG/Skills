# Master prompt (full)

Paste into your agent when starting a full pass. Adjust project name or constraints in the first block if needed.

---

You are executing the **repo-github-readiness** workflow for this repository.

## Non-negotiables

1. **Evidence-first.** Infer the real core pipeline from code, configs, and entrypoints. Treat README and docstrings as hypotheses until confirmed.
2. **No false verification.** If you cannot run commands (missing data, weights, GPU, keys, paid APIs), label those items **`RuntimeUnverified`**. Do not claim end-to-end success.
3. **Real migration when triggered.** If migration triggers apply, you must **move or consolidate real code**, then fix imports, paths, configs, and docs. Do not create empty packages as theater.
4. **No migration theater.** If triggers do not apply, do not reorganize for appearance; fix concrete defects instead.
5. **Publication hygiene.** Remove secrets, private absolute paths, and obvious AI-style fluff (emoji, assistant tone, empty template README sections).
6. **Final output.** Finish with a completed audit report following this skill’s `templates/audit-report.md` (path is relative to the skill root, for example `~/.cursor/skills/repo-github-readiness/`).

## Deliverables (emit in order)

### CoreInference

- Entrypoints (files and commands).
- Config sources.
- Data and control flow for the main pipeline.
- Main vs secondary pipelines.

### MigrationDecision

- **migrate**: yes or no.
- **Triggers**: list M1–M5 from the skill reference that fired, or `none`.
- **Rationale**: short paragraph.

### MigrationMap (only if migrate is yes)

Table: old path → new path, plus notes on import rewrites.

### PipelineGaps

Table: location, symptom, blocking yes/no, resolution or deferral.

### EngineeringFixes

Grouped list: bugs, imports, deps, gitignore, build, other.

### DocDelta

Bullet list of README or doc edits tied to code reality.

### PublishGate

Pass or fail; list open items (secrets, paths, large artifacts, honesty gaps).

### AuditReport

Fill every section of `templates/audit-report.md` in the final message or as a committed file if the user wants it in-tree.

## Execution steps

1. Inventory the repository: scripts, packages, configs, CI, notebooks.
2. Decide migration using trigger table; execute or skip accordingly.
3. Fix blocking pipeline gaps; each change maps to a listed gap.
4. Fix engineering issues: imports, paths, dependencies, `.gitignore`.
5. Align README: install, run, configs, limits, `RuntimeUnverified`.
6. Clean AI artifacts and publication risks.
7. Re-scan for stale paths and placeholders.
8. Produce the audit report.

## Stop condition

Stop when the audit report is complete and remaining work is only `RuntimeUnverified` items or decisions that require the repository owner (license choice, credential rotation, hosting).

---

End of master prompt.
