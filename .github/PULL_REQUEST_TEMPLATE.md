<!-- Thank you for your contribution. Please complete every section below. -->

## Summary

<!-- Explain what this change does and, above all, why it is needed. -->

## Linked issues

<!-- Reference the issues this pull request resolves so they close automatically on merge. -->

Closes #

## Type of change

- [ ] feat — a new feature
- [ ] fix — a bug fix
- [ ] docs — documentation only
- [ ] refactor — a change that neither fixes a bug nor adds a feature
- [ ] test — adding or correcting tests
- [ ] chore — maintenance not affecting source or tests
- [ ] ci — continuous integration changes
- [ ] build — build system or dependency changes

## Test plan

<!-- Confirm each quality gate has been run and is green. -->

- [ ] `uv run ruff format --check .`
- [ ] `uv run ruff check .`
- [ ] `uv run mypy src/`
- [ ] `uv run pytest --cov=src --cov-fail-under=80`
- [ ] `uv run bandit -r src/`
- [ ] `uv run pip-audit`

## Checklist

- [ ] All quality gates are green.
- [ ] Written output is in British English at C2 proficiency.
- [ ] Commit messages follow the conventional commits format.
- [ ] Requirements, ADRs and tests have been updated where behaviour changed.
- [ ] The acceptance criteria and testing criteria from the linked issue are satisfied.
