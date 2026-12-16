---
company: Hugging Face
title: "Building Robust and Domain-Adapted Tabular Foundation Models"
url: https://huggingface.co/blog/ibm-research/rad-tfm
published: 2026-12-15
collected: 2026-12-16
---

IBM Research's RAD-TFM improves tabular foundation models (TabPFN V2, TabICL V2, NVIDIA's Kumo Tabular) by treating the synthetic pretraining distribution as an adversarial optimization problem — searching for synthetic tasks with a large "optimality gap" vs strong baselines while staying close to a reference distribution from real-world dataset meta-features. Results: up to +10.8pp mean normalized ROC-AUC on TabPFN V2 using under 100,000 synthetic datasets (<0.1% of its pretraining data); on TabICL V2, mean normalized AUC rose from 0.837 to 0.868 across 177 datasets; on Kumo, win rate vs TabPFN-3.5 on value-dependent-missingness tasks rose from 12% to 92%. No license/weights/code release stated — only an arXiv paper and a NeurIPS 2026 poster/talk.

## card

**Що сталося:** IBM Research представила RAD-TFM — метод покращення табличних фундаментальних моделей (TabPFN V2, TabICL V2, NVIDIA Kumo Tabular) через трактування синтетичного розподілу претренування як adversarial-задачі оптимізації.

**Контекст:** Метод шукає синтетичні навчальні задачі з великим "optimality gap" відносно сильних базових моделей, лишаючись близько до референсного розподілу, вивченого з мета-ознак реальних датасетів.

**Деталі:**
- До +10.8 відсоткових пунктів середнього нормалізованого ROC-AUC на TabPFN V2, використовуючи менше 100 000 синтетичних датасетів (<0.1% його даних претренування).
- На TabICL V2: середній нормалізований AUC зріс з 0.837 до 0.868 на 177 датасетах.
- На Kumo: відсоток перемог проти TabPFN-3.5 на задачах з value-dependent missingness зріс з 12% до 92%.
- Ліцензія, ваги моделі чи код не вказані — лише arXiv-стаття та постер/доповідь на NeurIPS 2026.
