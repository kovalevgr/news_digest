---
company: Google Research
title: "Transforming raw NMR spectra into precise molecular structures"
url: https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/
published: 2026-12-23
collected: 2026-12-24
---

Google Research introduces a scientist-guided multi-agent system (chemistry rule-checks + a 3D-ML NMR simulator + cooperating Gemini 4 Argon agents) that infers a molecule's 2D structure and 3D stereochemistry straight from experimental NMR data, reaching 95% top-1 / 100% top-3 exact match on 20 curated NMRBank problems.

## card

**Що сталося:** Google Research представляє мультиагентну систему для розшифровки структури молекул з сирих ЯМР-спектрів: команда агентів на базі Gemini 4 Argon перевіряє десятки-сотні кандидатних 2D/3D-структур за кілька раундів, використовуючи симулятор на основі моделі NMRNet (Uni-Mol) та хімічні правила валідності. Окрема група агентів-критиків шукає невідповідності даним і вносить точкові виправлення; фінальні судді враховують симетрію, перекриття піків та умови експерименту.

**Контекст:** Пряме "одноразове" передбачення структури за спектром погано справляється зі близькими ізомерами, різниця спектрів яких мінімальна — одна молекулярна формула може відповідати мільйонам кандидатних структур. Система будується на відкритій моделі NMRNet/Uni-Mol, базах NMRBank/NMRGym та мультиагентному фреймворку Google Antigravity "Teamwork"; інтерактивний інтерфейс для хіміків (порівняння ізомерів, довільні SMILES) побудований на Gemini 4 Argon.

**Деталі:**
- На 20 відібраних задачах з публічної бази NMRBank (18 — з тестової вибірки NMRGym, half обрані як "складні" для одноагентного базлайну, half — випадкові): top-1 точний збіг 95% (19/20), top-3 — 100% (20/20).
- Середня top-1 схожість Morgan Tanimoto — 0.98; єдиний промах top-1 дав 0.66.
- Команда агентів приблизно вдвічі перевершила одноагентний базлайн на Gemini 4 Argon і обійшла GPT-6-Astra, Gemini 4 Carbon, Claude Opus 5.5 та Gemini 4 Neon (точні числа по моделях пост не наводить, лише стовпчикову діаграму).
- Симулятор ЯМР можна запустити на звичайному ноутбуці; систему можна відтворити, згодувавши технічний звіт (arXiv:2612.28288) у Google Antigravity Teamwork. Готового публічного продукту пост не описує.
- Подальші плани: цілеспрямований молекулярний дизайн, взаємодії білків/біомолекул, автономні лабораторії.
