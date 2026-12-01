---
company: google-research
title: "Bringing climate risk into focus with GenFocal"
url: https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/
date: 2026-11-30
found_via: TIER-1 rss
---

Google Research introduces GenFocal, a probabilistic ML framework (published in Nature Machine Intelligence) that downscales coarse global climate simulations into sharp, 2-hourly regional weather projections with uncertainty quantification.

## card

**Що сталося:** Google Research публікує GenFocal — імовірнісну модель machine learning (стаття в Nature Machine Intelligence), яка перетворює грубі глобальні кліматичні симуляції (сітка ~150 км, щоденні дані) у деталізовані регіональні прогнози погоди (сітка ~25 км, кожні 2 години) з кількома реалізаціями для оцінки невизначеності. Модель складається з трьох частин: rectified flow для узгодження статистики кліматичної моделі з історичною погодою ERA5, умовна дифузійна модель для деталізації та етап "зшивання" для безперервних багатоденних послідовностей.

**Контекст:** Пост опубліковано 30 листопада 2026 на блозі Google Research; продовжує лінійку робіт команди з downscaling кліматичних моделей для оцінки регіональних ризиків (ураганів, екстремальної спеки).

**Деталі:**
- На тестовому прогоні 2010-2019 (ансамбль CESM2-LENS2, 100 членів) GenFocal згенерував 80 тропічних циклонів; груба LENS2-симуляція відтворила лише 17, спостереження ERA5 — 78.
- Для спекотних хвиль у континентальних США (2010-2019): похибка 99-го перцентиля теплового індексу знижена на понад 35% проти методів BCSD і STAR-ESDM; похибка одночасної спеки+вологості — на 44%.
- Для п'ятиденних хвиль спеки середня похибка знижена на 44% (проти BCSD) і 57% (проти STAR-ESDM).
- Прогнози на 2020-2080 узгоджуються з фізичними симуляціями WRF; модель передбачає частіші виходи ураганів на берег у Мексиканській затоці та на Східному побережжі США у 2050-х.
- Код відкритий на GitHub; попередньо натреновані ваги, бенчмарки (Zenodo) і готові ансамблі прогнозів (Google Cloud Storage) також опубліковані.
