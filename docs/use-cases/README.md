# Use cases

A use case describes how an actor (a person or an outside system) reaches one
goal with Finance Tracker 2: what starts it, the steps when all goes well, and
what happens when something goes wrong.

Use cases help us find requirements and agree on what the system does before
designing it. They are written for goals with several steps, more than one
actor or unclear error paths. Simple requirements don't need one.

## How they fit with the other docs

| Record | What it says | Where it lives |
|---|---|---|
| Use case | How an actor reaches a goal, from start to finish | This folder |
| Requirement | One testable statement about the system | [requirements.md](../requirements.md) |
| User story | A piece of work that delivers part of a use case | GitHub issues |

A use case links to its user stories from its normal flow, and to its NFRs from
its supplemental information.

## Writing one

Use cases are written with the
[`use-case` skill](../../.claude/skills/use-case/SKILL.md), which works through
one with Oscar step by step. In Claude Code, type `/use-case`. The
[PM role](../../.claude/skills/pm/SKILL.md) also uses it when gathering
requirements.

The skill's [template](../../.claude/skills/use-case/template.md) shows what
each use case contains, and can also be filled in by hand.

## Rules

- Each use case is a file in this folder named `UC-NNN-short-title.md`, in
  lowercase with hyphens after the number.
- Numbers are permanent. Never renumber or reuse one, because requirements and
  issues refer to them.
- Status is Draft or Agreed. Only Oscar marks a use case Agreed.
- Add every new use case to the index below.
- Link to the file in the ID field.

## Index

| ID | Name | Primary actor | Status |
|---|---|---|---|
