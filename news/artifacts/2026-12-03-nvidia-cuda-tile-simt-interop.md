---
company: nvidia
title: "Combine Tile Code and SIMT Library Calls in One Kernel with NVIDIA CUDA Tile"
url: https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/
date: 2026-12-03
found_via: TIER-1 rss
---

NVIDIA previews Tile/SIMT interoperability in CUDA 13.5, letting a cuTile kernel call supported SIMT library functions (MathDx Tile, NVSHMEM, Warp) directly instead of round-tripping through global memory between separate kernels.

## card

**Що сталося:** NVIDIA анонсувала preview-функціональність у CUDA 13.5, яка дозволяє tile-ядрам (cuTile) напряму викликати SIMT-бібліотечні функції в межах одного kernel — раніше проміжні результати доводилось передавати через глобальну пам'ять між окремими kernel-ами.

**Контекст:** Підтримуються бібліотеки MathDx Tile 0.5.0 (cuFFTDx, cuBLASDx, cuSolverDx, nvCOMPDx), NVSHMEM 3.9.0 та Warp 1.20.0; доступ через Python (`nvmath.tile.fft`, `foreign_call`) або C++ (`--enable-tile --tile-preview simt` у nvcc). Виклик власних `__device__`-функцій запланований на майбутній реліз.

**Деталі:**
- Розподілене 3D FFT на системі VR200 NVL72 (до 64 GPU) показує продуктивність на рівні cuFFTMp.
- Приклад surface reconstruction отримує прискорення 1.5x-2.8x завдяки TF32 Tensor Cores порівняно з FP32.
- Статус: preview, API може змінюватись між релізами. Опубліковано 3 грудня 2026.
