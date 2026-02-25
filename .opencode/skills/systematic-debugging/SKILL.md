---
name: systematic-debugging
description: Step-by-step methodology for diagnosing and resolving bugs efficiently
---

## The Debugging Process

### Step 1: Define the Problem

Before touching code, answer these questions:

- What is the expected behavior?
- What is the actual behavior?
- When did it start happening (or was it always broken)?
- Is it reproducible? If so, what are the exact steps?
- Does it happen in all environments or only specific ones?
- What is the impact and severity?

### Step 2: Gather Evidence

Collect data before forming hypotheses:

- **Error messages**: Read the full stack trace. The root cause is often not the top frame.
- **Logs**: Check application logs around the time of the failure. Look for warnings before the error.
- **Git history**: Use `git log --oneline --since="2 weeks ago"` and `git bisect` to find the introducing commit.
- **Environment**: Verify versions of runtime, dependencies, and configuration differences.
- **Data**: Inspect the actual data involved — is it malformed, missing, or unexpected?

### Step 3: Isolate

Narrow the scope systematically:

1. **Binary search the codebase**: Comment out halves of the suspected code path to narrow the location
2. **Minimal reproduction**: Strip away everything unrelated until you have the smallest case that exhibits the bug
3. **Boundary testing**: Test at the edges of the suspected component — verify inputs and outputs at each layer
4. **Compare working vs. broken**: If it works in one environment or with one input but not another, what differs?

### Step 4: Form and Test Hypotheses

For each hypothesis:

1. State it precisely: "The bug occurs because X happens when Y is true"
2. Predict what evidence would confirm it
3. Predict what evidence would disprove it
4. Run the smallest possible test to check
5. If disproved, record what you learned and form a new hypothesis

Common root cause categories:
- **State**: Wrong value, stale cache, uninitialized variable
- **Timing**: Race condition, missing await, event ordering
- **Boundary**: Off-by-one, null/undefined, empty collection
- **Environment**: Config difference, version mismatch, missing dependency
- **Data**: Malformed input, encoding issue, schema mismatch

### Step 5: Fix and Verify

When you have the root cause:

1. Write a test that reproduces the bug (should fail before the fix)
2. Apply the minimal fix
3. Verify the test passes
4. Check that existing tests still pass
5. Consider whether the same class of bug exists elsewhere
6. Verify the fix in the original reproduction scenario

### Step 6: Prevent Recurrence

After fixing:

- Add regression tests covering the specific scenario
- Add input validation if the bug was caused by unexpected data
- Add assertions or invariant checks at critical points
- Update documentation if the bug revealed a non-obvious constraint
- Consider whether tooling (linting, type checking) could catch similar issues

## Anti-Patterns

Avoid these common debugging mistakes:

- **Changing code randomly** without understanding the problem first
- **Only reading the first line** of an error message
- **Assuming the bug is where it manifests** (often it originates elsewhere)
- **Fixing symptoms instead of root causes** (e.g., adding a null check instead of preventing null)
- **Not writing a regression test** after finding the fix
- **Ignoring intermittent failures** — they are real bugs with timing-dependent triggers

## When to Use

Load this skill when:
- Investigating a bug report
- Debugging test failures
- Diagnosing production incidents
- Performing root cause analysis
