---
company: huggingface
title: "Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments"
url: https://huggingface.co/blog/allenai/dr-tulu2
date: 2026-12-01
found_via: TIER-1 rss
---

Allen Institute for AI (Ai2) cross-posts its DR Tulu 2 announcement to the Hugging Face blog: an open 4B deep-research agent (built on Qwen3.5-4B, RL-trained with no distillation) that matches or beats much larger open agents on 9/10 research benchmarks. Same release already radar-tracked under research-institutes via the allenai.org canonical post (2026-12-01, ⭐ highlight).

## card

**Що сталося:** Ai2 представляє DR Tulu 2 — відкритий агент для глибоких досліджень на 4B параметрів (на базі Qwen3.5-4B, без дистиляції), навчений RL у симульованих пошукових середовищах "DR-Anything"; досягає найкращого серед відкритих DR-агентів результату на 9 з 10 бенчмарків.

**Контекст:** Цей запис — крос-пост на блозі Hugging Face того самого релізу, який основна стаття news-рутини вже зафіксувала в радарі (`radar/research-institutes.md`, канонічний пост allenai.org/blog/dr-tulu2, 2026-12-01, позначено ⭐ як друга топ-подія дня) — додано в topics для повноти company-огляду, без повторного підрахунку як дублікат.

**Деталі:**
- Симульований пошук замінює живий веб: ~$17.52 проти $4,548 за аналогічне навчання на живому вебі; середнє очікування пошуку в rollout — 0.8с проти 186с.
- +9.7 п.п. над Tongyi DeepResearch (із summarizer) і +8 п.п. над агентом на базі Nemotron-3-Super-120B у середньому; середній бал на 10 бенчмарках 49.3 проти 50.2 у значно більшого Qwen3.5-397B-A17B.
- Випущено: ваги (Hugging Face), фреймворк і код навчання DR-Anything (GitHub), навчальні середовища/дані (колекція на HF).
