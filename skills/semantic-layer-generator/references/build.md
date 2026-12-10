# Build a semantic layer

1. **Choose a useful initial scope.** Use the intended consumer and outcome when known. A work question, process description, or input/output pair can guide priorities. With source materials alone, build a core of supported definitions and bindings. Ask only about choices that materially affect the work and cannot be settled from available sources. Continue with the rest.
2. **Survey the sources.** Identify what each material covers. For large sources, start with their structure and follow dependencies and discrepancies that affect the intended outputs. Note gaps that limit the chosen scope.
3. **Extract reusable rules.** Capture what changes the outcome, such as counting grain and grouping for an aggregate or matching keys and the treatment of missing or ambiguous input for a transformation. For an example pair, record the observed changes and leave their wider scope open until supported.
4. **Choose the artifact.** Inspect how the consumer will find it. With no prescribed format, start with one `semantics.md` for a small project. Split into an index and focused files when navigation or different consumers warrant it. Add machine-readable structure where a consumer or check needs it.
5. **Verify the smallest useful path.** Follow the [shared checks](../SKILL.md#stage-verify-and-activate). Use a known example when available and a neighboring case that could expose a scope or selection error. If evidence only supports a draft, deliver the supported portion and identify what is missing.

## Examples

- A handbook defines active membership and a catalog lists status codes. Bind the codes whose meaning the sources establish. Keep time windows open if they are unspecified.
- A manually corrected output drops a product ID suffix. Check the catalog or other pairs before activating that transformation. The original pair can verify that case.
