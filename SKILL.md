# Gentricity - Solar for Design System

Reusable Open Design design-system package for Gentricity's commercial solar social creative system.

## Product Overview

Gentricity creates commercial solar content around financial modelling before system specification. The setup brief and source ZIP describe the product stance as: "Solar for commercial businesses. Model the financials first, spec the system later."

The product provides commercial businesses with a model-first solar decision narrative: it supports evaluating a project's financial case, communicating measured performance, and turning approved proof points into social creative that can be rendered consistently.

The captured source files show a proof-led social content system, not a broad app UI. Primary surfaces are 1080x1350 feed posts and carousel artboards for business-case storytelling. The core capabilities evidenced by the source files are:

- Model-first commercial solar messaging.
- Source-backed proof posts and carousel frames.
- Richmond XCorner case-study proof using captured values: `126 kWp`, `111%`, and `~35% gross ROI in year one`.
- Reusable logo/topline, centered content block, proof panel, content-fit metric card, and optional major CTA patterns.
- HTML/CSS artboards intended to feed a future automated renderer.

Source references:

- `context/source-context.md`
- `context/assets/gentricity-design-system-current/evidence.md`
- `context/assets/gentricity-design-system-current/files/client-docs/social-content-system/design-system-current/gds-tokens.css`
- `context/assets/gentricity-design-system-current/files/client-docs/social-content-system/design-system-current/index.html`
- `context/assets/gentricity-design-system-current/files/client-docs/social-content-system/design-system-current/artboards-1080x1350.html`
- `context/assets/gentricity-design-system-current/files/client-docs/social-content-system/design-system-current/components-and-tokens.html`
- `context/assets/gentricity-design-system-current/files/public/assets/logo-dark.svg`
- `context/assets/gentricity-design-system-current/files/public/assets/logo-white.svg`

No GitHub repositories, local code folders, Figma files, runtime build assets, or font files were linked in the source context.

## Product Context

The package is designed for a production-grade social creative system, not a generic website starter. It should be reused when a future project needs source-backed commercial solar posts, proof carousels, or HTML renderer templates. The most important product behavior is proof discipline: every strong claim needs source context, and every metric must be approved or omitted.

## Package Contents

- `DESIGN.md` - canonical design-system rules.
- `colors_and_type.css` - source-backed color, Inter-first type, spacing, component, and artboard CSS.
- `SKILL.md` - agent-usable skill entry with package usage guidance.
- `PROVENANCE.md` - evidence notes, preserved files, and limitations.
- `assets/logo-dark.svg` - preserved dark Gentricity logo.
- `assets/logo-white.svg` - preserved white Gentricity logo.
- `source_examples/` - copied current-state source HTML/CSS examples.
- `preview/` - focused review cards for the Design System tab.
- `ui_kits/app/` - runnable applied social artboard kit using modular JSX components.
- `context/` - intake evidence from setup and the uploaded ZIP.

No `build/` directory exists because the evidence did not include captured runtime build assets. No `fonts/` directory exists because no source font files were captured; `colors_and_type.css` loads Inter from Google Fonts and makes it the first font for every package type role.

## Preview Manifest

Keep this section synchronized with the actual `preview/*.html` files.

- `preview/colors-primary.html` - Inspect the source-backed primary palette: logo navy, token navy/blue, light blue-cyan CTA glow, green proof, mint, orange logo accent, amber, soft, ink, muted, and border roles. Demonstrates `colors_and_type.css` color tokens.
- `preview/colors-theme-light.html` - Inspect the light proof theme for source-backed posts: white/soft canvas, locked dark logo, green eyebrow, centered content block, and navy proof panel. Demonstrates the single proof post structure without footer microcopy.
- `preview/colors-theme-dark.html` - Inspect the dark hook and CTA themes: navy/blue gradients, white logo, mint/amber labels, restrained light blue-cyan radial emphasis. Demonstrates dark surface contrast, Inter typography, and CTA hierarchy.
- `preview/typography-specimens.html` - Inspect Inter-rendered social display, headline, metric, context, eyebrow, and UI text specimens. Demonstrates the type scale and numeric treatment.
- `preview/spacing-tokens.html` - Inspect the 8px-derived spacing scale and artboard rhythm. Demonstrates `--gds-space-*` values and centered content spacing.
- `preview/spacing-radius.html` - Inspect radius roles for buttons, cards, proof panels, metric cards, and pills. Demonstrates component shape hierarchy.
- `preview/spacing-shadows.html` - Inspect card, proof, and lift shadows. Demonstrates restrained visual depth appropriate for a commercial proof system.
- `preview/components-buttons.html` - Inspect primary, secondary, proof, and CTA buttons. Demonstrates source-backed CTA posture and focus/hover rules.
- `preview/components-inputs.html` - Inspect review-tool form controls for renderer setup and source approval states. Demonstrates tokenized inputs without inventing product-app surfaces.
- `preview/components-proof-panels.html` - Inspect proof panels, content-fit metric cards, centered content rule, review warning, and CTA pill. Demonstrates the refined component inventory.
- `preview/artboards-social.html` - Inspect refined 1080x1350 artboard patterns for single proof, carousel hook, carousel proof, and CTA frames. Demonstrates the automated-rendering templates, including compact metric cards that fit values such as `126 kWp`.
- `preview/brand-assets.html` - Inspect preserved real Gentricity logo files loaded from `assets/logo-dark.svg` and `assets/logo-white.svg`. Demonstrates asset preservation and logo usage.

## Reuse Workflow

1. Start with `DESIGN.md` to understand the canonical system rules.
2. Import `colors_and_type.css` into any HTML creative, preview, renderer template, or prototype.
3. Use `assets/logo-dark.svg` on light surfaces and `assets/logo-white.svg` on navy/blue surfaces.
4. Use `preview/` to review tokens and component behavior before creating new artifacts.
5. Use `ui_kits/app/` as the applied reference for modular artboard composition.
6. Use `source_examples/` when you need to compare against the original captured source.
7. If adding new evidence, update `PROVENANCE.md`, `DESIGN.md`, `colors_and_type.css`, preview cards, and this manifest together.

## Source-Backed Creative Rules

- Preserve the proof-led structure: locked logo/topline, strong claim, measurable proof, centered content, compact metric cards, and optional major CTA.
- Use only evidenced metrics unless a new approved source is provided.
- Treat the logo's orange as a restrained mark accent, not a general page color.
- Keep artboards commercial and measured, with high clarity and no decorative solar hype.
- Keep source/progress/rounding context in the review workflow or caption metadata; do not render it as footer microcopy or a bottom-right CTA inside public social posts.

## Applied UI Kit

`ui_kits/app/` contains a runnable React/Babel browser kit:

- `ui_kits/app/index.html`
- `ui_kits/app/README.md`
- `ui_kits/app/components/TokenBadge.jsx`
- `ui_kits/app/components/MetricCard.jsx`
- `ui_kits/app/components/SourceFooter.jsx`
- `ui_kits/app/components/ArtboardCanvas.jsx`
- `ui_kits/app/components/PatternRail.jsx`
- `ui_kits/app/components/App.jsx`

The kit loads `../../colors_and_type.css`, composes modular components, and renders a product-like creative workspace for reviewing Gentricity social artboard patterns.

## Provenance

Formalized by Open Design from candidate f86cf22b-25fa-4c4c-8a44-755951146beb.
