# Workflow

How work moves from idea to done in this project. Oscar leads and approves;
Claude builds. Work happens in small steps, and nothing is built until we
share an understanding of what we're building and why.

## Overview

| Step | Board status | What happens |
|---|---|---|
| 1. Define | Backlog | Requirements, then stories and tasks |
| 2. Understand | Backlog | Agree what we're building and why |
| 3. Approve | Backlog → Building | Oscar approves; a branch is created |
| 4. Build | Building | Small steps: build, review, iterate, commit |
| 5. Validate | Validating | PR opened; every criterion checked |
| 6. Done | Done | PR merged into `develop`; issue closed |

## 1. Define

- Requirements go in [requirements.md](requirements.md), numbered CON-001
  (constraint), FR-001 (functional), NFR-001 (non-functional) and ASR-001
  (architecturally significant).
- Goals with several steps or unclear error paths are worked through as
  [use cases](use-cases/README.md), which help define its requirements and
  user stories.
- User stories that implement those requirements are opened as issues from
  the `User story` form. They reference the requirement IDs they cover.
- Related tasks are opened from the `Task` form, and bugs from the `Bug` form.
- Priority and Size are set on the board.

## 2. Understand

Before anything is built, Oscar and Claude agree what the issue delivers and
why. The result is written down:

- The **issue** is updated with the agreed acceptance criteria, out-of-scope
  items and notes.
- Consequential choices go in the decision log,
  [decisions/](decisions/README.md), one file per decision. The decision
  records the issue it came from, and Claude comments on that issue
  "Recorded as D-NNN" with a link, so each points to the other.
- Claude posts a **plan comment** on the issue consisting of small steps, as a
  checklist. This tracks progress between commits.

### Tasks and steps

A **task** is work worth tracking on its own, such as setting up CI. It gets
its own issue and is linked to its story as a sub-issue when it has one.

A **step** is one small piece of building a story or task. Steps live as a
checklist in the issue's plan comment (see below), not as issues. This keeps
stories from turning into piles of tiny issues.

## 3. Approve

Oscar gives a clear go-ahead. Only then does Claude start building. The issue
moves to **Building**, and a branch for the issue is created from `develop`.

## 4. Build

Building is a loop, repeated for each step in the plan:

1. Claude builds the step.
2. Oscar reviews the code, asks about anything he's unsure of, and edits as
   he sees fit. Claude re-reads files before continuing, since they may have
   changed.
3. We iterate until Oscar says the step is ready.
4. The step is committed, by either of us. Every commit Claude contributed to
   carries the co-author trailer:
   `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`
5. The step is ticked in the plan comment, and we move to the next one.

Each step updates the docs it affects in the same commit. Documentation is
not left until the end.

### When the plan turns out wrong

If the story turns out too big, or an assumption fails, we stop and go back
to step 2: update or split the issue and revise the plan.

A bug found along the way gets its own `bug` issue, unless it's in the code
being written in the current step.

## 5. Validate

When every step is done, a pull request is opened from the issue's branch
into `develop`, with `Closes #<issue>` in its description, and the issue
moves to **Validating**.

We check each acceptance criterion (or "Done when" item) and tick it in the
issue with a note saying how it was checked, for example "test X passes" or
"checked manually in Firefox". Anything that fails goes back to Building.

## 6. Done

When every criterion is met, the PR is merged into `develop`. The issue
closes and moves to **Done**, and we pick the next issue.

## Branches

| Branch | Purpose |
|---|---|
| `develop` | Default branch. All work is merged here through PRs. |
| `production` | What Vercel deploys. |
| Issue branches | One per issue, created from `develop`, merged back by PR. |

Issue branches are named `<issue-number>-<short-description>`, in lowercase
with hyphens, for example `12-csv-import`.

`develop` is promoted to `production` by a pull request from `develop` into
`production`, once a set of stories has been validated and merged into
`develop`. Oscar decides when a set is ready.

## Commit messages

Commit messages follow
[Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): summary
```

- **Type** is one of the types below.
- **Scope** is optional: the area of the app (`transactions`, `budgets`) or of
  the repo (`readme`, `github`, `claude`).
- **Summary** is written in the imperative mood: "add readme", not "adding
  readme" or "added readme".

| Type | Use for | Example |
|---|---|---|
| `feat` | Something new the user can do | `feat(transactions): add CSV import` |
| `fix` | A bug fix the user would notice | `fix(budgets): correct monthly rollover` |
| `docs` | Documentation only | `docs(readme): add project context` |
| `refactor` | Code change with no change in behaviour | `refactor(api): split transaction service` |
| `test` | Adding or fixing tests only | `test(import): cover duplicate rows` |
| `build` | Dependencies, build tooling | `build: add vitest` |
| `ci` | CI configuration (GitHub Actions) | `ci: run tests on pull requests` |
| `chore` | Repo upkeep that fits nowhere else | `chore(github): add issue forms` |

`feat` and `fix` are only for changes a user would notice. Documentation,
tooling and repo setup use their own types, even when they add something new.

Enforcement: not yet. Once skeleton code exists, we plan to add a
commit-message linter (such as commitlint) that rejects other types.
