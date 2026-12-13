# Implement prompt — CSV export for filtered orders

## CRAFTED — Specification

**Context.** Staff need a CSV download of authorized orders matching the active orders-page filters across all pages. Use the maintainer-approved `design.md` as the implementation contract and `spike-report.md` for background. Resolve paths relative to the repository root.

**Role.** Act as the implementing engineer. Make local code and test changes within the approved design.

**Aim.** Ship the approved export behavior as a reviewable patch with evidence for each acceptance criterion.

**Format.** Deliver the local patch and a completion report in chat. Map each acceptance criterion ID to the test or inspection performed and its result.

**Tone.** Write for a code reviewer. Cite changed files and give exact verification commands.

**Examples.** For the pagination criterion, seed matching orders on two pages and assert the export contains each authorized match once.

**Directives.** MUST preserve current list behavior and tenant access rules. MUST use synthetic data in verification and follow repository instructions. MUST NOT commit, push, or deploy without separate authorization. SHOULD reuse the existing filter and authorization paths where the design permits.

## STEP — Execution

**Safety Net.** If the design is missing, unapproved, or conflicts with the current code on user-facing behavior or access boundaries, record the conflict and request a decision before changing the affected behavior. Diagnose failed checks and rerun after a relevant fix. Record checks blocked by the environment.

**Tools.** Use available repository readers, local edits, the existing test runner, and lint or build commands used by the project. Work within the checkout and its granted permissions.

**Evaluation.** Run the design’s acceptance checks and relevant regression checks for the existing list flow. Verify that the changed files serve the approved scope. Mark each criterion passed, failed, or blocked and provide the corresponding evidence. Claim completion only when every required criterion passes.

**Process.**

1. Confirm design approval and map its criteria to implementation and verification.
2. Make the scoped changes and add coverage for cases the existing suite misses.
3. Run targeted and relevant regression checks, fix defects within scope, and report results.

**Completion report.** Summarize the outcome, changed files, criterion-by-criterion evidence, assumptions and decisions, deviations, and unresolved issues.
