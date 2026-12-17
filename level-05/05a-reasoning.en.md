<div align="center">

`~/ai-engineer-roadmap/level-05/05a-reasoning`

[← Main Roadmap](../README.en.md) · [RU](05a-reasoning.md) · `EN`

</div>

---

# `05.A // POST-TRAINING & REASONING`

> [!NOTE]
> Specialization focused on training models to reason, verify intermediate outputs, and improve via reinforcement learning with verifiable rewards.

## `// core topics`

### 1. Reinforcement Learning with Verifiable Rewards (RLVR)
- [ ] **Policy Optimization Algorithms:** `PPO`, `GRPO`, `DAPO`, `RLOO`, `REINFORCE++` — loss formulations, clipping, KL regularization, and advantage normalization.
- [ ] **Verifiers & Environments:** building deterministic grading environments (sandboxed code execution, symbolic math verifiers, formal checks, unit test suites).
- [ ] **RL Training Stability:** diagnosing reward hacking, entropy collapse, response length drift, and gradient instability.

### 2. Synthetic Data & Reasoning Trajectories
- [ ] **Trajectory Generation & Filtering:** rejection sampling (`STaR`, `ReST`), Chain-of-Thought distillation, deduplication, and difficulty balancing.
- [ ] **Curriculum Learning:** dynamically scheduling task difficulty toward the model's frontier (problems with partial pass rates).
- [ ] **Process Supervision:** comparing Outcome Reward Models (`ORM`) and Process Reward Models (`PRM`).

### 3. Test-Time Compute & Agentic RL
- [ ] **Inference-Time Scaling:** majority voting (`self-consistency`), best-of-N with verifiers, tree search (`MCTS`, step-level beam search).
- [ ] **Multi-Turn Agentic RL:** training models over multi-step tool interactions (shell, code interpreter, search, file system) with environment feedback.
- [ ] **RL Training Infrastructure:** decoupled rollout and training pipelines (vLLM/SGLang rollout workers paired with FSDP/Megatron weight updates).

---

## `// tools & references`

| Category | Resources |
| :--- | :--- |
| **RL Frameworks** | [verl](https://github.com/volcengine/verl) · [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) · [TRL](https://github.com/huggingface/trl) · [Open-R1](https://github.com/huggingface/open-r1) |
| **Evaluation** | [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) · [Lighteval](https://github.com/huggingface/lighteval) · [SWE-bench](https://github.com/SWE-bench/SWE-bench) |
| **Key Papers** | *DeepSeekMath (GRPO)* · *DeepSeek-R1* · *Let's Verify Step by Step (PRM)* · *STaR* |

---

## `// capstone`

> [!NOTE]
> **`[CAPSTONE 05.A]`**
> - Shipped a reproducible RLVR pipeline (`GRPO` or equivalent) paired with a deterministic verification environment (code, math, SQL, or domain tasks).
> - Demonstrated measurable accuracy gains over an SFT baseline on a held-out benchmark with controlled token budgets and verified absence of reward hacking.
