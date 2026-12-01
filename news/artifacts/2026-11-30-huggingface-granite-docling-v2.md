---
company: huggingface
title: "Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion"
url: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
date: 2026-11-30
found_via: TIER-1 rss
---

IBM's Docling team releases Granite Docling V2 (2B and 500M compact vision-language models, plus Flash variants) for single-step document-to-structured-data conversion, succeeding SmolDocling/Granite Docling 258M. The 2B model's trending card was already radar-tracked under community (huggingface.co/ibm-granite/granite-docling-v2-2b, different URL/content — model card vs. this full announcement).

## card

**Що сталося:** Команда Docling від IBM випускає Granite Docling V2 — два компактні open-weight vision-language моделі (2B і 500M параметрів, плюс швидші варіанти Flash) для перетворення сторінки документа у структурований формат за один прохід; наступники SmolDocling та Granite Docling 258M.

**Контекст:** Пост опубліковано 30 листопада 2026 на блозі Hugging Face від IBM; модель 2B вже з'явилася в радарі як trending-картка на Hugging Face (`ibm-granite/granite-docling-v2-2b`) без деталей — цей пост дає повний офіційний анонс.

**Деталі:**
- Granite Docling V2 2B — найточніша модель, найкращі результати на 10 бенчмарках конвертації документів, працює зі щільним текстом, дрібним шрифтом, складними таблицями й формулами.
- Granite Docling V2 500M — майже така ж точність, але швидша (18.49 сторінки/с на одному GPU); застосовує глибший аналіз лише до сторінок, що цього потребують.
- Обидві моделі видають відкритий формат DocLang (зберігає типи елементів, позиції на сторінці, порядок читання), який Docling конвертує в Markdown, HTML або JSON.
- Ліцензія — Apache 2.0; підтримка Hugging Face Transformers, vLLM, MLX-VLM (Apple silicon) та Docling; доступні playground-простір, бенчмарк-експлорер і технічний звіт.
