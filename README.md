# void

A minimal, pure-black Zola blog organized around focused subdirectories:

- `content/systems/` — OS, distributed systems, storage, memory, networking
- `content/inference/` — LLM serving, kernels, quantization, scheduling
- `content/compilers/` — IRs, passes, codegen, runtimes
- `content/hardware/` — GPUs, accelerators, microarchitecture, profiling
- `content/notes/` — Short logs, reading notes, experiments

## Local development

```powershell
# Install Zola (one-time)
winget install getzola.zola

# Serve locally with live reload
zola serve

# Build static output into ./public
zola build
```

## Writing a post

Create a Markdown file inside any section directory, e.g. `content/inference/flash-attention.md`:

```toml
+++
title = "Notes on FlashAttention"
date = 2026-12-26
description = "Why IO-awareness matters more than FLOPs."
[taxonomies]
tags = ["inference", "gpu"]
+++

Your markdown content here.
```

## Adding a new subdirectory

1. Create `content/<name>/_index.md` with `title`, `description`, `sort_by = "date"`, and `template = "section.html"`.
2. Add it to `extra.nav` and `extra.sections_order` in `config.toml`.

## Deployment

Works directly with GitHub Pages, Cloudflare Pages, Netlify, or Vercel using:
- Build command: `zola build`
- Output directory: `public`
