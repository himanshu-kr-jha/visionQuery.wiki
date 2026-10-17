# Development Workflow

The authoritative rules are in [`CLAUDE.md`](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/CLAUDE.md); this page explains them for people.

## Planning

Work is GitHub issues.
Each milestone is an issue labelled `milestone`, and each piece of work is a sub-issue labelled `task` (or `spike` for investigations).
Every task has acceptance criteria written so a test can check them.
Work proceeds in order: the lowest open task of the earliest open milestone, unless there is a reason to change it.

## The team

Development is done by a team of Claude Code agents, defined in [`.claude/agents/`](https://github.com/himanshu-kr-jha/visionQuery/tree/develop/.claude/agents), coordinated by the main session acting as tech lead.

| Agent | Model | Role |
|---|---|---|
| **tech lead** (main session) | | Picks the issue, hands it through the team, opens and merges the PR, escalates to the human owner. |
| **senior-developer** | Opus | Builds features and spikes, test-first, on the issue's branch. |
| **developer** | Sonnet | Fixes what the tester, the reviewer or CI finds, and bug issues. Never widens scope. |
| **tester** | Sonnet | Verifies a branch before any PR exists: full checks, real coverage of each acceptance criterion, end-to-end use. Never edits code. |
| **pr-reviewer** | Opus | Reviews the PR against the issue, glossary and ADRs, judges product impact, gives the merge verdict. Never edits code. |

```mermaid
flowchart LR
    lead([tech lead picks issue]) --> sd[senior-developer<br/>builds test-first]
    sd --> t{tester}
    t -- not ready --> dev[developer fixes]
    dev --> t
    t -- ready --> pr([tech lead opens PR])
    pr --> r{pr-reviewer}
    r -- findings --> dev2[developer fixes]
    dev2 -- code changed --> t
    dev2 -- no code change --> r
    r -- ready to merge --> m([CI green: squash-merge, issue closes])
```

How the team keeps moving:

- **Pipelined.** The senior-developer hands an issue back and starts the next one straight away in its own git worktree, while the tester, developer and pr-reviewer finish the previous one. No two agents share a working tree.
- **Two fix rounds at most.** After two rounds of fixes, only security or correctness defects still block. Every other finding is filed as one follow-up issue under the same milestone, and the PR merges.
- **One stack-test run per PR.** The tester runs the slow full-stack tests on each PR head; the pr-reviewer runs `make check` and reads the change.
- **Docs and config changes** are checked by the pr-reviewer alone, with no tester run.

A security or correctness defect left after two rounds, or anything that would change an ADR, a glossary term or an issue's acceptance criteria, goes to the human owner instead of being decided by the team.
Hand-backs and verdicts are posted on the PR (or on the issue before the PR exists) so the history is visible.

## Test-driven

1. Write a test for an acceptance criterion and watch it fail.
2. Write the least code that makes it pass.
3. Refactor with the tests green.

An issue is closed only by a merged pull request whose CI is green and whose tests cover all its acceptance criteria.
Bugs start with a failing test that reproduces them as closely as possible to how an Operator would hit them.

## Branches

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    branch feature/2-uv-workspace
    commit id: "test + feat"
    checkout develop
    merge feature/2-uv-workspace
    branch release/v1.0.0
    commit id: "release fixes"
    checkout main
    merge release/v1.0.0 tag: "v1.0.0"
    checkout develop
    merge release/v1.0.0
```

| Branch | Purpose |
|---|---|
| `main` | Released code only. Every merge is a release, tagged `vMAJOR.MINOR.PATCH`. |
| `develop` | Integration. The default branch; every feature PR targets it. |
| `feature/<issue>-<slug>`, `fix/...`, `chore/...`, `docs/...` | Short-lived work branches from `develop`. |
| `release/vX.Y.Z` | Cut from `develop` when a version is complete; only fixes; merged into `main` and back into `develop`. |
| `hotfix/vX.Y.Z` | Urgent fixes from `main`, merged into `main` and `develop`. |

Nobody pushes directly to `main` or `develop`; both require a pull request.
Feature PRs are squash-merged; releases use merge commits.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): imperative subject`.

- Types: `feat`, `fix`, `test`, `refactor`, `docs`, `chore`, `ci`, `build`, `perf`.
- Scope: the package or area (`memory`, `perception`, `web`...).
- The body references the issue (`Refs #12`); the PR description closes it (`Closes #12`).

Commits, PRs, issues and comments carry no AI-agent attribution of any kind.

## Pull requests

Every PR uses the template: what changes for the product, how it was built test-first, and a checklist.
Before merging:

- All CI checks pass (lint, format, type check, import contracts, tests).
- The tester said "ready for PR" on the latest code change; until CI exists, its verdict on the final commit stands in for CI (for docs-only or config-only changes, the pr-reviewer's verdict does).
- The pr-reviewer said "ready to merge", or two fix rounds are done, no security or correctness finding remains, and the rest is filed as a follow-up issue.
- Review threads are resolved.

## Releases

When every milestone of a version is closed, cut `release/vX.Y.Z` from `develop`, fix only what blocks the release, merge into `main`, tag it, and merge back into `develop`.

## Glossary and decisions

New domain concepts go into `CONTEXT.md` as they appear.
Decisions that are hard to reverse, surprising and the result of a real trade-off get an ADR.
