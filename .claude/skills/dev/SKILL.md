---
name: dev
description: "Take a checklist task or subtask from plan to pull request. Usage: /dev BE01, /dev FE05.8"
disable-model-invocation: true
argument-hint: "<task-id>, e.g. BE01, FE04 or BE03.2"
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Agent, mcp__api-tester__*, mcp__claude-in-chrome__*
---

# Develop $ARGUMENTS

Deliver what `$ARGUMENTS` asks for, tested and in a pull request. A subtask ID (`BE03.2`) means only that
subtask; a task ID means its remaining unticked subtasks.

One session does the whole task. Planning, code and tests share context, so don't hand them to separate
agents. A subagent is worth it for a wide search across the repos, or for the final review described below.

## Read first

`docs/` and `.claude/` are in the `tshirt-docs` repository. The packages are inside it, or next to it in cloud sessions.

- `docs/CHECKLIST.md`: what is ticked and what the task depends on. If everything asked for is done, say so and stop.
- `docs/tasks/be/` or `docs/tasks/fe/`: the task document, for scope and acceptance criteria.
- The section for this task in `docs/tasks/test-strategies.md`, if there is one.
- The code itself. Several documents are older than the code: where they disagree, trust the code, then
  `docs/BACKEND-API.md` and `docs/DESIGN-PIPELINE-SPEC.md` section 9, and mention the mismatch in the summary.

## Plan

State a short plan: files to touch, decisions and signatures that matter, risks, test cases. No code outlines.
Then carry on, unless one of these applies. In that case give the
plan as far as it can be known, ask with your recommendation, and wait for the answer:

- The task document is missing, or it overlaps something already built (BE07-09, FE10 and FE05.7-10 overlap
  the mockup features in `tshirt-render` and `/admin/mockups`).
- A dependency in the checklist is not done, or the requirements can be read in ways that lead to different work.
- The change touches the database schema, payments, a release of `@tshirt-platform/shared`, or adds a
  dependency or an outside service.

## Build

Each package is its own git repository, and so is the one holding `docs/`. In every repository you change,
work on `feat/<task-id>` branched from an up-to-date `master` (the parent task's ID for a subtask), or
continue that branch if it holds current, unmerged work on this task. Old task branches were never deleted: if one
is merged or abandoned, start from `master` under another name. If the session was given another branch, use that.
Nothing is committed to `master` directly.

Commit after each subtask with a concise message and no `Co-Authored-By` line. Stage files by name: running
the backend rewrites `.medusa/types`, a build adds `.medusa/server`, and uploads land in `static/`. None of them
belongs in a commit.

Write the tests along with the code. Cover the behaviour the task promises and the ways it can fail; the list
in `test-strategies.md` is a starting point.

## Check

Read `.claude/skills/test-task/SKILL.md`: it lists the commands per package and which checks apply to what. The
task is done when the applicable ones pass, run for real against running services where they need them. Fix what
fails at its cause. If something cannot be run or fixed here, leave that subtask unticked and report the command and its output.

## Review

First tick the finished subtasks in `docs/CHECKLIST.md` and commit, so that the review covers every commit.

Every pull request gets a review before it merges, by a subagent that has not seen your reasoning. Give it the
diff against `master` and the acceptance criteria, not your conclusions. It passes when the reviewer finds no
real defect and no unmet criterion; taste and hypothetical cases don't count.

Fix what it finds, run the affected checks again and have the new diff reviewed. If the second review still
fails, push, open the pull request without merging it, and tell the user what still fails.

## Finish

1. Push each branch and open a pull request to `master` with `gh pr create` (in cloud sessions, where
   that is refused, `gh api repos/<owner>/<repo>/pulls`): what changed and why, how it was
   checked with real results, and what is left. For a single subtask, push, and open the pull request only
   when the parent task is complete or the user asks.
2. Merge as the merge rule in the root `CLAUDE.md` says. What does not meet it stays open; say which condition failed.
3. Reply with the pull request links, the test results and anything the user must decide.
