---
name: res-architect
description: Plan the implementation after a RES SaaS study. Read its knowledge base directly, choose the stack, data model, API and build order, and create a working feature matrix. Use when a RES study is ready and the user wants to build or plan the app.
---

# RES architecture

Read [the RES continuation contract](../res-fluxo/references/continuation.md).
Locate the relevant `re-<product>/` KB. Read `BUILD.md`, `00-charter.md`,
`STATUS.md`, `inventory/`, `flows/`, `rules/`, `data-model/`,
`api/endpoints.md`, `design/tokens.md`, `clone/prd.md`, `clone/parity.md`,
`clone/barriers.md` and `questions.md` as relevant. The RES KB is the source;
do not require a separate recon map.

Write `res/source.md` with the KB path, study date, scope, coverage and open
questions. Write `res/architecture.md` (the adjacent `architecture.md` is a
starting template) and migrations or `res/schema.sql` when a database is
needed. Choose the stack from the user's constraints and the evidenced
requirements; the original stack is a clue, not an obligation or a ban.

For each flow, define the new app's route or action, permissions, inputs,
outputs, persistence and failure states. Use RES `[net]` shapes and `[obs]`
rules to infer contracts; label any remaining inference. Record integration
barriers and access methods from RES rather than assuming that an observed
endpoint is an approved runtime dependency.

Create `res/features.csv` with
`feature,area,priority,original,clone,notes`. Derive rows and priorities from
the RES charter, feature inventory and PRD. Set the implementation priority
to `must`, `should` or `could` for the agreed release. Retain each study's
priority code and its meaning in `notes`. Pipedrive P1–P5 ranks exploration
priorities and does not define release weights. Use `clone=no` for unbuilt work
and retain verified implementation status where one exists. Put RES IDs and
open questions in `notes`. This CSV tracks implementation; it never replaces
the RES evidence. Order the build by the user's release scope and meaningful
dependencies. Continue with `res-design`, `res-build` or `res-backend`.
