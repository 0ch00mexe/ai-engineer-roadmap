<div align="center">

`~/ai-engineer-roadmap/level-05/05b-systems`

[← Main Roadmap](../README.en.md) · [RU](05b-systems.md) · `EN`

</div>

---

# `05.B // ML SYSTEMS & INFERENCE`

> [!NOTE]
> Specialization focused on low-level compute optimization, GPU kernel engineering, distributed execution, and high-throughput LLM serving.

## `// core topics`

### 1. Low-Level GPU Engineering
- [ ] **Modern Accelerator Architecture:** warps, streaming multiprocessors (`SM`), Tensor Cores, shared memory bank conflicts, asynchronous transfers (`TMA`, `cp.async`).
- [ ] **Kernel Stack:** **CUDA C++**, **CUTLASS / CuTe**, **OpenAI Triton**, `torch.compile` / TorchInductor.
- [ ] **Profiling & Roofline Analysis:** `Nsight Compute` (`ncu`), `Nsight Systems` (`nsys`), HBM bandwidth utilization, and Model FLOPs Utilization (`MFU`).

### 2. Inference Engine Internals
- [ ] **Memory & Scheduling:** continuous batching, `PagedAttention`, chunked prefill, prefix caching (`RadixAttention`).
- [ ] **Phase Disaggregation:** disaggregated prefill / decode serving, optimizing `TTFT` (Time to First Token) and `TPOT` (Time Per Output Token).
- [ ] **Fast Decoding:** `FlashAttention` / `FlashDecoding`, `Speculative Decoding` (`EAGLE`, `Medusa`, draft models), low-overhead constrained decoding (FSM / grammar masks).

### 3. Quantization & Distributed Execution
- [ ] **Low-Bit Formats:** `FP8`, `INT8`, `INT4` (`AWQ`, `GPTQ`, `Marlin` kernels), `FP4` / `NF4`, KV-cache quantization, extreme compression (1.58-bit / `BitNet`).
- [ ] **Parallelism:** Tensor Parallelism (`TP`), Pipeline Parallelism (`PP`), Context Parallelism (`CP`), Expert Parallelism (`EP`) for MoE, `NCCL` collectives (`AllReduce`, `AllGather`, `All-to-All`).

---

## `// tools & references`

| Category | Resources |
| :--- | :--- |
| **Serving Engines** | [vLLM](https://github.com/vllm-project/vllm) · [SGLang](https://github.com/sgl-project/sglang) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) |
| **Kernels & Compilers** | [Triton](https://github.com/triton-lang/triton) · [CUTLASS](https://github.com/NVIDIA/cutlass) · [FlashInfer](https://github.com/flashinfer-ai/flashinfer) · [GPU Mode](https://github.com/gpu-mode) |
| **References** | *Programming Massively Parallel Processors (PMPP)* · *FlashAttention 1/2/3 papers* · *How to Scale Your Model* |

---

## `// capstone`

> [!NOTE]
> **`[CAPSTONE 05.B]`**
> - Implemented and profiled (`ncu` / `nsys`) a custom fused GPU kernel (e.g., fused RMSNorm + RoPE, quantized GEMV/GEMM, or a FlashAttention variant) with verified speedup over PyTorch.
> - Or contributed a measurable optimization to an open-source inference engine (`vLLM`, `SGLang`, `llama.cpp`) backed by reproducible `TTFT` and throughput benchmarks.
