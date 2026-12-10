---
layout: page
title: SIGMo
description: High-Throughput Batched Subgraph Isomorphism on GPUs for Molecular Matching
img: assets/img/projects/sigmo_logo.png
importance: 1
category: work
github: https://github.com/antonio-decaro/SIGMo
github_stars: antonio-decaro/SIGMo
---

SIGMo is a portable, high-throughput subgraph isomorphism framework for GPUs, designed for **batched molecular matching** in drug discovery pipelines.

Subgraph isomorphism is NP-complete in general, but the molecular matching formulation comes with domain constraints that SIGMo exploits through a filter-and-join strategy:

- **Multi-level iterative filtering** based on neighborhood signature encoding, which prunes candidates before the join phase.
- **GPU-optimized join** using a stack-based DFS traversal.
- **Portability**: written in SYCL, it runs on NVIDIA, AMD and Intel GPUs.

### Highlights

- Up to **1470× speedup** over state-of-the-art subgraph isomorphism frameworks on a large dataset from ZINC.
- **7.7 billion matches per second** on a cluster with 256 GPUs.

### Links

- Paper: [SC 2025](https://doi.org/10.1145/3712285.3759782) ([PDF]({{ '/assets/pdf/SC25.pdf' | relative_url }}), [slides]({{ '/assets/pdf/slides/SC25.pdf' | relative_url }}))
- Code: [github.com/antonio-decaro/SIGMo](https://github.com/antonio-decaro/SIGMo)
