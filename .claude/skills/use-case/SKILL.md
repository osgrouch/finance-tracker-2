---
name: use-case
description: Work through a use case with the user, step by step, and write it up. Use when the user wants to create, review or extend a use case, or to explore how an actor reaches a goal with the system, including alternative and error paths.
---

# Use case

Work with the user to describe how an actor reaches one goal with the system.
The user supplies the intent and makes the decisions. You ask, draft and look
for gaps.

A finished use case has enough detail to specify requirements from, to start
early design (its actors and flows show where the system's boundary is), and
for everyone involved to agree on what the system does.

This skill is not tied to any project. Take the location, naming, IDs and
requirement formats from the project's own docs. If they don't say where use
cases go, ask before creating a file.

## What a use case captures

| Part | What it says |
|---|---|
| Name | What the use case is about: a verb and an object, e.g. "Withdraw cash" |
| Actors | People or systems outside the system's boundary |
| Description | A brief summary of the user's goal |
| Trigger | The event that starts the use case |
| Preconditions | The state of the system before it starts |
| Postconditions | The state of the system afterwards, on success and on failure |
| Normal flow | The happy path, with its related user stories |
| Alternative and exception flows | Edge cases and error paths ("what if ...?") |
| Supplemental information | Quality attribute requirements. Always required. |

## How to work through it

Ask about one stage at a time, with at most three questions per message. Offer
a draft answer when you have a reasonable one, since correcting a draft is
easier than starting from nothing. Skip what the user has already answered.

1. **Frame it.** Read any related use cases and requirements first. Agree the
   name, actors, goal and trigger. Check the size: one actor reaching one goal,
   usually in one sitting. "Manage accounts" is too big; "click Save" is too
   small.
2. **Set the boundaries.** Agree the preconditions, and the postconditions for
   both success and failure.
3. **Walk the normal flow.** Number the steps. Each step is one action by an
   actor or one response by the system. Say what happens, not how the screen
   looks or how the code works.
4. **Ask "what if?" at every step.** Consider missing or invalid input,
   duplicates, cancelling halfway, no permission, no data yet, a failure
   partway through, and an outside system being unavailable. Tie each flow to
   the step it leaves from, and say where it rejoins or how it ends.
5. **Cover quality attributes.** Ask which ones matter here, such as
   performance, security, reliability and usability, and how each would be
   measured. If none needs a specific requirement, write that and why.
6. **Write it up.** Fill in [template.md](template.md), show it to the user and
   revise it until they agree.

## Afterwards

List what the use case revealed, as suggestions for the user to decide on:

- Functional and quality attribute requirements that aren't recorded yet
- User stories for the normal flow and for the larger alternative flows
- Questions still open

Don't create requirements, stories or issues from this skill. That follows the
project's own process.

## Rules

- Never invent an answer to finish a section. Record it as an open question.
- Mark assumptions as assumptions.
- Keep design and technology choices out of the flows. If one comes up, note
  it as an open question.
