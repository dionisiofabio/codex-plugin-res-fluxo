---
name: res-design
description: Implement a design system from RES screen, component and token evidence. Use after a RES study when the user wants design tokens, components or visual fidelity for the new app.
---

# RES design

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `design/tokens.md`, `components/`, relevant `screens/` and indexed
evidence, plus `res/architecture.md` if present. The user's visual target
decides whether to reproduce observed colors, type, spacing and motion or
adapt them. Do not impose a mandatory palette change.

Write `res/design/tokens.json`, `res/design/tokens.css` and
`res/design/components.md`. The adjacent `tokens.json` is a starting
structure. Record RES evidence IDs for measured values and states, and mark
unmeasured values as choices. Use the observed screenshots and tokens at the
fidelity requested, including precise measurements when useful.

Build reusable primitives in the app's stack if requested. Check contrast
with the adjacent `contrast.py` and report any failures. Preserve RES's
clean-room boundary for source code, logos, illustrations, brand names and
long text; resolve font or asset licensing through the RES barriers. Continue
with `res-build`.
