---
company: nvidia
title: "Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization"
url: https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/
date: 2026-12-04
found_via: TIER-1 rss
---

NVIDIA introduces Tensor Flop Utilization (TFU), a fleet-scale proxy for Model FLOPs Utilization computed purely from GPU telemetry (tensor pipe activity × SM-clock ratio) instead of workload-specific FLOPs formulas, letting operators measure utilization across heterogeneous workloads (training, inference, vision, speech, RL) at fleet scale.

## card

**Що сталося:** NVIDIA представила Tensor Flop Utilization (TFU) — метрику-проксі для Model FLOPs Utilization (MFU), що обчислюється виключно з телеметрії GPU (активність tensor pipe, помножена на співвідношення SM-clock до референсного clock), без потреби в FLOPs-формулах для кожного типу навантаження. Це дозволяє вимірювати ефективність використання GPU на масштабі всього флоту для різнорідних навантажень — тренування, інференс, зір, мова, RL.

**Контекст:** Валідація проведена на змішано-точному претренінгу MoE-гібриду Mamba-Transformer на 6144 GPU GB200.

**Деталі:**
- TFU в середньому відхиляється від MFU, що звітують застосунки, не більш ніж на 1 відсоткову пункт, кореляція 0.98 на 174 завданнях.
- На флоті (54.8 млн GPU-годин): тренування LLM в середньому — 17.2% TFU; інші типи завдань — від 5.8% (інференс) до 11.4% (мультимодальне тренування).
- Найкраще налаштовані тренувальні запуски LLM досягають приблизно 30–40% TFU; 787 запусків у вибірці флоту досягли ≥30%, із середнім 32.3%. Опубліковано 4 грудня 2026.
