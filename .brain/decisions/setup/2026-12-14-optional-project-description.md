---
status: proposed
description: "Is the description of the project optional in `init` and the starter procedure, with the agent writing it from the code when it finishes the setup?"
---
# An optional description of the project in the starter

Source: the conversation of the owner with the agent, 2026-12-14. The owner asked to drop the required description of the project from `init` and let the agent write it when it finishes the brain, keeping the question as optional.

## Context

`init` and the starter procedure ask for one sentence describing the project, and `init` cannot go on without it: the question has no default, so `init --yes` without `--description` stops with "no answer for description" ([questions.ts](../../../tools/src/init/questions.ts)). The sentence goes into the `description` of the manifest, and from there into the managed blocks of the instruction files ([setup.md](../../architecture/setup.md)).

At the start of the setup the person often has no good sentence ready, while the agent that finishes the setup reads the code and the documentation of the repository anyway (the step "Read the code" of [the procedure](../../../templates/README.md)). After that it can propose a better sentence than one written in a hurry before it. The specification only requires a non-empty `description` in the manifest ([V-MANIFEST, V-FRONTMATTER](../../../spec/validity.md#rules)), so a placeholder keeps the skeleton valid.

## Options

1. **Required, as now:** the person writes the sentence before the skeleton is built. Simple, but it asks for what the person may not know yet, and the sentence is often worse than one written after reading the code.
2. **Optional, written by the agent:** `init` and the procedure ask, and an empty answer is allowed. With no answer, the manifest keeps the placeholder of the template `<One sentence: what this brain is the source of truth for.>`, which `lint` accepts. In the step "Describe the project" of finishing the setup, the agent replaces it with one sentence from what it read in the code and asks the person to confirm it. A description given during the setup is kept, translated for a brain in another language. Until the setup is finished, the managed blocks start with the placeholder, next to the pointer to `DOTBRAIN-SETUP.md`; `index` in the step "Generated views" carries the final sentence into them.

## Recommendation

Option 2: it removes a question the person cannot always answer well, and gives the sentence to the agent at the moment it knows the project, with the person confirming it ([an agent with a person in the loop](../model/2026-11-17-agent-with-a-person-in-the-loop.md)).

## Who decides and when

The owner of the brain (dkowcun), before [step 14](../../steps/14-optional-project-description.md) is agreed.
