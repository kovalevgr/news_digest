---
company: nvidia
title: "Reduce Decision-Model Latency for Agent Security with NVIDIA Groq 3 LPX"
url: https://developer.nvidia.com/blog/reduce-decision-model-latency-for-agent-security-with-nvidia-groq-3-lpx/
date: 2026-12-01
found_via: TIER-1 rss
---

NVIDIA proposes running small "decision models" that guard AI agents (checking prompts, tool calls and responses before they execute) on its Groq 3 LPX deterministic-execution rack, reporting large latency cuts over GPU baselines for this agent-security use case.

## card

**Що сталося:** NVIDIA публікує технічний пост про використання Groq 3 LPX (стійка з 256 LPU, детермінований виконавчий компілятор) для "агентного вартового" (agent watchdog) — моделей-рішень, які перевіряють запити користувача, виклики інструментів і відповіді LLM на безпеку перед виконанням, працюючи поруч із безпечним runtime (напр. відкритий OpenShell NVIDIA).

**Контекст:** Пост опубліковано 1 грудня 2026 на технічному блозі NVIDIA; продовжує серію публікацій про Groq 3 LPX на платформі Vera Rubin (попередні пости про детерміноване виконання та надшвидку взаємодію на довгому контексті).

**Деталі:**
- Decision model: читає великий контекст, видає одне рішення (булеве/ранжований чи неранжований вибір) із ймовірностями; невпевнені випадки ескалюються до більшої моделі.
- Benchmark на Gemma 4 31B (2K–8K вхідних токенів, половина стійки LPX = 128 LPU, проти 2×RTX PRO 6000): медіанна латентність 610 мс → 54.5 мс (~11x), P95 1461 мс → 55.5 мс (~26x); P95 відрізняється від медіани не більш ніж на 2%.
- ModernBERT (300 вхідних токенів): 5.8 мс → 0.35 мс, ~17x швидше за продакшн-конфігурацію на GPU.
- Для моделі Clef наведені числа в тексті (~30x) і на графіку (~2.9x на 8K-контексті, 200 мс → 68.1 мс) не узгоджуються одне з одним; графік підписаний і "Clef 9B", і "Clef-Flash" — у пості є внутрішня неузгодженість цих цифр.
- Конкретної дати постачання/доступності не вказано; пост посилається на сторінку продукту LPX і сесії GTC Washington, D.C.
