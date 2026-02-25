---
description: Generate a conventional commit for staged changes
agent: build
---

Create a git commit for current changes.

1. Run `git status` to see changed files
2. Run `git diff --cached` for staged changes. If nothing staged, run `git diff` and ask which files to stage.
3. Analyze what changed and why
4. Generate commit message: `<type>(<scope>): <description>`
   - Types: feat, fix, docs, refactor, test, chore, perf
   - Imperative mood, under 72 chars
   - Add body if change needs explanation
5. Present the message and ask for confirmation before committing

If `$ARGUMENTS` is provided, use as context for the message.
