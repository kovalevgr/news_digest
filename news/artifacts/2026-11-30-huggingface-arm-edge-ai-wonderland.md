---
company: huggingface
title: "Edge AI in wonderland"
url: https://huggingface.co/blog/Arm/edge-ai-in-wonderland
date: 2026-11-30
found_via: TIER-1 rss
---

Arm publishes an overview of on-device AI use cases (voice cloning TTS, offline live translation, e-book narration) built on Arm-optimized models from its AI Portal, running on phones and Raspberry Pi with no internet connection required.

## card

**Що сталося:** Arm публікує огляд on-device AI — застосунків, що працюють повністю на пристрої без інтернету — на основі каталогу оптимізованих для Arm моделей (Arm AI Portal). Пост базується на виступі автора на Arm Create в Шеньчжені.

**Контекст:** Пост опубліковано 30 листопада 2026 на блозі Hugging Face від Arm; демонструє конкретні приклади голосових і перекладацьких пайплайнів на реальних пристроях (телефон, Raspberry Pi), а не нову модель.

**Деталі:**
- Qwen3-TTS 0.6B Base (синтез мови, 10 мов) запущено на телефоні vivo X300 з клонованим голосом автора мандаринською; варіант Custom Voice дає ~240 мс латентності на Samsung Galaxy S26 на одному ядрі CPU з прискоренням SME2.
- Phonon-31M (Gradium, 31M параметрів, лише англійська) працює на Raspberry Pi 5 з латентністю ~128 мс, генеруючи мову у 2.5 рази швидше за реальний час.
- Офлайн-переклад у реальному часі ланцюжком з 4 моделей: Silero VAD (детекція мови) → Parakeet TDT 0.6B (розпізнавання, 25 європейських мов) → Hy-MT2 1.8B (переклад, 33 мови, ~600 МБ при 2-бітній квантизації — у 16 разів менше за 32-бітні ваги) → Qwen3-TTS/Phonon-31M (озвучення).
- Стек використовує LiteRT, ExecuTorch, MNN, llama.cpp та Arm KleidiAI; каталог Arm AI Portal і простір на Hugging Face пропонують сотні оптимізованих під Arm моделей (YOLO26n, Depth Anything v3, Nemotron-3 Diarization, FLUX.2 Klein 4B та інші).
- Пост не наводить оцінок якості перекладу після квантизації — лише латентність і розмір.
