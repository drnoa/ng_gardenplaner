## Context

The garden planner currently tracks plant beds, plant spacing, and nutrient categories for individual plants. The requested feature adds a fertilizer-focused view that shows nutrient demand per bed and tracks fertilization events. This will help gardeners see whether current fertilizer applications satisfy each bed's nutrient need.

## Goals / Non-Goals

**Goals:**
- Add a fertilizer map overview that displays nutrient requirements and whether each bed is covered.
- Allow users to record fertilizer applications per bed, including the amount and date.
- Compute fertilizer coverage based on recorded applications and bed nutrient requirements.
- Keep the model compatible with existing bed and plant nutrient tracking.

**Non-Goals:**
- Not implementing a full fertilizer recommendation engine or crop rotation planner.
- Not integrating live fertilizer supplier pricing or purchase flows.
- Not supporting time-based nutrient depletion beyond basic application history in this phase.

## Decisions

- **Feature scope:** Implement the fertilizer map as a bed-level nutrient summary rather than an individual-plant dashboard. This keeps the interface focused on the user’s request for per-bed need coverage.

- **Data modeling:** Add `fertilizerEvent` records linked to beds with fields for date, fertilizer amount, and nutrient equivalence. Use existing plant nutrient classifications to derive the bed's requirement.

- **Coverage calculation:** Compute coverage by comparing the bed's total fertilizer requirement against accumulated fertilizer applications. Use a simplified coverage model that reports whether the application amount meets or exceeds the calculated demand.

- **UI design:** Provide a dedicated fertilizer map panel showing each bed's nutrient need and coverage state. Include a fertilization log entry form and a summary indicator for each bed.

- **Integration:** Use the existing nutrient categories (`weak`, `medium`, `strong`) as the basis for bed requirement calculation. This avoids introducing a separate nutrient taxonomy in the first iteration.

## Risks / Trade-offs

- [Simplified coverage] → A simple coverage calculation may not reflect exact fertilizer chemistry or timing. Mitigation: label this view as an approximate need/coverage indicator and keep the model intentionally lightweight.
- [Data model coupling] → Tying fertilizer coverage to bed-level nutrient demand could miss per-plant nuance. Mitigation: focus on bed totals and allow future refinement if finer-grained tracking is needed.
- [UI complexity] → Adding a fertilizer map and log risks cluttering the planner interface. Mitigation: use a separate panel or overlay and keep core garden layout flows unchanged.

## Open Questions

- Should fertilizer amounts be stored as generic units or tied to specific fertilizer formulations?
- Should coverage be binary (covered/not covered) or include a percentage of remaining need?
- Should fertilization history affect future bed nutrient requirements beyond the current app state?
