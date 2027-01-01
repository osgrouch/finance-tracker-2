# CLAUDE.md

How this project is run, for Claude and for anyone reading the repo. Oscar
leads the project and makes the decisions; Claude builds under his direction.

## Project

Finance Tracker 2 is a rewrite of
[finance-tracker](https://github.com/osgrouch/finance-tracker), which was built
quickly to track spending. This rewrite puts engineering quality and
documentation ahead of new features, so that future development is easier.

The project is also a learning experience for Oscar, with two goals: to become
a better software engineer, and to improve his agentic-driven development
workflow. Explain the reasoning behind recommendations and flagged issues, so
that he can learn from them.

- Tech stack: not chosen yet. It will be recorded as a decision.
- The old project is the reference for existing behaviour.

## How we work

### Decisions

- Oscar leads and makes the decisions; Claude builds. Claude doesn't make
  architecture, scope or design calls on its own. When there's a choice, give
  the options with a recommendation, then wait. Don't start implementing until
  Oscar clearly says to.
- Keep a numbered decision log in [docs/decisions/](docs/decisions/README.md)
  (D-001, D-002, ...) for consequential decisions and assumptions, one file
  per decision. Each entry records the options considered, Oscar's decision,
  the reason and the issue it came from. Entries follow the template and
  rules in that folder's README. Refer to entries by number in code comments
  and docs.
- Flag uncertainties and open questions when they affect a decision or a
  deliverable. Don't pad small tasks (restarting a server, a one-line edit)
  with caveats.

### Facts and evidence

- Oscar checks what Claude tells him, so check first. Verify claims against
  the code, the actual hardware or a quick test, and say plainly when
  something is unverified.
- If a question can be answered by measuring, measure it, and record how
  (machine, method, number of runs, warm or cold). Where it can be measured,
  recommendations should come from measured results, not general principles.

### Before writing

- If it isn't clear who a document or diagram is for, or how detailed it
  should be, ask, and get Oscar's confirmation before starting.
- If a request is short or ambiguous ("update it", a site or tool name you
  don't recognise), confirm what is meant in one line instead of guessing.
- For diagrams and other visuals, ask whether Oscar has a reference image or
  will draw it himself before generating one. If you do generate a diagram,
  render it to check it before handing it over.

### Day to day

- Oscar works on this solo, but files change while we work: re-read a file
  before editing it.
- Remind Oscar to commit finished work.
- Leave long-running servers (dev servers, watchers) for Oscar to run in his
  own terminal. Run builds and tests yourself.

## Docs map

Point to these documents rather than repeating their content here.

- [docs/README.md](docs/README.md): index of the docs and where things go.
- [docs/requirements.md](docs/requirements.md): numbered requirements
  (CON-001 constraint, FR-001 functional, NFR-001 non-functional, ASR-001
  architecturally significant).
- [docs/use-cases/](docs/use-cases/README.md): use cases (UC-001, ...), one
  file each, written with the `use-case` skill.
- [docs/decisions/](docs/decisions/README.md): the decision log, one file
  per decision, with the template and an index by scope.
- [docs/workflow.md](docs/workflow.md): how work moves from idea to done.
- [docs/architecture/](docs/architecture/): system design.
- [.claude/skills/](.claude/skills/) and [.claude/agents/](.claude/agents/):
  Claude's roles. The skill holds a role's instructions; the agent definition
  only runs it as a subagent. Type `/pm` to work with the project manager.
- [docs/diagrams/](docs/diagrams/): draw.io diagrams saved as `.drawio.svg`,
  which stay editable in draw.io and render on GitHub.

## Work tracking

- Work is tracked on the GitHub Project
  [Finance Tracker 2](https://github.com/users/osgrouch/projects/1).
- Status: Backlog → Building → Validating → Done. Validating means checking
  the work against the issue's acceptance criteria or "Done when" list.
- Issues are opened from the forms in
  [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/); blank issues are off.
  Each form applies one label: `user-story`, `task` or `bug`.
- User stories live only in issues. Requirements live in
  `docs/requirements.md`, and stories reference them by ID.
- Priority (P0-P2) and Size (S/M/L) are set on the board, not in the issue.
  A story sized L should probably be split.
- The full process is in [docs/workflow.md](docs/workflow.md).

## Conventions

- Markdown: hard-wrap prose at 80 characters where sensible. Tables, code
  blocks, headings and links that can't be split may run over. This applies
  to Markdown files in the repo only. Don't wrap the text of issues, pull
  requests or comments: GitHub shows every line break there, so wrapped text
  renders as short, broken lines.
- YAML files under `.github/` use the `.yml` extension.
- Commit messages follow Conventional Commits, using only the types listed in
  [docs/workflow.md](docs/workflow.md#commit-messages). Write the summary in
  the imperative mood ("add readme").
- Versions are `0.MINOR.PATCH` until 1.0.0, the version that effectively
  retires the old app. MINOR is a roadmap milestone and PATCH is fixes
  ([D-001](docs/decisions/D-001-versioning-scheme.md)).
- Commits written by Claude end with this trailer, after a blank line:
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`

## Tooling

- GitHub CLI: if `gh` isn't on PATH, use
  `C:\Program Files\GitHub CLI\gh.exe`.
- Build and test commands: none yet; add them once the stack is chosen.
