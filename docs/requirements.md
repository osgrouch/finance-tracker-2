# Requirements

What Finance Tracker 2 must do (functional requirements), how well it must do
it (non-functional requirements), which requirements shape the architecture
(architecturally significant requirements) and what limits the system must obey
(constraints).

[Use cases](use-cases/README.md) describe how the requirements come together to
reach a user's goal. User stories describe a piece of work that delivers part
of a use case, live in GitHub Issues and reference the requirement IDs below.

## Rules

- IDs are permanent. Never renumber or reuse one, because issues and
  decisions refer to them.
- To drop a requirement, set its status to Withdrawn and say why in Notes.
  Don't delete the row.
- Status is one of: Proposed, Accepted, Withdrawn.
- Write each requirement as one specific, testable statement: "The system
  shall ...". Constraints don't need that wording, but must also be specific
  and possible to check.
- Every requirement names its source: where it came from, such as a use case
  (UC-001), the old finance-tracker or Oscar.
- Say what is needed, not how to build it. Design choices go in the
  [decision log](decisions/README.md).

## Constraints (CON)

Design decisions with zero degrees of freedom: they are imposed on the project,
so there is nothing to choose. Each one names its source, such as a law, an
outside service or a fixed budget. If there were real options to choose from,
it's a decision and goes in the [decision log](decisions/README.md).

| ID | Constraint | Source | Status | Notes |
|---|---|---|---|---|

## Functional requirements (FR)

What the system does.

| ID | Requirement | Source | Status | Notes |
|---|---|---|---|---|

## Non-functional requirements (NFR)

How well the system does it. Each NFR addresses one quality attribute (QA)
from the list below, and needs a measure so that it can be verified.

| Quality attribute | Covers |
|---|---|
| Performance | Response times and use of resources |
| Security | Protecting data and access, including privacy |
| Reliability | Staying available, keeping data correct and recovering from failures |
| Usability | How easily people can use it, including accessibility |
| Maintainability | How easily it can be understood, tested and fixed |
| Modifiability | How easily features can be added, changed or removed |
| Monitorability | How easily its health, errors and activity can be seen while it runs |
| Integrability | How easily new components or outside services can be connected to it |
| Compatibility | Working correctly alongside other systems and exchanging data with them |
| Portability | Running on different browsers, devices and hosts |

Add to this list if an NFR doesn't fit any of them.

| ID | Quality Attribute | Requirement | Measure | Source | Status | Notes |
|---|---|---|---|---|---|---|

## Architecturally significant requirements (ASR)

Requirements that shape the architecture: changing one later would mean
changing the system's structure. Each one names the constraints, FRs and NFRs it
comes from, and the decisions that address it.

The ARCH role derives these from the constraints, FRs and NFRs recorded above.

| ID | Requirement | Derived from | Architectural impact | Decisions | Status |
|---|---|---|---|---|---|
