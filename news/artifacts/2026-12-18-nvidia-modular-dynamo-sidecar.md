---
company: NVIDIA
title: "Run Any Inference Engine in Its Own Container with a More Modular Dynamo"
url: https://developer.nvidia.com/blog/run-any-inference-engine-in-its-own-container-with-a-more-modular-dynamo/
published: 2026-12-18
collected: 2026-12-19
---

NVIDIA ships Dynamo 1.8.0 with a sidecar deployment option: the inference engine (vLLM, SGLang, or TensorRT-LLM) runs unmodified in its own container while a Rust sidecar registers it with Dynamo over a versioned gRPC interface, letting teams reuse existing engine images and upgrade Dynamo/engines independently; on GB200 NVL72 the sidecar delivered 20% more tokens than the in-process backend at high concurrency, at ~2ms extra latency per request.

## card

**Що сталося:** NVIDIA випускає Dynamo 1.8.0 з опцією sidecar-розгортання: інференс-двигун (vLLM, SGLang або TensorRT-LLM) працює незмінним у власному контейнері, а Rust-сайдкар реєструє його в Dynamo через версіонований gRPC-інтерфейс.

**Контекст:** Модульність дозволяє командам використовувати наявні образи двигунів і оновлювати Dynamo та двигуни незалежно один від одного, з окремими логами й health-check для діагностики; Python in-process бекенди залишаються доступними.

**Деталі:**
- На бенчмарку AgentX на GB200 NVL72 sidecar-режим дав на 20% більше токенів, ніж in-process бекенд, при високій конкурентності.
- Додаткова затримка — приблизно 2 мс на запит.
- Доступно вже зараз; є гайди з міграції та розгортання на Kubernetes.
