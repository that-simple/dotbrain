---
status: done
assignee: [user:dkowcun]
description: "A brain set up by `init` or by the starter procedure has, by default, a decision with `apply: always` on Conventional Commits in its managed block; with the answer `no` it has none."
---
# Step 12: Conventional Commits in the starter

<!-- BEGIN:dotbrain status -->
Status: `done` · Assignee: user:dkowcun
<!-- END:dotbrain status -->

The owner asked that projects set up with dotbrain use Conventional Commits by default, as this repository does (conversation with the agent, 2026-11-24).

## Goal

A team that sets up a brain with `init` or by the starter procedure gets, unless it answers `no`, a decision on Conventional Commits with `apply: always`, so its agent writes commit messages and pull request titles in that form from the first commit.

## Scope

- **The template** `templates/conventional-commits.md`: an accepted decision with `apply: always` and the placeholder `<YYYY-MM-DD>`, its Decision section within 150 words, with the content set by the [decision](../decisions/setup/2026-11-24-starter-conventional-commits.md).
- **The question of `init`** `conventional-commits` in `tools/src/init/questions.ts`, after `step-ids`: the choices `yes` and `no`, by default `yes`, also given as `--conventional-commits=<yes|no>`.
- **The skeleton.** `plan()` in `tools/src/init/skeleton.ts` writes `.brain/decisions/process/<date>-conventional-commits.md` from the template when the answer is `yes`, with the existing helper of the starter decisions.
- **The procedure** in `templates/README.md`: a row in the table of templates, a step after "Step names" that asks the question and copies the template, and the decision in the list of rules with `apply: always` for the managed block.
- **`README.md`**: the answer `conventional-commits` in the list of answers of `init`.
- **The brain**: the table and the list of first decisions in [setup.md](../architecture/setup.md).
- **Tests** in `tools/test/init.test.ts`: with the default answer `init` writes the decision and its rule appears in the managed block of `CLAUDE.md`; with `no` it writes neither. The answers in `tools/test/package.test.ts` name the new question.

## Out of scope

- A release of the package with this change: a separate step by the [decision on releases](../decisions/tooling/2026-11-20-package-releases.md).
- commitlint, a `commit-msg` hook or any other check of commit messages in a set-up project.
- A change of the text of the specification.
- Brains set up before this step.

## Decisions

- [Conventional Commits in the starter](../decisions/setup/2026-11-24-starter-conventional-commits.md): the decision this step carries out.
- [Starter decisions from their own templates](../decisions/setup/2026-11-11-starter-decisions-from-templates.md): every starter decision has its own template filled in without judgment.
- [The role of `init`](../decisions/tooling/2026-11-03-init-skeleton-for-agent.md): a wizard of the skeleton, question by question.
- [The budget of `apply: always` rules](../decisions/agents/2026-10-28-always-rules-budget.md): at most 10 rules and 150 words each.
- [Conventional Commits](../decisions/repository/2026-11-24-conventional-commits.md) in this repository: the commits of this step follow it.

## Acceptance criteria

- `npm run check` passes.
- `init --yes` in an empty repository writes `.brain/decisions/process/<date>-conventional-commits.md`, its rule is in the managed block of `CLAUDE.md`, and `dotbrain lint` passes there.
- `init --yes --conventional-commits=no` writes no such decision and no such rule.
- The test of the templates covers `templates/conventional-commits.md`, its Decision section within the budget.
- The starter procedure in `templates/README.md` and [setup.md](../architecture/setup.md) name the new decision.

## Log

- 2026-11-26: The template `templates/conventional-commits.md` (an accepted decision with `apply: always`, its Decision section 84 words), the question `conventional-commits` of `init` after `step-ids` (`yes` or `no`, by default `yes`), the decision written by `plan()` with the answer `yes`, the new step 7 of the procedure in `templates/README.md` (the steps after it renumbered, the decision named among the rules with `apply: always`), the answer in `README.md`, and the table and the list of first decisions in [setup.md](../architecture/setup.md). Tests: `init` with the default answer writes the decision and its rule is in the three instruction files; with `no` it writes neither; the wizard asks the new question; the template is a rule with `apply: always` within 150 words. Checked: `npm run check` (54 tests including the test of the package, the conformance cases unchanged); `init --yes` in an empty repository writes `.brain/decisions/process/<date>-conventional-commits.md` with its rule in `CLAUDE.md`, `AGENTS.md` and `.github/copilot-instructions.md`, and `dotbrain lint` passes there; `init --yes --conventional-commits=no` writes no such decision and no such rule, and `lint` passes; `--conventional-commits=maybe` is rejected with exit code 2.
- 2026-11-26: The review against the brain (`brain-review` subagent) found no contradiction with a decision, the specification or the instruction files, and two omissions outside the written scope, fixed on the instruction of the owner: the description of the `init` wizard in `README.md` now names the question on Conventional Commits, and the [decision on starter decisions from their own templates](../decisions/setup/2026-11-11-starter-decisions-from-templates.md) lists `templates/conventional-commits.md` in its description and its Decision section, its meaning unchanged. Checked: `dotbrain lint`, `index --check` and `npm run check`.
- 2026-11-26: Done, on the instruction of the owner. The review against the brain was done before the fixes in the entry above; `npm run check` passes on the final tree (54 tests). Step done.
