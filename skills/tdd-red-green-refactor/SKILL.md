---
name: tdd-red-green-refactor
description: Apply Avi's local-only red-green-refactor TDD workflow for codebase tasks without autonomous branches, commits, pushes, pull requests, CI changes, or persistent evidence artifacts. Use when the user explicitly asks for TDD, red-green-refactor, test-first implementation, or when a high-risk codebase change would clearly benefit from failing tests before implementation. Especially useful for backend logic, auth, billing, sync, storage, permissions, migrations, data integrity, parsers, APIs, and regression-prone behavior.
---

# TDD Red-Green Refactor

Use this as Avi's constrained TDD harness: disciplined red-green-refactor, but local-only and subordinate to the active codebase workflow.

## Relationship To Project Workflow

When used in a codebase chat:

1. Follow the project's active agent/context workflow first.
2. Read the applicable AGENTS.md chain before editing.
3. Apply this skill only to the specific risky slice or behavior.

This skill does not replace project instructions, package-manager rules, validation rules, or direct user constraints.

## Hard Prohibitions

Never do these because of this skill:

- create a branch
- commit
- push
- open a pull request
- modify CI configuration
- add GitHub Actions workflows
- force a PR/evidence pipeline
- create persistent Playwright recordings/screenshots/traces unless the user explicitly asks
- install new tools just to satisfy this workflow unless the user approves or the project already expects them

Report evidence in chat from local test results instead.

## When To Use

Use this workflow when:

- the user asks for TDD, red-green-refactor, or test-first work
- behavior is regression-prone
- the change touches important data or permissions
- a small failing test can pin the intended behavior
- the project already has relevant tests or a lightweight test path

Do not force this workflow for:

- tiny visual tweaks
- exploratory discussion
- copy changes
- one-off UI polish
- changes where test setup would dominate the work

If the change is useful but the test cost is disproportionate, say so briefly and use the normal project workflow.

## Local TDD Loop

Work in one thin slice at a time.

1. Define the observable behavior.
   - State the behavior in one sentence.
   - Identify the smallest useful slice.
   - Identify the cheapest meaningful test level: unit, integration, API, or browser.

2. Red.
   - Write or update one focused test that captures the missing behavior.
   - Run the narrowest relevant test command.
   - Confirm it fails for the expected reason, not because of setup noise.

3. Green.
   - Write the smallest production change needed to pass the test.
   - Avoid unrelated refactors or abstractions.
   - Run the focused test again.

4. Refactor.
   - Refactor only while tests are green.
   - Preserve behavior.
   - Re-run the relevant tests after meaningful refactor steps.

5. Close.
   - Run the relevant broader validation command when not excessive.
   - Update AGENTS.md only if a durable contract, workflow, invariant, or recurring trap changed.
   - Report what failed first, what passed after implementation, and what validation ran.

## Test Selection

Prefer the smallest test that proves the behavior:

- Pure logic: unit test.
- Backend handler or data invariant: integration/helper test around the real boundary available in the repo.
- API behavior: route/API test when available.
- UI state/data flow: component or browser test only if the repo already has a suitable path.
- Visual-only changes: manual UI check is often enough unless state or data behavior changed.

Do not add Playwright or another heavy test tool solely because this skill is active. Use existing project tooling unless the user asks to expand the test stack.

## Step Size

Keep steps small:

- One behavior per red-green cycle.
- One failing test at a time.
- Minimum code to green.
- Refactor only after green.
- If a test fails unexpectedly, shrink the step and inspect the failure before adding more code.

## Plans

For simple tasks, do not write plan files. State the slice briefly in chat and proceed.

For complex tasks, create a compact local plan only if it helps execution and fits the project's context workflow. Do not create `plans/` as a new convention unless the project already supports that or the user asks.

## Final Response

Include:

- the behavior covered by the failing test
- the implementation result
- focused and broader validation run
- any validation not run and why
- any UI path to experience the result, if relevant

Do not frame the work as PR-ready unless the user asked for branch/PR preparation.
