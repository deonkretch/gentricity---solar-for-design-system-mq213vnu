---
name: gentricity-solar-design-system
description: Use the Gentricity commercial solar social creative system for model-first, source-backed HTML artboards, proof-led carousels, and reviewable design-system previews.
user-invocable: true
---

# Gentricity Solar Design System

## What's inside

This package contains a refined Open Design design system for Gentricity's commercial solar creative work:

- `README.md` - reusable package guide, product context, contents, preview manifest, and workflow.
- `DESIGN.md` - canonical visual, typography, layout, component, motion, voice, and anti-pattern rules.
- `colors_and_type.css` - reusable source-backed CSS tokens and component classes.
- `preview/` - focused review cards for colors, typography, spacing, components, brand assets, and social artboards.
- `assets/` - preserved Gentricity logo SVGs.
- `source_examples/` - copied source-backed HTML/CSS examples from the intake snapshot.
- `context/` - source evidence and provenance from the uploaded current-state ZIP.
- `ui_kits/app/` - runnable applied interface kit for composing social artboards from modular JSX components.
- `PROVENANCE.md` - evidence trail and limitations.

No `fonts/` or `build/` directory is required for the current package because the source evidence did not include font files or runtime build assets.

## Source context

The source evidence is `assets_gentricity-design-system-current.zip`, unpacked under `context/assets/gentricity-design-system-current/files/`. It contains the current HTML/CSS social design system, token CSS, clean 1080x1350 artboards, a component inventory, and real Gentricity logo SVGs.

The product context is commercial solar for businesses: model the financials first, spec the system later. Captured creative examples center on Richmond XCorner proof points including `126 kWp`, `111%`, and `~35% gross ROI in year one`.

## When to use

Use this system when generating:

- Gentricity social posts and carousels.
- Commercial solar case-study proof creative.
- Model-first lead-generation visuals.
- HTML artboards for automated social rendering.
- Design-system previews or implementation-ready creative templates.
- Web sections that must reuse the Gentricity proof-led visual language.

Do not use this system for unrelated solar brands, consumer lifestyle solar campaigns, generic sustainability pages, or unsourced performance claims.

## How to use

1. Read `README.md` for package structure, preview manifest, and reuse workflow.
2. Read `DESIGN.md` for canonical rules before writing any artifact.
3. Import `colors_and_type.css` into HTML previews, prototypes, or renderer templates.
4. Inspect `preview/` to understand token behavior and component expectations.
5. Use real logo assets from `assets/`, not recreated marks.
6. Check `source_examples/` when you need the original current-state artboard or component implementation patterns.
7. Use `ui_kits/app/` as the applied composition reference for modular social artboard generation.
8. Review `PROVENANCE.md` and `context/` when a design decision needs evidence.

When creating new creative, preserve the sequence: locked logo/topline, strong claim, measurable proof, vertically centered content, compact metric cards, and optional major CTA. Keep source and rounding context in review notes or captions, not as footer microcopy inside the public social post. If a metric is not evidenced, leave it out or mark it as pending source approval.

## Design system highlights

- Palette: navy/blue commercial foundations, light blue-cyan CTA glow on dark frames, green proof/action accent, orange only as logo-derived solar mark.
- Type: Inter-first typography, large compressed social headlines, tabular metric numerals, tracked uppercase eyebrows.
- Layout: fixed 1080x1350 feed artboards with 72px padding, locked logo placement, and vertically centered content groups.
- Components: logo lockups, eyebrow labels, centered content blocks, proof panels, content-fit metric cards, CTA pills, review warnings.
- Voice: measured, source-backed, model-first, commercial.
- Anti-patterns: no invented metrics, no generic solar hype, no crowded artboards, no orange floods, no decorative AI-style gradients.
