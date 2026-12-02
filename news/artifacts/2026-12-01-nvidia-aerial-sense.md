---
company: nvidia
title: "NVIDIA Aerial Sense: Unlocking High-Fidelity Sensing in Cellular Networks"
url: https://developer.nvidia.com/blog/nvidia-aerial-sense-unlocking-high-fidelity-sensing-in-cellular-networks/
date: 2026-12-01
found_via: TIER-1 rss
---

NVIDIA announces Aerial Sense, an open programmable platform combining radio data access, GPU-accelerated signal processing and AI algorithms to turn AI-RAN cellular infrastructure into sensing platforms, with four sensing entry points (UE, DU, multimodal, RU) at different availability stages.

## card

**Що сталося:** NVIDIA представляє Aerial Sense — відкриту програмовану платформу, що поєднує доступ до радіоданих, GPU-прискорену обробку сигналів і AI-алгоритми для перетворення AI-RAN-інфраструктури мобільних мереж на сенсорні платформи (виявлення перешкод, аналіз середовища тощо) через чотири точки доступу: UE-, DU-, мультимодальне та RU-сенсування.

**Контекст:** Пост опубліковано 1 грудня 2026 на технічному блозі NVIDIA; DU-сенсування доступне вже зараз через Aerial ISAC SDK, UE — у ранньому доступі з публічним релізом на початку 2027, мультимодальне ще не доступне, RU — заплановано на 2027.

**Деталі:**
- UE-сенсування: CUDA-прискорений програмний UE з uApp-фреймворком, приклад — виявлення перешкод; Highway 9 Networks демонструє адаптивне з'єднання 5G для гуманоїдного робота з урахуванням перешкод.
- DU-сенсування: dApp-фреймворк відкриває понад 85 потоків RAN-даних через інтерфейс E3; Aerial ISAC SDK 1.1 включає два приклади dApp, алгоритм NeuralMTI, ноутбуки для симуляції і датасети.
- Обробка Range-Doppler: ~2.4 мс на карту на NVIDIA DGX Spark (прискорення ~11x проти CPU) і ~1.6 мс на GH200 Grace Hopper Superchip (~17x).
- NeuralMTI (пригнічення клатера, симуляція): у середньому +41.2% точності виявлення, -60.7% фіктивних виявлень, у 85 разів нижча потужність клатера порівняно з традиційними ISAC-підходами.
- Два ISAC-датасети (індорні канальні оцінки PUSCH, зовнішні IQ-вибірки SRS з відео) опубліковані на Hugging Face; WNC анонсував 32T32R MIMO O-RU для інтеграції з Aerial Testbed.
