---
status: done
assignee: [user:dkowcun]
description: "`@that-simple/dotbrain@1.1.0` is on npm with Conventional Commits in the starter from step 12, tagged `v1.1.0` on `main`; the specification stays at 1.0.0."
---
# Step 13: release 1.1.0

<!-- BEGIN:dotbrain status -->
Status: `done` · Assignee: user:dkowcun
<!-- END:dotbrain status -->

Step [12](12-starter-conventional-commits.md) added the question on Conventional Commits to `init` and the starter procedure without changing the specification, and is on `main`; the published package `1.0.1` does not have it (conversation of the owner with the agent, 2026-11-26).

## Goal

People who run `init` from npm are asked whether commits follow Conventional Commits and, by default, get the decision with `apply: always`: `@that-simple/dotbrain@1.1.0` is on npm. The version is `1.1.0` because step 12 adds a function and keeps the earlier calls working, a MINOR change by semver ([decision on releases](../decisions/tooling/2026-11-20-package-releases.md)). The specification stays at version `1.0.0`, so the managed blocks keep linking to `spec-v1.0.0` ([decision](../decisions/model/2026-11-17-spec-version-in-semver.md)).

## Scope

- **The version.** `package.json` and `package-lock.json` have the version `1.1.0`; `README.md` names `1.1.0` in its status, in the name of the tarball, and as the version to write into the hook of a setup without `init`.
- **The brain.** [tooling-and-distribution.md](../architecture/tooling-and-distribution.md) and [roadmap.md](../roadmap.md) name `1.1.0` as the current version, with step 12.
- **The publication**, each action on an explicit instruction of the owner, because it is outside the repository:
  - the agent checks the package from `main` after the merge (`npm run check`, `npm pack --dry-run`);
  - the tag `v1.1.0` is set on the release commit on `main` and pushed;
  - the owner runs `npm publish` by hand, with their npm account;
  - from the registry, `npx --yes @that-simple/dotbrain@1.1.0 init` in an empty repository writes a valid skeleton with `1.1.0` in its hook, `spec: 1.0.0` in its manifest and the decision on Conventional Commits.
- The log of the publication and `done` go to `main` separately, after the publication.

## Out of scope

- A change of the specification and the tag `spec-v<version>`.
- GitHub releases, a changelog, CI.
- Any change of the tools.

## Decisions

- [Releases of the npm package](../decisions/tooling/2026-11-20-package-releases.md): a release is a step, the version raised by semver, tagged `v<version>`, published by the owner.
- [The specification version in semver](../decisions/model/2026-11-17-spec-version-in-semver.md): the version of the specification changes only with its text.
- [`README.md` commands without a version](../decisions/tooling/2026-11-20-readme-commands-without-version.md): `README.md` names the exact version only for the hook.
- [Distribution channels](../decisions/tooling/2026-10-28-distribution-channels.md): the npm package carries the tools, the templates and the specification.
- [Conventional Commits in the starter](../decisions/setup/2026-11-24-starter-conventional-commits.md): what this release delivers.

## Acceptance criteria

1. `package.json` has the version `1.1.0`, `npm run check` passes, and `init` from the tarball writes `1.1.0` into the hook, `spec: 1.0.0` into the manifest and, by default, the decision on Conventional Commits.
2. `@that-simple/dotbrain@1.1.0` is on npm; with it, in an empty repository, `init --yes` writes the decision on Conventional Commits with its rule in `CLAUDE.md` and `lint` and `index --check` pass, and `init --yes --conventional-commits=no` writes no such decision.
3. The tag `v1.1.0` is on the release commit on `main` and is pushed.

## Stages

1. Ready for release: the version, `README.md` and the brain.
2. The publication after the merge: the tag, `npm publish`, the check from the registry, and `done`.

## Open questions

- With an answers file from before step 12, without the key `conventional-commits` and without `--yes`, `init` now asks the new question; with `--yes` it takes `yes`. Should `README.md` say so with the release? Proposed: no, the list of answer keys already describes the question, and the decision on releases keeps no changelog. Answered: no, the owner accepted the plan of stage 1 with this answer (2026-11-26).

## Log

- 2026-11-26: Stage 1, ready for release. `package.json` and `package-lock.json` have the version `1.1.0`; `README.md` names the package `1.1.0` in its status and its Status section, the tarball `that-simple-dotbrain-1.1.0.tgz`, and `1.1.0` as the version of the hook of a setup without `init`. [tooling-and-distribution.md](../architecture/tooling-and-distribution.md) names the current version `1.1.0` with step 12, and [roadmap.md](../roadmap.md) names this step. The open question is answered: `README.md` gets no note on answers files from before step 12, as the owner accepted with the plan of this stage. `1.0.1` is left only where it names the history (step 11 and the examples in decisions). Checked: `npm run check` (54 tests including the test of the package, the conformance cases unchanged), and the tarball from `npm pack` installed into a temporary directory: `init --yes` in an empty repository writes `@that-simple/dotbrain@1.1.0 lint` into `.claude/settings.json`, `spec: 1.0.0` into `.brain/README.md` and `.brain/decisions/process/<date>-conventional-commits.md` with its rule in `CLAUDE.md`, with `lint` and `index --check` passing; `init --yes --conventional-commits=no` writes no such decision and no such rule, with `lint` and `index --check` passing.
- 2026-12-09: Stage 2, the publication. After the merge of pull request #3, on `main` at its merge commit `37213c5` with the version `1.1.0`: `npm run check` passes (54 tests) and `npm pack --dry-run` lists `@that-simple/dotbrain@1.1.0`, 71 files. The review against the brain (`brain-review` subagent) before the merge found no discrepancy. The annotated tag `v1.1.0` is set on the release commit `f3be846` and pushed (criterion 3). The owner ran `npm publish`; npm reported the package as being processed, and `1.1.0` became `latest` in the registry about two minutes later (criterion 2). From the registry, `npx --yes @that-simple/dotbrain@1.1.0` in an empty repository: `init --yes` writes `@that-simple/dotbrain@1.1.0 lint` into the hook, `spec: 1.0.0` into the manifest and `.brain/decisions/process/<date>-conventional-commits.md` with its rule in `CLAUDE.md`, and `lint` and `index --check` pass; `init --yes --conventional-commits=no` writes no such decision and no such rule, and `lint` and `index --check` pass. The specification stays at `1.0.0`, without a new `spec-v` tag. The step is done.
