# A smooth isometric embedding of the complete hyperbolic plane in Euclidean four-space

Peiwei Wu and Qian Peng (2026), version 2.0.0. [Zenodo version DOI](https://doi.org/10.5281/zenodo.24865385).

The complete hyperbolic plane admits a bounded smooth isometric embedding in Euclidean four-space. It extends continuously and injectively to the closed Poincare disk. On the ideal boundary the extension restricts to a smooth embedded circle. The same construction applies to every smooth metric on the open disk that strictly dominates the round background metric specified in Theorem 1.2.

## Proof and sources

The paper proves exterior estimates for a compact primitive metric addition in any prescribed finite derivative order. A tubular retraction along the oscillation plane gives injectivity at each step, following Kenta Kitamura's observation. Summable exterior errors then give smooth convergence on interior compact sets and along the ideal circle. OpenAI Family 333 supplies the compact analytic construction. Its Lean 4 formalization covers smooth isometric immersions of closed surfaces. The proofs of the prescribed-order estimate and the noncompact embedding are given in this article. [Lean scope for Family 333](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/lean/docs/333.md). [Kitamura's manuscript](https://github.com/KitaKen1/smooth-isometric-embeddings-r4/blob/dfd56cb7f1ead21fff0435c0b757cded8245325b/PDF/smooth-isometric-embeddings-r4.pdf).

## Manuscript and versions

[Read the paper](hyperbolic-plane.pdf) or [read the TeX source](hyperbolic-plane.tex). Compile the single source file with `tectonic hyperbolic-plane.tex`. The [v2.0.0 release](https://github.com/zxcipo753/hyperbolic-plane-isometric-embedding-r4/releases/tag/v2.0.0) contains the PDF, the source archive and a SHA-256 manifest.

The [first version](https://doi.org/10.5281/zenodo.24864558) gives the twice continuously differentiable embedding. The [concept DOI](https://doi.org/10.5281/zenodo.24864557) covers the version history.

## Authors

- Peiwei Wu. [ORCID 0009-0008-3096-1669](https://orcid.org/0009-0008-3096-1669).
- Qian Peng, corresponding author. [ORCID 0009-0009-2486-2485](https://orcid.org/0009-0009-2486-2485). [Email](mailto:qianpeng@student.unimelb.edu.au).

## Author contributions and use of AI

The project brief for Peiwei Wu and Qian Peng identified the complete-plane question, supplied the closed-surface reference and proposed an exhaustion by annuli. An author checked the citations and estimates in the first version and the smoothness argument against the source manuscripts. Qian Peng is the corresponding author. Codex developed the locally finite construction and the prescribed-order estimates, adapted Kitamura's embedding argument, searched the literature and drafted and revised the manuscript.
