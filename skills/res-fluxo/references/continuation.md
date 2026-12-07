# Continuing a RES study into implementation

Use these conventions when the user selects implementation or a specific
continuation stage. A request for RES research ends with the upstream report
and handoff. A completed study alone does not start development.

The RES knowledge base (`re-<product>/`) is the source of truth. Keep its
`BUILD.md`, `STATUS.md`, charter, coverage matrix, evidence tags, network
shapes, rules, design tokens, PRD, parity criteria, barriers and open
questions available throughout implementation. A completed handoff zip may
be unpacked beside the app project; it is preferable to copying the live
study's sandbox and logs.

The local continuation skills are `res-architect`, `res-design`, `res-build`,
`res-backend`, `res-test`, `res-diff`, `res-entrepreneur`, `res-brand`,
`res-launch` and `res-deploy`. Start with `res-architect` after a study, then
choose later skills according to the user's goal. Branding, launch and
deployment are optional stages. These are local MIT-licensed adaptations of
the former Replica downstream skills; they are not part of the upstream RES
repository.

## Shared working contract

- Locate the RES KB from the user-supplied path or the matching
  `re-<product>/BUILD.md`. If there are several candidates, use the product
  named by the user; otherwise ask before choosing one. A closed study is
  ideal, but an explicitly partial study can be used with its gaps marked.
- Put implementation plans, matrices and logs in `res/` in the app project.
  `res/source.md` records the KB path, study date, scope, coverage and open
  questions. Put application source in the user's chosen project layout, not
  inside the RES evidence folder. Keep a relative link to the study in the working files.
- Carry RES tags (`[obs]`, `[net]`, `[doc]`, `[inf]`) and IDs into decisions.
  An inferred or blocked item remains uncertain until observed or decided.
  Network shapes are valid evidence for the new app's behavior and API design.
- For more information about the original, resume `reverse-engineering-saas`
  under its safety model and the user's authorization. Update the KB before
  changing derived plans or tests.
- Use the user's implementation and visual-fidelity goals. RES clean-room and
  data-handling rules still apply: no copied source code, logos, illustrations,
  brand names or long text in the new app; no real customer data in the KB.
  Document licensing and launch barriers as RES does, without adding a
  mandatory rebrand or fixed parity threshold.
