---
company: NVIDIA
title: "NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents"
url: https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
published: 2026-12-15
collected: 2026-12-16
---

NVIDIA releases Nemotron 3.5 Decision, an open, customizable 8B model that outputs probability-scored choices from a defined option set instead of generating text — targeting the many small judgment calls (tool selection, security checks, escalation) AI agents make at each step. On the Hugging Face Decision Index it has the lowest median latency (~18ms per decision on one RTX PRO 6000) of any 5–10B model, and sits on the speed-accuracy frontier of EXO Labs' independent local.ai benchmark on DGX Spark. Available on Hugging Face (NVFP4/BF16), via OpenRouter and cloud providers, and through NIM, vLLM, SGLang, llama.cpp; post-trainable with NeMo AutoModel or PyTorch recipes.

## card

**Що сталося:** NVIDIA випустила Nemotron 3.5 Decision — відкриту, кастомізовану 8B-модель, що видає оцінені за ймовірністю варіанти з заданого набору замість генерації тексту, для швидких рутинних рішень AI-агентів (вибір інструменту, перевірки безпеки, ескалація).

**Контекст:** На Hugging Face Decision Index модель має найнижчу медіанну затримку серед моделей розміром 5–10 млрд параметрів; також перебуває на межі швидкість/точність у незалежному бенчмарку EXO Labs local.ai на NVIDIA DGX Spark.

**Деталі:**
- Медіанна затримка ~18 мс на рішення на одному NVIDIA RTX PRO 6000 — найнижча серед моделей 5–10B на Hugging Face Decision Index.
- Доступна на Hugging Face у форматах NVFP4 та BF16.
- Доступна через хостинг-провайдерів (OpenRouter, кілька хмарних платформ) і через NVIDIA NIM, vLLM, SGLang, llama.cpp.
- Можливе дотренування через NVIDIA NeMo AutoModel або PyTorch-рецепти.
- Конкретні умови ліцензії в анонсі не вказані.
