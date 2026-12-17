<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="AI & LLM Engineer Roadmap" src="assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Level](https://img.shields.io/badge/LEVEL-00_%E2%86%92_05-181A1D?style=flat-square&labelColor=2B2E33)](README.en.md)
[![Stack](https://img.shields.io/badge/STACK-PYTHON_%7C_PYTORCH_%7C_LLM_%7C_CUDA-181A1D?style=flat-square&labelColor=2B2E33)](#levels)
[![License](https://img.shields.io/badge/LICENSE-MIT-181A1D?style=flat-square&labelColor=2B2E33)](LICENSE)

[RU](README.md) · `EN`

[Overview](#overview) · [Principles](#principles) · [Levels 00–05](#levels) · [Resources](#resources) · [Community](#community)

</div>

---

> [!NOTE]
> A structured engineering roadmap from foundational Python and math to LLM architecture, post-training, evaluation systems, and GPU programming. Progress is measured by shipped artifacts and completed checkpoints rather than course completion certificates.

<a id="overview"></a>
## `// overview`

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    L0["00 // STARTING POINT<br/>Python · Math · Linux/Git · Prototypes"]
    L1["01 // DEEP LEARNING<br/>PyTorch · micrograd/nanoGPT · Transformer from Scratch"]
    L2["02 // LLM ANATOMY<br/>RoPE/GQA/MoE · Quantization · Local Inference · VLM"]
    L3["03 // DATA, EVALS & POST-TRAINING<br/>Synthetic Data · Evals · SFT/LoRA · DPO/GRPO"]
    L4["04 // ML SYSTEMS & GPU<br/>CUDA/Triton · Speculative Decoding · PagedAttention"]

    L0 --> L1 --> L2 --> L3 --> L4

    L4 --> VA["05.A // Post-training & Reasoning"]
    L4 --> VB["05.B // ML Systems & Inference"]
    L4 --> VC["05.C // Mechanistic Interpretability"]
    L4 --> VD["05.D // Embodied AI & World Models"]
```

---

<a id="principles"></a>
## `// principles`

1. **Artifacts over timelines.** Every level concludes with concrete engineering output: code, a trained model, a benchmark suite, or a custom GPU kernel.
2. **Build → Inspect.** AI coding tools accelerate prototyping, but shipped code requires manual inspection and baseline security verification (secret isolation, access control, rate limits, input validation).
3. **High-leverage focus: data, evals, and post-training.** Under limited compute (1–2 GPUs or on-demand cloud rentals), the highest return comes from dataset quality, rigorous evaluation, and post-training rather than pre-training base models from scratch.
4. **Theory in parallel with practice.** Core foundations (math, PyTorch, paper implementations) progress alongside applied system building.
5. **Single focus at the frontier.** Level 05 narrows down to one specialization instead of spreading thin across multiple research domains.

---

<a id="levels"></a>
## `// level breakdown`

### `00 // STARTING POINT`

**Objective:** establish Python, math, and developer tooling fundamentals, and ship initial applied prototypes.

**Python, Data, and Classical ML**
- [ ] **Python:** syntax, data structures, OOP, file I/O, `NumPy`, `Pandas`.
- [ ] **SQL Basics:** `SELECT`, `WHERE`, `GROUP BY`, `JOIN`.
- [ ] **Classical ML Mechanics:** `train / val / test` splits, overfitting and regularization, gradient descent, loss functions, evaluation metrics.

**Math Essentials**
- [ ] **Linear Algebra:** vectors, matrices, matrix multiplication, dot product, projections.
- [ ] **Calculus:** derivatives, partial derivatives, gradients, the Chain Rule.
- [ ] **Probability & Information Theory:** distributions, Bayes' theorem, entropy, cross-entropy.

**Environment and Applied Prototyping**
- [ ] **Linux & Git:** terminal, `bash`, SSH, environments (`venv` / `uv`), Docker basics, Git/GitHub.
- [ ] **Prototyping:** building bots, parsers, API services, and workflows on top of LLM APIs.
- [ ] **Baseline Application Security:** secret isolation, access control, rate limiting, input validation.

> [!NOTE]
> **`[CHECKPOINT 00 → 01]`**
> - Implemented a minimal neural network in pure `NumPy` with manual backpropagation.
> - Built and verified at least one working applied prototype powered by an LLM API.

---

### `01 // DEEP LEARNING & PYTORCH`

**Objective:** move from equations to modern neural networks and implement the Transformer architecture from scratch.

- [ ] **Neural Networks: Zero to Hero (A. Karpathy):** implement end-to-end from `micrograd` to `nanoGPT` and a custom tokenizer.
- [ ] **PyTorch Internals:** tensors, `autograd`, optimizers (`AdamW`), normalization (`LayerNorm`, `RMSNorm`), learning rate schedulers, experiment tracking (`Weights & Biases` / `TensorBoard`).
- [ ] **Transformer from Scratch:** implement *Attention Is All You Need* without high-level wrappers.
- [ ] **Applied Systems:** build RAG pipelines, tool-using agents (*function calling / tool use*), and document processing workflows.

> [!NOTE]
> **`[CHECKPOINT 01 → 02]`**
> - Built a minimal Transformer in PyTorch with full understanding of every layer and tensor shape.
> - Shipped a reproducible applied RAG or agentic system.

---

### `02 // LLM ANATOMY, MULTIMODALITY & LOCAL INFERENCE`

**Objective:** understand modern open-weight architectures and run them efficiently on local or dedicated hardware.

- [ ] **Modern LLM Architecture:**
  - [ ] BPE tokenization.
  - [ ] Positional encoding (`RoPE`).
  - [ ] Attention variants: `MHA`, `MQA`, `GQA`, `FlashAttention`.
  - [ ] Sparse architectures: `Mixture of Experts (MoE)`.
  - [ ] Non-transformer alternatives: `Mamba` / State Space Models (`SSM`).
- [ ] **Local Inference & Optimization:**
  - [ ] Quantization: `GGUF`, `AWQ`, `FP8`.
  - [ ] Inference engines: `llama.cpp`, `vLLM`, `SGLang`.
- [ ] **Multimodality & Generation:**
  - [ ] Diffusion models: `Flow Matching`, `DiT`.
  - [ ] Audio: speech recognition (`Whisper`) and local TTS models.
  - [ ] Vision-Language Models (`VLM`).

> [!NOTE]
> **`[CHECKPOINT 02 → 03]`**
> - Quantized, deployed, and profiled an open-weight model locally (`vLLM` / `llama.cpp` / `SGLang`) for throughput and VRAM usage.
> - Replaced a proprietary external API with local inference in an applied service.

---

### `03 // DATA, EVALS & POST-TRAINING`

**Objective:** master the full cycle of dataset engineering, objective evaluation, and specialized model post-training.

- [ ] **AI Data Engineering:** collection, cleaning, deduplication, quality filtering, synthetic data generation.
- [ ] **Evaluation Systems (`Evals`):** reference benchmarks, `LLM-as-a-Judge`, and deterministic verifiers.
- [ ] **Post-training:**
  - [ ] *Fine-tuning:* `SFT`, `LoRA`, `QLoRA` (`Unsloth`, `Axolotl`).
  - [ ] *Alignment & Reasoning:* `DPO`, `GRPO`, and Reinforcement Learning with Verifiable Rewards (`RLVR`).
- [ ] **Cognitive Systems & Memory:** advanced RAG, knowledge graphs, episodic and semantic memory, multi-agent orchestration.

> [!NOTE]
> **`[CHECKPOINT 03 → 04]`**
> - Curated a custom dataset and built a reproducible `evals` suite.
> - Post-trained an open-weight model (`SFT` + `DPO` / `GRPO`) and demonstrated measurable improvement over the base model.

---

### `04 // ML SYSTEMS, GPU PROGRAMMING & EMBODIED AI`

**Objective:** go down to hardware-level compute optimization or extend models into physical systems.

- [ ] **GPU Programming:**
  - [ ] Memory hierarchy: `HBM`, `SRAM / Shared Memory`, registers.
  - [ ] Bottleneck analysis: `Memory-Bound` vs `Compute-Bound`.
  - [ ] Writing custom kernels in **OpenAI Triton** or **CUDA C++**.
- [ ] **Efficient Inference & Compression:** `Speculative Decoding`, `PagedAttention`, `KV-cache` optimization, model distillation.
- [ ] **Embodied AI *(optional track)*:** `ROS 2`, computer vision, sensors, actuators, and autonomous control loops.

> [!NOTE]
> **`[CHECKPOINT 04 → 05]`**
> - Wrote a custom Triton/CUDA kernel benchmarked against a baseline PyTorch implementation, **or** deployed a local autonomous agent controlling physical sensors and actuators.

---

### `05 // FRONTIER (SINGLE SPECIALIZATION)`

At the final level, the roadmap branches into four independent tracks. Select **one** specialization — each track includes its own syllabus, tooling stack, and capstone checkpoint:

| ID | Track | Core Topics | Track Syllabus |
| :--- | :--- | :--- | :--- |
| `05.A` | **Post-training & Reasoning** | `RLVR`, `GRPO`, self-improving agents, synthetic reasoning traces | [Open →](level-05/05a-reasoning.en.md) |
| `05.B` | **ML Systems & Inference** | `CUDA`, `Triton`, `vLLM` / `SGLang`, low-bit / 1-bit quantization, latency & throughput optimization | [Open →](level-05/05b-systems.en.md) |
| `05.C` | **Mechanistic Interpretability** | Weight analysis, circuit discovery, Sparse Autoencoders (`SAE`), activation steering | [Open →](level-05/05c-interp.en.md) |
| `05.D` | **Embodied AI & World Models** | Robotics, Vision-Language-Action (`VLA`), physical world models | [Open →](level-05/05d-embodied.en.md) |

---

<a id="resources"></a>
## `// resources`

| Domain | Resource | Purpose |
| :--- | :--- | :--- |
| **Python & ML (Start)** | [CS50P](https://cs50.harvard.edu/python/) · [fast.ai](https://course.fast.ai/) | Foundational Python and practical introduction to machine learning |
| **Mathematics** | [3Blue1Brown](https://www.3blue1brown.com/) · [MIT 18.06 (G. Strang)](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) | Visual intuition for linear algebra, gradients, and neural networks |
| **Deep Learning from Scratch** | [Neural Networks: Zero to Hero (A. Karpathy)](https://karpathy.ai/zero-to-hero.html) | Building `micrograd`, `nanoGPT`, and a tokenizer from scratch |
| **LLM Reference** | [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | Structured guide to transformers, quantization, and post-training |
| **DL & LLM Theory** | [Understanding Deep Learning (S. Prince)](https://udlbook.github.io/udlbook/) · [Stanford CS336](https://github.com/stanford-cs336) | Modern DL textbook and building language models from scratch |
| **GPU / CUDA / Triton** | *PMPP* (D. Kirk, W. Hwu) · [GPU Mode](https://github.com/gpu-mode) | GPU architecture and kernel programming in CUDA and Triton |

---

<a id="community"></a>
## `// community`

- **Local Models & Hardware:** [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/), *EleutherAI* and *GPU Mode* Discord communities.
- **Papers & Research:** [Hugging Face Daily Papers](https://huggingface.co/papers), [arXiv (`cs.LG`)](https://arxiv.org/list/cs.LG/recent), [arXiv (`cs.CL`)](https://arxiv.org/list/cs.CL/recent), [Lil'Log](https://lilianweng.github.io/) by Lilian Weng.

---

## `// usage`

```bash
git clone https://github.com/0ch00mexe/ai-engineer-roadmap.git
cd ai-engineer-roadmap
```

1. Fork this repository.
2. Track progress directly in the `[x]` checkboxes.
3. Store level artifacts and project code inside `level-00/` — `level-05/`.
4. Pull Requests with fixes, improved resources, or benchmark templates are welcome.
