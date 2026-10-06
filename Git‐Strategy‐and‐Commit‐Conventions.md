# Git Strategy and Commit Conventions

## Branches

| Branch | Use |
|---|---|
| `develop` | Daily work. Push often. |
| `integration` | Staging. We merge `develop` into it when we deploy to staging. |
| `main` | Finished features that could go to production. We merge `integration` into it. |

```
feature branch -> develop -> integration -> main
```

For each ticket, we work on a short branch made from `develop`:
`feature/<ticket>-<short-name>`, for example `feature/38-add-indicator-values`.

## Commits

We make small commits. One commit, one clear change.

Format: `type(scope): short description`

| Type | Use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `refactor` | Cleaner code, same behavior |
| `test` | Tests |
| `chore` | Config, scripts, build |

Rules: write in English, use the imperative (`add`, not `added`), keep it under 72 characters.

```
feat(indicator): add validation of indicator values
fix(country): block a second import
docs(wiki): add git strategy page
```

## Pull requests

We need a pull request to merge into `integration`. A teammate reviews it.

**Author:** keep it small, say what changed and how to test it.

**Reviewer:** read the code, run the tests, and check:
- the code is clear and easy to maintain
- input is validated and errors are handled
- no secret is committed

Explain each requested change. Approve only when it is ready.

## Good habits

- Pull before you push.
- Never rewrite shared history.
- Never commit secrets or generated files.
