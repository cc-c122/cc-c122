# Hi, I'm cc

- Email: [chenyucang223@gmail.com](mailto:chenyucang223@gmail.com)

I'm an undergraduate student building and learning around **AI infrastructure**, **GPU programming**, and **LLM inference systems**.

My current focus is the path from kernels to inference engines:

- CUDA kernels and GPU operator optimization
- LLM inference: KV Cache, continuous batching, scheduling, and vLLM-style serving
- Hardware backends and framework integration
- C++ / Python systems programming

## Featured Projects

### [vLLM Kunlun](https://github.com/cc-c122/vLLM-Kunlun)

A community-maintained vLLM hardware plugin for running vLLM on Kunlun XPU.

It explores hardware-pluggable inference backends, model support, framework integration, and deployment documentation for LLM serving beyond the default GPU stack.

Docs: [vllm-kunlun.readthedocs.io](https://vllm-kunlun.readthedocs.io/en/latest/)

### [TileLang Remote Autotuning Agent](https://github.com/cc-c122/TileLang-Remote-Autotuning-Agent)

A safe and reproducible autotuning agent for TileLang kernel samples.

It generates candidate kernels from a constrained search space, runs correctness and benchmark commands locally or through SSH, records every trial, and saves the best-seen kernel with auditable results.

### [AI Inference Lab](https://github.com/cc-c122/AI-Inference-Lab)

A learning lab for LLM inference internals.

It connects a mini LLaMA-style decoder, CUDA Transformer kernels, and a mini vLLM-style serving system with prefill/decode, continuous batching, request scheduling, and paged KV cache blocks.

### [CUDA Kernels](https://github.com/cc-c122/CUDA-kernels)

A learning repo for implementing and optimizing common deep learning kernels such as Softmax, RMSNorm, GEMM, and FlashAttention-related building blocks.

### [MioHTTPServer](https://github.com/cc-c122/MioHTTPServer)

A C++17 HTTP/1.1 server project for practicing Linux networking, epoll, non-blocking I/O, thread pools, and RAII.

### [AI PR Reviewer](https://github.com/cc-c122/AI-PR-Reviewer)

An AI-assisted pull request review tool that fetches GitHub PR context, combines static analysis signals with an AI/mock model, and generates structured review findings.

## What I'm Working Toward

I use GitHub to document my learning process through small but concrete systems:

- implementing model internals instead of only calling APIs
- understanding GPU kernels through correctness checks and benchmarks
- connecting low-level operators to higher-level inference serving
- building developer tools that make engineering workflows more repeatable
