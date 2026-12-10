# Revise a semantic layer

## Diagnose

1. **Find what was used.** Start from the request and any available evidence, input, actual or expected output, trace, or feedback. Consult the project's semantic entry point and history. For a reported run, trace the actual route, source, layer version, and rule. If the version is unknown, make the attribution conditional.
2. **Find the first material divergence.** Compare expected and actual decisions or outputs with the same inputs and source state where possible. Use the table below to locate the correction. Ask for the smallest missing fact that could change the diagnosis. Continue with findings the evidence supports.

| Finding | Where to act |
| --- | --- |
| Definition, scope, or exception is wrong | Correct the canonical rule and cite the evidence. Check dependent cases and the nearest scope boundary. |
| An active rule lost its basis | Follow the [withdrawal guidance](../SKILL.md#evidence-and-scope). |
| A valid definition resolves to the wrong object | Correct the binding or selection condition if the layer owns the choice. Otherwise inspect the loader. Check an exact match and an ambiguous case. |
| The consumer had the right inputs and rule, then executed incorrectly | Locate the failing step and give a minimal reproduction. |
| A source was unavailable or incomplete | Record a temporary failure with the run. Document a persistent limit in the layer if it affects interpretation or selection. |
| A technically correct result misses the user's purpose | Check whether the layer lacks a concept or rule, or the consumer needs a change to presentation or follow-up. |

## Prepare and verify

1. **Prepare a candidate.** Make the smallest supported change to the canonical definition or binding. Update its affected references, derived artifacts, examples, and checks. Keep old interpretations and raw traces in run records or project history. For a small change, a diff and evidence reference suffice. If the diagnosis remains open, report the finding and the next check that could resolve it.
2. **Replay and check the boundary.** Reproduce the discrepancy where possible and check a neighboring case that should keep working. For a withdrawn rule, check the new outcome on affected inputs and the old outcome where evidence remains valid. Add missing regression coverage for a reproducible defect. State how any source changes limit the comparison. Follow the [shared checks](../SKILL.md#stage-verify-and-activate).

## Examples

- An expedited request uses the default map even though its own map is packaged. Check whether the selection rule or loader chose the wrong map. Replay both expedited and standard requests.
- Use approved batch prices as the reference for replaying a multiplier. If approval is withdrawn for some items, check that those items use the established fallback or stay unresolved while approved items still use the multiplier.
