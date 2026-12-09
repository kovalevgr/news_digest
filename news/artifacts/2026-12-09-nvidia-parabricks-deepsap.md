---
company: NVIDIA
title: "Reduce Reference Bias and Improve Splice Junction Detection with NVIDIA Parabricks and DeepSAP"
url: https://developer.nvidia.com/blog/reduce-reference-bias-and-improve-splice-junction-detection-with-nvidia-parabricks-and-deepsap/
published: 2026-12-08
collected: 2026-12-09
---

NVIDIA ships Parabricks v4.8 (GPU genomics toolkit) plus DeepSAP, a new open-source RNA-seq model co-developed with Genentech for splice-junction/indel detection (F1 0.971 on the Baruzzo benchmark). v4.8 adds GPU-accelerated Minimap2 seeding (1.5x speedup), pangenome aligner Giraffe v1.75.1 with CRAM I/O (1.1–1.4x speedup), BWA-MEM 0.7.17 compatibility, and Rubin/CUDA 13.3.1 support. Both available via NVIDIA NGC.

## card

**Що сталося:** NVIDIA випустила Parabricks v4.8 — GPU-прискорений інструментарій для геноміки — та DeepSAP, нову модель RNA-seq з відкритим кодом, розроблену спільно з Genentech для детекції сплайс-з'єднань.

**Контекст:** DNA-вирівнювання до єдиного лінійного референсного геному спричиняє "reference bias" — варіанти недопредставлених популяцій часто пропускаються; DeepSAP і Giraffe вирішують це для RNA-seq та пангеномного вирівнювання відповідно.

**Деталі:**
- DeepSAP: F1 = 0.971 на симульованому бенчмарку Baruzzo для детекції сплайс-з'єднань; поєднується з вирівнювачами типу STAR.
- Minimap2 у v4.8: сидинг тепер на GPU — 15.6→10.17 хв на 4× RTX PRO 6000 (прискорення 1.5x проти v4.7).
- Giraffe v1.75.1 (пангеномне вирівнювання): додано CRAM I/O; 1.1x швидше для парних прочитань (30.62→27.92 хв), 1.4x — для одиничних (11.3→7.98 хв), на 4× RTX PRO 6000.
- Також: сумісність з BWA-MEM 0.7.17, підтримка Hi-C у fq2bam, підтримка Rubin (CUDA 13.3.1), прискорення DeepVariant/fq2bam_meth.
- Доступність: Parabricks v4.8 та окремий контейнер DeepSAP — через NVIDIA NGC.
