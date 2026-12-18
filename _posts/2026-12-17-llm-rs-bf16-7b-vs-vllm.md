---
layout: post
title: "llm-rs vs vLLM on a BF16 7B: Tied at the Top, and the Middle Gap Found"
author: Mohan Kumar
series: llm-rs
tags: [rust, cuda, llm-inference, gpu-kernels, vllm, tensor-cores]
---

The [last head-to-head]({% post_url 2026-11-20-llm-rs-7b-vs-vllm %}) ran a 4-bit 7B model. This one runs Qwen2.5-7B in plain BF16, on the same RunPod RTX A5000 (24 GB, 768 GB/s), with AIPerf 0.13 as the load generator and vLLM 0.34 on the other side. I wanted to know two things: does continuous batching in llm-rs actually keep the tensor cores busy, and where does it still lose to vLLM?

The short version:

- **One request:** llm-rs is **4% faster** (46.0 vs 44.1 tok/s), at 21.5 ms a token against the ~19.8 ms it takes just to read the 15.2 GB of weights.
- **128 and 256 at once:** a **tie**, at about 2,200 tok/s.
- **16 and 64 at once:** vLLM led by **12% and 28%**. The profile pointed at one kernel. A dispatch change took c64 up **16%**, and the gap is now 6% at c16 and 10% at c64.

## Setup

Each AIPerf cell used fixed-length synthetic prompts, streaming chat completions and `ignore_eos`: 256 tokens in and 256 out, plus a long-prompt cell with 2,048 in. The request counts were 16 at c1, 64 at c16, 256 at c64, and 512 at c128 and c256. Every prompt was fresh, so the prefix-cache hit rate was 0% on both servers.

Every configuration ran twice, interleaved, and the rounds agree within 2%. I compared two settings of each server:

- **Defaults.** llm-rs uses vLLM's: 90% of GPU memory, a BF16 KV cache, 256 running sequences and a 2,048-token step budget.
- **Tuned.** Both servers ran at 95% of memory with at most 128 running sequences. llm-rs also stored KV *values* in FP8 and kept keys in BF16. On this model that's lossless (WikiText-2 perplexity 7.665 vs 7.664). Full FP8 keys break it, because Qwen2.5's key biases run into the hundreds. The tuned llm-rs has 171K KV tokens to vLLM's 128K.

## Results

Output tokens/s:

| | c1 | c16 | c64 | c128 | c256 | 16 at once, 2,048 in |
|---|---:|---:|---:|---:|---:|---:|
| llm-rs, defaults, before | 46.0 | 533 | 1,321 | 2,179 | 2,059 | 304 |
| **llm-rs, defaults, now** | **46.0** | **561** | **1,528** | 2,176 | 2,071 | **314** |
| llm-rs, tuned, now | 45.9 | 561 | 1,537 | 2,199 | 2,201 | 317 |
| vLLM, defaults | 44.1 | 597 | 1,694 | 2,190 | 1,934 | 333 |
| vLLM, tuned | 44.1 | 596 | 1,697 | 2,192 | 2,186 | 333 |

Latency, llm-rs defaults now against vLLM defaults:

| | TTFT, llm-rs / vLLM | Inter-token latency, llm-rs / vLLM |
|---|---:|---:|
| c1 | 81 / 89 ms | 21.5 / 22.4 ms |
| c16 | 584 / 591 ms | 26.3 / 24.5 ms |
| c64 | 1,223 / 1,411 ms | 37.1 / 32.2 ms |
| c128 | 1,651 / 1,929 ms | 52.3 / 50.8 ms |

From 128 requests up, both engines hit the same wall. A step is then bound by tensor-core throughput, where our GEMMs run close to cuBLAS: 86–95% of its speed on an RTX A4500, the same Ampere chip. At c256 with defaults, llm-rs came out ahead even with less KV cache (106K tokens vs 124K).

## Are the tensor cores doing the work?

This is what I most wanted to check, since continuous batching should turn decode into GEMMs. Nsight Systems, counting kernels that issue `mma.sync`:

| | GPU busy | Tensor-core share of kernel time | GEMMs | Attention |
|---|---:|---:|---:|---:|
| c1 | 99.6% | 2.5% | 1.1% | 1.4% |
| c16 | 99.7% | 95.3% | 92.1% | 3.2% |
| c64 | 99.6% | 95.7% | 88.8% | 6.9% |
| c128 | 99.3% | 94.4% | 83.1% | 11.3% |

