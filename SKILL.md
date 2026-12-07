---
name: plan-keeper
description: Maintain a local technical plan with approval, progress, and session recovery. Use for implementation planning, backfilling implemented work, coordinating repositories, or preparing release instructions.
---

# Plan Keeper

Keep one canonical `.ai/plans/<task-id>.md` per task in a designated main Git working tree. Run the helper from that tree, even when implementing in another repository. Resolve skill assets and scripts relative to this skill's directory.

## Open the task

- Use the supplied or previously established plan path or task ID. Otherwise check likely plans and match their objective and scope. Ask if several could match.
- For a new task, choose a stable issue ID or date-and-slug and run `python3 <skill-dir>/scripts/plan_keeper.py init <task-id>`. For an existing task, run `check <task-id>` with the same script. Stop on failure; inspect an existing plan instead of overwriting it.
- On recovery, read the parent first, then relevant linked records. Compare their repository paths, branches, commits, and progress with the actual working trees. Reconcile discrepancies before continuing. If the original working tree is unavailable, ask for it or the original plan.

## Write only what the task needs

- Use the [plan template](assets/implementation-plan.md) in UTF-8 Markdown and the user's language. State the goal, current behavior with code or test evidence, changes grouped by file or module, and checks with observable expectations. Mark assumptions.
- For each core behavior change, include a short before/after diff or code example under its real file and symbol. Show the decisive branch, mapping, call, or contract; omit unchanged boilerplate. Distinguish proposed code from implemented code. For implemented work, prefer excerpts from the actual source or diff with file and symbol references. If only a narrative is available, mark any illustrative snippet as unverified and avoid presenting its symbols as existing code. Add Mermaid flowcharts for branches or sequence diagrams for interactions only when they clarify the design. Record material trade-offs and specific risks.
- Remove empty sections, placeholders, generic advice, and repeated facts from every generated file. Link to details maintained elsewhere. Keep approvals, evidence, and blockers; a blocker should identify the missing fact, affected step, and who can resolve it if known.
- Keep the body as the current effective design, updating its change descriptions and examples in place. Keep superseded approvals and material decisions as brief revision records with references; avoid accumulating full v1/v2 histories, chat narration, and intermediate test reports. Reconcile stale progress statements with the latest known state. Give an unapproved follow-up a clearly separate pending scope and status so it cannot appear covered by a completed task.
- Preserve the canonical path and prior decision history. When backfilling implemented code, separate implemented behavior, verified evidence, and remaining work. Attribute carried-over test results to the original record and state whether they were rerun. Tie delivery status to specific commits or PRs; mark missing mappings as unknown. Record-only backfills need no retroactive approval.

## Approve and track implementation

- Present the plan path and revision for explicit user approval before implementation. Record approval with its revision and a chat reference or dated summary. Existing authorization in the conversation counts when it clearly covers that revision and scope. Keep `DRAFT` while waiting; read-only investigation may continue.
- A material change in scope, approach, or risk increments the revision and sets `REPLANNING`. Obtain approval for the revision before implementing the changed work. Preserve prior approvals. Repository and action-specific permission requirements still apply.
- Set `APPROVED`, then `IN_PROGRESS` as work starts. Update meaningful progress, decisions, affected files, and next action. Use `BLOCKED` for a blocker and `VERIFYING` during checks. Progress-only updates keep the revision.
- Record final verification once per affected scope, linking detailed reports when available. Include the decisive scenarios, outcome, gaps, and delivery references; retain an earlier failure only if it explains a remaining blocker or design decision. Set `COMPLETED` when the approved delivery scope is met, including release evidence if release is in scope. Keep the plan for follow-ups.

## Work within each project

- Read applicable AGENTS.md, PROJECT.md, and relevant code and tests. Reuse existing APIs, error handling, configuration, dependencies, and logging conventions, including levels, fields, and trace propagation. Add useful diagnostics for new failures without exposing sensitive values.
- Keep cohesive logic together. Extract functions for meaningful reuse or a clear responsibility; avoid wrappers and fragmentation that only shorten functions.
- For multiple repositories, record each root, branch/commit baseline, change boundary, and shared contract in the parent. Isolate changes, checks, and commits by repository and preserve unrelated work.
- Create `.ai/plans/<task-id>/<module-slug>.md` from the [module template](assets/module-record.md) only for details needing separate review or tracking. Link it from the parent. Keep local details there and update the parent when shared scope, acceptance, or task-level blockers change. Reserve `release-runbook.md` for release preparation.

## Verify the changed behavior

- For each task, derive relevant normal, boundary, and failure cases from the changed behavior and record each case's expected result and verification method. Consider empty or invalid input, limits, cancellation, retries, ordering, partial failure, and compatibility only where affected; confirm uncertain expectations from code or requirements.
- Start with narrow existing checks. Prefer unit tests for deterministic logic, Docker or Compose for real protocols, startup, dependency failure and recovery, and target-environment checks for actual configuration, permissions, and networking. Use race or concurrency checks when shared state changes. Choose the smallest method that demonstrates the behavior.
- For container checks, reuse project setup and representative versions; exercise the normal entry point with isolated test data and test endpoints.
- Check readiness, assert expected results, and cover relevant failures. Record commands, versions, scenarios, outcomes, and simulation limits. For any unverified case, record the reason and remaining impact; distinguish simulated results from target-environment evidence. Add container files only when needed and clean up only task-created resources under applicable permission rules.

## Prepare release files when needed

- During development, record only release constraints that affect implementation, such as version compatibility, config defaults, and required diagnostics. After development and testing, create and link `.ai/plans/<task-id>/release-runbook.md` from the [runbook template](assets/release-runbook.md) when entering release preparation. Preserve existing files and resolve naming collisions.
- Record actual versions, dependency-ordered operations, gates, rollback actions, and recovery checks. Separate SDK publication from consumer deployment. Provide actual log sources and queries with expected evidence and next diagnostic steps. Validate queries with sanitized success and controlled failure samples when available; mark missing release prerequisites as blockers.
- For configuration changes, add `config/<project>.<environment>.yaml` beside the runbook. Use actual supported keys and value types, changed settings only, and secret references. Follow the [YAML example](assets/release-config.example.yaml) for useful comments about defaults, units, activation, or rollback. Link it from the applying step and describe how to verify activation.

## Protect local records

- Before reading or writing a plan, run the helper's `check <task-id>` (or `init` for creation). For companions, also reject symlinks along the path and verify `git check-ignore -q -- <companion-path>` from the main working tree. Keep all companions under `.ai/plans/<task-id>/`. Stop on failed checks.
- Before staging or publication, repeat these checks, stage project files by path, and inspect the index in each affected repository. Never force-add or publish plans. If a plan is tracked or staged, stop and report it; ignore rules cannot erase history.
