# repo-github-readiness

An [Agent Skill](https://cursor.com/docs/context/skills) for auditing heterogeneous repositories, inferring real pipelines from code evidence, aligning documentation with entrypoints, and preparing a tree that is honest and safe to publish on GitHub.

## When to use it

- Mixed notebooks, scripts, and library code with unclear “main” paths.
- README, configs, and runnable commands disagree.
- Broken imports, stale paths, missing dependencies, or hollow placeholders on critical paths.
- You want publication hygiene: structure, docs, `.gitignore`, and explicit `RuntimeUnverified` labels instead of overstated claims.

## When not to use it

- Situations that need legal or compliance sign-off (the skill only surfaces risks).
- Large product redesigns unrelated to correctness and publication readiness.
- Destructive git operations without explicit user approval.

## Repository layout

| Path | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Skill definition (YAML frontmatter + workflow, constraints, compact master prompt). |
| [reference.md](reference.md) | Migration triggers (M1–M5), pipeline alignment, publish gate, repo-type adapters. |
| [checklists.md](checklists.md) | Per-phase checklists aligned with the eight-phase workflow. |
| [examples.md](examples.md) | Short good vs bad patterns. |
| [templates/audit-report.md](templates/audit-report.md) | Skeleton for the final `AuditReport`. |
| [templates/master-prompt-full.md](templates/master-prompt-full.md) | Long-form master prompt for paste-in. |

## Install (Cursor)

1. Clone this repository (or download a release archive).
2. Copy the folder into your skills directory, for example:
   - **Cursor (user skills):** `~/.cursor/skills/` (create `skills` if needed), or a path you have configured for project skills.
   - **Other agents:** Some setups use `~/.agents/skills/`; use whatever path your client documents for skill roots.
3. Ensure the skill folder name and `SKILL.md` `name:` field stay consistent with how your client discovers skills (`repo-github-readiness` in the frontmatter of [SKILL.md](SKILL.md)).
4. In the agent, invoke the skill by description or by pasting the master prompt from [SKILL.md](SKILL.md) or [templates/master-prompt-full.md](templates/master-prompt-full.md).

Exact skill discovery rules depend on your Cursor version and settings; prefer the official Cursor documentation for skills if paths differ.

## Workflow summary

Eight phases, each with a named deliverable: `CoreInference` → `MigrationDecision` → optional `MigrationMap` → `PipelineGaps` → `EngineeringFixes` → `DocDelta` → `PublishGate` → `AuditReport`. Full detail is in [SKILL.md](SKILL.md) and [checklists.md](checklists.md).

## Principles

- **Evidence before claims:** Treat README as a hypothesis; confirm against code, configs, and entrypoints.
- **No fake verification:** Dependencies on data, weights, GPUs, keys, or paid APIs are labeled `RuntimeUnverified`.
- **Real migration only when justified:** Prefer targeted fixes when structure is already coherent.
- **No hollow scaffolding:** Avoid unused packages, empty modules, or duplicate “future” APIs without callers.

## License

See [LICENSE](LICENSE).

## Contributing

Issues and pull requests are welcome. Keep changes aligned with the skill’s operating constraints in [SKILL.md](SKILL.md) (evidence-first, minimal fluff, no overstated verification).
