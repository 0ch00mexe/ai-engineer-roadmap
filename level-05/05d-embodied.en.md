<div align="center">

`~/ai-engineer-roadmap/level-05/05d-embodied`

[← Main Roadmap](../README.en.md) · [RU](05d-embodied.md) · `EN`

</div>

---

# `05.D // EMBODIED AI & WORLD MODELS`

> [!NOTE]
> Specialization at the intersection of foundation models, robotics, and physical world modeling: real-time control policies, physics simulation, and Vision-Language-Action architectures.

## `// core topics`

### 1. Robotics Foundations & Simulation
- [ ] **Middleware & Control:** `ROS 2`, forward and inverse kinematics, coordinate frames (`TF2`), PID control, `RGB-D` cameras, LiDAR, and IMU sensors.
- [ ] **Physics Simulators:** `MuJoCo`, `Isaac Lab` / `Isaac Sim`, `Genesis` — building reproducible environments and massively parallel GPU rollouts.

### 2. Control Policies & VLA (Vision-Language-Action)
- [ ] **Imitation Learning & Teleoperation:** collecting demonstrations, Action Chunking with Transformers (`ACT`), `Diffusion Policy`, and `Flow Matching` for continuous action spaces.
- [ ] **Vision-Language-Action Models (`VLA`):** action tokenization, fine-tuning multimodal policies (`OpenVLA`, `π0`-style architectures, `LeRobot`), and language-conditioned execution.
- [ ] **Physics RL & Sim-to-Real:** training policies in simulation (`PPO` / `SAC`), domain randomization, and transferring policies onto physical hardware.

### 3. World Models
- [ ] **Environment Dynamics Prediction:** video-based and latent world models (`Dreamer`, `JEPA` family, action-conditioned video models).
- [ ] **Planning in Latent Space:** evaluating action trajectories via learned dynamics models prior to real-world execution.
- [ ] **Real-Time Edge Inference:** quantizing and deploying control policies on onboard compute (`Jetson`, local GPUs) under strict control-loop latency budgets (10–50 Hz).

---

## `// tools & references`

| Category | Resources |
| :--- | :--- |
| **Robotics Stack** | [LeRobot (Hugging Face)](https://github.com/huggingface/lerobot) · [OpenVLA](https://github.com/openvla/openvla) · [ROS 2](https://docs.ros.org/) |
| **Simulators** | [MuJoCo](https://github.com/google-deepmind/mujoco) · [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [Genesis](https://github.com/Genesis-Embodied-AI/Genesis) |
| **Key Papers** | *Diffusion Policy* · *ACT (ALOHA)* · *RT-2 / OpenVLA* · *DreamerV3* · *V-JEPA* |

---

## `// capstone`

> [!NOTE]
> **`[CAPSTONE 05.D]`**
> - Trained and evaluated a control policy (`ACT`, `Diffusion Policy`, or `VLA`) on a manipulation or navigation task in simulation and/or on physical hardware (e.g., an accessible robot arm on `LeRobot`).
> - Reported reproducible success rate, control-loop latency (Hz), and failure analysis under lighting shifts, object perturbations, or sensor noise.
