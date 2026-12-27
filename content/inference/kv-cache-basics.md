+++
title = "Sizing KV cache before choosing a batch size"
date = 2026-12-22
description = "Quick back-of-the-envelope math for decode memory pressure."
[taxonomies]
tags = ["inference", "llm", "memory"]
+++

During autoregressive decode, throughput is almost always bounded by memory bandwidth rather than compute. The first number worth computing before tuning a serving engine is the KV cache footprint per token:

```text
bytes_per_token = 2 * num_layers * num_kv_heads * head_dim * dtype_bytes
```

With grouped-query attention (GQA), `num_kv_heads` is much smaller than `num_query_heads`, which is the main reason long-context serving became practical without exploding HBM usage.

## Checklist when profiling decode

1. Measure **KV cache utilization** and preemption rate before touching kernel flags.
2. Separate **prefill** (compute-bound) from **decode** (bandwidth-bound) in your latency histograms.
3. Verify whether `continuous batching` is actually saturating memory bandwidth at your target sequence length.
