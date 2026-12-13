---
company: perplexity
title: "Introducing Code Mode in the Agent API"
url: https://www.perplexity.ai/hub/blog/introducing-code-mode-in-the-agent-api
date: 2026-12-03
found_via: gap-scrape (Jina — anonymous Jina worked cleanly this run; backfilled, missed by prior runs' WebSearch fallback)
---

Perplexity introduces Code Mode in the Agent API: instead of a full model round-trip per tool call, the model writes one script that calls tools directly inside an embedded JavaScript runtime, cutting cost and raising scores on its WANDR research benchmark.

## card

**Що сталося:** Perplexity представляє Code Mode (`programmatic_tool_calling`) в Agent API: модель пише короткий скрипт, що сам викликає інструменти (пошук, fetch, MCP, sandbox) паралельно та фільтрує результати в коді, замість повного звернення до моделі після кожного виклику. Скрипти виконуються як JavaScript у вбудованому QuickJS WebAssembly-рантаймі прямо в циклі агента.

**Контекст:** Code Mode розвиває Search as Code (представлений у червні, Python у sandbox-контейнері), але вже не потребує завантаження контейнера — і дає моделі типізований доступ `tools.*` до будь-якого дозволеного інструменту Agent API.

**Деталі:**
- На бенчмарку WANDR: Sol-6.2 + Code Mode — 80.5% за $3.85/задача (на 47% дешевше попереднього пресету `xhigh` від 5 листопада); Opus 5.5 + 3×Sol-6.2 + Code Mode — 89.4% за $10.30/задача (на 53% дешевше попереднього `ultra`).
- Раніше код-виконання працювало лише на рівнях `xhigh`/`ultra` — на новіших моделях середнього рівня `high + Code Mode` вперше дає приріст (47.7% за $0.38/задача, +2.9 п.п. до базового виклику інструментів) без ручних сценаріїв.
- Новий `exec_wait` дозволяє не блокувати цикл агента на довгих фонових викликах: у парних прогонах WANDR це скоротило медіанну тривалість на 12.5% (28.9→25.3 хв) та p95 — на 40.9% (97.3→57.5 хв).
