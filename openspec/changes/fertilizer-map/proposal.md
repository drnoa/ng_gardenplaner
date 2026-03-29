## Why

Users need a clear way to see fertilizer requirements per bed and track applications over time. A fertilizer map that shows nutrient need coverage will help gardeners know if their fertilization is sufficient.

## What Changes

- Add a fertilizer map view that shows nutrient demand for each bed.
- Add a fertilization log to record when and how much fertilizer is applied per bed.
- Show whether each bed's applied fertilizer covers its calculated nutrient requirement.
- Expose nutrient coverage status in the garden planning UI for better decision support.

## Capabilities

### New Capabilities
- `fertilizer-map`: Displays the nutrient requirement and coverage status for each bed.
- `fertilization-logging`: Records fertilizer applications per bed with amount and date.
- `fertilizer-coverage`: Computes whether fertilizer applications satisfy the bed's nutrient need.

### Modified Capabilities
- 

## Impact

- UI changes to add a fertilizer map and fertilization logging panel.
- Data model additions for fertilizer events and bed nutrient balances.
- Logic to calculate nutrient need coverage for beds based on current fertilization records.
- Potential integration with existing bed and plant nutrient data in the garden planner.
