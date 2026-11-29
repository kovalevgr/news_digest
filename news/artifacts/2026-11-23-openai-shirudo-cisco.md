---
company: openai
title: "OpenAI and Cisco introduce Shirudo"
url: https://openai.com/index/introducing-shirudo/
date: 2026-11-23
found_via: gap-scrape (WebFetch — openai.com/news listing; missed by the 2026-11-27/28 gap-scrapes)
---

OpenAI and Cisco launch Shirudo, an open-source eBPF-based runtime that lets operators apply temporary security "shields" to running Linux systems while patches are prepared.

## card

**Що сталося:** OpenAI та Cisco представили Shirudo — open-source runtime на базі eBPF, що дозволяє накладати тимчасові захисні "щити" на працюючі Linux-системи, поки готується офіційний патч, без перезапуску сервісу.

**Контекст:** Рішення адресує розрив між виявленням вразливості та її патчингом у продакшн-системах; демонструється на реальному сценарії експлойту.

**Деталі:**
- У контрольованому тесті щит, згенерований Codex, заблокував спробу експлойту Java4Shell проти працюючого сервісу Elasticsearch.
- Перезапуск сервісу не був потрібен.
- Runtime побудований на eBPF та опублікований як open-source.
