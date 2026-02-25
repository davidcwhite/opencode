---
description: Review code changes for quality, bugs, and best practices
agent: build
---

Review code changes. Focus on correctness, security, performance, and Python best practices.

If `$ARGUMENTS` is provided, review that file or path: $ARGUMENTS

Otherwise, review uncommitted changes via `git diff` and `git diff --cached`.

Use @code-reviewer for detailed analysis.

Summarize:
1. Issues by severity (blocking, should fix, suggestion)
2. Overall assessment (ready to merge, needs changes)
3. Top priorities to address
