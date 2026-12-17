<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="AI & LLM Engineer Roadmap" src="assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Level](https://img.shields.io/badge/LEVEL-00_%E2%86%92_05-181A1D?style=flat-square&labelColor=2B2E33)](README.md)
[![Stack](https://img.shields.io/badge/STACK-PYTHON_%7C_PYTORCH_%7C_LLM_%7C_CUDA-181A1D?style=flat-square&labelColor=2B2E33)](#levels)
[![License](https://img.shields.io/badge/LICENSE-MIT-181A1D?style=flat-square&labelColor=2B2E33)](LICENSE)

`RU` · [EN](README.en.md)

[Карта пути](#roadmap) · [Принципы](#principles) · [Уровни 00–05](#levels) · [Ресурсы](#resources) · [Комьюнити](#community)

</div>

---

> [!NOTE]
> Структурированный инженерный маршрут от базового Python и математики до архитектуры LLM, post-training, систем оценки и программирования GPU. Прогресс измеряется собранными артефактами и закрытыми чекпоинтами, а не количеством пройденных курсов.

<a id="roadmap"></a>
## `// карта пути`

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    L0["00 // ТОЧКА СТАРТА<br/>Python · Математика · Linux/Git · Прототипы"]
    L1["01 // DEEP LEARNING<br/>PyTorch · micrograd/nanoGPT · Transformer с нуля"]
    L2["02 // АНАТОМИЯ LLM<br/>RoPE/GQA/MoE · Квантизация · Локальный инференс · VLM"]
    L3["03 // ДАННЫЕ, EVALS И POST-TRAINING<br/>Synthetic Data · Evals · SFT/LoRA · DPO/GRPO"]
    L4["04 // СИСТЕМНЫЙ ML И GPU<br/>CUDA/Triton · Speculative Decoding · PagedAttention"]

    L0 --> L1 --> L2 --> L3 --> L4

    L4 --> VA["05.A // Post-training & Reasoning"]
    L4 --> VB["05.B // Системный ML & Инференс"]
    L4 --> VC["05.C // Механистическая интерпретируемость"]
    L4 --> VD["05.D // Embodied AI & World Models"]
```

---

<a id="principles"></a>
## `// принципы`

1. **Артефакты вместо сроков.** Каждый уровень завершается конкретным инженерным результатом: кодом, обученной моделью, бенчмарком или ядром.
2. **Собрал → Разобрал.** Использование ИИ-инструментов ускоряет прототипирование, но итоговый код требует ручного ревью и базовой проверки безопасности (секреты, права доступа, лимиты запросов, валидация ввода).
3. **Ключевой рычаг — данные, evals и post-training.** При ограниченных вычислительных ресурсах (1–2 GPU или облачная аренда по часам) наибольшая отдача достигается за счёт качества данных, воспроизводимой оценки и дообучения, а не обучения базовых моделей с нуля.
4. **Баланс теории и практики.** Фундаментальные темы (математика, PyTorch, реализация статей) идут параллельно с прикладной сборкой систем.
5. **Один фокус на фронтире.** На Уровне 05 выбирается одна специализация вместо распыления на все направления сразу.

---

<a id="levels"></a>
## `// структура уровней`

### `00 // ТОЧКА СТАРТА`

**Задача:** заложить базу Python, математики, рабочего окружения и собрать первые прикладные прототипы.

**Python, данные и классический ML**
- [ ] **Python:** синтаксис, структуры данных, ООП, работа с файлами, `NumPy`, `Pandas`.
- [ ] **Базовый SQL:** `SELECT`, `WHERE`, `GROUP BY`, `JOIN`.
- [ ] **Механика классического ML:** разбиение `train / val / test`, переобучение и регуляризация, градиентный спуск, функции потерь, базовые метрики.

**Математический минимум**
- [ ] **Линейная алгебра:** векторы, матрицы, матричное умножение, скалярное произведение, проекции.
- [ ] **Математический анализ:** производные, частные производные, градиенты, цепное правило (*Chain Rule*).
- [ ] **Теория вероятностей:** распределения, теорема Байеса, энтропия и кросс-энтропия.

**Окружение и прикладная сборка**
- [ ] **Linux и Git:** терминал, `bash`, SSH, окружения (`venv` / `uv`), базовый Docker, Git/GitHub.
- [ ] **Прототипирование:** сборка ботов, парсеров, API-сервисов и автоматизаций поверх LLM API.
- [ ] **Базовая безопасность:** изоляция ключей, контроль доступа, rate limiting, валидация входных данных.

> [!NOTE]
> **`[CHECKPOINT 00 → 01]`**
> - Написана простая нейросеть на чистом `NumPy` с ручным расчётом backpropagation.
> - Собран и проверен минимум один рабочий прикладной прототип с LLM API.

---

### `01 // DEEP LEARNING И PYTORCH`

**Задача:** перейти от базовых формул к современным нейросетям и реализовать архитектуру Transformer с нуля.

- [ ] **Neural Networks: Zero to Hero (A. Karpathy):** самостоятельная реализация от `micrograd` до `nanoGPT` и собственного токенизатора.
- [ ] **PyTorch:** тензоры, `autograd`, оптимизаторы (`AdamW`), нормализация (`LayerNorm`, `RMSNorm`), планировщики learning rate, логирование экспериментов (`Weights & Biases` / `TensorBoard`).
- [ ] **Transformer с нуля:** воспроизведение архитектуры *«Attention Is All You Need»* без высокоуровневых обёрток.
- [ ] **Прикладные системы:** построение RAG-пайплайнов, агентов с вызовом инструментов (*tool use / function calling*) и систем обработки документов.

> [!NOTE]
> **`[CHECKPOINT 01 → 02]`**
> - Реализован собственный мини-Transformer на PyTorch с полным пониманием каждого слоя и размерностей тензоров.
> - Собрана прикладная RAG- или агентная система с воспроизводимым запуском.

---

### `02 // АНАТОМИЯ LLM, МУЛЬТИМОДАЛЬНОСТЬ И ЛОКАЛЬНЫЙ ИНФЕРЕНС`

**Задача:** разобрать устройство современных open-weight моделей и освоить их локальный запуск и оптимизацию.

- [ ] **Современная архитектура LLM:**
  - [ ] BPE-токенизация.
  - [ ] Позиционное кодирование (`RoPE`).
  - [ ] Механизмы внимания: `MHA`, `MQA`, `GQA`, `FlashAttention`.
  - [ ] Разреженные архитектуры: `Mixture of Experts (MoE)`.
  - [ ] Альтернативы трансформерам: `Mamba` / State Space Models (`SSM`).
- [ ] **Локальный инференс и оптимизация:**
  - [ ] Квантизация: `GGUF`, `AWQ`, `FP8`.
  - [ ] Инференс-движки: `llama.cpp`, `vLLM`, `SGLang`.
- [ ] **Мультимодальность и генерация:**
  - [ ] Диффузионные модели: `Flow Matching`, `DiT`.
  - [ ] Аудио: распознавание речи (`Whisper`) и локальные TTS-модели.
  - [ ] Vision-Language Models (`VLM`).

> [!NOTE]
> **`[CHECKPOINT 02 → 03]`**
> - Open-weight модель квантизирована, развёрнута локально (`vLLM` / `llama.cpp` / `SGLang`) и профилирована по скорости и потреблению VRAM.
> - Внешний закрытый API в прикладном сервисе заменён на локальный инференс.

---

### `03 // ДАННЫЕ, EVALS И POST-TRAINING`

**Задача:** освоить цикл подготовки данных, объективной оценки и дообучения специализированных моделей.

- [ ] **Data Engineering для ИИ:** сбор, очистка, дедупликация, фильтрация по качеству, генерация синтетических датасетов (*Synthetic Data*).
- [ ] **Системы оценки (`Evals`):** построение эталонных бенчмарков, `LLM-as-a-Judge` и детерминированных верификаторов.
- [ ] **Post-training:**
  - [ ] *Fine-tuning:* `SFT`, `LoRA`, `QLoRA` (`Unsloth`, `Axolotl`).
  - [ ] *Alignment & Reasoning:* `DPO`, `GRPO` и обучение с подкреплением от верификаторов (`RLVR`).
- [ ] **Когнитивные системы и память:** продвинутый RAG, графы знаний, эпизодическая и семантическая память, мультиагентные контуры.

> [!NOTE]
> **`[CHECKPOINT 03 → 04]`**
> - Собран собственный датасет и построена воспроизводимая система `evals`.
> - Выполнено дообучение open-weight модели (`SFT` + `DPO` / `GRPO`), и на метриках подтверждён прирост качества относительно базовой версии.

---

### `04 // СИСТЕМНЫЙ ML, ПРОГРАММИРОВАНИЕ GPU И EMBODIED AI`

**Задача:** освоить низкоуровневую оптимизацию вычислений на GPU либо интеграцию моделей с физическими системами.

- [ ] **Программирование GPU:**
  - [ ] Иерархия памяти: `HBM`, `SRAM / Shared Memory`, регистры.
  - [ ] Профилирование узких мест: `Memory-Bound` vs `Compute-Bound`.
  - [ ] Написание кастомных ядер на **OpenAI Triton** или **CUDA C++**.
- [ ] **Эффективный инференс и сжатие:** `Speculative Decoding`, `PagedAttention`, оптимизация `KV-cache`, дистилляция моделей.
- [ ] **Воплощённый ИИ *(опциональный трек)*:** `ROS 2`, компьютерное зрение, работа с датчиками, сервоприводами и автономной автоматикой.

> [!NOTE]
> **`[CHECKPOINT 04 → 05]`**
> - Написано собственное ядро на Triton/CUDA с замером ускорения относительно базовой реализации на PyTorch **либо** развёрнут локальный агент, управляющий физическими датчиками и приводами.

---

### `05 // ФРОНТИР (ВЫБОР СПЕЦИАЛИЗАЦИИ)`

На финальном уровне маршрут разветвляется. Выбирается **один** узкий вектор глубокой специализации — у каждого трека свой детальный план, стек и финальный чекпоинт:

| Код | Направление | Ключевые темы | План трека |
| :--- | :--- | :--- | :--- |
| `05.A` | **Post-training & Reasoning** | `RLVR`, `GRPO`, self-improving agents, синтетические траектории рассуждений | [Открыть →](level-05/05a-reasoning.md) |
| `05.B` | **Системный ML & Инференс** | `CUDA`, `Triton`, `vLLM` / `SGLang`, low-bit / 1-bit квантизация, оптимизация latency и throughput | [Открыть →](level-05/05b-systems.md) |
| `05.C` | **Механистическая интерпретируемость** | Анализ весов, поиск цепей (*circuits*), Sparse Autoencoders (`SAE`), activation steering | [Открыть →](level-05/05c-interp.md) |
| `05.D` | **Embodied AI & World Models** | Robotics, Vision-Language-Action (`VLA`), модели физического мира | [Открыть →](level-05/05d-embodied.md) |

---

<a id="resources"></a>
## `// ресурсы`

| Область | Ресурс | Назначение |
| :--- | :--- | :--- |
| **Python & ML (старт)** | [CS50P](https://cs50.harvard.edu/python/) · [fast.ai](https://course.fast.ai/) | Базовый Python и практическое введение в машинное обучение |
| **Математика** | [3Blue1Brown](https://www.3blue1brown.com/) · [MIT 18.06 (G. Strang)](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) | Визуальная интуиция линейной алгебры, градиентов и нейросетей |
| **Deep Learning с нуля** | [Neural Networks: Zero to Hero (A. Karpathy)](https://karpathy.ai/zero-to-hero.html) | Реализация `micrograd`, `nanoGPT` и токенизатора с нуля |
| **Справочник по LLM** | [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | Структурированный маршрут по трансформерам, квантизации и post-training |
| **Теория DL и LLM** | [Understanding Deep Learning (S. Prince)](https://udlbook.github.io/udlbook/) · [Stanford CS336](https://github.com/stanford-cs336) | Современный учебник по DL и построение языковых моделей с нуля |
| **GPU / CUDA / Triton** | *PMPP* (D. Kirk, W. Hwu) · [GPU Mode](https://github.com/gpu-mode) | Архитектура GPU и программирование ядер на CUDA и Triton |

---

<a id="community"></a>
## `// комьюнити`

- **Локальные модели и железо:** [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/), Discord-сообщества *EleutherAI* и *GPU Mode*.
- **Статьи и обзоры:** [Hugging Face Daily Papers](https://huggingface.co/papers), [arXiv (`cs.LG`)](https://arxiv.org/list/cs.LG/recent), [arXiv (`cs.CL`)](https://arxiv.org/list/cs.CL/recent), блог [Lil'Log](https://lilianweng.github.io/) (Lilian Weng).
- **RU-сообщество:** [ODS.ai](https://ods.ai/), инженерные ML-каналы (*Сиолошная*, *Data Secrets*, *Gonzo ML*, *Abstract DL*).

---

## `// использование`

```bash
git clone https://github.com/0ch00mexe/ai-engineer-roadmap.git
cd ai-engineer-roadmap
```

1. Сделайте Fork репозитория.
2. Отмечайте выполненные пункты в чекбоксах `[x]`.
3. Складывайте артефакты и код проектов в директории `level-00/` — `level-05/`.
4. Дополнения, исправления ссылок и улучшения принимаются через Pull Request.
