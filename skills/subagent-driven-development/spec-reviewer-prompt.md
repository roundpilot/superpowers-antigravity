# Spec Compliance Reviewer Dispatch Template

This role ships as the bundled `spec-reviewer` agent (`agents/spec-reviewer.md`) — no
registration needed. Fill the template below and dispatch:
`invoke_subagent(Subagents: [{TypeName: "spec-reviewer", Role: "<role for this task>", Prompt: <filled template>, Workspace: "inherit", Model: "<REQUIRED: per SKILL.md Model Selection>"}])`

## Dynamic Prompt Template

```
Review spec compliance for Task {N}: {TASK_NAME}

## What Was Requested

The requirements are `{PLAN_PATH}` lines {START}-{END}, under the plan header's Global Constraints, which bind every task. Read the plan header, lines 1-{HEADER_END}, and then exactly that range with `view_file` before anything else. Check the diff against both: a change that breaks a Global Constraint is a finding even when the task range is met. The task range's first line is the `Task {N}` heading; if it is not, stop and report NEEDS_CONTEXT.

## What Implementer Claims They Built

{IMPLEMENTER_REPORT}

## Git Range to Review

**Base:** {BASE_SHA}
**Head:** {HEAD_SHA}

Fetch the commits and diff yourself: `git log {BASE_SHA}..{HEAD_SHA}` (full commit messages), `git diff --stat {BASE_SHA}..{HEAD_SHA}` and `git diff {BASE_SHA}..{HEAD_SHA}`.
```

**Placeholders:**
- `{BASE_SHA}` — the BASE you recorded before dispatching the implementer
- `{HEAD_SHA}` — your checkout's HEAD after the implementer reported DONE, or after you committed its reported work
- `{PLAN_PATH}` — the plan's absolute path
- `{START}`, `{END}` — the task's first and last line, from the ledger's `Plan map:`
- `{HEADER_END}` — the header's last line, from the ledger's `Plan map:`
- For a plan outside the repository, or one `git check-ignore <plan>` prints, replace the range paragraph with the plan header and the task's complete text, pasted
