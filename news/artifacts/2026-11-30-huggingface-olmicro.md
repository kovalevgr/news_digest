---
company: huggingface
title: "Introducing Olmicro: Small, efficient hybrid models built in the open"
url: https://huggingface.co/blog/allenai/olmicro
date: 2026-11-30
found_via: TIER-1 rss
---

Allen Institute for AI (Ai2) releases Olmicro, five fully open hybrid base language models (275M-2.7B params) with full training data, code, and 1,707 intermediate checkpoints. Same story also radar-tracked under research-institutes (allenai.org/blog/olmicro, different URL).

## card

**Що сталося:** Ai2 випускає Olmicro — п'ять повністю відкритих гібридних базових мовних моделей (275M, 450M, 810M, 1.4B, 2.7B параметрів) з гібридною архітектурою (80% рекурентних шарів Gated DeltaNet, 20% шарів повної уваги, без позиційного кодування), призначених для дослідницьких експериментів на скромному обладнанні.

**Контекст:** Пост опубліковано 30 листопада 2026 одночасно на блозі Hugging Face та allenai.org (той самий матеріал, що вже потрапив у радар-категорію research-institutes); продовжує лінійку відкритих моделей Ai2 (Olmo Hybrid).

**Деталі:**
- Тренування у три етапи: передтренування (423B-5.07T токенів залежно від розміру), 100B токенів mid-training, 100B токенів розширення контексту до 64K; реліз включає 1707 проміжних чекпоінтів.
- Модель 2.7B набирає 56.5 на OlmoBaseEval — близько до SmolLM3 3B (56.7), використовуючи менше тренувальних токенів (5.27T проти 11.2T).
- При контексті 65536 токенів модель 2.7B споживає ~1.55 GiB пам'яті проти 7.50 GiB для гіпотетичної моделі з повною увагою того ж розміру.
- Після RL-дотренування точність MATH-500 зросла з 37.4% до 77.3%, AIME 2026 pass@1 — з 1.5% до 14.5%.
- Опубліковані ваги, чекпоінти, тренувальні дані, код і результати оцінювання на Hugging Face та GitHub.
