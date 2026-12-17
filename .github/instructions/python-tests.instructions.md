---
description: "Use when creating or changing Python functions or writing Python tests. Requires focused automated tests for function behavior."
applyTo: "**/*.py"
---

# Python Function Tests

- When adding or changing a Python function's behavior, add or update focused automated tests for the expected behavior.
- Follow the project's existing test framework, test locations, naming, and fixtures. For Django projects, use the configured Django test setup.
- If no test framework or convention exists, use `pytest`, place tests in `tests/`, and name test files `test_*.py`.
- Cover representative inputs, important boundary cases, and invalid inputs when relevant. Assert observable results rather than implementation details.
- Run the focused tests after changing a function and report the command and result. If tests cannot run, say why.
