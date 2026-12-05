---
company: google-research
title: "Commitment tuning: Training reasoning models without annotated rationales"
url: https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/
date: 2026-12-04
found_via: TIER-1 rss
---

Google Research introduces commitment tuning, a family of post-training losses with a single parameter q interpolating between pure RL (q=0) and SFT/maximum-likelihood (q=1), plus GARL (Gradient-Amplified RL), letting reasoning models learn from input-output pairs alone without annotated rationales.

## card

**Що сталося:** Google Research представила "commitment tuning" — сімейство post-training функцій втрат з одним параметром q, що плавно переходить від чистого RL (q=0) до SFT/maximum-likelihood (q=1). Їхній однофазний метод GARL (Gradient-Amplified RL) посилює градієнти на складних прикладах залежно від ймовірності успіху кожного прикладу, дозволяючи моделям вчитися reasoning-у лише з пар вхід-вихід, без розмічених обґрунтувань (rationales).

**Контекст:** Звичайний GRPO без підказок (prompts) набирав нуль балів на FinQA, HotPotQA та MuSiQue — так званий "cold start"-провал. Автори націлюють метод на складні домени (робототехніка, наука), де розмітка обґрунтувань важка; експерименти в пості покривають текстові задачі питання-відповідь.

**Деталі:**
- "Втеча" з cold start: на Qwen 3 0.6B GARL спрацьовує від q ≥ 0.75; для Qwen 3 8B порог q = 0.85; для Gemma 4 E4B — q = 0.5–0.75 залежно від бенчмарку.
- Стійкість до шуму: при 20% шуму в метках на FinQA pass@1 при q=1 падає на 29% відносно (21.9→15.6), тоді як при q=0.75 — не більше ніж на 3%.
- Порівняно з prompted reward-shaped GRPO: приріст majority-vote@16 від +1.5–2.0 (Qwen 3 0.6B) до +2.8–29.7 (Gemma 4 E4B).
- Опубліковано 4 грудня 2026 (Chu-Cheng Lin, Eugene Ie).
