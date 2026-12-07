---
name: res-build
description: Build the new app from the RES knowledge base and implementation plan, screen by screen and flow by flow. Use when the user wants to implement or continue a RES-studied app.
---

# RES build

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `BUILD.md`, screens, flows, rules, API shapes, data model, parity
criteria and evidence relevant to the feature, plus `res/architecture.md`
and `res/design/` when present. The RES KB remains the detailed spec.

Implement in the user's chosen app project. Start with a working core flow,
then follow the release scope. Include the observed empty, loading, filled,
error, permission and responsive states that apply. Use shared design tokens
where useful, including the actual measured values when visual fidelity is
the goal. Write the new app's code; follow RES's clean-room boundary for
the original's code, assets and long text.

Update `res/features.csv` with verified `yes`, `partial` or `no` status and
keep `res/build-log.md` with the RES screen/flow IDs, what was implemented,
tests run and remaining gaps. Save clone screenshots under
`res/clone-screens/` when comparing visuals. If behavior is unclear, resume
`reverse-engineering-saas` under its safety model, update the KB, then
continue. RES network shapes may inform the new app's behavior and API.

Use `res-backend` for real persistence and integrations, `res-test` for flow
verification, and `res-diff` for parity comparisons as needed.
