---
name: res-entrepreneur
description: Research user complaints and unmet needs around a RES-studied product, then turn sourced findings into product improvements and positioning. Use when the user wants a better alternative or market angle.
---

# RES market improvements

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `findings.md`, `clone/implications.md`, `clone/prd.md`, public
sources and open questions. Extend the RES evidence base with public reviews,
forums, feature requests and changelogs relevant to the user's market.

Record review source, URL, date, rating when present and text in
`res/reviews.csv`; do not invent reviews, counts or quotations. Use suitable
browser tools, public feeds or APIs with human-scale request rates. The
adjacent `reviews.py` and `themes.json` can group themes:

```bash
python3 "<installed path to the res-entrepreneur skill>/reviews.py" res/reviews.csv --out res/feedback.md
```

Describe sample limits, then rank complaints, missing features and underserved
jobs by evidence and relevance. Write `res/fixes.md` with a feasible fix plan
and positioning options. Add chosen improvements to `res/features.csv` without
claiming that the original had them. Factual comparisons may name the original
where appropriate; do not present its identity or reviewers as belonging to
the new app. Continue with `res-build`, `res-brand` or `res-launch` if requested.
