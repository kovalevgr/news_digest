---
company: huggingface
title: "Harness Adapters for All, Now!"
url: https://huggingface.co/blog/harness-adapters-for-all
date: 2026-12-07
found_via: gap-scrape (WebFetch — huggingface.co/blog listing)
---

Hugging Face releases six Inkling 2 Mini "harness adapters" — small LoRA weight sets that tune an open-weight model to a specific agent harness (Pi, Hermes Agent, Codex CLI, Oh My Pi, OpenCode, DeepSeek Harness) — plus a training recipe and walkthrough for building new ones, following up its November 20 "harness adapters at scale" post.

## card

**Що сталося:** Hugging Face випускає шість "harness adapters" для Inkling 2 Mini — невеликих наборів LoRA-ваг, що адаптують відкриту модель під конкретний agent harness (Pi, Hermes Agent, Codex CLI, Oh My Pi, OpenCode, DeepSeek Harness) — разом з рецептом тренування і покроковим гайдом для створення власних адаптерів.

**Контекст:** Продовження посту від 20 листопада "Introducing harness adapters" (LoRA на Qwen3.8-27B); цей пост додає готові адаптери для Inkling 2 Mini та поширює підхід на Qwen4-35B-A3B.

**Деталі:**
- Pi-адаптер на Terminal-Bench 2.1: 70.8% з 89 задач (хоч одна з трьох спроб) проти 56.2% у базової моделі; при лімітах 4 години використовує на 38% менше вихідних токенів і на 22% менше викликів інструментів при порівнянному pass rate.
- Hermes Agent-адаптер на SWE-bench Pro: 42 з 50 складних задач проти 36 у базової моделі (ліміт 2 години); на Terminal-Bench 2.1 обидві версії дають 60.9%, але адаптер використовує на 40% менше вихідних токенів.
- Чотири адаптери для Qwen4-35B-A3B (xhigh) скорочують медіанну кількість вихідних токенів на 35–59% на задачах, які розв'язали обидві версії; автори зазначають, що немодифікована базова модель на нижчому рівні reasoning іноді наздоганяє адаптер.
- UltraCyber-адаптер (захисне виправлення коду) підвищує Patch-Eval з 41.1% до 48.0%, а cwe-bench — з 7.6% до 10.3%.
- Тренувальний датасет UltraTerminal — ~5 тис. задач у форматі Harbor (hard-спліт — ~2.3 тис., з них 1060 оцінені проти GLM-5.3); тренування невеликого Pi-адаптера на LFM3-1.7B через Hugging Face Jobs коштує ~$10.
- Адаптери для Pi/Hermes Agent/Codex CLI/Oh My Pi/OpenCode/DeepSeek Harness доступні на Hub (організація harness-hub, включно з GGUF для локального запуску); адаптери для Qwen4 — скоро, xhigh-прогони позначені як експериментальний preview.
