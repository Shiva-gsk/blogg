+++
title = "Why tail latency dominates distributed reads"
date = 2026-12-20
description = "A short note on fan-out amplification and hedged requests."
[taxonomies]
tags = ["systems", "latency", "networking"]
+++

When a single user request fans out to `N` backend shards, the overall response time is governed by the *slowest* shard, not the average.

If each shard has a 99th-percentile latency spike with probability `p = 0.01`, the probability that a request touching `N = 50` shards hits at least one slow shard is:

```text
1 - (1 - 0.01)^50 ≈ 0.395 (39.5%)
```

Average latency barely moves while p99 explodes.

## Practical levers

- **Bounded queues** and explicit backpressure instead of letting work pile up invisibly.
- **Hedged requests** after a short delay (e.g., p95) with idempotent cancellation.
- **Strict timeout budgets** propagated from the edge downward so dead work stops early.
