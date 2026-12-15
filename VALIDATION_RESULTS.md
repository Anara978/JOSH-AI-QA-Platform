# Validation results

**Evidence window:** December 12–14, 2026. Figures come from saved regression summaries, authenticated execution records, and case reports. Regression snapshots overlap and are shown independently. Native UI checks, generated cases, fixture HTTP requests, and externally executed product tests are different units.

## Internal JOSH validation

| Recorded checkpoint | Tests selected for run | Passed | Skipped | Failures / errors | Elapsed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Startup and offline readiness | 747 | 727 | 20 | 0 / 0 | 22.142 s |
| Native incident fix | 748 | 728 | 20 | 0 / 0 | 22.196 s |
| Browser integration | 757 | 737 | 20 | 0 / 0 | 21.568 s |
| Structured OpenAPI planning | 761 | 741 | 20 | 0 / 0 | 23.051 s |
| Restricted API registration | 767 | 747 | 20 | 0 / 0 | 25.071 s |

The recorded runs excluded 17 historical deployment-admission cases that depended on earlier staging artifacts. They are separate from the 20 reported skips and carry no pass claim. Later native-workflow work used targeted checks, including runs of **24** and **21** Python tests, with zero failures in each. A native self-test reported **638 checks**, with no target execution. These figures are separate checkpoints, not a combined total.

- **Approval and cancellation:** interactive authentication, Reject before approval, and Cancel after approval were observed. The latter two left the target unexecuted. The isolated browser cancellation control also reached a confirmed cancellation with cleanup verified.
- **Read-only SQL:** the synthetic SQLite check passed, and the source database was verified unchanged. A native smoke check verified the corrected progress, completion, and warning indicators.
- **Reviewed Python:** an intentionally mixed fixture produced one pass, one failed assertion, one skip, and one setup error. Worker isolation and cleanup were verified. The worker took **0.321 s**, and the workflow including review took **9.275 s**.
- **Controlled execution:** checks covered registered scope, denied requests, cancellation, evidence consistency, and worker or browser cleanup. A separate native synthetic project passed from profile registration through execution, evidence linkage, and reopening. Registration and signing took **8.618 s**, case binding **0.967 s**, and the execution workflow **14.758 s**. The fixture had no external network access.
- **Resolved JOSH defects:** a cancellation-startup race, an approval-host crash on invalid launch input, misleading SQL progress styling, and UI requirements incorrectly routed toward SQL. The native hosted-registration signing handoff was verified after correcting a signing identity mismatch.

## Application testing

- **Scientific Calculator:** two Calculator requirements were executed through JOSH. Both exposed the same responsive click issue in the tested snapshot. An independent browser comparison also observed the issue at both viewports. A separate passing control and a cancellation control validated JOSH's browser workflow. [Calculator case study](case-studies/SCIENTIFIC_CALCULATOR.md)
- **Toolshop live API pilot:** two approved GET cases passed. Both returned HTTP 200, JSON media type, and an array root. The workflow times were **10.054 s** and **7.129 s**. The network-and-body times were **0.695 s** and **0.481 s**, respectively.
- **Toolshop catalog UI:** six cases were planned. The final report recorded **3 passed**, **3 blocked**, and **0 confirmed product defects**. Five requirements reached the browser across the original and retry batches, producing eight distinct runs. Three requirements reached a conclusive final verdict. The separate filter exploration is described in the case study.
- **Toolshop structured planning:** the retained output included **81 operations with cases**, **405 generated scenarios**, and **343 scenarios with a contract assertion**. These are planning counts. They do not indicate test execution or coverage of deployed behavior.

## December 14 synthetic quality-engineering benchmark

- **Initial blind run:** four cases executed. One clean control passed all four checks. JOSH detected one of three seeded defects from complete runtime evidence. Two seeded cases lacked sufficient assertion evidence for a verdict.
- **Subsequent retests:** the concurrency retest showed two accepted requests totaling four units against three available. Retained retest output confirmed this second seeded deviation, while automatic structured evidence transfer was still unsuccessful. Three other checks in that case were blocked. The browser consistency retest passed three checks, but its browser step timed out before yielding a cross-layer comparison. Both retests were new attempts on original cases.
- **Evidence recovery:** three separate isolated development runs verified a failed assertion, a passing control, and interruption. Each retained its checkpoint and generated an investigation without a screenshot. The interrupted run retained partial evidence with no final assertion verdict.
- **Authenticated native validation:** a fresh synthetic case executed in **4.03 s**. Execution succeeded and the intentional assertion failed. JOSH saved a complete checkpoint showing capacity **6 → 5** with no screenshot and automatically generated an investigation with three follow-up proposals. The duration covers test execution and excludes preparation and approval.
- **Read-only handoff:** targeted checks against the saved native run verified four scoped specialist views and rejected five invalid requests. Standalone specialist execution against that checkpoint remains unverified.

The initial cases, their retests, and the synthetic validation runs are separate measurements. [Benchmark case study](case-studies/PROGRESSIVE_QE_BENCHMARK.md)

## Timing interpretation

Timing labels retain their recorded scope. Browser measurements, full workflow time, fixture preparation, approval and startup, and evidence processing are distinct. Manual review and correction were not consistently timed. There is no verified manual comparator or time-savings percentage. These are observed durations from specific runs.
