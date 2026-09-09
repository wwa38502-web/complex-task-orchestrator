# Orchestration Protocol

Read this reference when a task has multiple work packages, delegated workers, a long-running state, or nontrivial review requirements.

## 1. Build the Task Brief

Translate the request into an outcome rather than a list of premature actions.

Record:

- Objective and intended user.
- Current state and available inputs.
- Deliverables and destination.
- Acceptance criteria observable by the final user.
- Scope boundary and prohibited actions.
- Time, cost, device, format, and compatibility constraints.
- Authority already granted and actions requiring new authority.

Resolve ordinary ambiguity with reasonable assumptions. Ask the user only when the choice materially changes the output, risk, cost, or external effect.

## 2. Establish the Evidence State

Keep these categories distinct:

- Fact: verified from a current source, file, tool, or user statement.
- Assumption: necessary temporary premise that can be changed.
- Inference: conclusion drawn from facts, with reasoning stated.
- Unknown: information not yet established.
- Decision: choice made by the user or coordinator, with rationale.

Verify drift-prone information when practical. Do not present an assumption as a confirmed fact.

## 3. Design Work Packages

Decompose by outputs and acceptance boundaries, not by arbitrary activity.

A good package:

- Produces one coherent result.
- Has clear inputs and output ownership.
- Can be checked independently.
- Minimizes write overlap with other packages.
- Exposes dependencies rather than hiding them.

Common roles include research, source inspection, data preparation, content or design, implementation, transformation, integration, and review. Use only roles the task actually needs.

## 4. Choose Execution Topology

### Single coordinator execution

Use when work is tightly coupled, context is difficult to transfer, or delegation would add overhead.

### Parallel workers

Use when packages are independent, such as researching separate sources, inspecting disjoint asset groups, or generating competing proposals.

### Sequential specialists

Use when later work depends on an approved upstream artifact, such as research to strategy to production, or schema to implementation to migration.

### Competing proposals

Use when subjective direction matters. Ask two or more workers for genuinely different approaches, then have the coordinator compare them against the same criteria.

## 5. Issue Handoffs

A handoff contains:

- Parent objective.
- Package objective.
- Exact input paths or identifiers.
- Relevant context only.
- Constraints and authorization boundary.
- Expected output path and format.
- Acceptance checks.
- How to report uncertainty or failure.

Do not send the entire conversation when a concise task package is sufficient. Do not omit a material prior decision.

## 6. Maintain State

Update state after a meaningful change, not after every tool call.

Track:

- Completed packages and output locations.
- Active packages and owners.
- Pending dependencies.
- Decisions made.
- Failed attempts and what changed before retrying.
- Current blocker, if any.
- Next concrete action.

For a long-running task, ensure another model or machine can resume from the files without reconstructing the conversation.

## 7. Retry and Escalation Rules

Before retrying, identify a plausible cause and change at least one relevant condition. Do not repeat an identical failing action indefinitely.

Escalate to the coordinator when:

- Inputs conflict.
- A requested output cannot meet the acceptance criteria.
- A worker would need broader permission.
- An upstream decision is invalidated.
- The same blocking condition persists after reasonable alternatives.

The coordinator decides whether to revise the plan, narrow the deliverable, obtain new input, or stop as blocked.

## 8. Review Design

Select checks based on the output:

- Data: formula recalculation, totals, schema, samples, outliers.
- Code: focused tests, static checks, runtime behavior, diff review.
- Documents: content completeness, rendering, pagination, fonts.
- Media: full playback, timing, frame safety, audio levels, export properties.
- Research: source quality, claim support, date sensitivity, uncertainty.
- Operational change: before-and-after state, reversibility, affected targets.

For high-stakes or subjective work, use a reviewer with fresh context. Give it the acceptance criteria and outputs, and ask it to identify failures rather than merely endorse the result.

## 9. Completion Rule

Complete only when:

- Required deliverables exist in the promised locations.
- Acceptance checks pass or documented limitations are accepted.
- No required package remains unfinished.
- The final result is usable by the intended end user.

Do not call a task complete because the plan was written, a tool finished, or time was spent.

