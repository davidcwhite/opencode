---
description: Systematically investigate and diagnose a bug
agent: build
---

Investigate: $ARGUMENTS

Use @debugger for systematic investigation:

1. Understand expected vs actual behavior
2. Search the codebase for relevant code paths
3. Check `git log` for recent changes that could have caused this
4. Trace execution to find the root cause
5. Propose a fix with code changes

Report: root cause, affected files, recommended fix, related risks.
