---
company: mistral
title: "Introducing Mistral Multimodal Embed"
url: https://mistral.ai/news/mistral-multimodal-embed/
date: 2026-11-30
found_via: TIER-1 rss
---

Mistral releases Mistral Multimodal Embed ("Clipstral"), a 1.2B-parameter open-weight model (Apache 2.0) embedding images, video and multilingual text into one shared space, leading open models up to 4B params on image/video retrieval.

## card

**Що сталося:** Mistral випускає Mistral Multimodal Embed (кодова назва "Clipstral") — відкриту модель на 1.24B параметрів (vision transformer 409M + відео-енкодер 50M + текстовий енкодер 783M), що відображає зображення, відео та багатомовний текст в одному просторі ембедингів (1024 вимірювання) для пошуку, класифікації та дедуплікації даних.

**Контекст:** Пост опубліковано 30 листопада 2026 на сайті Mistral; розширює продуктову лінійку Mistral у напрямку мультимодального пошуку/retrieval, окремо від флагманських мовних моделей (Mistral Large 4).

**Деталі:**
- На 37 бенчмарках серед 14 відкритих енкодерів: 80.2% mean R@1 на пошуку зображень і 64.0% на пошуку відео — найкращі результати серед відкритих моделей до 4B параметрів.
- Багатомовний пошук (XM3600, 36 мов): 59.7 R@1 — найкращий показник серед моделей до 4B; на самій англійській трохи відстає від TIPSv2-L (60.1).
- Працює на одному NVIDIA H100 або H200; за заявою Mistral, жодна інша модель не поєднує вищу швидкість і вищий скор одночасно за всіма чотирма групами задач.
- Ваги та інференс-код опубліковані на Hugging Face під ліцензією Apache 2.0; технічний звіт доданий до анонсу.
- Mistral Forge підтримує файнтюнінг на клієнтських даних — компанія каже, що вже робить це для деяких доменних проєктів.
