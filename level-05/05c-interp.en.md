<div align="center">

`~/ai-engineer-roadmap/level-05/05c-interp`

[← Main Roadmap](../README.en.md) · [RU](05c-interp.md) · `EN`

</div>

---

# `05.C // MECHANISTIC INTERPRETABILITY`

> [!NOTE]
> Specialization focused on reverse-engineering neural networks: uncovering internal representations, isolating computational circuits, and steering model behavior through activations.

## `// core topics`

### 1. Representation Geometry & Transformer Circuits
- [ ] **Residual Stream Framework:** decomposing attention heads (`OV` and `QK` circuits) and MLP layers, Logit Lens, and Tuned Lens.
- [ ] **Canonical Mechanisms:** Induction Heads, Indirect Object Identification (`IOI`), and algorithmic tasks (modular arithmetic, grokking).
- [ ] **Causal Interventions:** Activation Patching, Path Patching, Causal Scrubbing, and Attribution Patching.

### 2. Superposition & Sparse Dictionary Learning
- [ ] **Linear Representation Hypothesis & Superposition:** polysemantic neurons and feature packing in lower-dimensional spaces.
- [ ] **Sparse Autoencoders (`SAE`) & Transcoders:** training `ReLU`, `TopK`, and `JumpReLU` SAEs as well as Cross-Layer Transcoders (`CLT`), evaluating `L0`, variance explained, and CE loss recovered.
- [ ] **Automated Interpretability & Attribution Graphs:** automated feature labeling and prompt-level circuit / attribution graph extraction.

### 3. Steering & Auditing (Representation Engineering)
- [ ] **Activation Steering:** steering vectors (contrastive activation addition, refusal directions), surgical feature clamping without weight updates.
- [ ] **Model Diagnostics & Auditing:** linear probes for detecting hallucinations, sycophancy, deception, and adversarial failures.

---

## `// tools & references`

| Category | Resources |
| :--- | :--- |
| **Libraries & Platforms** | [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) · [SAELens](https://github.com/jbloomAus/SAELens) · [nnsight](https://github.com/ndif-team/nnsight) · [Neuronpedia](https://www.neuronpedia.org/) |
| **Curricula & Threads** | [ARENA 3.0 (Mech Interp)](https://github.com/callummcdougall/ARENA_3.0) · [Transformer Circuits Thread](https://transformer-circuits.pub/) |
| **Key Papers** | *A Mathematical Framework for Transformer Circuits* · *Toy Models of Superposition* · *Towards Monosemanticity* · *Scaling Monosemanticity* |

---

## `// capstone`

> [!NOTE]
> **`[CAPSTONE 05.C]`**
> - Replicated or discovered a non-trivial computational circuit in an open-weight model validated through causal activation / path patching.
> - Or trained an `SAE` / `Transcoder` on a target layer and demonstrated reproducible activation steering with quantitative evaluation of side effects.
