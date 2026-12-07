---
name: res-diff
description: Compare a RES-based app with the studied product across features, behavior and visual fidelity. Use when the user asks what is missing, how close the app is, or whether it meets the chosen release scope.
---

# RES parity

Read [the RES continuation contract](../res-fluxo/references/continuation.md),
the KB's `clone/parity.md`, feature inventory, flows, screen evidence and
barriers, plus `res/features.csv` and the new app. Choose comparisons from
the user's fidelity and release goals. Do not impose a universal score or
mandatory rebrand.

Run the tools from the app project using the directory containing this
`SKILL.md`. Select the
reference image from the KB evidence index. The macOS helper accepts the
JPEG captures in the Pipedrive study directly. Elsewhere supply a decoded
non-interlaced PNG copy while preserving the original evidence.

```bash
diff_dir="<installed path to the res-diff skill>"
python3 "$diff_dir/parity.py" res/features.csv --markdown > res/parity.md
python3 "$diff_dir/imgdiff.py" "$reference_screen" res/clone-screens/S-001.png --mode layout
python3 "$diff_dir/imgdiff.py" "$reference_screen" res/clone-screens/S-001.png --mode pixel
```

Use the KB's evidence index to select the correct reference screenshot; keep
viewport and state comparable. Layout and pixel modes answer different
questions. Compare behavior against RES rules and acceptance tests, including
errors and persistence. `res/parity.md` should report scores, missing work,
material defects, inferred areas and relevant production barriers. The user
and release scope determine what to build next. Continue with `res-build`,
`res-entrepreneur` or `res-deploy` as appropriate.
