---
company: huggingface
title: "Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning"
url: https://huggingface.co/blog/allenai/molmoweb2
date: 2026-12-02
found_via: TIER-1 rss
---

Ai2 cross-posts MolmoWeb 2 (open visual web-agent family, 4B/mid/27B sizes, SFT+RL-on-live-websites) to the HF blog. Same release already covered in depth in `radar/research-institutes.md` via the allenai.org canonical post (⭐ highlight, 2026-12-03 radar run).

## card

**Що сталося:** Ai2 крос-постить на блог Hugging Face анонс MolmoWeb 2 — відкритого сімейства візуальних веб-агентів (розміри 4B, середній, 27B) на базі Qwen3.5, навчених через два етапи SFT на ~34 000 траєкторіях браузингу, а потім RL на живих вебсайтах.

**Контекст:** Цей самий реліз уже детально покритий у radar/research-institutes.md (джерело allenai.org/blog/molmoweb2, ⭐ highlight учорашнього/сьогоднішнього radar-прогону) — тут фіксується лише факт крос-посту на HF, без повторного аналізу.

**Деталі:**
- 27B-модель: 75.3% успіху задач на Online-Mind2Web (було 64.8% до RL), 46.0% ідеального завершення на Odysseys, 94.2% на WebVoyager.
- Відмова виконувати 95.5% шкідливих запитів на WebTailBench-Refusals.
- Опубліковано 2 грудня 2026.
