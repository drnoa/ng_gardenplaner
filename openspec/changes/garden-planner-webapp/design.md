## Context

The garden planner web application will help users design vegetable beds and planting arrangements visually. The current need is for a planner that supports multiple plant cultures per bed, row-based planting, placements for larger plants, automatic spacing guidance, and nutrient requirement classification. Zollinger.ch is the preferred source for plant selection, so the app should present a catalog consistent with their available plants.

## Goals / Non-Goals

**Goals:**
- Provide a visual bed layout interface for arranging plant cultures.
- Support both row-oriented planting and larger standalone plant placements.
- Automatically compute appropriate plant spacing based on plant profiles and neighbors.
- Model plant nutrient requirements as weak feeder, medium feeder, or strong feeder.
- Present a plant catalog derived from Zollinger.ch for user selection.

**Non-Goals:**
- Not implementing detailed long-term crop rotation or full fertilization scheduling.
- Not integrating live Zollinger.ch search or purchase flows initially.
- Not building a full backend-first ERP or inventory system in this change.

## Decisions

- **Architecture:** Build a single-page web app with a front-end-driven garden design experience. The app will maintain a local model of beds, plants, and layout rules. This keeps the first iteration lightweight and focused on the UX.

- **Layout model:** Use a bed grid model for row-oriented crops and a free-position layer for larger plants. Rows are represented as ordered planting slots; large plants are placed as discrete items within the same bed.

- **Spacing rules:** Represent spacing as a plant attribute that defines minimum distance to neighboring plants. Use automatic spacing guidance from plant profiles rather than requiring manual numeric input.

- **Nutrient classes:** Store each plant with a nutrient category of `weak`, `medium`, or `strong` feeder. This is a simple, user-friendly abstraction that supports planning and compatibility checks.

- **Plant catalog source:** Represent Zollinger.ch plants as a catalog dataset in the app. Initially use a curated local data set or JSON mapping rather than a live API to keep the feature stable and testable.

## Risks / Trade-offs

- [Data freshness] → The Zollinger.ch catalog may become outdated if the source changes often. Mitigation: implement catalog versioning and allow manual catalog updates later.
- [Spacing accuracy] → Automatic spacing rules may not cover every crop combination precisely. Mitigation: provide clear guidance and allow review of recommended spacing values.
- [UI complexity] → Combining row layout and free placement can be confusing. Mitigation: keep the interface minimal with separate row and large-plant placement modes.

## Migration Plan

No migration from an existing system is required for this initial change. If existing garden data needs to be imported later, add an import path after the first release.

## Open Questions

- Should plant spacing guidance be derived from absolute distance values or abstract row spacing categories?
- Will the Zollinger.ch catalog be sourced from a published dataset or manually curated list initially?
- Should nutrient compatibility checks be surfaced inside the layout editor or only in a summary panel?
