---
company: Hugging Face
title: "What You Can Build in 24 Hours with Small Language Models on a Lenovo ThinkStation PGX (NVIDIA GB10)"
url: https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx
published: 2026-12-09
collected: 2026-12-10
---

Dharma-AI, a Brazilian AI company, builds a local privacy gateway during a weekend Lenovo/NVIDIA hackathon on a Lenovo ThinkStation PGX (NVIDIA GB10, 128GB): it classifies and anonymizes sensitive requests locally before routing tasks to a local model, Claude Sonnet, or Claude Opus. Its decision model scored 98.5% on synthetic tests but only 68.0% on real traffic, rising to 87.6% after one night of continuous learning.

## card

**Що сталося:** Бразильська компанія Dharma-AI за вихідні побудувала на хакатоні Lenovo/NVIDIA локальний "privacy gateway" на Lenovo ThinkStation PGX (NVIDIA GB10, 128 ГБ): система класифікує запити за чутливістю, локально анонімізує чутливі дані і маршрутизує задачі або на локальну модель, або на Claude Sonnet/Claude Opus.

**Контекст:** Проєкт зроблено з нуля за час хакатону (одна ніч безперервного донавчання моделі рішень вже встигла суттєво покращити показники) — демонструє практичний підхід до приватності через локальну класифікацію/анонімізацію перед відправкою у хмару.

**Деталі:**
- Модель прийняття рішень (routing): 98.5% точності на синтетичних тестах, але лише 68.0% на реальному трафіку.
- Після однієї ночі безперервного навчання точність на реальному трафіку зросла до 87.6%.
- Анонімізатор чутливих даних: 15% leak rate на тестовому наборі секретів (за визнанням самих авторів, у розділі обмежень).
- Маршрутизація: локальна модель на GB10, або ескалація до Claude Sonnet / Claude Opus залежно від чутливості і складності запиту.
