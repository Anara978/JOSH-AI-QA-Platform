# JOSH | AI-assisted QA platform

JOSH is an independently developed, proprietary QA platform by **Anara Ashmukhanbetova**. It connects requirements, test planning, controlled execution, investigation and evidence reporting in a native macOS QA Control Center. Development and validation are ongoing.

## Validation highlights — December 13, 2026

- **747 passed, 20 skipped, zero failures or errors** in the recorded 767-test Python regression checkpoint.
- **638 native application checks** at a separate checkpoint.
- **81 API operations, 405 generated planning scenarios, 343 with contract assertions** in the Toolshop planning exercise.
- **Two Calculator viewport failures reproduced**, identifying one shared defect.
- **Two live Toolshop API cases passed**; six catalog requirements closed with three passed, three blocked and no confirmed product defects.
- **8 saved projects, 31 execution records, 124 restored files hash-verified**, and all six Home workflow routes verified after the interface redesign.

These are distinct checkpoints and units, not additive totals. Generated scenarios are not executed tests. No comparative time savings are claimed.

## Why I built JOSH

QA work often spans requirements, contracts, test data, scripts and evidence. JOSH connects these stages to trace results to requirements, distinguish product failures from test limitations and identify unresolved scenarios.

## Capabilities

- **Main QA Coordinator and Task Analyzer:** requirements decomposition, planning and specialist routing.
- **Jira QA Agent:** local Jira-style intake, OpenAPI import, backlog, risks, traceable cases and report drafts.
- **API QA Agent:** reviewed read-only API checks and response assertions.
- **SQL QA Agent:** static SQL checks and controlled read-only SQLite validation.
- **Python QA Agent:** static analysis and reviewed pytest execution, including Playwright browser checks.
- **Evidence Manager and Investigation Assistant:** execution history, expected versus actual results, evidence-linked investigation, human-confirmed defects and retest linkage.

The redesigned Home interface provides interactive Plan, Design, Test, Automate, Track and Improve navigation. Execution remains subject to scope review and human authorization.

## Implementation status

Recorded workflows validate local deterministic planning, API GET, SQLite, pytest, browser execution, cancellation and evidence retention. Native OpenAPI import, defect tracking and bounded hosted profile registration have targeted verification. Newly imported live contracts and newly registered public hosted profiles have not yet been verified live. Complex browser flows require reviewed fixtures. Jira reports are local drafts. Documented validation did not use an active external AI provider.

**Technology:** Swift, AppKit, Python, SQLite, SQLGlot, pytest, Docker, Playwright, Chromium, OpenAPI and JSON.

## Portfolio

- [Validation results](VALIDATION_RESULTS.md)
- [Scientific Calculator](case-studies/SCIENTIFIC_CALCULATOR.md)
- [Toolshop](case-studies/TOOLSHOP.md)
- [Development history](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Copyright and usage restrictions](COPYRIGHT.md)

Source code and executable artifacts are private. Visual materials will be added separately.
