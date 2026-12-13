---
company: perplexity
title: "Introducing the browser in the Agent API"
url: https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api
date: 2026-12-10
found_via: gap-scrape (Jina — anonymous Jina worked cleanly this run; backfilled, missed by prior runs' WebSearch fallback)
---

Perplexity adds a Chromium browser tool to the Agent API: agents get a text-based accessibility-tree view of pages (screenshots on demand) driven from Code Mode scripts, and beat vendor browser/computer-use tools on the same tasks across three frontier models.

## card

**Що сталося:** Perplexity додає інструмент браузера (Chromium у пісочниці агента) до Agent API: модель керує сторінкою через Code Mode-скрипт і текстове "дерево доступності" замість аналізу скріншотів, зі скріншотом лише за потреби. На бенчмарку BU Bench V2.1 (200 задач на живих сайтах) харнес Perplexity обійшов власні браузерні/computer-use інструменти OpenAI, Anthropic та Google на тій самій моделі.

**Контекст:** Функція добудовує Agent API (запущений раніше) та Code Mode (`programmatic_tool_calling`, представлений 3 грудня) — скрипт відкриває сторінку, взаємодіє з нею і читає результат без повернення до моделі.

**Деталі:**
- BU Bench V2.1: GPT-6.2 Sol — 75.1% за $0.60/задача (харнес Perplexity) проти 66.5% за $0.49 (OpenAI computer use); Claude Opus 5.5 — 67.1% за $1.23 проти 54.3% за $0.86 (інструмент Anthropic); Gemini 4 Neon — 73.5% за $3.05 проти 49.5% за $2.60 (Gemini Computer Use).
- DeepSearchQA (500 запитань, рівень high): точність 84.2% без браузера → 86.0% з браузером ($0.084 → $0.097 за запитання); браузер відкривався лише у 53 з 500 запитів.
- Браузер містить 23 функції (читання дерева доступності, JS-виконання, навігація, вкладки, завантаження файлів, сирі команди Chrome DevTools Protocol); доступний за замовчуванням на рівнях high/xhigh/ultra, окремої плати за браузер немає.
