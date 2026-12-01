---
company: huggingface
title: "AutoFA: Towards Targeted AI Improvement"
url: https://huggingface.co/blog/nvidia/autofa
date: 2026-11-30
found_via: TIER-1 rss
---

NVIDIA open-sources AutoFA, a toolkit combining a fixed failure taxonomy with a coding-agent discovery loop to explain why models fail on evals, producing far more precise and reusable failure-mode detectors than a one-pass baseline.

## card

**Що сталося:** NVIDIA публікує AutoFA (github.com/NVIDIA/AutoFA) — відкритий інструмент для пояснення, чому AI-моделі провалюють оцінювання, а не лише скільки балів вони набирають. Підхід поєднує класифікацію за фіксованою таксономією причин провалу (на основі таксономії Scale AI, розширеної NVIDIA) з "знизу-вгору" пошуком нових типів помилок через цикл кодового агента, який реалізує їх як перевикористовувані Python-детектори.

**Контекст:** Пост опубліковано 30 листопада 2026 на блозі Hugging Face від NVIDIA; інструмент застосовано до кількох бенчмарків (CharXiv, BabyVision, ChartQA Pro, DeepSWE) та до власної моделі Nemotron 3.5 Super VL.

**Деталі:**
- На CharXiv 21% провалів пояснюються тим, що модель правильно читає графік, але все одно відповідає, коли відповіді не існує (упередження щодо "має бути відповідь"); на BabyVision — 26%, на ChartQA Pro — 12%.
- У кодових агентів (DeepSWE) найчастіша причина провалу — вигадування правил, яких специфікація не містила: 9 з 35 провалів у GLM-5.3, 10 з 47 у Kimi K3, 10 з 48 у Qwen 3.8.
- На пулі 4110 провалених спроб Nemotron 3.5 Super VL AutoFA знайшов 31 якісний тип помилки проти 1 у базового однопрохідного підходу; відповідність заявленій поведінці (adherence) — 78-90% проти 60-69%.
- Детектори можна повторно запускати на пізніших чекпоінтах моделі; звіти можна хостити командою `autofa serve`, нові типи помилок пропонуються через GitHub issues.
