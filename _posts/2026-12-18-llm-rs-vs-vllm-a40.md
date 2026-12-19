---
layout: post
title: "llm-rs vs vLLM on an A40: Same Chip, Different Answers"
author: Mohan Kumar
series: llm-rs
tags: [rust, cuda, llm-inference, gpu-kernels, vllm, tensor-cores]
---

[Yesterday's post]({% post_url 2026-12-17-llm-rs-bf16-7b-vs-vllm %}) compared llm-rs and vLLM 0.34 on BF16 Qwen2.5-7B on an RTX A5000. It ended with a fix tuned on that card. So I reran the whole benchmark on an NVIDIA A40, the cheapest datacenter card on RunPod that runs llm-rs ($0.59/hr). The A40 is a good test because it isn't a new architecture. It's the same GA102 chip as the A5000, with the same instruction set, so the same kernels run unchanged. Only the proportions differ:

| | RTX A5000 | A40 |
|---|---:|---:|
| SMs | 64 | 84 |
| Memory | 24 GB | 48 GB |
| Bandwidth | 768 GB/s | 696 GB/s |
| Power limit | 230 W | 300 W |

Same chip, same code, and three of yesterday's conclusions changed.

## Results

The setup is identical to yesterday's: AIPerf 0.13 with streaming chat completions, fixed lengths of 256 in and 256 out (plus a long-prompt cell with 2,048 in), `ignore_eos`, fresh prompts, and two interleaved rounds per configuration. The rounds agree within 1%. "Tuned" means 95% of GPU memory and at most 128 running sequences for both servers; llm-rs also stores KV values in FP8, which is lossless on this model.

Output tokens/s, mean of the two rounds:

| A40 | c1 | c16 | c64 | c128 | c256 | 16 at once, 2,048 in |
|---|---:|---:|---:|---:|---:|---:|
| **llm-rs, defaults** | **38.9** | 493 | 1,497 | 2,322 | **2,879** | 319 |
| llm-rs, tuned | 38.9 | 494 | 1,513 | **2,350** | 2,351 | 323 |
| vLLM, defaults | 35.6 | 500 | 1,578 | 2,308 | 2,805 | **328** |
| vLLM, tuned | 35.5 | **501** | **1,579** | 2,304 | 2,300 | 328 |

Taking each engine's better setting, here's where things stand on the two cards:

| | A40 | A5000 |
|---|---|---|
| One request | llm-rs **+9%** | llm-rs +4% |
| 16 at once | vLLM +1% | vLLM +6% |
| 64 at once | vLLM +4% | vLLM +10% |
| 128 at once | llm-rs **+2%** | tie |
| 256 at once | llm-rs **+3%** | tie |
| 2,048-token prompts | vLLM +2% | vLLM +5% |

On the A40, llm-rs is ahead or within 4% everywhere.

## What changed between the cards

**1. The single-request lead grew to 9%.** One request means reading all 15.2 GB of weights per token. At 696 GB/s that takes at least 21.8 ms, and llm-rs decodes at 25.5 ms a token, 86% of that limit. vLLM takes 28.0 ms. With less bandwidth than the A5000, the share of it each engine reaches matters more, and our gemvs reach more.

**2. The "tuned" setting stopped being an improvement.** On the 20 GB A4500 and the 24 GB A5000, capping running sequences at 128 and freeing memory for KV cache helped a lot, because the KV cache was the limit. With 48 GB it isn't: our defaults already hold 457K KV tokens, and vLLM's 506K. Now the cap only gets in the way. At 256 requests it cost llm-rs 18% (2,879 → 2,351) and vLLM 18% (2,805 → 2,300). On this card the defaults are the best setting for both engines. **A "best configuration" is a property of the card, not of the engine.**

**3. Yesterday's fix doesn't help here.** That fix sent batches of 9–64 rows to our prefill GEMM instead of our decode GEMM, because on the A5000 the decode GEMM slowed down sharply as rows grew. On the A40, timed on the same layer shapes, it barely slows at all:

| Gate/up GEMM, µs | 8 rows | 16 | 24 | 40 | 56 |
|---|---:|---:|---:|---:|---:|
| Decode GEMM, A5000 | 415 | 419 | 434 | 499 | 581 |
| Decode GEMM, A40 | 515 | 517 | 520 | 524 | 531 |
| Prefill GEMM, A40 | | 539 | 540 | 545 | 550 |

On the A5000 the decode GEMM loses 40% between 8 and 56 rows. On the A40 it loses 3% and stays ahead of the prefill GEMM throughout. My best guess is that the 64-SM, 230 W card runs out of compute for the kernel's per-step input conversion once the batch reaches a few dozen rows, while the A40's extra SMs and power budget absorb it. The serving sweep agrees:

| A40, output tokens/s | 16 at once | 32 at once | 64 at once |
|---|---:|---:|---:|
| Old cutoff (decode GEMM up to 64 rows) | **499** | **903** | **1,511** |
| New cutoff (8 rows, 32 for gate/up) | 493 | 891 | 1,501 |

So the change that gave +16% at 64 requests on the A5000 costs about 1% on the A40. The results table above was measured with the new cutoff, so llm-rs would be about 1% higher at 16–64 requests with the old one. That doesn't change any conclusion, but it means a fixed threshold is wrong for at least one of the two cards.

## The tensor cores, again

Nsight Systems, counting kernels that issue `mma.sync`:

| A40 | GPU busy | Tensor-core share of kernel time | GEMMs | Attention |
|---|---:|---:|---:|---:|
| One request | 99.7% | 1.8% | 0.6% | 1.2% |
| 128 at once | 99.5% | 93.7% | 81.1% | 12.6% |
| 256 at once | 97.9% | 91.7% | 75.4% | 16.3% |

It's the same picture as on the A5000. Under load, more than 90% of kernel time runs on tensor cores and the GPU stays busy. A single request runs on the gemvs by design, since a matrix-vector product is a memory problem. Attention's share grows with load, to 16% at 256 requests, because with 48 GB of KV cache all 256 run at once and their contexts keep growing.

## What's next

The lesson of the two runs is that the crossover between the two GEMMs isn't a constant. It depends on SM count, clocks and power limits, even within one chip family. Instead of picking a threshold per card, llm-rs should measure it. At startup, during warmup, it can time both GEMMs on the model's own layer shapes at a few row counts and use the crossover it finds. That costs well under a second and keeps the A5000's +16% without giving up the A40's 1%.

After that, the remaining gap at 16–64 requests calls for a GEMM written for small batches: BF16 inputs loaded asynchronously, and enough weight tiles in flight to stream at the gemvs' rate while the tensor cores work.

A few caveats, as before. This is one model, one workload shape with no shared prefixes, and fixed output lengths. At 256 in / 256 out, half the GPU work is prefill, even though AIPerf reports output tokens. And both cards are Ampere: FP8 needs Ada or Hopper, and that's a run for another day.
