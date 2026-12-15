# 0001 - Agent Prompt/Permission Curation

## Summary
Curate the OpenCode agent definition files under `.opencode/agent/` to make prompt wording and permission patterns consistent with OpenCode V2 semantics and current project reality. This is a focused consistency/cleanup feature (Feature B) following Feature A (`764a7dd`, analyst specs permission-order fix).

## Goals
- Normalize permission patterns to be deterministic under OpenCode V2 **last-matching-rule-wins** semantics.
- Remove redundant/undocumented `write` permission rules where `edit` already covers edit/write/patch.
- Align agent wording with a **general-purpose IT/software delivery** project (and "general-purpose software developer" for the developer role), removing stale ETL-specific framing.
- Align branch/workflow wording to `develop` (renamed from `development`).
- Keep agent scopes and behavior unchanged except for the intended clarity/normalization.

## Non-goals
- No reviewer shell hardening and no reviewer behavior changes (shell access remains allowed as-is).
- No new agents, no agent renames, no workflow redesign.
- No changes to orchestration flow beyond wording/pattern cleanup.
- No implementation of product/runtime code outside agent prompt definitions (this feature's implementation will only touch agent/spec files as scoped).
- No undoing Feature A (`analyst.md` already fixed; do not regress its permission order).

## Context / Baseline
- Base branch: `develop` (renamed from `development`), prepared feature branch: `feat/agent-prompt-curation` from `origin/develop`.
- Feature A already merged into `develop`: `764a7dd fix: allow analyst to write specs (#3)`.
- Current `analyst.md` on base is correct (broad `edit *` deny, then `edit specs/**` allow). It is the reference pattern for last-match-wins.
- Known V2 semantics (project decision): last matching rule wins; broad rules should come before exceptions; `edit` covers edit/write/patch; separate `write` rules are redundant.

## Affected Files
- `.opencode/agent/developer.md` (wording + permission cleanup)
- `.opencode/agent/docs.md` (permission-pattern normalization + redundant rule cleanup)
- `.opencode/agent/feature-orchestrator.md` (wording + redundant rule cleanup)
- `.opencode/agent/reviewer.md` (light permission cleanup only; no shell/behavior change)

### Consistency note (no change)
- `.opencode/agent/analyst.md` remains unchanged. It already follows the correct V2 pattern and Feature A outcome.

## Requirements and Constraints
- **Scope constraint:** Only consistency/wording + permission-pattern cleanup.
- **Behavior constraint:** Preserve each agent's effective access scope.
- **Reviewer constraint:** Keep `shell * allow` and all review responsibilities unchanged; only remove redundant `write` deny.
- **Docs constraint:** Keep allowed edit paths exactly `README.md`, `docs/**`, `notebooks/README.md`; keep `specs/**` denied.
- **Developer constraint:** Preserve ability to edit project files and run shell commands; preserve deny for `specs/**`.
- **Orchestrator constraint:** Preserve read-only coordination role (no edit/shell except allowed read-only git commands) and same subagent delegation set.
- **Branch/workflow constraint:** Use `develop` as integration branch; feature work on `feat/<name>` from `develop`; PR targets `develop`; maintainer merges.

## File-by-File Change Plan

### 1) `.opencode/agent/developer.md`
**Intent:** Keep implementation permissions/functionality, remove redundant `write` rules, and align wording to general-purpose software delivery + `develop`.

**Permission changes (exact intent):**
- Keep: `read/glob/grep * allow`, `edit * allow`, `shell * allow`, `subagent * deny`.
- Remove: `write * allow` and `write specs/** deny` (redundant with `edit`).
- Keep deny-before/after structure valid under last-match-wins by placing broad `edit * allow` before `edit specs/** deny` (same effective pattern as today, minus redundant write rules).

**Wording changes:**
- Description: "Implement features from specifications and project standards" (can remain) or equivalent general-purpose phrasing; avoid ETL-specific role text.
- Body line 1: replace "You are an ETL/data engineering developer..." with "You are a general-purpose software developer responsible for implementing features in this project based on approved specifications."
- Git/PR workflow: keep `develop` references (already correct) but ensure text is consistent and not stale/confusing; explicitly frame as "sync with latest `develop`" / "branch from `develop`" / "PR to `develop`".
- No workflow redesign; keep existing responsibilities (tests/checks, notebook proof when useful, PR prep, no merge).

### 2) `.opencode/agent/docs.md`
**Intent:** Make permission scope deterministic (explicit deny-then-allow), keep same allowed paths, remove redundant `write` rules.

**Permission changes (exact intent):**
- Add explicit `edit * deny` before specific file/path allows (normalizes pattern; avoids reliance on default-ask for unmatched paths).
- Keep allows for `README.md`, `docs/**`, `notebooks/README.md` via `edit` only.
- Keep `edit specs/** deny` as final edit rule (may be redundant given broad deny, but retained explicitly for clarity and safety).
- Remove all `write` rules.
- Keep `shell * deny`, `subagent * deny`.

**Wording changes:**
- Minimal/none required. Remove the accidental trailing implementation note at end of `docs.md` if present (stale prompt noise, not agent instructions).

### 3) `.opencode/agent/feature-orchestrator.md`
**Intent:** Keep coordination behavior/permissions, remove redundant `write` rule, align wording to general-purpose IT/software delivery.

**Permission changes (exact intent):**
- Keep subagent allowlist pattern (deny `subagent *`, then allow specific subagent allows).
- Keep read-only git shell allowlist after broad shell deny.
- Remove `write * deny` (redundant because `edit * deny` is present and edit covers write/patch; also orchestrator is non-editing by role). Keep `edit * deny`.
- Keep ordering valid under last-match-wins.

**Wording changes:**
- Body line 1: replace "You are the technical lead for this ETL/data engineering project..." with "You are the technical lead for this general-purpose IT and software delivery project..."
- Keep rest of workflow text unchanged.

### 4) `.opencode/agent/reviewer.md`
**Intent:** Light normalization only; no behavior/scope change.

**Permission changes (exact intent):**
- Remove redundant `write` deny.
- Keep `shell * allow` exactly as-is (no hardening).
- Keep `edit * deny` and `subagent * deny`.
- Keep read/glob/grep allows.

**Wording changes:**
- None.

## Proposed Final Permission Blocks

### `.opencode/agent/analyst.md` (NO CHANGE - reference only)
```yaml
permissions:
  - { action: "read", resource: "*", effect: "allow" }
  - { action: "glob", resource: "*", effect: "allow" }
  - { action: "grep", resource: "*", effect: "allow" }
  - { action: "edit", resource: "*", effect: "deny" }
  - { action: "edit", resource: "specs/**", effect: "allow" }
  - { action: "shell", resource: "*", effect: "deny" }
  - { action: "subagent", resource: "*", effect: "deny" }
```

### `.opencode/agent/developer.md` (proposed)
```yaml
permissions:
  - { action: "read", resource: "*", effect: "allow" }
  - { action: "glob", resource: "*", effect: "allow" }
  - { action: "grep", resource: "*", effect: "allow" }
  - { action: "edit", resource: "*", effect: "allow" }
  - { action: "edit", resource: "specs/**", effect: "deny" }
  - { action: "shell", resource: "*", effect: "allow" }
  - { action: "subagent", resource: "*", effect: "deny" }
```

### `.opencode/agent/docs.md` (proposed)
```yaml
permissions:
  - { action: "read", resource: "*", effect: "allow" }
  - { action: "glob", resource: "*", effect: "allow" }
  - { action: "grep", resource: "*", effect: "allow" }
  - { action: "edit", resource: "*", effect: "deny" }
  - { action: "edit", resource: "README.md", effect: "allow" }
  - { action: "edit", resource: "docs/**", effect: "allow" }
  - { action: "edit", resource: "notebooks/README.md", effect: "allow" }
  - { action: "edit", resource: "specs/**", effect: "deny" }
  - { action: "shell", resource: "*", effect: "deny" }
  - { action: "subagent", resource: "*", effect: "deny" }
```

### `.opencode/agent/feature-orchestrator.md` (proposed)
```yaml
permissions:
  - { action: "read", resource: "*", effect: "allow" }
  - { action: "glob", resource: "*", effect: "allow" }
  - { action: "grep", resource: "*", effect: "allow" }
  - { action: "subagent", resource: "*", effect: "deny" }
  - { action: "subagent", resource: "analyst", effect: "allow" }
  - { action: "subagent", resource: "developer", effect: "allow" }
  - { action: "subagent", resource: "reviewer", effect: "allow" }
  - { action: "subagent", resource: "docs", effect: "allow" }
  - { action: "edit", resource: "*", effect: "deny" }
  - { action: "shell", resource: "*", effect: "deny" }
  - { action: "shell", resource: "git status*", effect: "allow" }
  - { action: "shell", resource: "git branch*", effect: "allow" }
  - { action: "shell", resource: "git log*", effect: "allow" }
```

### `.opencode/agent/reviewer.md` (proposed)
```yaml
permissions:
  - { action: "read", resource: "*", effect: "allow" }
  - { action: "glob", resource: "*", effect: "allow" }
  - { action: "grep", resource: "*", effect: "allow" }
  - { action: "shell", resource: "*", effect: "allow" }
  - { action: "edit", resource: "*", effect: "deny" }
  - { action: "subagent", resource: "*", effect: "deny" }
```

## Proposed Wording Changes (exact)

### `developer.md`
- Replace:
  - `You are an ETL/data engineering developer responsible for implementing features in this project based on approved specifications.`
- With:
  - `You are a general-purpose software developer responsible for implementing features in this project based on approved specifications.`

### `feature-orchestrator.md`
- Replace:
  - `You are the technical lead for this ETL/data engineering project. Your role is to orchestrate subagents to deliver high-quality features within the permissions and boundaries defined above.`
- With:
  - `You are the technical lead for this general-purpose IT and software delivery project. Your role is to orchestrate subagents to deliver high-quality features within the permissions and boundaries defined above.`

### `docs.md` / `reviewer.md`
- No wording changes required (reviewer remains behavior-identical; docs body remains scope-identical). Remove only stale trailing note in `docs.md` if confirmed as accidental non-instruction text.

## Branch / Workflow / PR Notes
- Integration branch: `develop` (renamed from `development`; do not target `development`).
- Feature branch: `feat/agent-prompt-curation` (already prepared) based on `origin/develop`.
- PR target: `develop`.
- Maintainer merges the PR (no auto-merge by agents).

## Implementation Tasks / Steps
1. Confirm on `feat/agent-prompt-curation` based on `origin/develop` and that Feature A commit is present.
2. Update `.opencode/agent/developer.md`: apply proposed permission block and developer wording change.
3. Update `.opencode/agent/docs.md`: apply proposed permission block (add explicit broad deny, remove `write` rules, keep allows/specs deny). Remove stale trailing note if present.
4. Update `.opencode/agent/feature-orchestrator.md`: apply proposed permission block (remove redundant `write` deny) and wording change.
5. Update `.opencode/agent/reviewer.md`: remove redundant `write` deny only; keep shell allow and all other lines/behavior intact.
6. Validate rule ordering and scope.
7. Prepare PR to `develop` with summary, how-to-test, and explicit note that reviewer shell was intentionally not hardened.

## Validation Plan
- Verify last-match-wins rule ordering for each edited file (broad rule before exceptions; final matching rule yields intended effect).
- Verify scopes: developer can edit outside specs but not specs; docs only allowed doc paths; orchestrator read-only + limited git + allowed subagents; reviewer unchanged shell/read-only/no-subagent.
- Verify `analyst.md` unchanged.
- `git diff -- .opencode/agent/*.md specs/` shows only intended changes.

## Acceptance Criteria
- 4 agent files match proposed permission blocks/writing cleanup.
- No `write` permission rules remain in affected files.
- Developer wording uses "general-purpose software developer".
- Orchestrator wording uses "general-purpose IT and software delivery project".
- Docs uses explicit deny-then-allow pattern with same allowed paths.
- Reviewer shell unchanged.
- No scope expansion / no workflow redesign.

## Open questions
- None blocking.
