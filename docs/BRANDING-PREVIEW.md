# Historical branding previews

This document preserves the v1.7 review record. For current information, see the [product portal](../README.md), [documentation](README.md) and [published brand identity](https://github.com/RunnerNerve/.github/blob/main/profile/BRANDING.md).

The following notes apply only to their original preview branches.

# ORG-05 — Product presentation v1.7 (branch preview)

Reference: [RunnerDeck/.github ORG-04 checkpoint](https://github.com/RunnerDeck/.github/commit/1b53bcb8f6b691d8c2d711f7ede021fa239e9fc6476fa7dc91e4dc45e7775511). Product base: `6af40788fd7be8c9576f81c185358f682c7d9fe1c3d094d8833d156e08edfc79`. This is a presentation-only preview, not a software release.

The existing shared hero PNG is retained and linked at the immutable ORG-04 commit. Existing shared badges and platform/navigation art are referenced at that same commit without copying files across repositories. Eight new product-specific SVGs use the same dark navy surfaces, multicolor luminous rims, curved light trails and official palette. They describe intended or proposed capabilities, not implemented software or telemetry. The Organization Hub WebP remains in the organization repository and is not substituted for the product header.

Changes: root README and documentation index receive supplementary graphics; original text, tables, links and development/security qualifiers are retained except for pinned image URLs, updated badge variants and branding preview labels. LICENSE, ROADMAP.md, ARCHITECTURE.md and RELEASE-READINESS.md remain unchanged. No workflows, application code, download links or release assets are introduced.

## Static validation

- 8 new SVGs checked for scripts, event handlers, external links and foreignObject: none found.
- 29 relative image/document references checked against the candidate tree: no missing targets.
- 13 pinned shared image references checked against the exact ORG-04 tree: no missing targets.
- Original README and documentation index text preservation checked by reversing presentation-only insertions and substitutions.
- Full browser rendering, image loading, mobile/light/dark and accessibility review pending ORG-06. External non-image navigation was retained, not independently tested.
- No merge to main; public branding remains v1.6 until separately authorized.

## ORG-06 — RC1 implementation (2026-12-09)

Branding v1.7 RC1 (preview), not an application version or a published release. Input product checkpoint `9b6fdb59d27463e8567387eb642bc9dcf1b0f438cf29e0d44336f33a05b6f522`; organization accessibility checkpoint `8a3f35cabd7dcd3e1ec2cbf5e041c068352902a2`. Public branding remains v1.6. Shared artwork stays pinned to ORG-04 commit `225d0e4844f31246ed7d35c2d6bd4b33d9a5360f` (13 references across the two presentation pages). All seven organization Accessibility Retest PASS results from the exact accessibility checkpoint are retained as historical browser-markup evidence; they are not a screen-reader or RC1 rendering test. The product preview previously passed structural checks (18/18 image elements with alternative text).

RC1 review navigation points to the companion branding branch for organization branding, design system and handbook. Public security/support/feedback routes and canonical organization identity remain unchanged. Before an authorized publication, normalize RC1-specific destinations to the corresponding public main routes and update labels only after visual acceptance; preserve fixed artwork pins. See the [joint acceptance report](https://github.com/RunnerDeck/.github/blob/branding/v1.7-neon-evolution/design-system/tests/ORG-06-RELEASE-READINESS.md).

Desktop 1280/1920, tablet 768, mobile 320/390 in light and dark themes, actual image loading, keyboard/focus, screen reader and external link activation remain OPEN. No merge, tag or public release authorized. No change to product LICENSE, substantive product documents or technical versions.

## ORG-07 — Visual polish (2026-12-09)

Product input `e2a949f66b168caf8e09137bad137fc98e254a9fb146035ec742bba091906aba`; organization visual polish candidate `7c2cd67d4297eb47c56ca5748534ad7432d1958d`. Replace eight shared ORG-04 card references in the root and documentation index with immutable references to the new organization 480 × 220 variants. Retain the five original banner/badge references at ORG-04, all eight local product cards and all earlier assets. The two mixed card families now use the same source dimensions and card-frame geometry. Add consistent 1000 × 112 resource headers and navigation to the documentation index, roadmap, architecture and release-readiness pages; substantive document text is unchanged. Existing license and technical versions are unchanged. This is branding v1.7 RC1 (preview), not a published release. All seven earlier Accessibility Retest PASS results remain historical evidence at their original checkpoint. Actual card alignment, image loading, responsive light/dark rendering, keyboard/focus, screen reader and navigation activation are still OPEN; see the [joint acceptance report](https://github.com/RunnerDeck/.github/blob/3b69f5dad9648ef019c1572e63543fe4240bb5d0b7bcf80600c681a7a1126651/design-system/tests/ORG-06-RELEASE-READINESS.md). No merge, tag or publication authorized.

## ORG-07 R2 — Professional layout refinement (2026-12-09)

Product input: `145d5706de8b0361f6e313c5a87ebe614828ebb07008d31eeeaa6d426b4ee6fa`. Organization input: `5260c6fc1c13cee28d456b7068b360b8145c1499`. Normalize excess source blank lines in the product overview; place the documentation index navigation with the introduction before the section heading and neon strip. Correct the existing product-banner alternative to identify RunnerDeck rather than the Organization Hub. All card image sources, card labels, links, substantive paragraphs, tables and earlier artwork pins remain unchanged. The organization profile layout and section order are refined in the companion candidate. Native GitHub Markdown remains the readable content layer. The earlier seven organization accessibility PASS results and all card geometry evidence are retained; all ten actual visual test gates remain OPEN for R2. No publication or merge authorized.
