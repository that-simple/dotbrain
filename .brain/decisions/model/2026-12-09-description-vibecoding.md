---
status: accepted
decided: 2026-12-09
description: "dotbrain is described as an open framework for working with AI agents (vibecoding), complete from start to finish, with a person in the loop, which structures the decisions, the architecture, the risks and the plan of the work of a project."
---
# The description of dotbrain: an open framework for vibecoding with a person in the loop

## Context

The owner changed the description of dotbrain (conversation of the owner with the agent, 2026-12-09). Until then it was "an open framework for working with AI agents in a code repository" ([overview.md](../../architecture/overview.md), `README.md`, `package.json`).

## Decision

dotbrain is an open framework for working with AI agents (vibecoding), complete from start to finish, with a person in the loop. It structures the decisions, the architecture, the risks and the plan of the work of a project and gives agents and people the context and the single source of truth about them. Its core is the brain, a `.brain/` directory in the code repository.

## Consequences

[overview.md](../../architecture/overview.md), `README.md` and the `description` of `package.json` use this description. The npm registry shows it from the next release of the package. The introduction of the specification stays as it is, because its text changes only with a new version of the specification ([decision](2026-11-17-spec-version-in-semver.md)). The decisions that dotbrain is an [open format with tools](2026-10-28-open-format-with-tools.md), works [only in a code repository](2026-11-05-code-repository-only.md) and is run by [an agent with a person in the loop](2026-11-17-agent-with-a-person-in-the-loop.md) stay in force.
