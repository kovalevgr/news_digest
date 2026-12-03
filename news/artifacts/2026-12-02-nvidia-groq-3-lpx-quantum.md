---
company: nvidia
title: "Run Low-Latency Quantum Workloads on NVIDIA Groq 3 LPX"
url: https://developer.nvidia.com/blog/run-low-latency-quantum-workloads-on-nvidia-groq-3-lpx/
date: 2026-12-02
found_via: TIER-1 rss
---

NVIDIA demonstrates quantum error-correction decoding running on the Groq 3 LPX rack-scale LPU system, reporting microsecond-scale latencies that beat CPU/GPU/FPGA decoders.

## card

**Що сталося:** NVIDIA показала, що детерміністична низьколатентна система NVIDIA Groq 3 LPX (256 LPU у стійці) здатна виконувати декодування квантової корекції помилок — TCBP+UF для surface codes і Correlated X+Z Relay-BP для bivariate-bicycle codes — з точністю на рівні або краще за CPU-, GPU- та FPGA-декодери.

**Контекст:** Це застосування Groq 3 LPX, спроєктованого для детерміністичного низьколатентного AI-інференсу, до окремої задачі — декодування квантових кодів корекції помилок.

**Деталі:**
- Середня latency на чипі: 3.6 мкс для surface code дистанції 13, 2.05 мкс для gross code.
- Це більш ніж у 10 разів швидше за CPU-реалізацію PyMatching.
- Прискорення у 14 разів на ітерацію порівняно з реалізаціями на FPGA.
- Опубліковано 2 грудня 2026.
