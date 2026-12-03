---
company: mistral
title: "Keyrings and TextOrca: a diversity-preserving, distortion-free watermark and a stronger detector, served under speculative decoding"
url: https://mistral.ai/news/keyrings-textorca-watermark/
date: 2026-12-02
found_via: TIER-1 rss
---

Mistral introduces Keyrings, a distortion-free LLM text watermarking sampler, and TextOrca, its companion detector that computes a closed-form p-value without threshold calibration, compatible with speculative decoding.

## card

**Що сталося:** Mistral представила Keyrings — безспотворювальний (distortion-free) семплер для watermarking тексту LLM, і TextOrca — парний детектор, що обчислює закритоформульне p-value без калібрування порогів.

**Контекст:** Рішення вирішує компроміс між силою watermark, різноманітністю виходу та сумісністю зі speculative decoding, з яким раніші методи погано справлялися.

**Деталі:**
- При цілі хибнопозитивних 0.1%: Keyrings і Keyrings+Copula детектують 91–95% watermarked-відповідей довжиною 256 токенів.
- Без помітної різниці в якості чи на агентних бенчмарках.
- Пропускна здатність — близько 0.82x від стандартного vLLM при максимальній конкурентності.
- Дата релізу/доступності в пості не вказана.
