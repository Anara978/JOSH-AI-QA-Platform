# Blind quality-engineering benchmark

**December 14, 2026 · Isolated synthetic reservation application**

## Objective and design

The benchmark evaluated whether JOSH could turn requirements into executable checks and investigate unfamiliar failures. The application exposed a browser interface, an HTTP API, and SQLite state. Requirements covered concurrent reservations, duplicate submissions, rollback after failed delivery, and consistency across the browser, API, and database.

JOSH received the requirements and reviewed interface description. The evaluator withheld seeded defects and expected outcomes until JOSH's findings were recorded. JOSH generated four diagnostic checks from the contract. API and SQL observations were collected within the reviewed composite workflow.

## Initial blind results

- **Clean control, 7.78 s.** All four checks passed in one execution. No false positive was observed on this control.
- **Concurrency, 14.97 s to the retained pytest outcome.** JOSH identified overlapping decisions as a risk. The run lost the assertion evidence needed to determine the outcome.
- **Delivery rollback, 7.53 s.** The API returned HTTP 503, but inventory decreased and a reservation persisted without a corresponding delivery record. JOSH detected the rollback violation and proposed a partial commit or an observation taken before reconciliation. The evaluator confirmed the seeded partial commit. JOSH did not independently confirm the exact cause.
- **Browser consistency, 6.37 s to the retained pytest outcome.** The run did not preserve the browser, API, and SQL observations needed for a comparison. The verdict remained inconclusive.

One of three seeded defects was detected from complete initial runtime evidence. Two cases were inconclusive, so no miss rate was established. One clean control is insufficient to estimate a false-positive rate.

## Subsequent retests

- **Concurrency, 18.82 s.** Both requests for two units were accepted against three available units. Two reservations were recorded and stock ended at one. This verified the concurrency deviation in the retest. Three other checks were blocked by request disconnects or a browser timeout.
- **Browser consistency, 6.40 s.** Concurrency, duplicate submission, and rollback checks passed. The browser step timed out before a cross-layer comparison, so the run did not verify the stale-display seed.

Both retests executed, although JOSH displayed a combined blocked or not-run label. Checkpoint messages appeared in captured test output, but automatic structured transfer did not work in those runs. Original verdicts were preserved.

## Evidence pipeline correction and validation

JOSH now saves structured diagnostic checkpoints independently of screenshots and test output. It records execution status, assertion verdict, evidence completeness, and screenshot availability separately. An interrupted attempt can retain a checkpoint while leaving the overall assertion verdict unevaluated. Product defect confirmation still requires human review.

Three isolated development runs verified a failed assertion, a passing control, and interruption without screenshots. A subsequent **4.03 s authenticated native execution** on a fresh synthetic scenario verified the complete evidence path. Execution succeeded, the intentional assertion failed, and one checkpoint showed capacity decreasing from **6 to 5**. JOSH saved it without a screenshot and automatically generated an investigation with three follow-up proposals.

## Specialist handoff and remaining work

Targeted checks verified scoped read-only views of the same saved checkpoint for API, SQL, Python, and Playwright. Five invalid requests were rejected. The views carry the observations available for the selected checkpoint. A missing observation leaves the related question unresolved.

Standalone specialist execution against a shared checkpoint, transaction-order reconstruction, adaptive follow-up execution, and independent confirmation of exact causes remain unverified. Risk-based regression selection still needs a reviewed dependency graph and case mapping, followed by validation against unseen changes.

[Validation results](../VALIDATION_RESULTS.md) · [Roadmap](../ROADMAP.md)
