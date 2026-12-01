---
company: nvidia
title: "Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents"
url: https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/
date: 2026-11-30
found_via: TIER-1 rss
---

NVIDIA publishes a tutorial post-training Nemotron 3.5 Super VL into a browser-based computer-use agent using NeMo Gym + NeMo RL (GRPO), raising task success from 50% to 85% on a held-out support-desk benchmark.

## card

**Що сталося:** NVIDIA публікує технічний посібник з дотренування Nemotron 3.5 Super VL для роботи як computer-use агент у браузерному воркфлоу підтримки клієнтів ("Support Desk Lab"): агент знаходить потрібний запис клієнта, заповнює поля та підтверджує збереження запиту. Для цього використано NeMo Gym (пов'язує завдання, інструменти й верифікатор) та NeMo RL (координує rollouts і оновлення моделі через GRPO).

**Контекст:** Пост опубліковано 30 листопада 2026 на технічному блозі NVIDIA; демонструє практичний пайплайн дотренування vision-language моделі під вузьку агентну задачу, а не випуск нової моделі.

**Деталі:**
- Базова модель виконала 10 з 20 валідаційних завдань (50%); після дотренування успішність на 20 тестових завданнях зросла до 85% (+35 п.п.), без регресій.
- Приклад виправлення: базова модель зберігала запит з пріоритетом Normal замість Urgent — дотренована модель коректно встановлює Urgent.
- Тренувальний прогін — 50 кроків (плюс 2-крокова smoke-test перевірка).
- Датасет `support-workflow-v1` розділений на train/validation/test із групуванням пов'язаних записів, щоб уникнути майже-дублікатів між сплітами.
- Код середовища, дані завдань і команди для відтворення опубліковані в супутньому репозиторії; саму дотреновану модель явно не випущено.
