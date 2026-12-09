# ORG-05 — Product presentation v1.7 (branch preview)

Reference: [RunnerDeck/.github ORG-04 checkpoint](https://github.com/RunnerDeck/.github/commit/225d0e4844f31246ed7d35c2d6bd4b33d9a5360f). Product base: `6af40788fd7be8c9576f81c185358f682c7d9fe1c3d094d8833d156e08edfc79`. This is a presentation-only preview, not a software release.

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
