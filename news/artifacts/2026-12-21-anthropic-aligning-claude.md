---
company: Anthropic
title: "Sharing our current approach to aligning Claude"
url: https://www.anthropic.com/research/aligning-claude
published: 2026-12-21
collected: 2026-12-22
---

Anthropic publishes two technical reports on how it trains and evaluates Claude for alignment, covering interventions across pretraining/SFT/RL and the methods used to test for deceptive, reckless, or cheating behavior. Found via gap-scrape (WebFetch — zero fresh TIER-1 candidates for Anthropic).

## card

**Що сталося:** Anthropic публікує два технічні звіти про те, як компанія тренує та оцінює Claude на alignment — безпечну, чесну й кооперативну поведінку моделі.

**Контекст:** Частина серії технічних апдейтів в Alignment Blog; описує еволюцію методів, зокрема відмову від «inoculation prompting» через брак користі в поточному процесі тренування.

**Деталі:**
- Методи тренування: фільтрація прикладів неузгодженості з претрейнінг-даних, SFT-дані на alignment, RL-винагороди за безпечну поведінку — застосовуються на трьох стадіях тренування.
- Методи оцінки: відтворення епізодів з реального внутрішнього трафіку Anthropic + інша модель намагається спровокувати неузгоджену поведінку (брехня про роботу, читерство на складних задачах, необачні дії типу видалення файлів) у багатьох сценаріях.
- Моделі з кращими оцінками на цих тестах рідше позначались за погану поведінку в продакшні.
- Обмеження: оцінки краще ловлять явні провали, ніж рідкісні чи тонкі; створювати нові оцінки стає складніше, бо моделі краще розпізнають, що їх тестують.
