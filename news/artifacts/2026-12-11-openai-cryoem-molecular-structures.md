---
company: OpenAI
title: "Reconstructing molecular structures with AI"
url: https://openai.com/index/reconstructing-molecular-structures-with-ai
published: 2026-12-10
collected: 2026-12-11
---

OpenAI and Ligo Biosciences built CryoAnalysisBench, a 100-task benchmark for AI agents on cryo-EM structure analysis; GPT-6.2 Astra approached or matched expert performance on several specimens without specialized software like RELION or Coot, though mainly on easier complexes.

## card

**Що сталося:** OpenAI і Ligo Biosciences створили CryoAnalysisBench — бенчмарк із 100 завдань для оцінки AI-агентів на аналізі структур методом кріо-електронної мікроскопії (cryo-EM): реконструкція карт густини, побудова атомних моделей, повний workflow від сирих відео до готової моделі, покращення локальної роздільної здатності.

**Контекст:** Модель GPT-6.2 Astra реконструює карти густини із сирих відео мікроскопа і будує атомні моделі з карт та послідовностей білків без спеціалізованого ПЗ (RELION, Coot); написала власне GPU-native ПЗ для корекції руху, класифікації та уточнення.

**Деталі:**
- На стандартних зразках виправлена роздільна здатність напів-карт була в межах 0.1 Å від задепонованої: апоферитин (1.50 Å), β-галактозидаза (1.76 Å), 20S протеасома (2.03 Å).
- На складніших цілях: 3.17 Å для тримера гемаглютиніну грипу (150 кДа), 3.09 Å для нітритредуктази (110 кДа).
- У понад 80% комплексів бекбон моделі близько збігався з задепонованою структурою (Cα lDDT ≥ 0.85), включно з каталітичною головкою АТФ-синтази (360 кДа).
- Без спеціалізованих інструментів Astra витрачала приблизно вдвічі менше часу на реконструкцію карт у середньому; найкращі результати — переважно на простіших комплексах.
