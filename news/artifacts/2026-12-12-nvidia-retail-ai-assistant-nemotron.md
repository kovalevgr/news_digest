---
company: NVIDIA
title: "Serve More Shoppers at Once: Scale Your Retail AI Assistant with NVIDIA Nemotron"
url: https://developer.nvidia.com/blog/serve-more-shoppers-at-once-scale-your-retail-ai-assistant-with-nvidia-nemotron/
published: 2026-12-11
collected: 2026-12-12
---

NVIDIA publishes a technical walkthrough on scaling a retail shopping-assistant agent (built on Nemotron 3.5 + LangChain Deep Agents) for concurrent load, showing prefix caching roughly doubling throughput and halving latency, plus a GPU-sizing method.

## card

**Що сталося:** NVIDIA опублікувала технічний розбір масштабування агента-асистента для роздрібної торгівлі (NVIDIA AI Blueprint, на базі Nemotron 3.5 Super VL + LangChain Deep Agents) під одночасним навантаженням багатьох покупців — метод вимірювання й зниження вартості інференсу та приклад розрахунку кількості GPU.

**Контекст:** Архітектура з 5 компонентів (Nemotron 3.5 Super VL для міркувань/зображень/відео, Nemotron 3.5 Embed для пошуку по каталогу, векторна БД з опційним прискоренням cuVS, NeMo Guardrails, Deep Agents harness); кожен хід покупця — 3 викликів моделі (активація навички, інструменти, перевірка обґрунтованості).

**Деталі:**
- Тест: 25 сценаріїв покупців, 880 викликів моделі, ~9.3M токенів промпту; vLLM 0.32.0 на 4×H100 з Mamba-aware prefix caching.
- При concurrency=64: з увімкненим prefix caching — TTFT p50 602 мс і 5.4 запит/с проти 1168 мс і 3.2 запит/с без кешування; cache hit rate ~60-64%, prefill-обчислення впали ~2.5x.
- Оцінка парку GPU для 100 запитів/с (concurrency=64): 19 чотирьох-GPU серверів (76 GPU) з прогрітим кешем проти 32 серверів (128 GPU) без кешу.
- Автор прямо зазначає: цифри ілюструють метод, а не є бенчмарком; кожна конфігурація прогнана один раз на одній моделі/каталозі/апаратному наборі.
