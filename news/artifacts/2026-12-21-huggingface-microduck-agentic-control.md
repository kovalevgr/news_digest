---
company: Hugging Face
title: "From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano"
url: https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck
published: 2026-12-21
collected: 2026-12-22
---

NVIDIA demonstrates an agentic pipeline — a small language model for tool selection plus a vision-language model — controlling Pollen Robotics' Microduck robot in Isaac Sim simulation on a Jetson Orin Nano, with a physical-robot follow-up promised.

## card

**Що сталося:** NVIDIA показує агентний конвеєр керування роботом Microduck (Pollen Robotics) у симуляції Isaac Sim, що виконується на Jetson Orin Nano: мовна модель обирає інструмент за текстовим запитом, VLM розпізнає об'єкти з камери.

**Контекст:** Hardware-in-the-loop підхід — розробники тестують агентні застосунки на залізі Jetson у відтворюваному симульованому середовищі перед переходом на фізичного робота; продовження з реальним роботом обіцяне окремим постом.

**Деталі:**
- Isaac Sim 6.2.0 з фізичним рушієм Newton симулює робота, суглоби, контакт стоп, камеру голови та time-of-flight сенсор.
- NVIDIA Nemotron 3.5 Bolt E2B (2GB) — вибір інструменту/розуміння мови; NVIDIA Cosmos 3 Edge — VLM для розпізнавання об'єктів із камери.
- Демо: робот сідає/встає за запитом, сканує кімнату й описує об'єкти (червоний конус, синя куля, зелений куб), підходить до синьої кулі (слідкуючи за нею в кадрі), перевертається.
- Кількісних метрик (латентність, точність виконання) у пості не наведено.
