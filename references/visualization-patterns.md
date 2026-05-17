# Visualization Patterns

Use this reference to choose data presentation and motion patterns.

## Surface Types

| Surface | Use When | Strong Pattern | Interaction |
|---|---|---|---|
| KPI summary | Users need orientation fast | Metric cards, data wall, sparkline strip | Hover shows definition, date range, denominator |
| Coverage | Users need scope and completeness | Dot matrix, calendar grid, binned heatmap | Hover shows representative record or bucket summary |
| Ranking | Users compare entities by dimension | Rank table with horizontal bars | Dimension tabs reorder rows with bar morph |
| Profile | Users inspect one entity | Radar/fingerprint for few comparable axes; metric cards for exact values | Hover each axis and card |
| Paired comparison | Users compare two entities, cohorts, versions, or periods | Diverging strip, paired bars, slope chart | Hover shows both values and split ratio |
| Time series | Users inspect change | Line, area, small multiples, event timeline | Hover nearest point; click filters/drills |
| Event sequence | Users replay process | Step line, state path, score flow | Scrub, hover point, replay animation |
| Distribution | Users inspect spread/outliers | Histogram, scatter, beeswarm, density cloud | Hover exact point/bin and sample count |
| Relationship | Users inspect connections | Network, matrix, chord-like summary only if needed | Hover edge/node; click filters connected records |
| Geospatial | Users inspect location | Map, symbol map, choropleth | Hover location, show count/rate/sample size |

## Animation Grammar

- KPI entry: count-up plus subtle sparkline grow.
- Rank change: FLIP row movement or width morph; avoid jump cuts.
- Filter change: fade irrelevant marks, keep spatial anchors where possible.
- Time replay: draw line from left to right; optionally pulse key events.
- Scatter/dot matrix: staggered point reveal by time/order; selected point scales slightly.
- Paired comparison: animate split line to the new ratio.
- Tooltip: appear within 100-150 ms, no layout shift, clamp inside viewport.

## Tooltip Contract

Every tooltip should answer:

- What is this mark?
- What exact value does it encode?
- What is the denominator or sample size?
- What context produced it: date, filter, entity, event, or phase?
- What color/position/size means, if not obvious?

Examples:

```text
Rank #3 Search API
Metric: p95 latency
Value: 184 ms
Requests: 1.2M
Filter: last 24 hours, production
```

```text
Funnel step
Step: Checkout
Conversion: 42.7%
Users: 8,421 / 19,719
Delta vs previous period: -3.2 pp
```

## Encoding Rules

- Position and length are more readable than area. Prefer bars/lines over bubbles for core comparisons.
- Use color for category or state, not for too many continuous scales at once.
- Keep color semantics stable across the app: success/failure, A/B cohort, positive/negative, active/inactive.
- For rates, show numerator/denominator nearby or in tooltip.
- For sparse or low-quality data, show sample reliability rather than hiding uncertainty.

## Anti-Patterns

- Do not replace a data tool with a marketing hero.
- Do not add decorative graphics that compete with the actual marks.
- Do not animate continuously unless the animation represents live or replayed data.
- Do not use radar charts for unrelated units or more than about seven dimensions.
- Do not show percentages without denominators when the denominator exists.
- Do not rely on native `title` attributes for complex data; implement a styled tooltip.
