---
status: accepted
decided: 2026-11-24
description: "The starter template offers a decision with `apply: always` on Conventional Commits from its own template, written by default: `init` and the procedure ask, with the answer `yes` by default."
---
# Conventional Commits in the starter

Source: the conversation of the owner with the agent, 2026-11-24, after this repository took up Conventional Commits ([decision](../repository/2026-11-24-conventional-commits.md)). The owner asked that projects set up with dotbrain use them by default too, and chose a question in `init` with the default `yes`.

## Context

The starter template writes the first decisions of a brain from their own templates, filled in with the answers to the questions of `init` or of the procedure ([decision](2026-11-11-starter-decisions-from-templates.md)): the languages of the work, the order of work and, when the team wants it, steps named by the keys of tickets. Nothing in it says how commit messages are written, so every project decides it itself or not at all, and an agent writes free sentences.

The other option was a decision always written, without a question, like the languages and the order of work; a team that does not want it would then change or reject it after the setup. A question costs one more answer in the wizard and keeps the brain of such a team free of a decision it rejects on its first day.

A starter brain then has at most four rules with `apply: always`, well under the budget of ten ([decision](../agents/2026-10-28-always-rules-budget.md)).

## Decision

- The starter template offers a decision on Conventional Commits from its own template, `templates/conventional-commits.md`, with `apply: always`, written to `decisions/process/<date>-conventional-commits.md`.
- `init` and the procedure ask whether commit messages and pull request titles follow Conventional Commits; the answer is `yes` or `no`, by default `yes`.
- The template is generic, without judgment to fill in: the subject `type(scope): description` of [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/); the types `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` and `revert`; an optional scope naming the area of the project; `!` and the `BREAKING CHANGE:` footer for a breaking change. The description is in the language of commits from the decision on languages; the types and the footer are keywords of the convention and are not translated.

## Consequences

[Step 12](../../steps/12-starter-conventional-commits.md) adds the template, the question of `init` and its tests. The table and the list of first decisions in [setup.md](../../architecture/setup.md) and the procedure in [templates/README.md](../../../templates/README.md) name the new decision. Brains set up earlier are not changed; a team adds the decision by hand if it wants it.
