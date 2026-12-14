---
status: draft
description: "Specification 2.0.0: every decision and step names in `approver` the person who approves it, and `lint` checks it; the owner of the brain may be a person, a role, an organization or nobody, also in `init`."
---
# Step 15: The person who approves, and an optional owner

<!-- BEGIN:dotbrain status -->
Status: `draft`
<!-- END:dotbrain status -->

The owner asked for this in the conversation with the agent, 2026-12-14, after [step 14](14-optional-project-description.md) was written. Both steps change `init`, the starter procedure and `README.md`: this step is done after step 14 and builds on its result.

## Goal

The owner of a brain may be a person, a role, an organization or nobody, and still every decision and every step names the person who approves it: `lint` reports a decision or a step without one, so no `proposed` decision and no step is left without someone who can resolve or agree it.

## Scope

The work follows the [decision on the person who approves](../decisions/model/2026-12-14-approver-person.md), option 2, once the owner accepts it.

- **The specification 2.0.0:** the field `approver` (MUST in decisions and steps, `user:<login>` like `assignee`), its meaning for a decision and for a step, `owner` as a person, role or organization, still SHOULD, and no longer the default decider; V-DECISION and V-STEP require `approver`, V-MANIFEST requires `spec: 2.0.0`; the migration from 1.0.0 in `spec/README.md`; the rules of the [agent contract](../../spec/agent-contract.md) and of the [agents adapter](../../spec/adapters/agents.md) on writing a decision or a step name the `approver` the person gives, never the agent.
- **The tools and the conformance suite:** `lint` checks `approver` and the version `2.0.0`, and for a brain with `spec: 1.0.0` points to the migration; new conformance cases for a missing `approver` and for one not of the form `user:<login>`; the existing cases migrated; tests.
- **The templates and `init`:** `approver: user:<login>` in the templates of a step, of decisions and of the starter decisions; `owner` optional in the template of the index; in `init`, the answer `-` to the question `owner` (by default still the name from the git configuration) leaves the manifest without `owner`, and a new question `approver` asks for the login of the person who approves the first decisions; the starter procedure in `templates/README.md` (the questions, and the decisions from the code with the `approver` given by the person instead of the owner); `README.md`.
- **This brain migrated:** `spec: 2.0.0`, `approver: user:dkowcun` in every decision and step, the views and the managed blocks of `CLAUDE.md` and `AGENTS.md` generated again; [governance.md](../architecture/governance.md), [core-model.md](../architecture/core-model.md) and [setup.md](../architecture/setup.md) describe the approver and the optional owner; [roadmap.md](../roadmap.md) and [tooling-and-distribution.md](../architecture/tooling-and-distribution.md) name the specification 2.0.0 as unreleased.

## Out of scope

- A release of the package and the tag `spec-v2.0.0`: a separate step by the [decision on releases](../decisions/tooling/2026-11-20-package-releases.md).
- The pilot brain and other brains of version 1.0.0: they migrate by the procedure of the specification.
- `approver` in the status line of a step.
- Checking that a login exists on the git host.

## Decisions

- [A person approves every decision and step; the owner is optional](../decisions/model/2026-12-14-approver-person.md): the decision this step carries out, `proposed` until the owner decides it.
- [The specification version in semver](../decisions/model/2026-11-17-spec-version-in-semver.md): a version changes with the text of the specification, and every version after 1.0.0 describes the migration from the previous one.
- [The role of `init`](../decisions/tooling/2026-11-03-init-skeleton-for-agent.md) and [starter decisions from their own templates](../decisions/setup/2026-11-11-starter-decisions-from-templates.md).
- [Dogfooding](../decisions/repository/2026-10-28-dogfooding.md): this brain changes with the convention, in the same pull request.
- [Conventional Commits](../decisions/repository/2026-11-24-conventional-commits.md): the commits of the incompatible change carry `!` and `BREAKING CHANGE`.

## Acceptance criteria

- `npm run check` passes.
- `lint` reports a decision or a step without `approver`, or with a value not of the form `user:<login>`, as an error; the conformance suite has a case for each.
- A brain with an organization as `owner`, or without `owner`, passes `lint`.
- `init --owner=- --approver=<login> --yes` in an empty repository writes a manifest without `owner` and starter decisions with `approver: user:<login>`, and `lint` passes there.
- `spec/README.md` describes the migration from 1.0.0, and this brain, migrated by it, passes `lint` and `index --check`.

## Stages

1. **The specification 2.0.0:** the documents of `spec/` above, with the migration.
2. **The tools and the conformance suite:** `lint`, the conformance cases and the tests; this brain is migrated in the same stage, so that `npm run check` passes after it.
3. **The templates and `init`:** the templates, the questions `owner` and `approver`, the procedure and `README.md`, with their tests.
4. **The brain:** governance.md, core-model.md and setup.md describe the approver and the optional owner; roadmap.md and tooling-and-distribution.md name the versions of the specification and the package.

## Open questions

- The decision of this step is `proposed`: the owner decides it before agreeing the step.
- The default of the question `approver` in `init`: none, so that the answer is required and `--yes` needs `--approver`, or a login taken from somewhere (for example the git configuration).
- The managed blocks of a brain outside this repository link to the specification at the tag `spec-v<version>` ([agents adapter](../../spec/adapters/agents.md)), and the tag `spec-v2.0.0` comes only with the release: whether the release is the next step, or the templates and `init` keep linking to `spec-v1.0.0` until it.
- Whether the "Who decides and when" section of a `proposed` decision stays, only for "when", once `approver` names the person.
