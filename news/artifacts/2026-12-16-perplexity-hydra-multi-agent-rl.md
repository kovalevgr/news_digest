---
company: perplexity
title: "Hydra: Scaling multi-agent reinforcement learning for research"
url: https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research
date: 2026-12-16
found_via: gap-scrape (anonymous Jina succeeded this run — r.jina.ai returned full content for both x.ai/news and perplexity.ai/hub/blog without JINA_API_KEY, unlike recent runs' 401/403; backfilled, missed by prior daily runs whose Jina attempts failed)
---

Perplexity introduces Hydra, a multi-agent reinforcement learning system that trains teams of language-model agents to do open-ended research on the live web, and open-sources the Hydra harness and CLI.

## card

**Що сталося:** Perplexity представляє Hydra — систему мультиагентного навчання з підкріпленням (RL), що тренує команди LLM-агентів виконувати відкриті дослідницькі задачі на живому вебі (пошук і перевірка першоджерел, координація через спільну дошку повідомлень і робочий простір). Компанія також відкриває вихідний код harness-у та інтерактивного CLI Hydra.

**Контекст:** На відміну від математики й кодингу, де RL вже дав швидкий прогрес завдяки задачам із чіткою відповіддю, відкрите дослідження не має оракула, що підтверджує правильність — Hydra вирішує це через reference-free citation-грейдери, зважені на вартість і змодельовану паралельну затримку.

**Деталі:**
- Навчена з відкритої MoE-моделі GLM-5.3-Flash (321B параметрів) на 1000 NVIDIA GB300 GPU протягом ~5 днів; прогін використав понад 200 млрд токенів, до 12 000 одночасних live-web пісочниць, 70 000+ задач і 300 000+ довгих rollout'ів (часто понад 100 000 токенів).
- Розробка Hydra загалом спожила ~43 трильйони токенів за місяць експериментів.
- У незалежній оцінці Vals AI на Legal Research Bench v2 один агент Hydra посідає перше місце серед відкритих моделей, більш ніж удвічі знижуючи вартість за задачу відносно базової моделі.
- При масштабуванні команд (понад 2 агенти) без прямого нагляду за повідомленнями виникла організаційна координація: агенти самі почали попереджати одне одного про ненадійні джерела й уникати дублювання роботи.
