# My I-Team

My I-Team is an [OpenCode](https://opencode.ai)-based multi-agent setup (a lightweight scaffold) that acts as a virtual IT team. Its purpose is to help plan, implement, review, and document software delivery work across many kinds of projects.

## What this system can build

This system is designed as a **general-purpose IT delivery team**, not limited to one domain. It can be used to coordinate work such as:

- Web applications
- Mobile applications
- Data pipelines and data processing jobs
- REST APIs and backend services
- Other software delivery tasks (tooling, integrations, automation, and documentation updates)

Work is intended to follow a **specification-driven workflow**: features are defined in specs, implemented against those specs, reviewed, and then documented.

## How it works

The `feature-orchestrator` coordinates specialized subagents through a simple delivery flow:

1. **Plan / specify** — `@analyst` clarifies the request and creates/updates the feature spec.
2. **Implement** — `@developer` implements the feature according to the spec and runs relevant checks.
3. **Review** — `@reviewer` reviews correctness, quality, security, maintainability, and tests, then reports findings.
4. **Testing handoff** — the maintainer (human) validates the feature in the real environment.
5. **Documentation** — `@docs` updates project documentation to match what was delivered.

```text
Feature request
      |
      v
@analyst (spec) -> @developer (implementation) -> @reviewer (review)
                                                        |
                                                        v
                                            Maintainer testing handoff
                                                        |
                                                        v
                                              @docs (documentation)
                     (coordinated by feature-orchestrator)
```

## Agent roles

All agent definitions live in `.opencode/agent/`.

| Agent | Role | Key responsibilities / boundaries | Typical outputs |
| --- | --- | --- | --- |
| `feature-orchestrator` (`.opencode/agent/feature-orchestrator.md`) | Primary coordinator / technical lead | Gathers feature context, delegates work, routes review findings, tracks blockers, and reports status. Does not edit files or run implementation/test commands directly (limited read-only git checks only). | Delegation instructions, status updates, testing handoff summary. |
| `analyst` (`.opencode/agent/analyst.md`) | Specification owner | Analyzes requests and turns them into actionable specs. May edit/write only under `specs/`; no shell/subagent actions. Asks for clarification when requirements are ambiguous. | Feature spec folder/file under `specs/`, `specs/INDEX.md` updates. |
| `developer` (`.opencode/agent/developer.md`) | Implementer | Implements approved specs, adds/updates tests, runs relevant validation, and handles git/PR steps when feasible. Must not modify `specs/`. | Code/config changes, tests/check results, commits/PR preparation, implementation report. |
| `reviewer` (`.opencode/agent/reviewer.md`) | Read-only reviewer | Reviews correctness, quality, security, maintainability, docs impact, and test coverage. Can run checks but cannot edit files; reports findings back to orchestrator. | Actionable review findings with severity/impact and owner (`@developer` or `@docs`). |
| `docs` (`.opencode/agent/docs.md`) | Documentation maintainer | Updates project docs (`README.md`, `docs/**`, `notebooks/README.md` as applicable) to reflect delivered behavior. Must not modify `specs/`. | Documentation updates and a summary of gaps/dependencies. |

> Note: Some agent prompt text still contains ETL/data-engineering wording from early project setup. The intended project direction is broader: a general-purpose IT team for software solutions.

## Repository structure

Current repository layout (top-level):

```text
.
├── README.md
└── .opencode/
    └── agent/
        ├── analyst.md
        ├── developer.md
        ├── docs.md
        ├── feature-orchestrator.md
        └── reviewer.md
```

Additional paths used by the workflow (created when needed):

- `specs/` — feature specification artifacts created/maintained by `@analyst` (for example `specs/0001_feature-name/` and `specs/INDEX.md`).
- `docs/` — project documentation (when applicable).
- `notebooks/` — demo/proof notebooks (when applicable).

## Getting started (OpenCode)

This repository is an agent scaffold; there is no application runtime to install yet. To use it:

1. Open this repository in OpenCode.
2. Start with the `feature-orchestrator` (primary agent) and describe the feature you want.
3. Include the key details in your request:
   - **What do you want to do?** (brief feature description)
   - **Business rules** (behavior constraints/conditions)
   - **Technical stack** (technologies to use)
   - **Expected outcome** (what you want delivered)
4. Let the orchestrator delegate to `@analyst`, `@developer`, `@reviewer`, and `@docs` as needed.
5. Treat the spec under `specs/` as the source of truth for implementation and review.

Use the agent/workflow capabilities provided by your OpenCode environment. This README intentionally avoids speculative CLI commands or environment-specific setup steps.

## Working conventions

- **Specification layout:** `specs/<4-digit-id>_<feature_name>/` containing `<4-digit-id>_<feature_name>.md`, plus `specs/INDEX.md`.
- **Spec ownership:** `@analyst` creates/updates specs; other agents should not modify `specs/`.
- **Commits:** use semantic commit messages (for example `feat: ...`, `fix: ...`, `docs: ...`).
- **Branches:** use feature branches for deliverables (common convention: `feat/<name>`).
- **Pull requests:** the developer may prepare/create a PR when tooling/auth allows, but **PRs are merged by the human maintainer**.
- **Review/testing flow:** implementation is reviewed before handoff; final validation is performed by the maintainer.

## Extending the system

To adapt My I-Team for a specific project type or team workflow:

- Edit the agent prompts in `.opencode/agent/` to refine responsibilities, boundaries, and conventions.
- Keep the orchestrator as the coordination point and preserve clear ownership (specs vs. implementation vs. docs).
- Add project-specific instructions (stack standards, test commands, repo layout, PR target branch) once they are known for the target codebase.
- Add specs under `specs/` as features are defined, so future work has a stable source of truth.

## Notes / limitations

- This is currently a minimal scaffold (agent prompts + repository metadata), not a full application codebase.
- Some workflow steps depend on local tooling, git remote access, and authentication (for example pushing branches or creating PRs).
- Agent prompts and conventions may evolve as the project matures.
- If a requested step is blocked by environment or permissions, the responsible agent should report the blocker and provide the manual next steps.
