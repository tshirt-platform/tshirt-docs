---
name: check-status
description: "Report checklist progress. Usage: /check-status or /check-status BE03"
disable-model-invocation: true
argument-hint: "[task-id], blank for all"
disallowed-tools: Edit, Write, NotebookEdit
---

# Checklist status: $ARGUMENTS

Read `docs/CHECKLIST.md` and count the `[x]` and `[ ]` boxes yourself; the summary table at the end of that file
is out of date. Skip the legend line. Take dependencies from the dependency graph there.

- **No task ID:** done/total per task in one table grouped by phase, the overall figure, then the unfinished
  tasks whose dependencies are done.
- **With a task ID:** its subtasks with their state, whether its dependencies are done, and the next one to do.

If a task has no document under `docs/tasks/`, say so (the DP tasks share `docs/DESIGN-PIPELINE-SPEC.md`).
