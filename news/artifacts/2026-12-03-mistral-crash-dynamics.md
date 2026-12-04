---
company: mistral
title: "Introducing Mistral Crash Dynamics."
url: https://mistral.ai/news/mistral-crash-dynamics/
date: 2026-12-03
found_via: TIER-1 rss
---

Mistral launches Crash Dynamics ("Crashtral"), its first physics foundation model, predicting full vehicle-crash deformation trajectories in seconds from a few-thousand-token mesh representation; early preview with Stellantis and TCS evaluating it.

## card

**Що сталося:** Mistral представила Crash Dynamics ("Crashtral") — свою першу фізичну foundation-модель у межах родини Forged models. Вона передбачає повну траєкторію деформації конструкції автомобіля при лобовому зіткненні за секунди (замість повільних високоточних симуляцій), читаючи 3D-сітку транспортного засобу як кілька тисяч токенів через трансформер зі спеціальними токенами для зварних швів і з'єднань.

**Контекст:** Модель натренована на ~40 000 повних симуляціях зіткнень восьми автомобілів. Доступна у трьох розмірах (29M, 358M, 1.5B параметрів), найточніша — 1.5B.

**Деталі:**
- Точність на рівні міліметрів; потребує до 18 разів менше даних для тонкішої сітки та майже у 19 разів менше для прогнозу Occupant Load Criterion у межах 1g.
- Похибка Occupant Load Criterion на 14% нижча за найкращий baseline, пікового уповільнення — на 23%, зміни швидкості — на 19%.
- Обробляє сітки понад 20 млн вузлів; донавчання на сітці з 30 млн вузлів вміщується на одному GPU H200.
- Зараз — ранній препʼю для клієнтів і партнерів (Stellantis, TCS оцінюють модель); відкриті ваги заплановані на Hugging Face у січні 2027. Опубліковано 3 грудня 2026.
