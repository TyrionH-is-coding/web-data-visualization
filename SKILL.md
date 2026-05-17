---
name: web-data-visualization
description: Use when designing, building, or improving data visualization for any existing web page, app, dashboard, report, or single-page HTML prototype. Applies to KPI panels, tables, rankings, cards, timelines, charts, maps, networks, search/filter results, hover tooltips, animated transitions, and domain-specific visual analytics where the output should respect the current product style and make data easier to understand.
---

# Web Data Visualization

Create polished, product-native data visualization for web pages and apps. The goal is not to add generic charts; it is to read the product and domain, classify the data being shown, choose a fitting visual grammar, and integrate it without breaking the existing design system.

## Workflow

1. **Clarify the visualization brief**
   - If the request is broad, ask for the minimum decisions before implementation:
     - Target page or feature area.
     - Data categories to visualize.
     - Desired chart style per category, or permission to choose.
     - Whether hover/focus feedback is required.
     - Whether the first deliverable should be a local MVP preview or direct integration.
   - If the user has not specified interaction, recommend hover/focus details for nontrivial charts by default.
   - If the user has not mapped data categories to visual forms, propose a concise mapping table before coding.

2. **Produce a local MVP preview first**
   - Default to building a small local prototype before touching the production page when the change is visual, exploratory, or subjective.
   - Use real local/API data when available; otherwise use a clearly labeled fixture that matches the expected schema.
   - Keep the MVP scoped to the main visual modules, hover behavior, layout density, and responsive shape.
   - Start a local server when needed and give the user the preview URL.
   - After the user reacts to the MVP, integrate the approved pieces into the target app.

3. **Inventory the data surfaces**
   - Identify KPI summaries, tables, lists/cards, rankings, time series, distributions, relationships, maps, event streams, drilldowns, and filters.
   - Record entities, measures, dimensions, dates, statuses, sample sizes, missing values, and whether values are raw observations or derived metrics.
   - Decide what the user is trying to do: monitor, compare, diagnose, explore, forecast, audit, or present.

4. **Respect the existing product language**
   - Preserve the app's current palette, density, spacing, navigation, and tone unless the user asks for a redesign.
   - Upgrade the visual layer through motion, hierarchy, interactivity, and clearer encodings before changing the brand.
   - Prefer local component patterns and existing helper APIs over new libraries when the app already has a pattern.

5. **Map domain semantics to visual semantics**
   - Turn domain nouns into entities: customers, papers, products, tasks, events, locations, genes, orders, assets.
   - Turn domain verbs into interactions: compare, follow, filter, replay, inspect, pin, group, drill down.
   - Turn domain states into stable color/shape semantics: success/failure, high/low risk, active/inactive, positive/negative, selected/unselected.

6. **Match visualization to analytic task**
   - Compare: bars, paired bars, slope lines, diverging strips, bullet charts.
   - Rank: sortable lists, rank morphing, compact bar tables.
   - Change over time: line charts, timelines, replay animation, small multiples.
   - Distribution: histogram, beeswarm, scatter, density cloud.
   - Relationship: paired comparison strips, node links, adjacency matrix, grouped cards.
   - Sequence/event path: state timeline, funnel, stepper, path trace, replay animation.
   - Multidimensional profile: radar only when axes are few and comparable; otherwise use small cards or a matrix.

7. **Add interaction deliberately**
   - Every nontrivial mark should expose exact values on hover or focus.
   - Tooltips should include the metric name, raw numerator/denominator when available, date/context, and why the value matters.
   - Keep click actions predictable: drill into detail, filter by mark, pin/compare, or replay.
   - Support keyboard focus for DOM marks when feasible; canvas marks need mouse/touch hit testing.

8. **Animate data changes, not decoration**
   - Use number count-up for KPI entry, bar width morph for rank/value changes, line draw for replay, and subtle highlight pulses for selected marks.
   - Avoid large decorative effects that hide data, slow scanning, or dominate the current app.
   - Keep motion short and stable: typically 150-800 ms, with easing that does not bounce unless the product is playful.

9. **Verify the result**
   - Run the app or open the HTML locally.
   - Check desktop and mobile screenshots.
   - Confirm charts render nonblank, labels do not overlap, tooltip content is accurate, and interactions survive filter changes.
   - Check browser console errors before finishing.

## When To Load References

- Read `references/visualization-patterns.md` when choosing charts, animation, and tooltip behavior for a new data surface.
- Read `references/integration-checklist.md` before merging a visualization into an existing app or preparing a GitHub-ready package.

## Brief Template

When requirements are under-specified, propose a table like this and ask the user to confirm or edit it:

| Data category | Purpose | Proposed visual | Interaction | Notes |
|---|---|---|---|---|
| KPI summary | Monitor headline state | Metric cards + sparklines | Hover definitions | Include freshness and denominator |
| Ranking/table | Compare entities | Bar table + sort tabs | Hover exact values | Animate rank changes |
| Timeline/events | Inspect change | Line/timeline/replay | Hover nearest point | Preserve selected filters |

For small tasks, do not over-ask. Make reasonable defaults explicit and proceed to the MVP.

## Implementation Rules

- Start from the existing app's actual data schema. Do not invent metrics unless clearly marked as derived.
- Show sample size and denominators for rates; do not present percentages alone when the numerator/denominator is available.
- If a metric is unreliable at low sample size, surface that uncertainty in the UI.
- Keep chart components responsive with stable dimensions: fixed canvas heights, constrained grids, and predictable label wrapping.
- For canvas/SVG, implement hover hit testing or accessible fallback text for key values.
- For dashboards, prioritize one primary visualization per section and use compact secondary cards for supporting values.
- Do not create a landing page when the user asked for an app or analytics interface; build the usable data view first.
- Do not integrate broad visual changes into the production page before an MVP preview unless the user explicitly asks for direct implementation.

## Reusable Module Families

Use these as building blocks across domains:

- **Overview wall**: KPI cards, counts, freshness, scope, and small trend strips.
- **Coverage map**: dot matrix, calendar heatmap, binned grid, or geographic view showing what data exists.
- **Rank/comparison table**: sortable rows with bars, deltas, confidence, and dimension tabs.
- **Entity profile**: compact scorecard for one customer/product/article/person/project/item with exact metric cards.
- **Pair/group comparison**: diverging bars, slope lines, before/after strips, cohort comparisons.
- **Timeline/replay**: event sequence, state changes, funnel steps, audit trail, or process flow.
- **Distribution/outlier view**: histogram, scatter, density, box/violin, or binned anomaly list.
- **Relationship view**: network, matrix, dependency graph, citation map, or grouped associations.
- **Detail-on-demand**: hover/focus tooltip, side panel, modal, pinned comparison, or linked table row.

## Domain Adaptation Examples

- E-commerce: sales KPIs, product rank, conversion funnel, cohort retention, geographic demand, basket relationships.
- SaaS/operations: incidents, latency, service health, user activity, task queues, dependency maps.
- Scientific/literature: paper sets, evidence priority, citation networks, gene/variant associations, trial timelines.
- Finance: portfolio exposure, performance attribution, risk buckets, transaction timelines.
- Education/content: learner progress, item difficulty, engagement timelines, topic maps.

Always rename labels, tooltips, colors, and interactions to match the target domain. The visualization pattern may transfer; the wording and metrics must come from the current product.
