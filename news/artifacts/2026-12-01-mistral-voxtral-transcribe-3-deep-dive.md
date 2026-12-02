---
company: mistral
title: "Voxtral Transcribe 3: Under the hood."
url: https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/
date: 2026-12-01
found_via: TIER-1 rss
---

Mistral publishes a technical deep dive on Voxtral Transcribe 3 (offline, Small/Mini sizes) and Voxtral Transcribe Realtime 3 (streaming), reporting state-of-the-art multilingual transcription accuracy and low-latency realtime turn detection.

## card

**Що сталося:** Mistral публікує технічний розбір Voxtral Transcribe 3 — офлайн-моделей розпізнавання мови (Small на базі Mistral Small 4, Mini на базі Ministral 3B) та Voxtral Mini Transcribe Realtime 3 — стрімінгової моделі з каузальним аудіо-енкодером для розпізнавання в реальному часі.

**Контекст:** Пост опубліковано 1 грудня 2026 на сайті Mistral; розширює лінійку Voxtral (мовленнєві моделі) — покриття мов зростає з 9 і 13 у попередніх версіях до 53 мов.

**Деталі:**
- FLEURS (53 мови, примусова мова): Small — середній WER 4.0%, Mini — 4.5%, проти 14.9% у Whisper large-v3; Small на рівні Microsoft AI Transcribe 2 й випереджає GPT Transcribe, Scribe v2, Gemini 3.5 Transcribe.
- Діаризація (cpWER на 5 бенчмарках): Small показує рекордно низький 6.6% на Switchboard і найкращий результат на AISHELL-4.
- Контекстне зміщення (Earnings-22, 10-хвилинні сегменти): повнота розпізнавання ключових фраз зростає з 81.4% до 94.6% при наданні контексту.
- Realtime (FLEURS, 35 мов): за затримки 480 мс модель випереджає GPT Live і Scribe v2 Realtime; налаштовуваний діапазон затримки 80–1200 мс (опція 2400 мс); виявлення кінця репліки дає нижчий рівень хибних обривань, ніж LiveKit Turn Detector v1, на затримках до 1 секунди.
- Доступні через API та консоль Mistral Studio; Mini коштує $0.003/хвилину, обробляє аудіо до 60 хвилин; realtime-модель працює у складі Voice Agents SDK разом із Mistral Small 4 і Voxtral TTS 3. Чи відкриті ваги моделей — у пості не вказано.
