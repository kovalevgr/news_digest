---
company: Hugging Face
title: "Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters"
url: https://huggingface.co/blog/LiquidAI/lfm3-dflash2
published: 2026-12-21
collected: 2026-12-22
---

Liquid AI releases DFlash2 speculative-decoding drafter models for its 4-bit LFM3-1.7B and LFM3-VL-2B models, claiming up to 4.5x faster generation on phones and 3.4x on laptops with output matching the full target model.

## card

**Що сталося:** Liquid AI випускає драфтер-моделі DFlash2 для спекулятивного декодування 4-бітних LFM3-1.7B та LFM3-VL-2B — пришвидшують генерацію на ноутбуках і телефонах без втрати якості виходу (вихід ідентичний цільовій моделі).

**Контекст:** Розвиток методу DFlash (блочне драфтування) та DFlash2 (кілька кандидатів-дерев на позицію); для менш потужних чипів (напр. Apple M4) Liquid AI пропонує альтернативні драфтери DSpark.

**Деталі:**
- Apple M5 Max: LFM3-1.7B — 1353 токени/с проти 400 без драфтера (3.4x); LFM3-VL-2B — 1283 проти 426 (3.0x).
- Samsung Galaxy S26 Ultra: LFM3-1.7B — 178 токенів/с проти 40 (4.5x); LFM3-VL-2B — 195 проти 51 (3.8x); весь forward pass — на NPU.
- Драфтер має 338.8M параметрів і драфтує 15 токенів за прохід; тренування на роллаутах BF16-моделей, чекпоінти відбирались за acceptance rate саме на 4-бітних моделях.
- Для Apple-кремнію потрібен чип M5/A19 чи новіший (рушій lfm3-metal); бенчмарки — batch size 1, тестові набори SpecForge (текст) і MMSpec (vision).
