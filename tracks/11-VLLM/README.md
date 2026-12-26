# vLLM: High-Throughput LLM Inference & PagedAttention

[<- Return to Main Directory](../../README.md)

[![YouTube Channel](https://img.shields.io/badge/YouTube-@dhruvnarayanraina-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@dhruvnarayanraina)
[![Instagram](https://img.shields.io/badge/Instagram-@dhruvtalkstech-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dhruvtalkstech/)
[![1-on-1 Classes](https://img.shields.io/badge/Personalized%201--on--1%20Classes-Book%20Now-8A2BE2?style=for-the-badge&logo=googleforms&logoColor=white)](https://forms.gle/NWaoUy4F8yxRHh5B7)

Naive LLM serving wastes up to **60–80% of GPU memory**—not on model weights, but on pre-allocated, fragmented Key-Value (KV) caches that sit mostly empty while requests wait in static batches. **vLLM** solves this at the memory-management and scheduling layers, delivering up to **24x higher throughput** than standard Hugging Face Transformers without changing model outputs.

---

## Architecture & Throughput Overview

![vLLM: Inference Architecture & Throughput Performance](./vllm-architecture.jpg)

---

## Foundational Research Paper

- **Paper:** *Efficient Memory Management for Large Language Model Serving with PagedAttention* (Kwon et al., SOSP 2023)
  - [arXiv Abstract (`2309.06180`)](https://arxiv.org/abs/2309.06180)
  - [arXiv Full PDF (`2309.06180`)](https://arxiv.org/pdf/2309.06180)
- **Original Announcement:** [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://blog.vllm.ai/2023/06/20/vllm.html)

---

## Why vLLM Is Fast: Core Mechanics

1. **PagedAttention (Virtual Memory for KV Cache)**
   - Traditional serving reserves a contiguous chunk of VRAM up to `max_model_len` for every request, causing internal and external fragmentation.
   - Inspired by **OS virtual memory paging**, PagedAttention splits each sequence's KV cache into fixed-size **blocks** stored non-contiguously in physical GPU memory, mapped through a logical block table.
   - **Bonus:** Sequences sharing a common system prompt or few-shot prefix share the same physical KV blocks via copy-on-write (**Prefix Caching**).

2. **Continuous (Iteration-Level) Batching**
   - Static batching forces fast requests to sit idle until the longest sequence in the batch finishes generating.
   - Continuous batching schedules at the **token-iteration level**: as soon as one request emits an EOS token, a new incoming request slots into the batch on the very next forward pass.

3. **GPU Execution & Quantization**
   - Combines **Multi-GPU Tensor Parallelism**, **FlashAttention**, **CUDA Graphs**, and weight/KV quantization (**AWQ**, **GPTQ**, **FP8**) to maximize memory-bandwidth utilization during decoding.

---

## Verified Free Resources (Docs, Repo & Videos)

### Official Documentation & Source
- [vLLM Official Documentation](https://docs.vllm.ai/en/latest/)
- [vLLM GitHub Repository](https://github.com/vllm-project/vllm)
- [PagedAttention Architecture Design Doc](https://docs.vllm.ai/en/latest/design/paged_attention.html)
- [OpenAI-Compatible Server Guide](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html)
- [Quantization Support (AWQ, GPTQ, FP8)](https://docs.vllm.ai/en/latest/features/quantization/index.html)

### Video Walkthroughs
- [PagedAttention: Behind vLLM's Insane Speed](https://www.youtube.com/watch?v=6uPnLkCiy5g)
- [vLLM Explained: PagedAttention & KV Cache Memory on One Whiteboard](https://www.youtube.com/watch?v=rQa0JPBG1Ps)
- [vLLM Explained in 10 Min: 3 Settings for Throughput & Latency](https://www.youtube.com/watch?v=ycEQJIyZ2sU)
- [Understanding vLLM with a Hands-On Demo](https://www.youtube.com/watch?v=s9Wjz7v-z0g)

---

## Quickstart & Key Serving Flags

Start an OpenAI-compatible inference server in one command:

```bash
pip install vllm

vllm serve Qwen/Qwen2.5-7B-Instruct \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192 \
  --enable-prefix-caching
```

| Flag | What It Controls | When to Tune |
| :--- | :--- | :--- |
| `--tensor-parallel-size N` | Shards model across `N` GPUs | Model weights don't fit on a single GPU |
| `--gpu-memory-utilization` | Fraction of VRAM reserved for weights + KV cache blocks (default `0.90`) | Lower to `0.80` if sharing GPU with other processes |
| `--max-model-len` | Maximum context window (prompt + output tokens) | Lower to fit more concurrent requests in KV cache |
| `--quantization awq` | Loads 4-bit quantized weights (`awq`, `gptq`, `fp8`) | Fit larger models in less VRAM with higher decode speed |
| `--enable-prefix-caching` | Reuses KV blocks for shared system prompts | Essential for RAG, agents, and multi-turn chat |

---

<div align="center">

Maintained by [DNRaina](https://github.com/DNRaina)

</div>
