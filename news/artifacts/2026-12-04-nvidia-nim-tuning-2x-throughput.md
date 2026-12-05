---
company: nvidia
title: "How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models"
url: https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/
date: 2026-12-04
found_via: TIER-1 rss
---

NVIDIA ships performance-tuned NIM microservices for open models: an automated agentic workflow tunes runtime settings (KV cache precision, batching, CUDA graph sizes, speculative decoding) while keeping weights/precision/GPU/context fixed, delivering up to 2x output-token throughput per GPU over default open-source engine settings on Blackwell/Hopper.

## card

**Що сталося:** NVIDIA випустила продуктивно-налаштовані (tuned) NIM-мікросервіси для відкритих моделей. Автоматизований агентний workflow підбирає runtime-параметри (точність KV cache, batching, розміри CUDA graph, speculative decoding), не змінюючи ваги моделі, точність, конфігурацію GPU чи довжину контексту — це дає до 2x приросту throughput (токенів на вихід на GPU) порівняно з дефолтними налаштуваннями тих же моделей на відкритих інференс-рушіях, на GPU Blackwell та Hopper.

**Контекст:** Вимірювання проведено на найвищому рівні конкурентності (concurrency), що утримує середню inter-token latency ≤20 мс і середній time-to-first-token ≤10 с.

**Деталі:**
- 37 моделей, 58 комбінацій модель–GPU; середнє геометричне прискорення — 1.39x.
- Gemma 4 26B A4B IT: 2.01x на H200.
- Llama 3.1 8B Instruct: 1.96x на GB300 NVL72.
- Nemotron 3.5 Lightning 30B: 1.88x на B200.
- GPT-OSS-120B: 1.82x на B200 (з EAGLE3 speculative decoding).
- Деякі малі моделі (напр. Nemotron 3 Nano) вже близькі до межі ефективності за дефолтних налаштувань. Опубліковано 4 грудня 2026.
