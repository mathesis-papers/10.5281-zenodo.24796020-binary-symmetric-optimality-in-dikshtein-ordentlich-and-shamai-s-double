# Binary symmetric optimality in Dikshtein, Ordentlich and Shamai's double-sided bottleneck

**Authors:** Haobo Ma, Wenlin Zhang

We prove Conjecture 3 in Section 3.1 (p. 11) of Dikshtein, Ordentlich and Shamai, extending their symmetric-channel comparison in Remark 6 beyond symmetric experiments: for each fixed pair of budgets, binary symmetric test channels attain the double-sided information bottleneck in an explicit interval ending at independence, uniformly over finite outputs. A quantitative Jensen inequality for squared posterior biases bounds the higher-order terms by the loss in the quadratic term. We also identify the optimizing posterior laws at positive correlation on that interval and give a direct proof of the comparison in Remark 6 at every crossover.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24796021](https://doi.org/10.5281/zenodo.24796021)
- Concept DOI: [https://doi.org/10.5281/zenodo.24796020](https://doi.org/10.5281/zenodo.24796020)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [op-dos2022c3](https://mathesis-omega-research.apps.chrono-ai.fun/papers/op-dos2022c3?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Binary symmetric optimality in Dikshtein, Ordentlich and Shamai's double-sided bottleneck. Mathesis, version 2. https://doi.org/10.5281/zenodo.24796021

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/0b8e5c633c617d660d0e7b09e12780539b717ab0/D5/S3/Entropy/DoubleSidedBottleneckBSC.lean#L928) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/0b8e5c633c617d660d0e7b09e12780539b717ab0/D5/S3/Entropy/DoubleSidedBottleneckBSC.lean#L928) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
