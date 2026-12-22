---
company: Anthropic
title: "Piloting a speed limit on AI self-improvement"
url: https://www.anthropic.com/news/piloting-a-speed-limit
published: 2026-12-21
collected: 2026-12-22
---

Anthropic pilots a mandatory 14-day pause on capabilities-directed research after each frontier model finishes training, reporting the pilot cut capabilities-directed compute from roughly 12% to 0.3% for its newest model versus the prior one. Found via gap-scrape (WebFetch — zero fresh TIER-1 candidates for Anthropic).

## card

**Що сталося:** Anthropic тестує пілот «обмеження швидкості» самовдосконалення ШІ — обов'язкову 14-денну паузу на capabilities-дослідження одразу після завершення тренування нової фронтир-моделі.

**Контекст:** Пов'язано з публікацією 18 грудня «Expanding our safeguards on AI research» (обмеження роботи Claude над претрейнінгом LLM) та з листопадовою заявою Даріо Амодея й грудневим оновленням звіту про ризики; мета — лишити людям час помітити проблеми, поки темп циклу «модель тренує модель» пришвидшується.

**Деталі:**
- Тестовий кейс — «Model 8» (завершена 3 грудня); 14-денний відлік рахувався з 3 грудня, внутрішня політика набула чинності 4 грудня.
- Заборонено: дослідження compute-множників, пришвидшення тренування, побудова capabilities-орієнтованих середовищ/датасетів, доручення цієї роботи іншим моделям.
- Дозволено: безпека й security, продуктова робота, математика/наука, оцінювання самої Model 8.
- Результат: лише ~0.3% обчислень Model 8 пішло на capabilities-роботу проти ~12% у Model 7 за перші 14 днів — зниження приблизно на 98%.
- Виявлені порушення — переважно дрібні й ненавмисні (прогалини політики); команда відповідала на понад 95% питань про політику протягом 24 годин; опубліковано відредаговану версію політики.
