---
company: Hugging Face
title: "SPECTER3: Embeddings for scientific search and patent retrieval"
url: https://huggingface.co/blog/allenai/specter3
published: 2026-12-08
collected: 2026-12-09
---

Ai2 publishes SPECTER3 on the Hugging Face blog: a family of four embedding models (270M–4B, plus a late-interaction variant) for scientific/patent retrieval reading up to 32K tokens, with the SPECTER-Bench evaluation suite (11 training tasks, 28 dev / 54 test sets). SPECTER3-base scores nDCG@10 0.828 vs. SPECTER2's 0.721; Recall@100 up to 83.8% (large) vs. SPECTER2's 67.1%. Models/data on Hugging Face, eval code on GitHub.

**Cross-system note:** the same release (same canonical story, different URL — `allenai.org/blog/specter3`) was already captured as a radar highlight on 2026-12-08 (`radar/research-institutes.md`). Written here as a normal company item per house convention (same story, different source/URL — kept in both, not treated as a duplicate).

## card

**Що сталося:** Ai2 опублікувала SPECTER3 на блозі Hugging Face — родину з чотирьох моделей ембедингів (270M–4B параметрів, плюс варіант з пізньою взаємодією) для наукового пошуку та патентного пошуку, що читають документи до 32 000 токенів (проти 512 у SPECTER2).

**Контекст:** Це той самий випуск, що вже потрапив до радара 06:00 UTC вчора (2026-12-08) як топ-вибір дня через первинне джерело `allenai.org/blog/specter3`; тут — та сама історія з іншого джерела (блог Hugging Face), без винаходу нових фактів.

**Деталі:**
- SPECTER3-base: nDCG@10 = 0.828 проти 0.721 у SPECTER2 (54 тест-набори SPECTER-Bench).
- Recall@100: до 83.8% (SPECTER3-large) проти 67.1% у SPECTER2.
- SPECTER-Bench: 11 тренувальних задач, 28 dev- та 54 test-наборів, із фільтром хибних негативів на базі ModernBERT.
- Доступність: моделі та набір даних — на Hugging Face, код оцінки — на GitHub, технічний звіт та повні результати — окремо.
