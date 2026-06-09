# TDD Red-Green Refactor Selection Guide

Use this reference only when deciding whether the local TDD workflow is worth applying.

## Strong Fits

- Auth, billing, permissions, data integrity, sync, storage, migrations, parsers, API contracts, and backend business rules.
- Bugs with a clear expected behavior.
- Regression fixes where a focused test can prevent recurrence.
- Refactors where existing tests are weak and a characterization test is cheap.

## Weak Fits

- Visual-only tweaks.
- Copy changes.
- Small layout polish.
- Spike/research tasks.
- Tasks where adding a test framework would be larger than the requested change.

## Decision Rule

Use TDD red-green-refactor when the failing test is likely to be cheaper than debugging the regression later.

Skip it when the test would mainly encode implementation details or add ceremony without meaningful protection.