From two requests up, **more than 94% of kernel time is on tensor cores**. One request is the exception, on purpose. Decoding one token is a matrix-vector product: each weight is read once and used once, so it's a memory problem, and the CUDA-core gemvs from [earlier posts]({% post_url 2026-12-05-llm-rs-two-biggest-gpu-wins %}) read at ~96% of DRAM bandwidth. That's why c1 beats vLLM.

## Finding the middle gap

The same profile ruled out the usual suspects:

- **Host overhead.** The idle gaps between kernels added up to 0.3% of the run.
- **Scheduling.** Changing the step budget from 512 to 4,096 tokens left throughput flat at c16 and c64. (512 did cut time to first token by almost 40% at c64, a free latency knob at these loads.)

So it was a kernel. At c64 most steps decode exactly 64 rows, and 68% of GPU time went to `gemm_decode_bf16`: the batched decode GEMM for 2–64 rows that the AWQ post described. It took **30.5 ms per step, about 500 GB/s**, where reading the weights once takes ~20 ms.

The reason is in how it stages inputs. It reads activations as f32 and rounds them to BF16 for every 64-column slice of K. At 16 rows that's cheap. At 64 rows the input tile is as many bytes as the weight tile it multiplies, so the kernel spends its time converting and moving inputs, not streaming weights. It topped out at 27–30 TFLOPS. Spreading its K splits over more blocks didn't help either: I added a switch and swept 64–256 blocks, and the best gain was 1.5%.

Meanwhile our prefill GEMM, built for big row counts, reads a BF16 copy of the activations that the preceding add-and-RMSNorm kernel already writes. I had only used it above 64 rows. Timed side by side on the same card:

| Rows | `o` proj, decode / prefill GEMM | `down` proj | gate/up + SiLU |
|---:|---:|---:|---:|
| 16 | 57.4 / **50.6** µs | 267 / **224** µs | **419** / 466 µs |
| 32 | 61.7 / **54.0** µs | 281 / **233** µs | **455** / 474 µs |
| 40 | 63.6 / **55.1** µs | 286 / **243** µs | 499 / **479** µs |
| 64 | 71.8 / **58.5** µs | 330 / **255** µs | 606 / **491** µs |

The prefill GEMM wins the plain projections from 16 rows, and the fused gate/up from about 34. So the fix is a dispatch change, not a new kernel. Plain BF16 projections now take the prefill GEMM above 8 rows, and gate/up above 32. Quantized weights keep the old 64-row cutoff. I swept the two thresholds under AIPerf before picking them:

| Plain / gate-up threshold | c16 | c32 | c64 |
|---|---:|---:|---:|
| 64 / 64 (before) | 536 | 924 | 1,339 |
| 16 / 32 | 536 | 963 | 1,529 |
| 32 / 48 | 535 | 918 | 1,530 |
| **8 / 32 (new default)** | **564** | **966** | **1,525** |

A 64-row step's GEMMs dropped from ~30.5 to ~26.7 ms, and c64's inter-token latency from 43 to 37 ms. One-row steps and steps over 64 rows are untouched, which is why c1, c128 and c256 didn't move. All 299 CUDA tests still pass.

## What's left

vLLM still leads by **6% at c16, 10% at c64, and 5% on 2,048-token prompts**. At 64 rows our GEMMs take ~26.7 ms against a ~20 ms floor, and the prefill GEMM was never designed for so few rows. The next kernel is a GEMM for small batches. It would take BF16 activations via `cp.async` and keep more weight tiles in flight, so it streams weights at the gemvs' rate while the tensor cores work.

A few caveats. This is one Ampere card (no FP8 tensor cores) and one dense model. Lengths are fixed and outputs run with `ignore_eos`, with no shared prefixes, so prefix caching plays no part. At 256 in / 256 out, half the GPU work is prefill even though AIPerf reports output tokens. The FP8-values KV cache in the tuned llm-rs setting is lossless here, but it isn't what vLLM ran.

As always, every number above, plus the profiles and kernel sweeps behind them, is in the llm-rs repo's `docs/PERF.md`.
