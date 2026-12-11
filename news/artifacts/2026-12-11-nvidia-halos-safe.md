---
company: NVIDIA
title: "How to Evaluate Autonomous Vehicle Behavior and Safety Performance with NVIDIA Halos SAFE"
url: https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/
published: 2026-12-10
collected: 2026-12-11
---

NVIDIA introduces Halos SAFE, a simulation-based safety evaluation framework for autonomous vehicles combining real-dashcam hazard injection (Scenario Transfer), a VLM-based triage reasoner, and a statistical workflow to tighten confidence bounds on rare-event safety metrics; core components released on GitHub/Hugging Face.

## card

**Що сталося:** NVIDIA представила Halos SAFE — фреймворк для оцінки безпеки автономних транспортних засобів у симуляції, що використовує тест-сюїти NCAP, DCAS та SOTIF для масштабного тестування рідкісних, високоризикових сценаріїв водіння.

**Контекст:** Складається з трьох компонентів: Halos Scenario Transfer (вставляє небезпечні взаємодії з реальних відеозаписів реєстраторів у реконструйовані логи їзди через video diffusion модель на базі Cosmos 3), Halos Safety Reasoner (vision-language модель, яка аналізує відео симуляції й логи, пояснює потенційно небезпечну поведінку та пріоритизує події для перегляду людиною) та Halos Data Science (статистичний workflow Sim2Val/X4Val, що комбінує обмежені тести з допоміжними даними для звуження довірчих інтервалів).

**Деталі:**
- Приклад застосування: оцінка політики NVIDIA Alpamayo 2 Edge проти Qwen-Drive-1.0 у симуляторі NVIDIA AlpaSim.
- Safety Reasoner може "галюцинувати" — його вихід призначений лише для сортування (triage), не для остаточного вердикту.
- Репозиторій Halos SAFE і Halos Data Science (NVlabs) — на GitHub; попередньо згенеровані сцени Scenario Transfer та модель Safety Reasoner — на Hugging Face.
- Конвеєр Scenario Transfer на момент публікації ще не випущений ("буде випущено найближчим часом"); компоненти плануються для майбутніх safety-сертифікованих продуктів рівнів L2++, L3, L4.
- Пост не містить конкретних кількісних результатів (звуження невизначеності, розміри вибірок) — лише якісну ілюстрацію концепції.
