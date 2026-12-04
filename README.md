**English** | [简体中文](README.zh-CN.md)

# serving-lab

A personal lab for learning LLM inference and serving infrastructure — by measuring, not by guessing.

## Why this lab exists

I'm a backend software engineer at a tech company, with a background in computer science and data.

When DeepSeek-R1 and DeepSeek-V4.1-Flash were released, together with their papers, I was struck by how far one lab can push the underlying infrastructure of large models — squeezing compute, inference, and caching to their limits, and even using TileLang to loosen the dependency on CUDA. I found that work both stunning and valuable. Admiring it turned into a strong interest of my own in AI infrastructure and inference optimization.

Why serving / inference infrastructure, instead of the noisier tracks — applications, agents, fine-tuning? Two reasons. First, genuine interest, as described above. Second, a calculated bet: this field still has many problems that require hands-on exploration and manual optimization, and comparatively fewer people working on them. Application-layer work — and even training itself — faces a higher risk of being automated away, with far more competition. I would rather go where the hard, hands-on problems are.

## Six-month goals

1. Independently propose well-scoped, infrastructure-level optimization options for a given problem.
2. Build a small, presentable demo that shows what I've learned and understood about AI infra and inference optimization.
3. Not necessarily land a job — but earn interview opportunities related to AI infra, inference, and optimization.

## How the lab works

- **Predict first, then measure.** Every experiment starts with a written prediction; the measured result is compared against it, and the gap is explained.
- **AI-guided, hands-on execution.** An AI mentor guides me through each experiment end to end; the doing and the evaluating are mine.
- **At least 10 hours per week.**
- Everything that fits runs on my own RTX 4090 (WSL2). When experiments outgrow it, I'll rent cloud GPUs.

Each experiment lives in its own subdirectory with a `README.md` recording three things: **how to reproduce it, what I predicted, and what I measured** — the raw material for my devlog and prediction cards.
