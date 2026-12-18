---
company: NVIDIA
title: "Flexible Floating Point Precision and Analysis in CCCL"
url: https://developer.nvidia.com/blog/flexible-floating-point-precision-and-analysis-in-cccl/
published: 2026-12-17
collected: 2026-12-18
---

NVIDIA adds header-only float-float/double-double arithmetic types, integer-based FP64 emulation, and precision-analysis tools (`cuda::fp_custom`, `cuda::fpmp2_stat`) to the CUDA Core Compute Libraries (CCCL), letting developers trade off numerical accuracy and performance beyond native float/double.

## card

**Що сталося:** NVIDIA додає до CUDA Core Compute Libraries (CCCL) нові header-only типи для арифметики float-float та double-double, емуляцію FP64 на цілих числах, а також інструменти аналізу точності (`cuda::fp_custom`, `cuda::fpmp2_stat`).

**Контекст:** Відповідь на випадки, коли нативний `float` недостатньо точний, а нативний `double` обмежує апаратну продуктивність (наприклад, на деяких GPU без повної double-підтримки); частина CCCL.

**Деталі:**
- Нові типи дозволяють вибирати проміжну точність між float і double без переходу на нативний double.
- Інструменти аналізу точності допомагають кількісно порівняти похибку й швидкість різних варіантів прямо в коді.
- Пост містить порівняння точності/діапазону типів і приклад коду float-float проти нативного double.
- Документація та приклади коду для початку роботи додані разом з релізом.
