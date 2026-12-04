---
company: huggingface
title: "Welcome Qwen 4: Cutting-edge intelligence on-device"
url: https://huggingface.co/blog/qwen4
date: 2026-12-04
found_via: TIER-1 rss
---

Alibaba's Qwen Team, with Hugging Face day-0 support, releases Qwen4-35B-A3B, a ~35B-parameter (3.8B active) multimodal MoE model with 1M-token context, adjustable reasoning effort, and Apache-2.0 weights across BF16/FP8/GGUF/MLX formats.

## card

**Що сталося:** Команда Qwen (Alibaba) за участі Hugging Face (day-0 підтримка) випустила Qwen 4 (Qwen4-35B-A3B) — мультимодальну MoE-модель (~35B основних параметрів, ~3.8B активних на токен, плюс ~20.5B параметрів per-layer n-gram embedding, разом ~56B). Модель приймає текст, зображення та відео, має контекстне вікно 1M токенів і регульоване "зусилля міркування" (xhigh/high/low/off, за замовчуванням high).

**Контекст:** За словами публікації, модель порівнянна з більшою Qwen 3.8 Flash Next, а подекуди й перевершує її. Випущена під ліцензією Apache-2.0. Той самий реліз уже частково висвітлений у radar (day-0 підтримка vLLM та трендові картки на HF, див. radar/oss-ml-systems.md та radar/community.md) — тут фіксується офіційний анонс моделі.

**Деталі:**
- Архітектура: 256 маршрутизованих експертів, гібридна увага, vision transformer для зображень/відео.
- Чекпоінти: BF16, FP8, oMLX, GGUF (4/6/8-біт).
- Day-0 підтримка: transformers, llama.cpp, Llama App, vLLM, SGLang, MLX, Inference Providers, Inference Endpoints; MTP-спекулятивне декодування для GGUF/oMLX.
- Опубліковано 4 грудня 2026.
