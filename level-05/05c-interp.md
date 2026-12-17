<div align="center">

`~/ai-engineer-roadmap/level-05/05c-interp`

[← Главный роудмап](../README.md) · `RU` · [EN](05c-interp.en.md)

</div>

---

# `05.C // MECHANISTIC INTERPRETABILITY`

> [!NOTE]
> Специализация по обратному инжинирингу нейросетей: вскрытию внутренних представлений, поиску вычислительных цепей и прямому управлению поведением моделей через активации.

## `// ключевые темы`

### 1. Геометрия представлений и анализ трансформеров
- [ ] **Residual Stream как шина коммуникации:** декомпозиция вклада голов внимания (`OV` и `QK` цепи) и MLP-слоёв, Logit Lens и Tuned Lens.
- [ ] **Классические механизмы:** Induction Heads, Indirect Object Identification (`IOI`), алгоритмические задачи (модульная арифметика, grokking).
- [ ] **Каузальные интервенции:** Activation Patching, Path Patching, Causal Scrubbing, Attribution Patching.

### 2. Суперпозиция и разреженные словари признаков
- [ ] **Гипотеза линейных представлений и Superposition:** полисемантичность нейронов и упаковка признаков в пространства меньшей размерности.
- [ ] **Sparse Autoencoders (`SAE`) и Transcoders:** обучение `ReLU` / `TopK` / `JumpReLU` SAE и Cross-Layer Transcoders (`CLT`), оценка реконструкции (`L0`, variance explained, CE loss recovered).
- [ ] **Автоматическая интерпретация и графы атрибуции:** авто-лейблинг фич, построение circuit / attribution graphs для конкретных промптов.

### 3. Управляемость и безопасность (Representation Engineering)
- [ ] **Activation Steering:** векторы направлений (contrastive activation addition, refusal directions), точечное подавление или усиление признаков без переобучения весов.
- [ ] **Мониторинг и аудит моделей:** линейные пробы (probes) для детекции галлюцинаций, скрытых целей, обмана и уязвимостей (jailbreak diagnostics).

---

## `// инструменты и фреймворки`

| Категория | Инструменты |
| :--- | :--- |
| **Библиотеки** | [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) · [SAELens](https://github.com/jbloomAus/SAELens) · [nnsight](https://github.com/ndif-team/nnsight) · [Neuronpedia](https://www.neuronpedia.org/) |
| **Курсы и гайды** | [ARENA 3.0 (Mech Interp)](https://github.com/callummcdougall/ARENA_3.0) · [Transformer Circuits Thread (Anthropic)](https://transformer-circuits.pub/) |
| **Статьи-ориентиры** | *A Mathematical Framework for Transformer Circuits* · *Toy Models of Superposition* · *Towards Monosemanticity* · *Scaling Monosemanticity* |

---

## `// финальный чекпоинт`

> [!NOTE]
> **`[CAPSTONE 05.C]`**
> - Воспроизведён или обнаружен нетривиальный вычислительный контур (circuit) в open-weight модели с подтверждением через каузальный activation / path patching.
> - Либо обучен `SAE` / `Transcoder` на выбранном слое модели и продемонстрирован воспроизводимый steering конкретного поведения с количественной оценкой побочных эффектов.
