# The sharp constant in the normalized Perron diameter problem of Dudarov et al.

**Authors:** Haobo Ma, Wenlin Zhang

Paths answer the printed Problem of Dudarov et al. (arXiv:2307.04740v1, §2.3, p. 6) negatively because the mean of a unit vector tends to zero. For the normalization of their Theorems 10 and 11, let S be the sum of the positive unit distance Perron vector on n vertices. Over graphs of diameter d, the infimum of 2S²/n − 1 is asymptotic to √(3/d). We bound the slack in the triangle inequality and construct cliques with distant groups of leaves.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25510776](https://doi.org/10.5281/zenodo.25510776)
- Concept DOI: [https://doi.org/10.5281/zenodo.25510775](https://doi.org/10.5281/zenodo.25510775)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [dudarov-et-al-2023-perron-diameter-normalization](https://mathesis-omega-research.apps.chrono-ai.fun/papers/dudarov-et-al-2023-perron-diameter-normalization?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). The sharp constant in the normalized Perron diameter problem of Dudarov et al.. Mathesis, version 1. https://doi.org/10.5281/zenodo.25510776

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5632aaa476b7ed9ff6e633803fd279c6d14da78a/D5/S3/Combinatorics/SpectralGraph/PerronDiameter/PrintedNormalization.lean) | No public receipt |
| Proposition (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5632aaa476b7ed9ff6e633803fd279c6d14da78a/D5/S3/Combinatorics/SpectralGraph/PerronDiameter/PrintedNormalization.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5632aaa476b7ed9ff6e633803fd279c6d14da78a/D5/S3/Combinatorics/SpectralGraph/PerronDiameter/PrintedNormalization.lean) | No public receipt |
| Proposition (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5632aaa476b7ed9ff6e633803fd279c6d14da78a/D5/S3/Combinatorics/SpectralGraph/PerronDiameter/PrintedNormalization.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
