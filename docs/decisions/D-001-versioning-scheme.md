# D-001: Version releases with Semantic Versioning, adapted to an app

- **Date:** 2026-12-31
- **Status:** Accepted
- **Scope:** System
- **Issue:** #2
- **Related:** none

## Context

The project needs version numbers to build a roadmap around and to say how far
along it is. It starts with a small prototype and grows until it can replace
the old finance-tracker.

[Semantic Versioning](https://semver.org) (`MAJOR.MINOR.PATCH`) defines MAJOR
by breaking changes to a public API. This is an app used by people, not by
other programs, so the numbers need meanings that fit it.

## Options considered

1. **Semantic Versioning, adapted to an app**: MINOR marks a milestone, PATCH
   marks fixes, and 1.0.0 marks a goal. Shows progress and is widely
   recognised, but its meanings differ from the official ones and have to be
   written down.
2. **Date-based versions** (such as `2027.1`): the number says when a release
   was made. Simpler, with nothing to judge, but says nothing about progress
   towards a goal.

## Decision

Option 1, with these meanings:

- **0.MINOR.0**: a roadmap milestone, released when `develop` is promoted to
  `production`.
- **0.MINOR.PATCH**: fixes released between milestones.
- **1.0.0**: the version that effectively retires the old finance-tracker.
  Every release before it is a `0.x` version.

## Reason

The roadmap needs numbers that show progress towards a goal, which dates don't.
Tying 1.0.0 to retiring the old app gives it a clear meaning.

## Consequences

- The roadmap can be planned as a series of `0.x` milestones.
- What the new app needs before it can retire the old one still has to be
  defined, through the requirements.
- What MAJOR and MINOR mean after 1.0.0 is not decided here. That needs a new
  decision when 1.0.0 is close.
