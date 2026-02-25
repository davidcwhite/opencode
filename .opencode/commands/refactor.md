---
description: Refactor Python code to improve quality without changing behavior
agent: build
---

Refactor the specified code while preserving behavior.

Target: $ARGUMENTS

Steps:
1. Read the current implementation and its tests
2. Identify improvements:
   - Extract repeated logic into functions
   - Simplify complex conditionals
   - Improve naming
   - Add missing type hints
   - Replace dicts with dataclasses where appropriate
   - Remove dead code
3. Make changes incrementally
4. Run `pytest` after each change to verify behavior is preserved
5. Run `ruff check` to verify style
6. Summarize what changed and why
