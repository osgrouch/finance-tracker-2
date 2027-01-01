# Documentation

This folder is the project's written record: what Finance Tracker 2 must do,
how it is built, why it is built that way, and how work on it is run.

Documentation is central to this rewrite. The original finance-tracker was
built quickly with little written down, which made it hard to change. Here,
the docs are kept in step with the code, so that anyone can understand the
system and the rationale behind it without reading all of the code.

## Contents

| Path | What it holds | What goes here |
|---|---|---|
| [requirements.md](requirements.md) | Numbered requirements: constraints (CON), functional (FR), non-functional (NFR) and architecturally significant (ASR) | What the system must do, how well, and within what limits |
| [roadmap.md](roadmap.md) | Which features are planned for which version | Planned features and ideas for later versions |
| [use-cases/](use-cases/README.md) | Use cases: one file each (UC-001, UC-002, ...), with an index | How a user reaches a goal with the system, including what can go wrong |
| [decisions/](decisions/README.md) | The decision log: one file per decision (D-001, D-002, ...), with the template and an index by scope | A decision made between multiple options, and why it was made |
| [workflow.md](workflow.md) | How work moves from idea to done: board statuses, branches, pull requests and commit conventions | Oscar and Claude's process for building this webapp |
| [architecture/](architecture/) | How the system is designed: its parts, data and how they fit together | How the system is built |
| [diagrams/](diagrams/) | Diagrams, drawn in draw.io and saved as `.drawio.svg` | Any diagram, referenced from the other docs |

> Note: User stories, tasks and bugs are not kept here. They live in GitHub
> issues, on the [project board](https://github.com/users/osgrouch/projects/1),
> and refer to requirements and decisions by ID.

## How the docs are kept

- **Updated with the code.** A change that affects a document updates it in
  the same commit.
- **Linked, not repeated.** Each fact lives in one place. Other documents
  link to it instead of copying it.
- **Stable IDs.** Requirement, use case and decision IDs are never renumbered or
  reused, because issues, code comments and other docs refer to them.
- **Diagrams stay editable.** A `.drawio.svg` file renders on GitHub and
  opens in draw.io for editing, so the image and its source can't drift
  apart.
- **Wrapped at 80 characters.** Prose is hard-wrapped at 80 characters.
  Tables, code blocks and links that can't be split may run over.
