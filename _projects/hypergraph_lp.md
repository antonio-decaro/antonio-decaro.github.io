---
layout: page
title: Hypergraph Label Propagation
description: Community detection on hypergraphs with portable GPU programming models
importance: 3
category: work
github: https://github.com/antonio-decaro/hypergraph-gpu-label-propagation
github_stars: antonio-decaro/hypergraph-gpu-label-propagation
---

Hypergraphs model relationships among more than two entities at once, but their sparsity and irregular structure make them hard to process efficiently on GPUs.

This project implements the **label propagation** community detection algorithm for hypergraphs with three portable programming models, **OpenMP, SYCL and Kokkos**, and compares their programmability and performance on NVIDIA, AMD and Intel GPUs.

The work received the **Best Paper Award** at PDP 2026.

### Links

- Paper: [PDP 2026](https://doi.org/10.23919/PDPCPS00030.2026.00015) ([PDF]({{ '/assets/pdf/PDP26_1.pdf' | relative_url }}), [slides]({{ '/assets/pdf/slides/PDP26_1.pdf' | relative_url }}))
- Code: [github.com/antonio-decaro/hypergraph-gpu-label-propagation](https://github.com/antonio-decaro/hypergraph-gpu-label-propagation)
