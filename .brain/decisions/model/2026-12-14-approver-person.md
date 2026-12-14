---
status: proposed
description: "Does every decision and every step name in `approver` the person who approves it, checked by `lint`, so that the owner of the brain may be a person, a role, an organization or nobody?"
---
# A person approves every decision and step; the owner is optional

Source: the conversation of the owner with the agent, 2026-12-14. The owner asked that the owner of a brain may also be an organization or nobody, and that `lint` checks that every decision and the plan always name a person who approves them. In the same conversation the owner chose the frontmatter field `approver: user:<login>`, required in all decisions and steps (the existing ones filled in by a migration), the specification version 2.0.0 and a separate step for this work.

## Context

The specification has `owner` in the manifest as SHOULD, "Person or role responsible for the brain", free text ([brain.md](../../../spec/brain.md#manifest)). The owner is the default decider: "Without another name, the decider is the owner of the brain" ([documents.md](../../../spec/documents.md#decisions-adr)), and the starter procedure makes the owner the decider of the decisions read from the code ([the procedure](../../../templates/README.md)). A step is agreed by "a person", but the step does not say who.

When the owner is an organization (a company, a team) or there is none, no one is named who can resolve a `proposed` decision or agree a step, and the contract requires a person for both ([agent contract](../../../spec/agent-contract.md), rules 4 and 6). The "Who decides and when" section of a `proposed` decision is prose: `lint` cannot tell whether it names a person. Accepted decisions and steps do not record who approved them at all.

## Options

1. **The owner as the default decider, as now:** nothing changes; a brain with an organization as owner or without one has no one who can resolve its decisions, and nothing checks it.
2. **`approver: user:<login>` in the frontmatter, checked by `lint`:** a new field, required in every decision (the person who resolves it, or resolved it) and every step (the person who agrees it), in the form of `assignee` (`user:<login>` with the login on the git host), so the prefix tells a person apart. `owner` becomes "person, role or organization" and stays optional; it is no longer the default decider. `lint` reports a decision or a step without `approver` or with another form. The required field makes brains of version 1.0.0 invalid, so the specification goes to 2.0.0 with a migration: set `spec: 2.0.0`, add `approver` to every decision and step (the owner when the owner is a person, otherwise the person the agent asks), and generate the views again. Commits of the change carry `BREAKING CHANGE`.
3. **A "Who decides" section in every decision and step:** readable in the text, but `lint` can check only that the section exists, not that it names a person.

## Recommendation

Option 2: it is the only one that `lint` can check, it reuses the form of `assignee` already in the specification, and it keeps the owner as free information about the brain.

## Who decides and when

The owner of the brain (dkowcun), before [step 15](../../steps/15-approver-and-optional-owner.md) is agreed.
