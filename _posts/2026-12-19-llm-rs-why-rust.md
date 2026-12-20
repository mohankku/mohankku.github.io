---
layout: post
title: "Why llm-rs Is Rust All the Way Down, From the HTTP Server to the GPU Kernels"
author: Mohan Kumar
series: llm-rs
tags: [rust, cuda, llm-inference, gpu-kernels, vllm, sglang, reliability]
---

llm-rs is written in one language from top to bottom. The HTTP server, the scheduler, the paged KV cache, the CPU backend, the CUDA host code, and the GPU kernels themselves are all Rust. The kernels are compiled to PTX by NVIDIA's [cuda-oxide](https://github.com/NVIDIA/cuda-rust). Most inference engines split the work: Python for everything above the kernels, then C++, CUDA, and Triton below, with PyTorch connecting the two.

Speed isn't the reason; the split stack can be just as fast. On an H100 llm-rs reaches 94% of vLLM's single-request speed, and on an A40 it [leads by 9%]({% post_url 2026-12-18-llm-rs-vs-vllm-a40 %}). The reason is a kind of bug: the kind a compiler catches before the code ever runs. To see how common those bugs are, I counted them in the issue trackers of the two most widely used open-source engines, vLLM and SGLang.

## Counting the bugs

The method was simple and deliberately conservative. I searched the titles of every GitHub issue in both repositories (as of December 19, 2026) for the error names Python raises when code doesn't fit together:

- `AttributeError`, `TypeError`, `NameError`, and `NoneType`
- `unexpected keyword argument` and `positional argument`
- `ImportError` and `ModuleNotFoundError`
- `undefined symbol`, which is a native extension that doesn't match the library it was built against

After removing issues that matched more than one term:

| | All issues | Title names one of these errors |
|---|---:|---:|
| vLLM | 21,183 | **431** |
| SGLang | 9,297 | **215** |

Not every match is the kind of bug I mean. Some are environment problems, and a few are deliberate error messages. So I drew a random sample of 80 matching issues and read each one:

| What the issue turned out to be | Issues | What a Rust build does with it |
|---|---:|---|
| A type, name, argument, or `None` bug in the engine's own code | 42 | Compile error |
| A dependency or the engine's own compiled ops changed their API, and the Python side didn't follow | 22 | Build error |
| Config or request data with an unexpected shape | 5 | Still fails at run time, as a typed error at load time |
| Not a code bug (environment, a missing CUDA library, an intentional "not supported yet") | 11 | Nothing |

About 80% of the sample (64 of 80) are bugs that a single Rust build rejects. Applied to the totals, that's roughly **350 vLLM issues and 170 SGLang issues, about 520 in all** (with a sample of 80, somewhere between about 460 and 580). The rate isn't falling. In 2026 alone, titles naming these errors arrived at about 10 a month for vLLM and 8 a month for SGLang.

This undercounts. Most bug reports don't put the exception in the title. If you search the whole issue text instead, 1,290 vLLM issues and 666 SGLang issues mention `AttributeError`, `TypeError`, or `NameError` somewhere. That figure includes pasted logs, though, so it's only a rough upper bound.

Here are a few from the sample and nearby:

