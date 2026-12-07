---
name: res-test
description: Test a RES-based app against the original study's flows, rules and parity criteria. Use when the user wants QA, end-to-end tests or bug fixes after implementation.
---

# RES testing

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `clone/parity.md`, `rules/`, `flows/`, `inventory/coverage.md` and
`questions.md`, and the implemented app. Write `res/test-plan.md` and
`res/bugs.md`; the adjacent templates are optional starting points.

For every in-scope flow, test the observed happy path, meaningful edge and
permission cases, and the RES Given/When/Then rules. Trace each expected
result to a RES ID. Keep inferred or blocked behavior separate from
confirmed expectations. Automate against the new app where useful, using
Playwright or the project's existing tools. Check browser errors, failed
requests, accessibility and responsive states when applicable.

For further observations of the original, resume `reverse-engineering-saas`
with its browser methods and safety model. Report reproduced defects with severity, steps, expected and
actual results, and evidence. Fix material failures and rerun the affected
flows. Continue with `res-diff` for parity assessment.
