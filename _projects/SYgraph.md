---
layout: page
title: SYgraph
description: A portable library for graph analytics on heterogeneous GPUs
img: assets/img/projects/sygraph_logo.png
importance: 2
category: work
github: https://github.com/antonio-decaro/SYgraph
github_stars: antonio-decaro/SYgraph
---

SYgraph is a portable, header-only framework for **graph analytics on heterogeneous GPUs**, written in SYCL.

Graph algorithms are memory-bound and irregular, and most state-of-the-art GPU implementations are written in CUDA, so they cannot run on supercomputers equipped with AMD or Intel GPUs. SYgraph addresses both problems:

- An efficient **two-layer bitmap data layout** optimized for GPU memory.
- **No pre- or post-processing** steps required.
- A single code base that targets **any SYCL-supported device**, including NVIDIA, AMD and Intel GPUs.

### Highlights

- Competitive performance against state-of-the-art frameworks on NVIDIA GPUs, on graphs with up to 21 million nodes and 530 million edges.

### Links

- Paper: [ICPP 2025](https://doi.org/10.1145/3754598.3754615) ([PDF]({{ '/assets/pdf/ICPP25.pdf' | relative_url }}), [slides]({{ '/assets/pdf/slides/ICPP25.pdf' | relative_url }}))
- Poster: [IWOCL 2025](https://doi.org/10.1145/3731125.3731132) ([PDF]({{ '/assets/pdf/IWOCL25.pdf' | relative_url }}))
- Code: [github.com/antonio-decaro/SYgraph](https://github.com/antonio-decaro/SYgraph)
