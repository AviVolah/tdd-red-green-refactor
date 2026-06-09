# TDD Red-Green Refactor

This repository contains Avi's local-only red-green-refactor TDD workflow for AI agents.

It keeps the useful TDD discipline:

- define a thin slice
- write or update a focused failing test
- confirm the test fails for the expected reason
- implement the smallest change to make it pass
- refactor only while tests stay green
- report local validation evidence

It intentionally does not authorize agents to create branches, commit, push, open pull requests, modify CI, or collect persistent evidence artifacts unless the user explicitly asks.

## Use

Agents can reference the skill at:

`skills/tdd-red-green-refactor/SKILL.md`

Project AGENTS.md files should specify when this workflow applies for that project.
