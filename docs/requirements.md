# Requirements

What Finance Tracker 2 must do (functional requirements), how well it must do
it (non-functional requirements), and which requirements shape the
architecture (architecturally significant requirements).

User stories live in GitHub Issues and reference the requirement IDs below.

## Rules

- IDs are permanent. Never renumber or reuse one, because issues and
  decisions refer to them.
- To drop a requirement, set its status to Withdrawn and say why in Notes.
  Don't delete the row.
- Status is one of: Proposed, Accepted, Withdrawn.
- Write each requirement as one testable statement: "The system shall ...".

## Functional requirements (FR)

What the system does.

| ID | Requirement | Status | Notes |
|---|---|---|---|

## Non-functional requirements (NFR)

Qualities the system must have: performance, security, reliability, usability
and so on. Each one needs a measure, so that it can be verified.

| ID | Category | Requirement | Measure | Status | Notes |
|---|---|---|---|---|---|

## Architecturally significant requirements (ASR)

Requirements that shape the architecture: changing one later would mean
changing the system's structure. Each one names the FRs and NFRs it comes from,
and the decisions that address it.

| ID | Requirement | Derived from | Architectural impact | Decisions | Status |
|---|---|---|---|---|---|
