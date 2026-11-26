---
status: accepted
decided: <YYYY-MM-DD>
apply: always
description: "Commit messages and pull request titles follow Conventional Commits 1.0.0."
---
# Conventional Commits

## Decision

Commit messages and pull request titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Scope, optional: the area of the project changed.
- A breaking change has `!` after the type or scope and a `BREAKING CHANGE:` footer.
- The description is in the language of commits from the decision on the languages of the work; the types and the `BREAKING CHANGE:` footer are keywords of the convention and are not translated.
