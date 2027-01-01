# Decisions

This document outlines decisions taken in the development of this project.
Each decision has its own file in this folder; this page holds the rules, the
entry template and the index.

## Rules

- Numbers are global and permanent: D-001, D-002, ... Never renumber or reuse
  one, because code comments and docs refer to them. Numbers don't depend on
  scope.
- Each decision is a file in this folder named `D-NNN-short-title.md`, in
  lowercase with hyphens after the number, for example
  `D-007-csv-import-format.md`.
- Don't rewrite an accepted decision. To change it, add a new decision and
  mark the old one "Superseded by D-NNN".
- Status is one of: Proposed, Accepted, Superseded by D-NNN, Deprecated.
- Add every new decision to the index below, under each scope it affects.
- When a decision comes from an issue, comment on the issue: "Recorded as
  D-NNN", with a link to the file.

## Index

Decisions grouped by scope. A decision that affects more than one scope is
listed under each of them.

### System

Decisions that affect the whole system or cut across areas.

| ID | Title | Status | Issue |
|---|---|---|---|
| [D-001](D-001-versioning-scheme.md) | Version releases with Semantic Versioning, adapted to an app | Accepted | #2 |

## Entry template

Copy this block into a new file for each decision.

```markdown
# D-NNN: Short title stating the decision

- **Date:** YYYY-MM-DD
- **Status:** Proposed | Accepted | Superseded by D-NNN | Deprecated
- **Scope:** System | <area>
- **Issue:** #N, or "none" with the reason (e.g. project setup)
- **Related:** FR-NNN, NFR-NNN, ASR-NNN, D-NNN

## Context

The problem, and the constraints and facts that matter. Note what was
measured and how.

## Options considered

1. **Option A**: what it is. Pros, cons.
2. **Option B**: what it is. Pros, cons.

## Decision

The option Oscar chose.

## Reason

Why this option over the others.

## Consequences

What follows from it: trade-offs accepted, follow-up work, what becomes
harder or easier.
```
