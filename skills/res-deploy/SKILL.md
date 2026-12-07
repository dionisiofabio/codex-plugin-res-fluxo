---
name: res-deploy
description: Prepare and deploy a RES-based app according to the user's authorization and the RES production barriers. Use when the user asks to publish, connect a domain, release mobile builds or assess launch readiness.
---

# RES deployment

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `clone/barriers.md`, `clone/prd.md`, `clone/parity.md`,
`res/architecture.md`, `res/parity.md`, `res/bugs.md` and any launch files
that exist. Use the adjacent `preflight.md` as a checklist to adapt, not as
a universal gate. Record results and decisions in `res/deploy.md`.

Verify the production build, material flows, data isolation, secrets,
backups, integration approvals, required disclosures and unresolved RES
barriers that apply to this release. Distinguish actual blockers from
optional parity or identity preferences. A failed rebrand sweep or arbitrary
feature score does not by itself veto a RES-backed release. If publication
has already been authorized, proceed within that scope; otherwise prepare
the reviewable release and request approval as the final step.

Configure the chosen host, domain, database, payment, email and OAuth
providers as needed. Leave manual sign-in, payment or secret entry to the
user when required; do not expose credentials. Test the live core flow after
deployment and record the URL, monitoring, rollback path and remaining
barriers. Release mobile builds only when part of the user's requested scope.
