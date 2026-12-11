---
company: Hugging Face
title: "QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU"
url: https://huggingface.co/blog/qvac/transcribepsy2
published: 2026-12-10
collected: 2026-12-11
---

Tether AI Research releases TranscribePsy2, second-gen open ASR models (0.6B for 25 European languages, 250M-EU-sub for 8 languages) beating NVIDIA Parakeet-TDT-0.6B-v3 and the first generation on the Open ASR Leaderboard, Apache 2.0, with PyTorch/TensorRT/GGUF builds for phone-to-GPU deployment.

## card

**Що сталося:** Tether AI Research випустила TranscribePsy2 — друге покоління відкритих моделей розпізнавання мови: TranscribePsy2-0.6B (627М параметрів, 25 європейських мов) і TranscribePsy2-250M-EU-sub (254М параметрів, 8 мов з Multilingual LibriSpeech).

**Контекст:** 0.6B-модель транскрибує verbatim за замовчуванням, з опціональним "clean" режимом (видалення повторів і filler words); 250M-модель замінює модель першого покоління TranscribePsy-250M-EU-sub того ж розміру.

**Деталі:**
- За Open ASR Leaderboard (станом на 2 грудня 2026): 0.6B перевершує NVIDIA Parakeet-TDT-0.6B-v3 на всіх 25 тестових наборах — приблизно на 19% менше помилок англійською, на 17% — у мультимовному треку; на Common Voice 25.0 (24 мови) — в середньому на 20% менше помилок.
- 250M-EU-sub перевершує попередника на всіх 25 наборах — на 27% менше помилок англійською, на 25% — мультимовно.
- WER (NeMo, beam 4): 5.46 англ./4.39 мультимовний для 0.6B; 7.26 англ./4.89 мультимовний для 250M.
- Швидкість: з fast-gpu-asr 0.6B працює в 2.5–3.3 рази швидше, ніж у NeMo на тому самому GPU; 250M перевищує 17,000x реального часу англійською на одному H100.
- Ліцензія Apache 2.0; PyTorch (NeMo), приклад TensorRT-збірки та GGUF-збірки (16-бітні до 4-бітних) на Hugging Face (організація qvac); GGUF працюють через qvac-fabric-speech.cpp на телефонах/ноутбуках/робочих станціях. Не підтримує streaming; автори не радять використання у критичних сферах без контролю людини.
