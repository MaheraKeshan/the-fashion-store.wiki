# Development Workflow

## Work tracking

Use GitHub Issues to define small, verifiable units of work. Use the project board to track work through the team's agreed states (for example, Todo, In Progress, In Review and Done).

An issue should describe:

- Context and problem.
- Scope and non-goals.
- Acceptance criteria.
- Relevant tests.
- Any migration, security or operational considerations.

## Working with Antigravity or other coding assistants

Treat generated code as a proposed change, not an automatically trusted change. For non-trivial work:

1. Ask for read-only inspection before broad modifications.
2. Review the implementation plan and files to change.
3. Keep changes scoped to the issue.
4. Inspect the actual diff, including newly added files.
5. Run typecheck, tests and build.
6. Review Git staging and exclude unrelated files/screenshots.
7. Commit only after reviewing staged changes.

Never paste `.env` values, merchant credentials, passwords, customer data or session tokens into prompts.

## Branches and commits

The project has used `main` as the working branch. Follow the repository's current branch protection and contribution policy if it changes.

Use descriptive commit messages, for example:

```text
feat(catalog): make product imports transactional
fix(web): upgrade Vitest to patched version
docs(security): add development-stage security test plan
```

Keep unrelated changes in separate commits. Do not commit screenshots or local artifacts unless they are intentionally part of the issue.

## Before committing

```powershell
git status --short
git diff --check
git diff --stat
```

After staging, inspect the staged changes specifically:

```powershell
git diff --cached --check
git diff --cached --stat
git diff --cached --name-only
```

## Before closing an issue

- Confirm every acceptance criterion has evidence.
- Run relevant tests locally.
- Confirm the change is committed and pushed.
- Check the latest GitHub Actions run for the pushed commit.
- Document known limitations and follow-up issues.

Do not mark an issue Done solely because code was generated or local tests passed if CI or a required external verification is still pending.

## Documentation maintenance

Update the relevant Wiki page or `docs/` document when an implementation changes an API contract, data model, security boundary, development command or operational procedure. Prefer linking to a canonical document rather than duplicating long specifications.
