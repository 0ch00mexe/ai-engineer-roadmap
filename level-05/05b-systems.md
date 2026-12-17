<div align="center">

`~/ai-engineer-roadmap/level-05/05b-systems`

[← Главный роудмап](../README.md) · `RU` · [EN](05b-systems.en.md)

</div>

---

# `05.B // ML SYSTEMS & INFERENCE`

> [!NOTE]
> Специализация по низкоуровневой оптимизации вычислений, GPU-ядрам, распределённому обучению и высоконагруженному инференсу языковых моделей.

## `// ключевые темы`

### 1. Низкоуровневое программирование GPU
- [ ] **Архитектура современных ускорителей:** warps, streaming multiprocessors (`SM`), Tensor Cores, bank conflicts в shared memory, асинхронные копирования (`TMA`, `cp.async`).
- [ ] **Стек написания ядер:** **CUDA C++**, **CUTLASS / CuTe**, **OpenAI Triton**, `torch.compile` / Inductor.
- [ ] **Профилирование и roofline-анализ:** `Nsight Compute` (`ncu`), `Nsight Systems` (`nsys`), анализ утилизации памяти (`HBM bandwidth`) и FLOPs (`MFU`).

### 2. Архитектура движков инференса
- [ ] **Управление памятью и батчингом:** continuous batching, `PagedAttention`, chunked prefill, prefix caching (`RadixAttention`).
- [ ] **Разделение фаз:** disaggregated prefill / decode, оптимизация `TTFT` (Time to First Token) и `TPOT` (Time Per Output Token).
- [ ] **Ускорение декодирования:** `FlashAttention` / `FlashDecoding`, `Speculative Decoding` (`EAGLE`, `Medusa`, draft models), структурированная генерация с минимальным overhead (FSM / grammar masks).

### 3. Квантизация и распределённые вычисления
- [ ] **Низкобитные форматы:** `FP8`, `INT8`, `INT4` (`AWQ`, `GPTQ`, `Marlin` kernels), `FP4` / `NF4`, квантизация KV-cache, экстремальное сжатие (1.58-bit / `BitNet`).
- [ ] **Параллелизм:** Tensor Parallelism (`TP`), Pipeline Parallelism (`PP`), Context Parallelism (`CP`), Expert Parallelism (`EP`) для MoE, коллективные операции `NCCL` (`AllReduce`, `AllGather`, `All-to-All`).

---

## `// инструменты и фреймворки`

| Категория | Инструменты |
| :--- | :--- |
| **Инференс-движки** | [vLLM](https://github.com/vllm-project/vllm) · [SGLang](https://github.com/sgl-project/sglang) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) |
| **Ядра и компиляторы** | [Triton](https://github.com/triton-lang/triton) · [CUTLASS](https://github.com/NVIDIA/cutlass) · [FlashInfer](https://github.com/flashinfer-ai/flashinfer) · [GPU Mode](https://github.com/gpu-mode) |
| **Материалы** | *Programming Massively Parallel Processors (PMPP)* · *FlashAttention 1/2/3 papers* · *How to Scale Your Model (JAX/TPU/GPU)* |

---

## `// финальный чекпоинт`

> [!NOTE]
> **`[CAPSTONE 05.B]`**
> - Реализовано и спрофилировано через `ncu` / `nsys` кастомное fused-ядро (например, fused RMSNorm + RoPE, квантизованный GEMV/GEMM или вариант FlashAttention) с подтверждённым ускорением относительно PyTorch.
> - Либо внесён измеримый вклад / оптимизация в открытый инференс-движок (`vLLM`, `SGLang`, `llama.cpp`) с воспроизводимыми бенчмарками `TTFT` / throughput.
