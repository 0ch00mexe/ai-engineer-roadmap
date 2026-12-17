<div align="center">

`~/ai-engineer-roadmap/level-05/05d-embodied`

[← Главный роудмап](../README.md) · `RU` · [EN](05d-embodied.en.md)

</div>

---

# `05.D // EMBODIED AI & WORLD MODELS`

> [!NOTE]
> Специализация на стыке генеративных моделей, робототехники и моделирования физического мира: управление реальными механизмами, симуляции и Vision-Language-Action политики.

## `// ключевые темы`

### 1. Робототехническая база и симуляторы
- [ ] **Middleware и управление:** `ROS 2`, кинематика (прямая и обратная), преобразования координат (`TF2`), PID-регуляторы, работа с камерами (`RGB-D`), LiDAR и IMU.
- [ ] **Физические симуляторы:** `MuJoCo`, `Isaac Lab` / `Isaac Sim`, `Genesis` — построение воспроизводимых сред и массовый параллельный сбор траекторий на GPU.

### 2. Политики управления и VLA (Vision-Language-Action)
- [ ] **Imitation Learning и телеуправление:** сбор демонстраций, Action Chunking with Transformers (`ACT`), `Diffusion Policy`, `Flow Matching` для непрерывного управления.
- [ ] **Vision-Language-Action модели (`VLA`):** токенизация действий, дообучение мультимодальных политик (`OpenVLA`, `π0`-подходы, `LeRobot`), выполнение инструкций на естественном языке.
- [ ] **RL в физике и Sim-to-Real:** обучение политик в симуляции (`PPO` / `SAC`), domain randomization, перенос обученной политики на реальное железо.

### 3. Модели физического мира (World Models)
- [ ] **Предсказание динамики среды:** видео-генеративные и латентные world models (`Dreamer`, `JEPA`-семейство, action-conditioned video models).
- [ ] **Планирование в воображении:** оценка траекторий через внутреннюю модель мира без дорогостоящих проб в реальной среде.
- [ ] **Edge-инференс в реальном времени:** квантизация и запуск политик на бортовых вычислителях (`Jetson`, локальные GPU) с жёстким бюджетом задержки (10–50 Гц).

---

## `// инструменты и фреймворки`

| Категория | Инструменты |
| :--- | :--- |
| **Стек робототехники** | [LeRobot (Hugging Face)](https://github.com/huggingface/lerobot) · [OpenVLA](https://github.com/openvla/openvla) · [ROS 2](https://docs.ros.org/) |
| **Симуляторы** | [MuJoCo](https://github.com/google-deepmind/mujoco) · [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [Genesis](https://github.com/Genesis-Embodied-AI/Genesis) |
| **Статьи-ориентиры** | *Diffusion Policy* · *ACT (ALOHA)* · *RT-2 / OpenVLA* · *DreamerV3* · *V-JEPA* |

---

## `// финальный чекпоинт`

> [!NOTE]
> **`[CAPSTONE 05.D]`**
> - Обучена и протестирована политика управления (`ACT`, `Diffusion Policy` или `VLA`) на задаче манипуляции или навигации в симуляторе и/или на физическом роботе (например, доступный манипулятор на стеке `LeRobot`).
> - Зафиксирован воспроизводимый success rate, латентность цикла управления (Hz) и анализ отказов при изменении освещения, положения объектов или шуме сенсоров.