- [vllm#22634](https://github.com/vllm-project/vllm/issues/22634): a Python stub for a compiled MoE kernel took fewer positional arguments than the real implementation.
- [sglang#12675](https://github.com/sgl-project/sglang/issues/12675): `flash_mla_with_kvcache() got an unexpected keyword argument 'descale_q'`, because the kernel library changed its signature.
- [vllm#22372](https://github.com/vllm-project/vllm/issues/22372): vLLM crashed on B200 while loading Qwen3 because `module 'vllm.envs' has no attribute 'VLLM_USE_TRTLLM_ATTENTION'`.
- [vllm#19481](https://github.com/vllm-project/vllm/issues/19481): EAGLE with the FlashInfer backend failed with `'FlashAttentionMetadata' object has no attribute 'num_decode_tokens'`, because one backend's metadata reached another's code.
- [sglang#32331](https://github.com/sgl-project/sglang/issues/32331): a prefill crash in the radix cache, `object of type 'NoneType' has no len()`.

None of these say anything bad about the people who wrote them. vLLM and SGLang support hundreds of model architectures on several hardware vendors, with hundreds of contributors, and they move fast. Bugs like these are what that pace costs in a language that checks nothing until the line runs.

## How Rust removes each kind

**Wrong names and wrong arguments** are compile errors. If a function gains a parameter, every caller stops compiling until it passes one. In Python, each caller finds out when its line runs, which may be on a user's machine with one particular model and one particular flag.

**`None`** becomes `Option`. Here's an example from this week. llm-rs gained a new GEMM kernel for Hopper GPUs (wgmma and TMA), and that kernel exists only in the sm_90a build. So the host holds it as an `Option<Kernel>`, and the compiler won't let any call site use it without saying what happens when it's absent. In this case it falls back to the Ampere kernels. In Python, the same omission compiles fine and becomes `'NoneType' object has no attribute ...` on the first machine without the kernel.

**Adding a variant updates every place that depends on it.** The new kernel became a new variant of the enum that picks a prefill GEMM. Rust's `match` must handle every variant. So the compiler listed each place that chooses a tile size, a thread count, or a shared-memory size, and none of them could quietly fall through to another kernel's numbers. That fall-through is exactly how one backend's metadata ends up in another backend's code path.

**Dependency drift** becomes a build error. Cargo pins every crate version in a lockfile and compiles everything together. If a crate changes an API, the build breaks on my machine, before anyone runs the code. Nobody gets an `ImportError` at startup.

## The kernel boundary

All of that is ordinary Rust. The one place types don't carry across in llm-rs is the boundary between host and kernel. The kernels compile to PTX, and launching one means handing the driver a list of untyped pointers to arguments. That's exactly where vllm#22634 and sglang#12675 happened. A Rust stack doesn't remove this boundary, so llm-rs guards it:

- At load time, the host reads every kernel's parameter list from the PTX.
- Every launch argument carries its kind: `u32`, `u64`, `f32`, or a TMA descriptor. Before each launch, the host checks the count and the kinds against the kernel's signature. On a mismatch it returns an error naming the kernel and the argument, and the launch never happens.
- Tests check that the kernels in the checked-in PTX, with their signatures, match the Rust kernel sources. Another test checks that the PTX was built from the current sources, using a hash of the sources.

Because the kernels and the host are in the same language and the same repository, these checks are a few hundred lines of code. Checking across Python, C++ bindings, and Triton would take far more.

Environment switches get the same treatment. Their names are strings, and the compiler can't check strings. So every `LLM_RS_*` name has to be listed in one registry. A test fails if the sources mention a name that isn't registered, or if a registered name is never used. The documentation for the switches is generated from that registry. The vllm#22372 crash above was a reference to a switch that didn't exist.

## What Rust doesn't fix

Here is the count for the bug classes where Rust doesn't help much:

| Title names | vLLM | SGLang |
|---|---:|---:|
| `illegal memory access` | 204 | 103 |
| `hang`, `deadlock`, or `race condition` | 297 | 176 |
| `segfault`, `segmentation fault`, `core dumped`, `double free`, or `use after free` | 64 | 36 |

**Illegal memory accesses on the GPU still happen.** cuda-oxide kernels index raw pointers in `unsafe` code. An out-of-range index in a Rust kernel is the same illegal memory access it would be in CUDA C++, and I've debugged my share of them. The argument check stops a launch with the wrong number or kinds of arguments, but not one with the wrong values.

**Hangs still happen.** Rust rules out data races in host code. It doesn't rule out deadlocks, and on the GPU it can't tell you that an mbarrier is waiting on the wrong phase.

**Wrong numbers still happen.** The compiler was perfectly happy with the FP8 KV-cache scales that wrecked perplexity on Qwen2.5-7B. Some of its key channels carry large constant biases that the scales couldn't absorb. Only a perplexity comparison caught it.

**The build itself can still be wrong.** Today's H100 session lost its first 13 minutes because a shell script built the sm_90a kernels after the sm_80 ones, and the build tool silently overwrote one output file with the other.

**Segfaults move to the edges.** llm-rs still calls the CUDA driver and NCCL through C interfaces, and a bug there crashes the process the same way it would for anyone.

And then there's breadth. llm-rs supports a handful of model families on NVIDIA GPUs and CPUs. vLLM supports hundreds of models across several vendors. Python is a big part of why that breadth is possible: adding a model is an afternoon's work for a contributor who has never touched a kernel. Rust makes every change go through the compiler, and some contributors will see that as friction, not safety.

## The trade

Rust doesn't make an inference engine correct. It moves one large class of bugs from run time to compile time: wrong names, wrong arguments, forgotten `None` cases, and APIs that drifted apart. In vLLM and SGLang, that class adds up to roughly 520 bug reports so far, and about 15 new ones a month in 2026 between the two projects. In llm-rs, those bugs stop at `cargo build`, on my machine, before any user runs the code. Keeping the GPU kernels in Rust too means the host-kernel boundary, the one place types can't flow, is small enough to check on every launch.

What's left is the hard part: memory indexing in kernels, synchronization, numerics, and performance. I'd rather spend my time there than on `AttributeError`.

*Method: GitHub issue search over issue titles in vllm-project/vllm and sgl-project/sglang, run on December 19, 2026. The duplicates were removed by issue number, and the sample of 80 was classified by hand. Counts are of reported issues, not distinct root causes, and a few issues are duplicates of each other.*
