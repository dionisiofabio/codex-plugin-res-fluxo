---
name: res-backend
description: Build authentication, storage, payments, jobs and integrations for an app studied with RES. Use RES rules, data model and observed API shapes as evidence for the new backend.
---

# RES backend

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
`res/architecture.md`, the KB's `data-model/`, `rules/`, `api/endpoints.md`,
`clone/parity.md` and open questions. Implement the new app's backend in
the chosen stack. RES `[net]` shapes inform fields, transitions, errors and
permissions; keep their IDs in `res/backend.md` where they affect decisions.

Build only the services the release scope needs. For each feature, define
validation, authorization, persistence, retries and failure handling. Test
cross-user access and important state transitions. Select payment, email and
integration providers from the user's requirements and RES barriers rather
than from a fixed vendor list. For an integration with the original service,
assess its authorization and access method separately; observation alone is
not a credential or permission.

Follow the user's authorization for creating development or production
resources. Keep secrets out of source, logs and chat; put variable names in
`.env.example`. Use test credentials for development checks and live
credentials only for authorized production setup. Update `res/features.csv`
and `res/backend.md` with verified work and remaining gaps. Continue with
`res-test`.
