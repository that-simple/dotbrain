---
status: agreed
description: "`@that-simple/dotbrain@1.1.0` is on npm with Conventional Commits in the starter from step 12, tagged `v1.1.0` on `main`; the specification stays at 1.0.0."
---
# Step 13: release 1.1.0

<!-- BEGIN:dotbrain status -->
Status: `agreed`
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

- With an answers file from before step 12, without the key `conventional-commits` and without `--yes`, `init` now asks the new question; with `--yes` it takes `yes`. Should `README.md` say so with the release? Proposed: no, the list of answer keys already describes the question, and the decision on releases keeps no changelog.
