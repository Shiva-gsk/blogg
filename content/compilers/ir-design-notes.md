+++
title = "Designing a small IR that stays easy to verify"
date = 2026-12-18
description = "Keep invariants explicit and run a verifier after every pass."
[taxonomies]
tags = ["compilers", "ir"]
+++

Most compiler bugs are not clever miscompilations—they are violated structural invariants introduced three passes earlier.

Two habits pay off immediately:

1. **Single Static Assignment (SSA)** with explicit block arguments instead of fragile phi placement rules.
2. A **mandatory verifier** that runs after every transformation in debug and test builds.

```text
parse -> lower -> verify -> opt_pass -> verify -> codegen
```

If a pass breaks type consistency, dominance, or terminator placement, fail right at the pass boundary instead of debugging corrupted assembly downstream.
