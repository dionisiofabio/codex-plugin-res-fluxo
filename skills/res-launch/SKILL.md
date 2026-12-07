---
name: res-launch
description: Prepare landing page, pricing, store listing and launch materials for a RES-based app when requested. Use the RES PRD, barriers and chosen positioning without mandatory rebranding or a fixed pricing model.
---

# RES launch

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `clone/prd.md`, `clone/barriers.md`, `findings.md`, and optional
`res/fixes.md` and `res/brand.md`. Produce only the launch materials relevant
to the user's product: `res/launch/landing.md`, `pricing.md`,
`listing.json` or `launch-plan.md` as applicable.

Ground product claims, comparisons and pricing research in dated sources.
Do not invent customers, testimonials, ratings or results. The original's
name may be used for a factual comparison when appropriate, but not as the
new app's identity. Attribute any short review quotation; do not present
another product's reviewers as the new app's customers.

For app-store publication, use the adjacent `listing.py` to check the
listing. `listing.example.json` is a starting shape. In descriptive fields,
matches with configured names are flagged for context review by default.
Set `allow_comparisons` to `false` only for an explicitly stricter project.
Review current store rules and RES barriers before publication. Choose
pricing, tiers and providers from the user's goals; no fixed count or vendor
is required. Continue with `res-deploy` when authorized.
