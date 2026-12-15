# JOSH | AI-assisted QA platform

JOSH is a proprietary AI-assisted QA platform independently developed by **Anara Ashmukhanbetova**. It turns software requirements into reviewable tests, runs approved checks, and connects findings to the evidence behind them.

**Status:** Active development and validation. This portfolio covers the verified work recorded through **December 14, 2026**.

## Validation Highlights

- **747 Python tests passed, 20 skipped, zero failures or errors** in the restricted API registration regression checkpoint.
- **638 native application checks** reported by a separate UI self-test.
- **81 API operations analyzed**, producing **405 planning scenarios**, of which **343 included contract assertions**. These figures measure planning output.
- **Two live API cases passed** in the controlled Toolshop pilot.
- **One shared Calculator defect reproduced at two viewports**, with independent browser comparison and authenticated JOSH execution.

- **One seeded defect detected in the initial blind benchmark.** The clean control passed and two seeded cases were inconclusive. Retained evidence from a later retest confirmed a second seeded deviation. Automatic structured evidence transfer was still unsuccessful during that retest.
- **4.03 s authenticated native run** verified that JOSH could save a failed diagnostic checkpoint and generate an investigation without a screenshot.

See the [validation results](VALIDATION_RESULTS.md) for scope, elapsed times, and limitations. The figures describe separate activities and are not combined into a single total.

## What JOSH does

JOSH connects requirements, test data, reviewed scripts, and results. Reviewers can follow a result back to its requirement, see which scenarios remain blocked, and decide whether a failed check supports a product defect.

The native macOS **QA Control Center** is the project workspace. The **Main QA Coordinator** and **Task Analyzer** turn requirements into candidate cases and match them to available specialist capabilities. The **Jira QA Agent** supports local, Jira-style intake, OpenAPI import into saved projects, backlog and risk assessment, traceable cases, and local report drafts.

- **API QA Agent** prepares reviewed, read-only API checks for registered targets. It supports bounded assertions on HTTP responses. Contract planning can describe scenarios that the runner cannot execute.
- **SQL QA Agent** supports static SQL checks and controlled read-only SQLite validation with explicit assertions.
- **Python QA Agent** supports static Python analysis and execution of reviewed pytest suites in Docker. The browser profile uses Playwright and Chromium for reviewed browser tests, including viewport checks, interactions, assertions, and screenshots.
- **Evidence Manager** retains and exposes execution history, expected and actual outcomes, screenshots, and reports. **Evidence Review and Investigation Assistant** supports evidence-linked investigation. Saved diagnostic checkpoints can trigger investigations and follow-up proposals. API, SQL, Python, and Playwright have read-only views of the same checkpoint. A human can confirm a defect and link later retest evidence.

The workflow is **intake → proposed cases → readiness and scope review → human authorization → execution → evidence and investigation → reporting**. A generated case is a planning artifact. Execution requires a separately prepared and reviewed input.

## Multi-Provider AI Manager

JOSH defaults to local deterministic analysis. The manager also supports a local mock for synthetic planning checks and a recommendation preview for deciding whether external assistance might help. An OpenAI Responses adapter is implemented as an optional advisory path that requires separate user consent. Copilot and enterprise or local-model adapters are listed as future integrations.

The recorded validation used local deterministic analysis and local synthetic tests. No external AI provider was activated or used, and provider advice does not authorize test execution.

## Implementation and validation status

- **Implemented and validated in recorded workflows:** deterministic requirements decomposition and routing, saved project and case traceability, controlled API GET, SQLite and pytest, offline Playwright with viewport checks, cancellation, evidence retention, and scoped Toolshop browser execution.
- **Implemented with targeted verification:** saved OpenAPI project import and reopening, a human-confirmed defect register, and native registration of a bounded hosted visible-text profile. The registration workflow passed end to end on an isolated synthetic target. Public execution of a newly registered profile and live execution of a newly imported OpenAPI project were not verified.
- **Verified on December 14:** screenshot-independent diagnostic checkpoints, separate execution and assertion statuses, automatic investigation from saved checkpoints, and read-only handoff across four specialist views.
- **Current limits:** standalone specialist execution against a shared checkpoint and independent confirmation of exact root causes remain unverified. The native registration form uses a fixed landing-page visible-text check. More complex browser flows use separately reviewed fixtures. OpenAPI execution requires an exact eligible registration, and unsupported assertions remain visible as planning entries. Jira-style reports are local drafts. The documented validation used local deterministic behavior without an active external AI provider.
- **Planned:** broader reviewed browser interactions, stronger readiness diagnostics, expanded contract assertion support, and a baseline for measuring QA effort on comparable tasks.

**Technology stack:** Swift, AppKit and macOS LocalAuthentication for the native experience, Python for orchestration and specialists, SQLite and SQLGlot for SQL, pytest and unittest for testing, Docker for isolated execution, and Playwright with Chromium for browser checks. OpenAPI and JSON are used for contracts and structured evidence.

## Explore the evidence

- [Validation results](VALIDATION_RESULTS.md)
- [Scientific Calculator case study](case-studies/SCIENTIFIC_CALCULATOR.md)
- [Toolshop validation summary](VALIDATION_RESULTS.md#application-testing)
- [Blind quality-engineering benchmark](case-studies/PROGRESSIVE_QE_BENCHMARK.md)
- [Development history](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Copyright and usage restrictions](COPYRIGHT.md)
