---
company: NVIDIA
title: "What's New for Game Developers: DirectX Shader Model 6.10 and RTX Mega Geometry"
url: https://developer.nvidia.com/blog/whats-new-for-game-developers-directx-shader-model-6-10-and-rtx-mega-geometry/
published: 2026-12-15
collected: 2026-12-16
---

NVIDIA roundup for game developers: DirectX Agility SDK 1.621 takes DirectX Linear Algebra out of preview in Shader Model 6.10 (merging Cooperative Vectors and WaveMMA, lets developers train/evaluate neural networks inside HLSL shaders on RTX GPUs), NVIDIA's RTX Neural Shading SDK and RTX Neural Texture Compression SDK adopt it, WaveWorks 2.2 goes open source (MIT license, CPU backend, D3D12/Vulkan samples), and RTX Mega Geometry lets ray tracing in *Gears of War: E-Day* use full-resolution Nanite meshes instead of simplified fallbacks.

## card

**Що сталося:** NVIDIA публікує технічний огляд оновлень для гейм-розробників: DirectX Agility SDK 1.621 виводить DirectX Linear Algebra з preview в Shader Model 6.10 (дозволяє тренувати/оцінювати нейромережі прямо в HLSL-шейдерах на RTX GPU), WaveWorks 2.2 стає open source під ліцензією MIT, а RTX Mega Geometry в *Gears of War: E-Day* дозволяє трасуванню променів використовувати повнороздільні Nanite-меші замість спрощених fallback-версій.

**Контекст:** Огляд об'єднує декілька окремих технічних оновлень (не єдиний анонс продукту) — ціль: технічні матеріали для розробників ігор про роботу з neural rendering та детальними оточеннями.

**Деталі:**
- DirectX Linear Algebra (злиття Cooperative Vectors і WaveMMA) вийшла з preview у Shader Model 6.10 через Agility SDK 1.621.
- RTX Neural Shading SDK використовує це API для тренування малих мереж, що відтворюють матеріальні шейдери й текстури.
- RTX Neural Texture Compression SDK отримав платформонезалежний LinAlg-шлях (раніше був лише CUDA).
- WaveWorks 2.2 — тепер open source (MIT), з CPU-бекендом для вітрових хвиль, readback водної поверхні для buoyancy/геймплею, семплами D3D12 та Vulkan.
- RTX Mega Geometry в *Gears of War: E-Day* дозволяє трасуванню променів працювати з повнороздільними Nanite-мешами, які бачить гравець.
- Спробувати LinAlg можна на будь-якому RTX GPU з dev-драйвером (потрібен акаунт NVIDIA Developer Program); Nsight Graphics підтримує capture/replay для LinAlg.
