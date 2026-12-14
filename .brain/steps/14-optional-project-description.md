---
status: draft
description: "The description of the project is optional in `init` and the starter procedure: with no answer, the agent writes it from the code when it finishes the setup, and the person confirms it."
---
# Step 14: An optional description of the project

<!-- BEGIN:dotbrain status -->
Status: `draft`
<!-- END:dotbrain status -->

The owner asked for this in the conversation with the agent, 2026-12-14.

## Goal

A person sets up a brain without having to write a description of the project first: `init` asks for it, but an empty answer is accepted, and the agent that finishes the setup writes the sentence from the code it read and asks the person to confirm it.

## Scope

- **The question of `init`** `description` in `tools/src/init/questions.ts`: an empty default, an empty answer accepted, a multi-line one still rejected; the prompt says that the answer is optional and that the agent writes the description when it finishes the setup.
- **The skeleton.** `brainReadme()` in `tools/src/init/skeleton.ts` keeps the placeholder `<One sentence: what this brain is the source of truth for.>` in the manifest when the answer is empty.
- **The procedure** in `templates/README.md`: in step 1 the description is an optional question; in "Finishing the setup", the step "Describe the project" says that a placeholder in the `description` of the manifest is replaced by one sentence from what the agent read in the code, confirmed by the person, and that a description given during the setup is kept.
- **`README.md`**: the list of questions of `init` and the answer keys say that `description` is optional; the example without `--description` works.
- **The brain**: the skeleton and the finishing of the setup in [setup.md](../architecture/setup.md).
- **Tests** in `tools/test/init.test.ts`: `init --yes` without a description writes the placeholder in the manifest and `lint` passes; with a description the result is as before; the test that expects "no answer for description" changes.

## Out of scope

- A release of the package with this change: a separate step by the [decision on releases](../decisions/tooling/2026-11-20-package-releases.md).
- A change of the text of the specification.
- `lint` reporting placeholders left in the brain.
- Brains set up before this step.

## Decisions

- [An optional description of the project in the starter](../decisions/setup/2026-12-14-optional-project-description.md): the decision this step carries out, `proposed` until the owner decides it.
- [The role of `init`](../decisions/tooling/2026-11-03-init-skeleton-for-agent.md): a wizard of the skeleton, finished by the agent.
- [An agent with a person in the loop](../decisions/model/2026-11-17-agent-with-a-person-in-the-loop.md): the person confirms what the agent writes.
- [Conventional Commits](../decisions/repository/2026-11-24-conventional-commits.md) in this repository: the commits of this step follow it.

## Acceptance criteria

- `npm run check` passes.
- `init --yes` without `--description` in an empty repository ends with exit code 0, the manifest has the placeholder in `description`, and `dotbrain lint` passes there.
- `init` with `--description` writes it into the manifest and the managed blocks as before.
- The wizard accepts an empty answer to the description question.
- The starter procedure in `templates/README.md` and [setup.md](../architecture/setup.md) describe both paths: a description given during the setup, and one written by the agent when finishing it.

## Open questions

- The decision of this step is `proposed`: the owner decides it before agreeing the step.
