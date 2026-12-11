---
company: Hugging Face
title: "The Open Data Behind Nemotron Models"
url: https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models
published: 2026-12-10
collected: 2026-12-11
---

NVIDIA publishes pretraining and post-training datasets behind seven Nemotron 3/3.5 models — 72 public Hugging Face datasets, RL blends built on NeMo Gym — positioning Nemotron as the only open-model family (per a Mozilla review) disclosing meaningful training data; NVIDIA plans $26B over five years mostly for open model development.

## card

**Що сталося:** NVIDIA опублікувала датасети передтренування та пост-тренування для семи моделей Nemotron 3 і 3.5 (Nano, Super, Ultra, 3.5 Super VL, 3.5 Lightning, 3.5 Bolt E4B), плюс RL-навчальні блоки на базі NeMo Gym.

**Контекст:** За огляду Mozilla (вересень 2026) серед 16 відкритих релізів моделей, Nemotron — єдина родина, що розкриває хоч якісь тренувальні дані; для зображень NVIDIA публікує лише анотації й посилання на вихідні зображення, не самі зображення.

**Деталі:**
- 72 публічні датасети на Hugging Face використано під час тренування всіх семи моделей.
- Передтренування: ~25 трильйонів токенів для Nano/Super, ~20 трильйонів для Ultra; Nemotron-CC складає 9.1 трильйона токенів у міксі Ultra.
- Семь публічних RL-блоків для 3 Ultra містять ~338,000 промптів, приблизно четвертина з яких тренує instruction following.
- Nemotron Nano/Super/Ultra/3.5 Super VL кожна отримала 83/100 за Artificial Analysis Openness Index.
- NVIDIA планує інвестувати $26 млрд протягом п'яти років, переважно у розробку відкритих моделей.
- Синтетичні дані генерувалися моделями DeepSeek, GLM, gpt-oss, Kimi, Mistral, phi-4, Qwen, Nemotron, з перевірками структури, автоматизованою верифікацією (компілятори, визначення мови) та цільовими фільтрами.
