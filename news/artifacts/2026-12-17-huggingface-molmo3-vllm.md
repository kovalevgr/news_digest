---
company: Hugging Face
title: "Adding segmentation and text-free pointing to vLLM for Molmo 3"
url: https://huggingface.co/blog/allenai/molmo3-vllm
published: 2026-12-17
collected: 2026-12-18
---

Ai2 details integrating Molmo 3's segmentation and text-free pointing capabilities into vLLM, including the engineering workarounds needed to fit the model's non-standard output modes into vLLM's serving architecture. Same story already covered from the engineering-infra angle in `radar/research-institutes.md` (2026-12-18) — different URL/angle, kept in both per house convention.

## card

**Що сталося:** Ai2 описує, як інтегрувала можливості сегментації та "text-free pointing" моделі Molmo 3 у vLLM, разом з інженерними обхідними рішеннями для нестандартних режимів виводу моделі в архітектурі обслуговування vLLM.

**Контекст:** Технічний пост про інфраструктурну інтеграцію; та сама історія вже потрапила в `radar/research-institutes.md` під інженерним кутом — тут дублюється за URL з HF-фіду як частина company-core покриття Hugging Face.

**Деталі:**
- Додає підтримку сегментації та "text-free pointing" (вказування без тексту) для Molmo 3 у vLLM.
- Описує конкретні технічні обхідні рішення для нестандартних виводів моделі в серверній архітектурі vLLM.
