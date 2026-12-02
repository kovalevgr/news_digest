---
company: huggingface
title: "Harness Engineering Through Configuration: What VAKRA Taught CUGA"
url: https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra
date: 2026-12-01
found_via: TIER-1 rss
---

IBM Research describes three configurable harness changes to its open-source CUGA agent — native function calling, a configurable tool shortlister, and a controlled final-answer pipeline — that substantially raise CUGA's scores on the VAKRA benchmark without changing the underlying model (GPT-OSS-120B).

## card

**Що сталося:** IBM Research публікує розбір трьох конфігурованих змін у гарнесі (не моделі) відкритого агента CUGA — рідний function calling, настроюваний "shortlister" інструментів і контрольований фінальний пайплайн відповіді — і показує, наскільки це підняло результати на бенчмарку VAKRA з тією самою моделлю GPT-OSS-120B.

**Контекст:** Пост опубліковано 1 грудня 2026 на блозі Hugging Face; команда оцінює, що ~45% приросту дав function calling, ~30% — shortlister, ~20% — пайплайн фінальної відповіді, ~5% — менші зміни.

**Деталі:**
- Tool Selection: з 12% (перший прогін CUGA) до 67.9% (зараз), довідковий LangGraph ReAct — 50.4%.
- Multihop: з 19% до 52.8%, довідковий ReAct — 27.9%.
- BI APIs: з ~20% (оцінка) до 47.2%, довідковий ReAct — 41.9%.
- Multihop з багатьма джерелами й політикою: з ~16% (оцінка) до 33.4%, довідковий ReAct — 18.7%.
- Застереження автора: результати з одного бенчмарку й однієї моделі, частина "перших прогонів" — оцінки, кожен бал — з одного прогону; GPT-5.5 з ReAct-агентом усе ще випереджає CUGA на перших трьох здібностях.
- Зміни влиті у відкритий репозиторій cuga-agent (15 pull request'ів); VAKRA-специфічна інтеграція — в окремому адаптері cuga-eval.
