# Revise a semantic layer

1. **Locate the rule and version used.** Start from the change request, evidence, or user feedback. Read the project's semantic entry point and relevant files or history. For a reported run, use whatever input, output, trace, and expected behavior are available. Follow the trace to the resolved route, source, revision, and rule when those details exist. If the run's version is unknown, make the attribution conditional and proceed with findings the current evidence supports.
2. **Trace the first material divergence.** Compare expected and actual decisions or outputs with the same inputs and source state where possible. Distinguish definition and scope, source or rule selection, source availability, consumer execution, and presentation. A numerically consistent result can still use the wrong concept or miss a distinction that matters to the user. Ask for the smallest missing piece that could change the diagnosis, such as the resolved mapping, one expected record, or a decision about a conflicting rule.
3. **Change the canonical artifact when justified.** Apply the supported correction in the narrowest valid scope. Update affected references, derived artifacts, examples, and checks through the project's normal workflow. Keep old interpretations and raw traces with the run or existing history. Use a diff and evidence reference for a small change. When the result is a diagnosis or a question, deliver the finding and next discriminating check.
4. **Replay and check the boundary.** Reproduce the original discrepancy when possible, then check a neighboring input that must preserve its behavior. Add a targeted regression to existing checks when a reproducible defect is uncovered and coverage is missing. If the source state changed, say how that limits comparison. Verify selection through the normal entry point when accessible, including which layer version was used. Summarize changes, evidence, affected consumers, checks, and the meaningful task to rerun.

## Where the correction belongs

| Finding | Action |
| --- | --- |
| Meaning, applicability, or exception is wrong | Fix the canonical rule and its basis. Check dependent cases and the nearest scope boundary. |
| A valid definition resolves to the wrong object | Fix the binding or selection condition when it belongs to the layer. Check the exact match and an ambiguous case. |
| The consumer had the right input and rule, then executed incorrectly | Identify the failing step and a minimal reproduction. Change consumer code when that work is included in the request. |
| A source was unavailable or incomplete | Record temporary failures with the run. Capture a persistent limit in the layer when it affects interpretation or selection. |
| The output was technically correct but missed the user's purpose | Determine whether the layer lacks a concept or decision rule, or whether the consumer needs to change its presentation or follow-up. |

## Examples

- An expedited request used the default mapping even though a separate mapping was packaged. Check the mapping selected through the ordinary entry point. Diagnose whether the selection rule is wrong or the loader skips a valid rule. On replay, verify the selected mapping and check that a standard request still uses its original route.
- A multiplier reproduces the approved values for one batch. Use that output as an independent reference for replay of that batch and retain the multiplier within the confirmed scope. If a new batch has no basis for recalculation, follow its existing rule or leave the decision open. A successful replay establishes the behavior for the known batch.
