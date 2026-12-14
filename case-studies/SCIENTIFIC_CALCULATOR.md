# Scientific Calculator | Responsive browser QA

## Objective

Evaluate number entry at two viewports using original requirements, independently of historical outcomes.

| Viewport | Action | Expected | Observed |
| --- | --- | --- | --- |
| 400 × 740 | Click 7 | Display 7 | Blank |
| 600 × 700 | Click 8 | Display 8 | Blank |

Initial planning grouped both requirements into a clarification and produced no actionable browser cases. Planning was improved to separate explicit UI requirements and support reviewed browser execution.

## Results

Both authenticated JOSH browser workflows completed with failed assertions, taking 8.578 s and 8.061 s including review. An independent browser comparison reproduced both failures. The evidence supported one shared responsive input defect at two reproduction points in the tested snapshot.

A separate passing control and cancellation control validated the browser workflow. These are internal JOSH validation, not additional Calculator requirements.

[Validation results](../VALIDATION_RESULTS.md)
