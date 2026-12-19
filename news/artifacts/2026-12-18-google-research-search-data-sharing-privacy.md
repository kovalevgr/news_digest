---
company: Google Research
title: "Why Europe's search data sharing mandate puts users' privacy at risk"
url: https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/
published: 2026-12-18
collected: 2026-12-19
---

Google Research argues the European Commission's July 2026 DMA decision requiring Google to share EEA search data with rival search engines relies on ad-hoc anonymization heuristics instead of established methods (k-anonymity, differential privacy), and that its own paper identifies four compounding attack surfaces that could re-identify users; ~91.8% of search events (700B+/year) would be shared with verbatim query text.

## card

**Що сталося:** Дослідники Google публікують аналіз "How Not to Anonymize Search Logs", стверджуючи, що вимога Єврокомісії (DMA, липень 2026) ділитися пошуковими логами з конкурентами спирається на недостатні методи анонімізації та створює серйозний ризик приватності.

**Контекст:** Позиційна/дослідницька стаття у відповідь на рішення Єврокомісії щодо обміну пошуковими даними в межах DMA; автори — Alessandro Epasto та Kareem Amin; Google каже, що не може самостійно змінити схему без перегляду вимог Комісії.

**Деталі:**
- Знайдено 4 взаємопідсилювальні вектори атаки: реідентифікація за текстом запиту, виведення з запитів/метаданих, сесіонізація, зв'язування із зовнішніми датасетами.
- ~91.8% пошукових подій (понад 700 млрд на рік) передавалися б із дослівним текстом запиту.
- Поточна схема анонімізації Комісії використовує ad-hoc евристики замість k-анонімності чи диференціальної приватності.
