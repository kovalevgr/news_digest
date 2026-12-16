---
company: Hugging Face
title: "NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs"
url: https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model
published: 2026-12-15
collected: 2026-12-16
---

NVIDIA (with two Stanford InfoLab researchers, work named for Kumo Labs) releases the Kumo-Labs Tabular Language Predictor (TLP), a multimodal LLM combining a tabular foundation model encoder with text describing columns/task, compressing any table into a fixed few tokens via a small trained projector. Trained on 1M+ synthetic examples only. Across 31 benchmark datasets at small context sizes it improves binary-classification AUROC by up to 22% over the tabular foundation model and 12% over the plain LLM, running up to 15x faster than the LLM at the largest context where the LLM still works. Classification only, up to 10 classes, requires text column descriptions; weights on Hugging Face, code on GitHub under OpenMDW-1.1 (permits commercial use), though described as a research model.

## card

**Що сталося:** NVIDIA (спільно з дослідниками Stanford InfoLab) випустила Kumo-Labs Tabular Language Predictor (TLP) — мультимодальну LLM, що поєднує кодувальник табличної фундаментальної моделі з текстовим описом колонок і задачі, стискаючи будь-яку таблицю в фіксовану кількість токенів через маленький навчений проєктор.

**Контекст:** Модель натренована виключно на синтетичних даних (1 млн+ прикладів) — без реальних табличних даних у пре-тренуванні; вирішує задачу класифікації (до 10 класів), вимагає текстових описів колонок.

**Деталі:**
- На 31 бенчмарк-датасеті при малих розмірах контексту покращує AUROC бінарної класифікації на до 22% порівняно з табличною фундаментальною моделлю та на 12% порівняно зі звичайною LLM.
- Працює до 15x швидше за LLM при найбільшому розмірі контексту, де LLM ще справляється.
- Натренована на 1 млн+ синтетичних прикладів, описана як "pre-trained on synthetic data only".
- Ваги — на Hugging Face, код — на GitHub під ліцензією OpenMDW-1.1 (дозволяє комерційне використання), хоча стаття називає модель дослідницькою.
