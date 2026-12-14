# Validation results

Evidence window: December 12–13, 2026. Recorded checkpoints overlap and must not be summed.

| Checkpoint | Selected | Passed | Skipped | Failures / errors | Elapsed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Startup readiness | 747 | 727 | 20 | 0 / 0 | 22.142 s |
| Native incident fix | 748 | 728 | 20 | 0 / 0 | 22.196 s |
| Browser integration | 757 | 737 | 20 | 0 / 0 | 21.568 s |
| OpenAPI planning | 761 | 741 | 20 | 0 / 0 | 23.051 s |
| Restricted API registration | 767 | 747 | 20 | 0 / 0 | 25.071 s |

17 historical deployment cases were excluded separately. Later targeted Python runs of 24 and 21 tests reported zero failures. A separate native self-test reported 638 checks.

Read-only SQL, reviewed Python execution, cancellation, human authorization and evidence retention were validated. An isolated synthetic project verified native profile registration through execution and reopening.

## Application testing

- Calculator: two viewport scenarios reproduced one shared responsive input defect.
- Toolshop: two live API cases passed, with full workflow times of 10.054 s and 7.129 s.
- Toolshop catalog: six requirements, three passed, three blocked, zero confirmed product defects. Eight browser executions across original and retry batches.
- Toolshop planning: 81 operations, 405 generated scenarios, 343 with contract assertions.

## Interface redesign and recovery

The December 13 development report records restored access to 8 saved projects and 31 execution records, with 124 restored files checked against saved hashes. Both application signatures verified. All six Home workflow routes were verified in the running application. The author subsequently confirmed the manual UI retest passed. No historical regression or external target execution was repeated for this recovery.

## Timing interpretation

Workflow, network, preparation, approval and review durations are distinct. No verified manual comparator or time-savings percentage is available.
