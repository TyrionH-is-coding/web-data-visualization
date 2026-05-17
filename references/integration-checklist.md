# Integration Checklist

Use this before merging or publishing a web data visualization.

## MVP Preview First

- Confirm the local MVP scope before production integration.
- Build the smallest preview that demonstrates layout, visual encodings, hover/focus feedback, and responsive behavior.
- Use real data or schema-faithful fixtures; label fixtures clearly.
- Start a local dev/static server when the page needs fetches, modules, or routing.
- Give the user the local preview URL and wait for direction when the visual direction is subjective.
- After approval, port the MVP into the target app using its existing component and styling patterns.

## Data Integrity

- Confirm the source files/endpoints and field meanings.
- Verify derived metrics with a small manual sample.
- Include sample sizes for rates and rankings.
- Handle missing or zero-denominator values explicitly.
- Avoid client exposure of secrets or private data.

## Product Fit

- Match the current spacing, border radius, color tokens, typography, and navigation density.
- Preserve existing terminology and filter labels unless the user asks to rename them.
- Keep the first screen useful; avoid replacing tools with explanatory landing pages.
- Reuse existing components and utilities where practical.

## Interaction

- Hover/focus feedback exists for marks, cards, bars, and canvas/SVG points if requested or useful for interpreting the chart.
- Tooltip text is specific, concise, and includes exact numbers.
- Filter changes update all dependent charts consistently.
- Click targets have predictable outcomes and no accidental navigation.
- Keyboard focus is available for DOM marks where feasible.

## Responsive Layout

- Test at desktop, tablet, and mobile widths.
- Use fixed canvas heights or aspect ratios.
- Ensure labels, buttons, and tooltip text do not overflow.
- Avoid nested cards unless they represent repeated items.

## Verification

- Run a local server when fetch/CORS or module loading requires it.
- Check browser console for errors.
- Capture at least one desktop and one mobile screenshot after major UI changes.
- Confirm charts render nonblank with real data.
- Confirm interactions still work after reload and filter changes.

## Packaging For GitHub

- Keep the skill folder focused: `SKILL.md`, `references/`, `assets/`, optional `scripts/`, optional `agents/openai.yaml`.
- Avoid generated screenshots, cache files, logs, and local server artifacts.
- If publishing the skill as a repo, make the skill folder itself the repository root or document the install path clearly in the repo description.
- Validate the skill with the creator validation script before pushing.
