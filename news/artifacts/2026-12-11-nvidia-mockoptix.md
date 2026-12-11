---
company: NVIDIA
title: "Develop NVIDIA OptiX Applications Faster with MockOptix"
url: https://developer.nvidia.com/blog/develop-nvidia-optix-applications-faster-with-mockoptix/
published: 2026-12-10
collected: 2026-12-11
---

NVIDIA ships MockOptix, a Google Mock-based testing framework in the OptiX Toolkit that intercepts OptiX API calls so host code can be unit-tested without running work on the GPU, catching agent-made refactor regressions and untested failure paths earlier.

## card

**Що сталося:** NVIDIA випустила MockOptix — фреймворк для тестування на базі Google Mock у складі OptiX Toolkit, який перехоплює викликиAPI OptiX, дозволяючи юніт-тестувати host-код без запуску роботи на GPU.

**Контекст:** AI coding-агенти можуть змінити виклик OptiX API або вміст складної структури — і це може залишитися непоміченим до запуску GPU-роботи; реальні збої OptiX також важко відтворити, тож шляхи обробки помилок часто лишаються непротестованими.

**Деталі:**
- Методи прибирають префікс `optix` (наприклад, `optixModuleCreate` → `MockOptix::moduleCreate`).
- Підтримує named matchers для складних структур (geometry/instance acceleration structures), приховуючи роботу з вказівниками та копіюванням пам'яті GPU.
- Три описані workflow: characterization tests (фіксація поточної поведінки перед рефакторингом агентом), test-driven development (строгі очікування в red/green/refactor циклах), error injection (примусове викликання помилки на кожному OptiX-виклику по черзі).
- Не замінює GPU-інтеграційні тести; пост не містить кількісних результатів/бенчмарків.
