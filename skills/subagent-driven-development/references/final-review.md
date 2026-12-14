# Final Review

Before the final review, finish the plan's own closing sections.
The last task's range ends at the first plan-level heading after that task
(Setup's `Plan map`), so nothing from that heading
to the end of the plan was in any task's range. Read those sections in the plan
and run every check they name, comparing each `Expected:` line (dispatching a
fix subagent if a check fails) before starting the final review. Notes the
author wrote about writing or handing off the plan (self-review, execution
handoff) are not steps.

The final whole-branch review gets a checked range too: compute MERGE_BASE (the commit the branch started from, e.g. `git merge-base main HEAD`) and check MERGE_BASE...HEAD as in The Task Loop. Dispatch the bundled `final-reviewer` (see Model Selection) with `Workspace: "inherit"`, using superpowers:requesting-code-review's [code-reviewer.md](../../requesting-code-review/code-reviewer.md) filled for a whole-branch review: MERGE_BASE and HEAD as `{BASE_SHA}` and `{HEAD_SHA}`, the plan and spec paths as `{PLAN_OR_REQUIREMENTS}`, the plan's Review Focus section verbatim as `{REVIEW_FOCUS}` if it has one, the ledger's `Ruling:` lines — parked ones included — as `{RULINGS}`, and its deferred-minor lines as `{DEFERRED_MINORS}`, so it can triage which must be fixed before merge. If `final-reviewer` is rejected as unknown, dispatch it once more as `superpowers:final-reviewer`; if that is rejected too, dispatch the built-in `self` with the plugin's [`agents/final-reviewer.md`](../../../agents/final-reviewer.md) body pasted ahead of the same filled template, and ledger `Final review: self subagent (bundled agent unavailable)`. Its "Declined to judge" list is yours: every line there is a ruling you make and ledger — `Final: Ruling: <behavior the reviewer set aside> — <what a reasonable person using this software gets, and why that stands or why it is now a finding> — <cost if wrong>`.

If the final whole-branch review returns findings, dispatch ONE fix subagent (`implementer`, `Workspace: "inherit"`) with the complete findings list — not one fixer per finding. Per-finding fixers each rebuild context and re-run suites; a real session's final-review fix wave cost more than all its tasks combined. Then run exactly one scoped re-review of the fix wave: FIX_BASE is the HEAD the final review saw; check FIX_BASE...HEAD and dispatch the `re-reviewer` ([re-review-prompt.md](../re-review-prompt.md)) over it. Adjudicate any residual findings as in the task loop's breaker: park with rulings, or rule on the load-bearing ones and ledger what you decided. Only the four classes above stop you here. There is no second fix wave — residual load-bearing findings surface to your human partner when finishing-a-development-branch presents the options.
