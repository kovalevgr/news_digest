---
company: huggingface
title: "Ash: a leading Physical AI model built for the edge"
url: https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model
date: 2026-12-04
found_via: TIER-1 rss
---

Multiverse Computing releases Ash, a compact vision-language-action model for robots built by applying its CompactifAI compression to Physical Intelligence's open π0.5, in two variants (Ash-Droid generalist, Ash-Libero specialist) roughly 60% smaller than the original and able to run on edge hardware (e.g. 8GB Jetson Orin Nano Super) where π0.5 does not fit.

## card

**Що сталося:** Multiverse Computing випустила Ash — компактну vision-language-action модель для роботів, отриману стисненням (CompactifAI) відкритої моделі π0.5 від Physical Intelligence. Представлено дві версії: Ash-Droid (універсальна) та Ash-Libero (спеціалізована), кожна приблизно на 60% менша за оригінал і здатна працювати на edge-обладнанні — зокрема, на 8GB Jetson Orin Nano Super, де оригінальна π0.5 взагалі не вміщується в пам'ять.

**Контекст:** Результати бенчмарків — від симуляції, не фізичних роботів; дані надані самими авторами.

**Деталі:**
- MolmoSpaces: Ash-Droid 30.8% проти 20.5% в оригіналу (1.51B проти 3.62B параметрів).
- RoboLab: Ash-Droid 41.8% проти 30.6%.
- LIBERO-PRO: Ash-Libero 58.1% проти 53.7%.
- Латентність (TensorRT, H200): 17.1 мс (Ash-Droid) проти 30.2 мс (оригінал); на RTX 5080: 25.7 мс проти 53.6 мс.
- Jetson Orin Nano Super: ~230 мс на рішення для Ash-Droid (оригінал не вміщується); Raspberry Pi 5 (INT8): 7.1с проти 16.9с на рішення.
- Пікова пам'ять приблизно вдвічі менша на GPU. Опубліковано 4 грудня 2026.
