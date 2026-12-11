---
company: Hugging Face
title: "Training the next Olmo with Google Cloud TPUs"
url: https://huggingface.co/blog/allenai/google-cloud-neurips
published: 2026-12-10
collected: 2026-12-11
---

Ai2 pretrains the next Olmo (72.6B total/4.1B active MoE) on a single slice of 3,072 Cloud TPU v4 chips over 14 trillion tokens in 17.8 days, matching or beating Olmo 3 32B with ~70% less training compute; fixed a mid-run expert-routing/inference mismatch; early-2027 release targeted, noncommercial research access available now.

## card

**Що сталося:** Ai2 разом із Google Cloud передтренував наступну версію відкритої моделі Olmo — MoE-модель на 72.6 млрд загальних параметрів (4.1 млрд активних на токен) — на одному слайсі з 3,072 Cloud TPU v4 на 14 трильйонах токенів за 17.8 днів.

**Контекст:** Кожен релізу Olmo з лютого 2024 включає ваги, тренувальні дані й код; модель будується на Olmo Hybrid (повна увага кожен 8-й шар, Kimi Delta Attention — лінійна увага — в решті), кожен MoE-шар маршрутизує токен до 8 з 256 експертів плюс shared expert.

**Деталі:**
- За попередніми оцінками, модель зрівнялася або перевершила Olmo 3 32B, використовуючи приблизно на 70% менше тренувального компьюту.
- З 422 годин роботи: 96.3% — тренувальні кроки, 1.7% — чекпойнти/оцінка, 2.0% — відновлення після незапланованих перезапусків; пікова MFU зросла з 12% на початку жовтня до ~30% на основному прогоні.
- На 6-й день тренування Ai2 змінила маршрутизацію експертів: тепер пул експертів токена залежить лише від вже побаченого тексту (раніше використовувались пізніші токени документа, що створювало розбіжність з інференсом).
- Стек: JAX, MaxText, Cloud Pathways, Pallas kernels, GKE; Ai2 перевірила, що PyTorch-based Olmo-core і MaxText дають однакові криві втрат.
- Передтренування завершено 18 листопада; mid-training і SFT пройшли на тому ж TPU-слайсі, RL — у процесі. Реліз орієнтовно на початок 2027; доступ до чекпойнтів для некомерційних дослідників — за запитом вже зараз.
