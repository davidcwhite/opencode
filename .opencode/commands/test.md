---
description: Run pytest and analyze results. Follows TDD when writing new code.
agent: build
---

Run tests and analyze results.

If `$ARGUMENTS` is provided, run: `pytest $ARGUMENTS`
Otherwise, run: `pytest`

If tests fail:
1. Read the traceback for each failure
2. Identify the root cause
3. Suggest a specific fix

If all tests pass:
1. Report pass count and any skipped tests
2. Suggest areas needing more coverage

When writing new functionality, follow TDD:
1. Write a failing test first
2. Confirm it fails with `pytest tests/test_<name>.py -x`
3. Write the minimal implementation
4. Confirm it passes
5. Refactor if needed, keeping tests green
