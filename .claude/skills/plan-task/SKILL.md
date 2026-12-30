---
name: plan-task
description: "Plan a checklist task without changing anything. Usage: /plan-task FE04"
disable-model-invocation: true
argument-hint: "<task-id>, e.g. BE03, FE04"
disallowed-tools: Edit, Write, NotebookEdit
---

# Plan $ARGUMENTS

Produce a plan the user can approve or correct. Change no files.

Read the task in `docs/CHECKLIST.md`, its document under `docs/tasks/`, its section in
`docs/tasks/test-strategies.md`, and the code it touches. Some documents are older than the code: check that
what they describe still exists, and that the work has not already been done another way.

Cover, briefly:

- **State**: which subtasks remain and whether the dependencies are done.
- **Changes**: per subtask, the files to create or modify and the signatures, data shapes or routes that matter.
  Record decisions, not code.
- **Order**, when one subtask depends on another.
- **Risks and edge cases** specific to this task.
- **Tests** that would prove it works.
- **Questions** only the user can answer, each with your recommendation.

End by pointing to `/dev $ARGUMENTS`.
