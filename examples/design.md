# Design prompt — CSV export for filtered orders

## CRAFTED — Specification

**Context.** Staff need a CSV download of all orders matching the current orders-page filters, across all pages of results. Use `spike-report.md` and the repository checkout as inputs. Resolve paths relative to the repository root.

**Role.** Act as the feature designer. Choose an approach within confirmed requirements and flag decisions that require the maintainer.

**Aim.** Produce a design that an Implement agent can follow and verify. Define how the export preserves the list flow’s filter semantics and authorization.

**Format.** Write `design.md` with the chosen approach and rationale, user flow, component and data changes, CSV contract, scope, and acceptance tests. Give each acceptance criterion an ID and an observable expected result.

**Tone.** Write for the maintainer and Implement agent. Use repository terminology and identify decisions that are still open.

**Examples.** A fixture with matches on two pages should export all matching authorized rows exactly once. An order belonging to another tenant should be absent, even when it matches the filters.

**Directives.** MUST specify eligible columns, ordering, CSV quoting and spreadsheet formula handling, access checks, limits, and empty and failed export behavior. MUST ground decisions in the spike and current code. MUST NOT implement the feature. SHOULD reuse existing filters and access checks where feasible.

## STEP — Execution

**Safety Net.** If the spike report is missing, request it. If checkout changes invalidate a material spike finding, verify the affected path and record the updated evidence. Flag any unresolved decision that affects access, data exposure, or expected behavior before implementation approval.

**Tools.** Use the spike report, repository search, existing tests and product requirements. Write only the design document in the checkout.

**Evaluation.** Check that the proposed flow has explicit access and filter semantics, a concrete CSV contract, and a documented response to oversized requests. Verify that the acceptance tests cover filtered results across pages, cross-tenant exclusion, empty results, and CSV encoding and formula handling. Each case must name the setup and expected result.

**Process.**

1. Review the spike evidence and confirm the relevant code paths.
2. Choose the approach and specify the user flow, data contract, boundaries, and failure behavior.
3. Translate decisions into acceptance criteria and send the design to the maintainer for approval.

**Completion report.** Give the design path, decisions and rationale, acceptance criteria reviewed, deviations, and any questions blocking approval.
