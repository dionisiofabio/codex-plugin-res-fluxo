---
name: res-brand
description: Develop or review a distinct name, identity and voice for a RES-based app when the user wants it. Use the RES barrier assessment without forcing a palette change or erasing observed design tokens.
---

# RES brand

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `clone/barriers.md`, `design/tokens.md`, and any `res/fixes.md` or
user brief. This stage is optional. Create `res/brand.md` and, if an
identity sweep is useful, `res/brand.json` with configured `avoid`, `domains`
and `colors` lists. Observed RES colors may remain in the new app; do not put
them in `colors` solely to force replacement.

Develop name, mark, palette and voice to the extent requested. Distinguish
the app's own identity from factual references to the original. Check
candidate names and rights where relevant; report the check and date rather
than assuming clearance. Preserve RES's boundary against copying logos,
illustrations, brand names as the app's identity, and long text.

The adjacent `sweep.py` reports configured names, domains and colors in the
project. Its hits require context review: a comparative page or authorized
integration is different from impersonation, and a measured color is not
automatically a defect. Run `contrast.py` from `res-design` if colors change.
Continue with `res-launch` when launch materials are wanted.
