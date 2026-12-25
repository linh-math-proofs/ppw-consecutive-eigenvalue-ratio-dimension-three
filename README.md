# The Payne–Pólya–Weinberger Conjecture for Consecutive Dirichlet Eigenvalue Ratios in Dimension Three

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.25553818](https://doi.org/10.5281/zenodo.25553818)  
**Source Problem:** [arXiv:2611.40467](https://arxiv.org/abs/2611.40467)  
**Read:** [Overview](OVERVIEW.pdf) · [Research Note](RESEARCH_NOTE.pdf)

## Quick Idea (Overview)

[![Research Overview](OVERVIEW.png)](OVERVIEW.pdf)

**Download:** [Overview PDF](https://github.com/linh-math-proofs/ppw-consecutive-eigenvalue-ratio-dimension-three/raw/main/OVERVIEW.pdf) · [Research Note PDF](https://github.com/linh-math-proofs/ppw-consecutive-eigenvalue-ratio-dimension-three/raw/main/RESEARCH_NOTE.pdf) · [Preview PDFs on Zenodo](https://doi.org/10.5281/zenodo.25553818)

Payne, Pólya and Weinberger conjectured that for every bounded open set Ω ⊂ ℝ^d and every m ≥ 1 the ratio λ_{m+1}(Ω)/λ_m(Ω) of consecutive Dirichlet eigenvalues is at most j_{d/2,1}^2/j_{d/2−1,1}^2, the value of λ_2/λ_1 for a ball. The cases m ≤ 4 are known in every dimension, Huang, Song, Zhou and Zou settled the planar case for all m, and Badalov (2026, aiXiv:2612.06107) previously stated the three-dimensional bound for all m using a computer-assisted interval certificate. We give an independent, purely analytic proof of the conjecture in dimension three for every m ≥ 1 and characterize equality: it holds if and only if Ω splits off a ball whose ground state lies in H_0^1(Ω), while the rest of Ω contributes exactly m − 1 eigenvalues up to the ball's first eigenvalue and none in the following gap. In particular the inequality is strict for connected Ω and m ≥ 2. The proof replaces the complex structure of the planar argument by quaternions: a degree argument on S^3 yields a common centre for quaternion-valued Ashbaugh–Benguria trial fields, and a spin–orbit sector lemma reduces everything to three radial inequalities proved by partial fractions.

## Repository layout

| path | what |
|---|---|
| [`OVERVIEW.pdf`](OVERVIEW.pdf) / [`OVERVIEW.tex`](OVERVIEW.tex) | Short standalone Overview of the result, obstruction, and proof mechanism |
| [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) / [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Notes

- **AI assistance.** The proof search, computational verification, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_ppw_consecutive_eigenvalue_ratio_dimension_three,
  author       = {Linh V. H. Le},
  title        = {The Payne–Pólya–Weinberger Conjecture for Consecutive Dirichlet Eigenvalue Ratios in Dimension Three},
  year         = {2026},
  doi          = {10.5281/zenodo.25553818},
  url          = {https://doi.org/10.5281/zenodo.25553818}
}
```
