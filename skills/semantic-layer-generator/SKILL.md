---
name: semantic-layer-generator
description: Build or revise a semantic layer from sources, examples, run traces, or feedback. Use to capture reusable definitions, mappings, and rules for interpretation or transformation. For tasks that only consume an existing layer, follow the project's workflow.
---

# Semantic Layer Generator

Produce a project artifact that says what concepts mean, where to find them, and when rules apply.

- For a new layer, read [Build](references/build.md).
- For changes to an existing layer, read [Revise](references/revise.md).

## Evidence and scope

For each material claim, record what it means or does, when it applies, what it binds to, and evidence you can cite. Include source versions, decisions, or exceptions that affect use. Use stable IDs where consumers or checks refer to rules.

Identify what each source can establish. A specification describes intended behavior, a catalog defines allowed values, code shows the implementation at a revision, and a trace shows a particular run. An authorized decision can settle the intended meaning. When sources disagree, compare their objects, conditions, dates, and versions. Keep distinct variants with clear applicability. If confirmed rules overlap, document and apply supported precedence or keep both bases and leave the affected choice open. Continue with unaffected work.

Activate rules only within their confirmed scope. Keep observations outside active selection and label hypotheses as assumptions for specific conditional uses. Require evidence before extending a rule. Keep one canonical definition and derive or link aliases, routes, examples, and other forms from it.

When evidence is withdrawn, expires, or proves wrong, exclude the rule from selection wherever it lacks valid support. For those inputs, prefer a supported replacement, then an applicable project fallback. Leave the choice unresolved if neither applies. Keep the former basis in history. Reactivation requires new evidence for the affected scope. If access is temporarily lost while the prior evidence remains valid, keep using it within its known scope and record what could not be rechecked.

## Project boundary

Use the project's artifact, format, and consumer entry point where available. Semantic artifacts can include definitions or mappings expressed in code. Limit changes to the layer and its checks unless the user authorizes broader work. For a consumer defect outside the request, report its location and a minimal reproduction. Follow the user's authorization for publication and external changes.

## Stage, verify, and activate

1. **Stage the candidate.** Use the project's staging workflow or an isolated copy to keep the candidate away from paths consumers read automatically.
2. **Verify the candidate.** Check each new or changed version for the affected scenarios and reuse project validators where available. Check syntax, reference resolution, bindings, rule selection, and agreement with derived artifacts as relevant. Check material claims in prose against their sources. For a deterministic example, compare affected outputs with an independent expectation when available. Use expectations derived from the rule or implementation under test only as consistency checks. When you can run the consumer, use its normal entry point with the staged candidate and verify which version or rule loads. Use fixtures or authorized read-only checks.
3. **Activate after required checks pass.** If the consumer is unavailable, report the entry point and mark its verification pending. Block activation if that check is required for the affected scenarios. If a required check fails, fix the candidate and rerun the affected checks, including the failed one. If any required check still fails or cannot run, keep the prior version active if one exists. Deliver the candidate as an inactive draft or unapplied diff and identify the blocker.

- If a required check fails after activation, reverse only your activation changes. If you cannot safely reverse them, report what is active and which use is blocked.
- If the active version still serves a rule with invalidated evidence, stage and verify a narrow deactivation where the project supports it. If you cannot deactivate the rule safely, mark the affected inputs unresolved and report what the active version still returns.

## Handoff

Report the artifact location, how to use it, its scope, open decisions, activation status, and checks that passed, failed, or were unavailable. State what the checks established. Identify the version by commit, file, rule reference, or fingerprint as appropriate. Give the user a real task to assess meaning and usefulness. Tie any confirmation they provide to the version and scenarios they tested.
