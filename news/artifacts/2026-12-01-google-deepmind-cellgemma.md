---
company: google-deepmind
title: "CellGemma: Predicting cell responses to help accelerate cancer research"
url: https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/
date: 2026-12-01
found_via: TIER-1 rss
---

Google DeepMind releases CellGemma, an open foundation model (built on Gemma 4 E4B) predicting how human cells respond to drugs, cytokines, CRISPR perturbations and real-world treatments; used with academic partners to find drugs that sensitize resistant tumor cells to CAR T immunotherapy, verified in the lab.

## card

**Що сталося:** Google DeepMind випускає CellGemma — відкриту фундаментальну модель на базі Gemma 4 E4B, що передбачає реакцію людських клітин на кандидатні препарати (хімічні ліки, цитокіни, CRISPR-перетворення, реальні дані пухлин пацієнтів). Разом з академічними партнерами модель уже застосували для пошуку препаратів, які роблять стійкі пухлинні клітини чутливими до CAR T-імунотерапії — результат підтверджено в лабораторії.

**Контекст:** Пост опубліковано 1 грудня 2026 на блозі Google DeepMind; CellGemma — наступне покоління після попередньої 27B-моделі на базі Gemma (Cell2Sentence-Scale, представленої раніше), тепер у 6 разів менша за розміром.

**Деталі:**
- Навчена на понад 564 млн станів клітин; захоплює майже на 50% більше справжнього біологічного сигналу, ніж простий статистичний середній показник, і єдина з перевірених моделей перевершує середнє значення на всіх 32 benchmark-оцінках.
- Має власний вбудований словник із майже 20 000 токенів — по одному на кожен людський ген, замість розбиття назв генів на підслова.
- Лабораторний кейс: ~1 млн віртуальних симуляцій по геномному скринінгу ~20 000 генів і хімічному скринінгу 15 000 препаратів для підвищення експресії антигену GPNMB на клітинах пухлини щитоподібної залози; відібрані препарати дозволили CAR T-клітинам, спрямованим на GPNMB, знищити пухлинні клітини, з якими вони інакше не впоралися.
- Відкрита ліцензія Apache 2.0; доступна на Hugging Face (ваги та демо-Space), Google Colab і Google AI Studio; повний препринт опубліковано окремо.
