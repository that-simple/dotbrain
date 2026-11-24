---
status: accepted
decided: 2026-11-24
apply: always
description: "Commit messages and PR titles in this repository follow Conventional Commits 1.0.0, with a fixed list of types and the area of the repository as the scope, checked in the review, without a tool."
---
# Conventional Commits

Source: the conversation of the owner with the agent, 2026-11-24, where the owner asked that dotbrain use semantic commits and accepted this decision (option A of three).

## Context

Commit messages in this repository are free sentences in English in the imperative, e.g. `Stage 1 of step 11: ready for release 1.0.1` or `Propose the decision on README commands without a version` ([decision on English](2026-11-17-dotbrain-docs-in-english.md)). Nothing says what kind of change a commit is or which part of the repository it touches, so the history cannot be filtered by kind (a fix of the tools, a change of the specification, a change of the brain) without reading each commit.

The repository has distinct areas: the brain (`.brain/`), the specification (`spec/`), the templates (`templates/`) and the tools (`tools/`). The package and the specification have versions in semver ([decision](../model/2026-11-17-spec-version-in-semver.md)), and a release is a step, without a changelog ([decision](../tooling/2026-11-20-package-releases.md)). Since the publication, `main` changes through PRs on GitHub, merged by the owner with merge commits.

This decision concerns only this repository. The specification and the templates assume no format of commits, as they assume no language of the brain.

The other options were commitlint in a `commit-msg` hook and in the checks, two devDependencies and a configuration for a rule an agent already follows from the managed block, and keeping free sentences. The check in the review is the simplest thing that works ([decision](../model/2026-10-28-simplest-thing-that-works.md)); a tool can be added later if the format drifts.

## Decision

Commit messages and PR titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`, the description in lowercase, in the imperative, without a final period.

- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`.
- Scope, optional: the area changed, `brain`, `spec`, `templates`, `tools` or `conformance`; none when the change spans several.
- A step goes in the description: `docs(brain): agree step 12`, `fix(tools): stage 1 of step 12, …`.
- A change incompatible with the published specification or CLI has `!` after the type and a `BREAKING CHANGE:` footer.
- A release commit is `chore(release): <version>`.

The history before this decision is not rewritten; merge commits made by GitHub stay as they are.

## Consequences

Every commit and PR title in this repository has this form, and the review against the brain reports a commit that does not. The decision has `apply: always`, so it goes into the managed block of `CLAUDE.md`. [Step stages](../collaboration/2026-11-03-step-stages.md) and [package releases](../tooling/2026-11-20-package-releases.md) keep their rules; only the wording of their commits changes.
