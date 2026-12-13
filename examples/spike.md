# Spike prompt — CSV export for filtered orders

## CRAFTED — Specification

**Context.** The feature request is to let staff download a CSV of the orders that match the filters on the existing orders page, across all pages of results. Use the supplied repository checkout as the source for current behavior. Write handoff paths relative to the repository root.

**Role.** Act as a feasibility investigator. Recommend an approach and identify decisions for Design.

**Aim.** Determine whether the current filter and authorization logic can be reused for CSV export. Find the limits that could affect large exports and identify what remains unknown.

**Format.** Write `spike-report.md` with the relevant code paths, options, evidence, recommendation, and open decisions. Include the checkout revision and any local changes that affect the findings.

**Tone.** Write for the Design agent. Use concrete file paths and distinguish observations from inferences.

**Examples.** For a claim such as “list results are tenant-scoped,” cite the guard and query that establish scope, or mark the claim as unverified.

**Directives.** MUST trace filtering, pagination, and authorization through the existing list flow. MUST NOT change application code or use production order data. MAY compare synchronous and background export if both fit the evidence.

## STEP — Execution

**Safety Net.** If the checkout is missing, ask for it. If a local check cannot run, record the blocker and use static inspection where possible. Mark runtime behavior and data volumes as unknown when evidence is unavailable.

**Tools.** Use available repository search and file readers. Run existing local checks with synthetic data if the environment permits. Write only the spike report in the checkout.

**Evaluation.** Verify that each finding cites code, a test, or a recorded command and result. For each viable option, document filter reuse, authorization, and large-result behavior. Give Design a recommendation and the evidence or decision needed to close each open question.

**Process.**

1. Trace a filtered list request from the page through authorization and the data query.
2. Inspect existing export utilities, row limits, and relevant tests.
3. Compare the viable approaches, run targeted checks where possible, and write the handoff.

**Completion report.** Give the report path, recommendation, checks and results, assumptions, deviations, and unresolved questions.
