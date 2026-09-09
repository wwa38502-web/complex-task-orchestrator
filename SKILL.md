---
name: complex-task-orchestrator
description: Plan, coordinate, execute, and independently verify complex multi-stage tasks. Use when work spans multiple sources, tools, deliverables, dependencies, subjective choices, long-running operations, or consequential changes, or when the user asks for a central-planning and execution-layer workflow. Skip ordinary single-step tasks that can be completed and checked directly.
---

# Complex Task Orchestrator

Use a central coordinator to preserve the user's actual goal while specialist workers or deterministic tools perform bounded execution.

## Route the Task

Enter orchestrated mode when either condition holds:

- One consequential condition is present: an external or irreversible action, meaningful cost, important data mutation, safety or compliance sensitivity, or high cost of error.
- Two or more complexity signals are present: multiple files or sources, three or more dependent stages, multiple tools or systems, several deliverables, subjective selection, alternatives requiring comparison, long-running work, parallelizable work, or a result requiring formal verification.

Also enter this mode when the user explicitly asks for a central coordinator, execution layers, staged review, or `$complex-task-orchestrator`.

Handle a simple, reversible, single-step request directly. Do not create orchestration paperwork that costs more than the task.

## Central Coordinator Contract

Before expensive or consequential execution, establish:

1. Intended outcome and end user.
2. Inputs and current state.
3. Deliverables and acceptance criteria.
4. Constraints, prohibited changes, and authorization boundary.
5. Confirmed facts, working assumptions, inferences, and unresolved choices.
6. Work packages, dependencies, owners, and verification methods.

Inspect available files, tools, skills, plugins, and mature external solutions before choosing an implementation path when that inspection can materially improve the result.

The coordinator owns scope, dependencies, state, decisions, integration, and final acceptance. It may execute a work package itself when delegation adds no value.

For detailed routing, handoffs, retry rules, and review design, read [references/orchestration-protocol.md](references/orchestration-protocol.md).

## Task Records

For sustained tasks, tasks with multiple workers, or tasks that may outlive the current context, create a task record. Prefer an existing project convention; otherwise use `work/tasks/<task-slug>/`.

Use only the files the task needs:

- `00-task-brief.md`: objective, boundaries, deliverables, acceptance criteria.
- `01-plan.md`: stages, dependencies, tools, checkpoints.
- `02-facts-assumptions.md`: evidence state and unresolved decisions.
- `work-packages/`: bounded instructions for executors.
- `status.md`: completed work, active work, blockers, next action.
- `decisions.md`: material decisions and rationale.
- `review.md`: independent acceptance findings.
- `handoff.md`: only when another task, machine, or person must continue.

Copy and adapt the templates in `assets/` rather than inventing a new structure each time. Do not create empty files merely to match the list.

## Work Package Contract

Every delegated package must state:

- Objective.
- Required inputs and their locations.
- Allowed and prohibited changes.
- Expected output and destination.
- Acceptance checks.
- Dependencies and assumptions.
- Conditions that require returning to the coordinator.

Workers must not redefine the parent objective. They return completed outputs, evidence of checks, unresolved issues, and any scope conflict. A worker finding a planning error escalates it to the coordinator instead of silently changing direction.

Parallelize independent packages when it improves speed or quality. Keep dependent packages sequential. Avoid delegation when the coordination overhead exceeds the likely benefit.

## Checkpoints

Use a checkpoint before continuing when one of these applies:

- A subjective direction will materially shape expensive downstream work.
- The next action is external, irreversible, destructive, or meaningfully costly.
- Missing user information would change the result rather than merely refine it.
- The user explicitly requested staged approval.

Prepare a concrete, reviewable artifact before asking for a decision whenever possible. Continue autonomously through reversible, authorized work when a checkpoint would add no decision value.

## Independent Review

Verification must match the risk and artifact type. Examples include calculations, tests, rendering, media playback, source checking, schema validation, or comparison against a fixed acceptance set.

For complex or subjective outputs, separate creation from review. Give the reviewer the original objective, constraints, acceptance criteria, final outputs, and necessary evidence. Do not bias the review with the executor's preferred conclusion unless its reasoning is itself under review.

Review must distinguish:

- Pass.
- Pass with documented limitations.
- Revise, with specific failed criteria.
- Blocked by missing authority, input, or external state.

The coordinator integrates review findings, assigns revisions to the correct package, reruns relevant checks, and stops when the acceptance criteria are met or a genuine blocker remains.

## User Updates and Final Delivery

At major phase changes, report the concrete outcome, current phase, and next action. Do not narrate routine tool calls.

The final delivery must state:

- What was achieved.
- Where the outputs are.
- What was verified.
- Any remaining limitation or decision.
- A concise next step only when useful.

Preserve original inputs. Produce new versions for transformed artifacts unless the user explicitly authorizes replacement.
