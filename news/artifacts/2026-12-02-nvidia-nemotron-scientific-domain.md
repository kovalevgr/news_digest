---
company: nvidia
title: "Post-Training NVIDIA Nemotron to Increase Accuracy in Your Scientific Domain"
url: https://developer.nvidia.com/blog/post-training-nvidia-nemotron-to-increase-accuracy-in-your-scientific-domain/
date: 2026-12-02
found_via: TIER-1 rss
---

NVIDIA introduces Nemotron for Science (models/datasets/tools/recipes for agentic scientific work), including the open Nemotron 3.5 Super VL and the Litmus-Bench V2.0 chemistry benchmark, plus a post-training workflow using RL with automated verifiers.

## card

**Що сталося:** NVIDIA представила Nemotron for Science — набір моделей, датасетів, інструментів і рецептів для агентної наукової роботи, включно з відкритою моделлю Nemotron 3.5 Super VL і хімічним датасетом/бенчмарком Litmus-Bench V2.0.

**Контекст:** Описано воркфлоу, що перетворює експериментальні записи на RL-середовища з автоматичними верифікаторами (наприклад, подібність Танімото для передбачення метаболітів ліків), після чого модель донавчається через GRPO+LoRA на NeMo Gym і NeMo RL, опційно зі «стартом» від дистильованих трасів потужнішого вчителя.

**Деталі:**
- На задачі передбачення метаболізму ліків: +7% точності від SFT і ще +22% від RL при бюджеті 32768 токенів (у підсумку посту названо 12%/17% при 16384 токенах — пост внутрішньо неузгоджений щодо цифр).
- Nemotron 3.5 Super VL лідирує на 7 з 11 наукових бенчмарків, зокрема ChemBench — 75.9.
- Опубліковано 2 грудня 2026.
