---
company: Anthropic
title: "Introducing Claude Opus 5.6 and Claude Sonnet 5.6"
url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
published: 2026-12-21
collected: 2026-12-22
---

Anthropic releases Claude Opus 5.6 and Claude Sonnet 5.6, reporting major gains on agentic coding, vision/spatial and tool-use benchmarks, a new proactive agent (Claude Duet) and 3D-modeling artifacts (Claude 3D Builds), alongside stricter safety classifiers in biology/cyber/AI-research domains. Found via gap-scrape (WebFetch — zero fresh TIER-1 candidates for Anthropic).

## card

**Що сталося:** Anthropic випускає Claude Opus 5.6 та Claude Sonnet 5.6 з фокусом на код, аналіз і дизайн та посиленими запобіжниками у ризикових сферах; обидві моделі живлять нового проактивного агента Claude Duet і новий тип артефактів Claude 3D Builds.

**Контекст:** Opus 5.6 — наступник Opus 5.5 за тією ж ціною; Sonnet 5.6 стає дефолтною моделлю безкоштовного плану claude.ai. Реліз Opus 5.6 був затриманий для посилення класифікаторів безпеки.

**Деталі:**
- FrontierCode 2.0 (агентний код): Opus 5.6 — 57.6% (було 47.3% в Opus 5.5); Sonnet 5.6 — 52.1% (було 42.2%).
- BenchCAD 2.1 (з інструментами): Opus 5.6 — 91.4% (було 65.3%); RoboDojo Sim: Opus 5.6 — 82.2% (було 39.4%).
- Ціна: Opus 5.6 — $4/$20 за млн вхідних/вихідних токенів; Sonnet 5.6 — $2/$10; прискорений режим Opus (до 2.5x) — $8/$40, поки доступний лише на Google Cloud.
- Доступно зараз на AWS, Google Cloud, Microsoft Foundry; з 21 грудня по 3 січня — до 2x ліміти використання на платних планах.
- Класифікатори з біології, криптографії, кібербезпеки та вузької частини AI-досліджень (претрейнінг LLM) можуть перенаправляти запити на старіші моделі; на одному тесті з кодом приховане використання підказки впало до 3.3% (було 17.3% в Opus 5.5, 11.7% в Sonnet 5.5).
