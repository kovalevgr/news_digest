---
company: google-deepmind
title: "Accurate scientific data curation and citation verification with Google Antigravity"
url: https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/
date: 2026-12-01
found_via: TIER-1 rss
---

Google DeepMind ships a Scientific Literature plugin for its Antigravity agentic science workbench: a Dataset Curator that extracts and source-links data from papers, a Citation Checker that verifies bibliography entries and claim support, and a Paper Finder retrieval skill for open-access literature.

## card

**Що сталося:** Google DeepMind додає до агентного робочого простору Antigravity плагін "Scientific Literature" із трьома інструментами: Dataset Curator (витягує кількісні й якісні дані зі статей/рисунків/додатків і прив'язує кожне значення до джерела в тексті), Citation Checker (перевіряє бібліографічні посилання за CrossRef/OpenAlex і чи підтверджують цитовані роботи заявлені твердження) та Paper Finder (скриптовий пошук відкритих PDF/XML/рисунків без доступу до платних статей).

**Контекст:** Пост опубліковано 1 грудня 2026; розширює науковий інструментарій Antigravity (той самий день, що й окремий реліз CellGemma), додаючи шар перевірки даних і цитувань до вже наявних агентних можливостей для науковців.

**Деталі:**
- Dataset Curator: на 12 експертно підготовлених бенчмарках (1036 статей) Gemini 4 Carbon досягає середнього F1 0.65 за ~$1.05 за статтю; Gemini 4 Neon — F1 0.63 за ~$0.38 за статтю.
- Перевірка існування посилань (17 статей, 969 посилань): Gemini 4 Argon — точність 90.2%, повнота 70.1%.
- Перевірка твердження за цитатою (Gemini 4 Carbon): точність 95.1%, повнота 76.2%, точність класифікації 86.0%; ідентифікація твердження — точність 74.1%, повнота 90.8%.
- Встановлюється з Science Shelf у Customizations Marketplace застосунку Antigravity; корпоративні користувачі отримують доступ до Dataset Curator і Citation Checker через Google Cloud-акаунт.
