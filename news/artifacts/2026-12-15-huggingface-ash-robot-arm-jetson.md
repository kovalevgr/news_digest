---
company: Hugging Face
title: "Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation"
url: https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm
published: 2026-12-15
collected: 2026-12-16
---

Multiverse Computing's Ash-Droid (1.51B params, ~58% smaller than π0.5) controls a low-cost open-source SO-101 arm from a Jetson Orin Nano Super (8GB), at ~230ms/decision via TensorRT and ~21W power draw. Two tasks (pick-pen-into-mug; hand snack bar to a person) were learned entirely in a custom MuJoCo simulation with a scripted expert plus NVIDIA Cosmos re-rendering — no real-arm teleoperation. On an RTX 5080, median decision time is 78ms vs 131ms for original π0.5 (~1.7x faster), using 3.3GB GPU memory vs 7.6GB.

## card

**Що сталося:** Multiverse Computing показала Ash-Droid (1.51 млрд параметрів, ~58% менша за π0.5) — модель, що керує недорогим open-source маніпулятором SO-101 з Jetson Orin Nano Super (8GB), за ~230 мс на рішення через TensorRT при споживанні ~21 Вт.

**Контекст:** Обидві задачі (взяти ручку й покласти в чашку; передати снек людині) вивчено повністю в кастомній симуляції MuJoCo зі скриптованим експертом і перерендерингом через NVIDIA Cosmos — без жодної реальної телеоперації рукою.

**Деталі:**
- Ash-Droid: 1.51 млрд параметрів, приблизно на 58% менше за оригінальну π0.5.
- На Jetson Orin Nano Super (8GB): ~230 мс/рішення через TensorRT, ~21 Вт споживання.
- На RTX 5080: медіанний час рішення 78 мс проти 131 мс у π0.5 (~1.7x швидше), GPU-пам'ять 3.3GB проти 7.6GB.
- Навчання повністю в симуляції (MuJoCo + скриптований експерт + re-rendering NVIDIA Cosmos), без real-arm teleoperation.
