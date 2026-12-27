+++
title = "Arithmetic intensity and the roofline"
date = 2026-12-15
description = "Deciding whether a kernel needs fewer FLOPs or fewer bytes."
[taxonomies]
tags = ["hardware", "gpu", "performance"]
+++

Before rewriting a kernel, calculate its **arithmetic intensity** (`FLOPs / byte` moved from main memory):

| Regime | Meaning | What actually helps |
| --- | --- | --- |
| Below ridge point | Memory-bound | Fusion, tiling, lower precision, better coalescing |
| Above ridge point | Compute-bound | Tensor cores, instruction scheduling, fewer FLOPs |

The ridge point of a device is simply:

```text
ridge_point = peak_flops_per_sec / peak_bandwidth_bytes_per_sec
```

Knowing which side of that line you are on prevents hours of optimizing the wrong bottleneck.
