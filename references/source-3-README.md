# Gentricity Applied Social Creative Kit

This kit demonstrates how to compose Gentricity's source-backed social creative system as reusable browser components.

## Structure

- `index.html` - runnable browser entry. Loads React, ReactDOM, Babel, `../../colors_and_type.css`, component files, and mounts `App`.
- `components/TokenBadge.jsx` - small token/status chip used in the workspace and pattern rail.
- `components/MetricCard.jsx` - source-backed metric module based on the captured proof cards; each card shrink-wraps to its value instead of stretching full width.
- `components/SourceFooter.jsx` - compatibility stub; public social artboards no longer render footer microcopy, bottom-right CTAs, or footer rules.
- `components/ArtboardCanvas.jsx` - 1080x1350 feed artboard composer for proof, hook, proof-stack, and CTA patterns.
- `components/PatternRail.jsx` - review rail listing the available social patterns and source basis.
- `components/App.jsx` - full creative workspace shell that composes the rail and artboard preview.

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Open Design preview or a browser.
2. Review the pattern rail for available source-backed templates.
3. Inspect the rendered artboard for composition, proof hierarchy, locked logo placement, and vertically centered content.
4. Reuse `ArtboardCanvas.jsx` and `MetricCard.jsx` in future renderer prototypes.
5. Keep `../../colors_and_type.css` loaded so the kit inherits the canonical tokens.

## Design Notes

- The kit models a creative review workspace, not a public product app.
- The rendered artboard uses the captured Richmond XCorner evidence: `126 kWp`, `111%`, and `~35% gross ROI in year one`.
- The component roles map to the refined source component inventory: logo lockup, eyebrow, centered content block, proof panel, content-fit metric card, warning/source review, and optional centered CTA pill.
- Keep source and rounding context in the review workflow or caption metadata; do not render it as small footer text inside the social post.
- Metrics should be replaced only with approved source-backed values.
- The logo files are loaded from `../../assets/` and must not be redrawn.

## Source Basis

The kit is based on the evidence copied from:

- `source_examples/gds-tokens-current.css`
- `source_examples/current-state-board.html`
- `source_examples/artboards-1080x1350-current.html`
- `source_examples/components-and-tokens-current.html`
- `assets/logo-dark.svg`
- `assets/logo-white.svg`

For canonical rules, read `../../DESIGN.md` before extending this kit.
