---
company: perplexity
title: Perplexity Guardian 1 Decider for cybersecurity
url: https://www.perplexity.ai/hub/blog/perplexity-guardian-1-decider-for-cybersecurity
date: 2026-12-16
backfilled: 2027-01-02
---

Perplexity launches Guardian 1 Decider, a security-decision model that reviews logs and agent sessions and answers yes/no policy questions with a calibrated probability instead of a bare verdict, targeting prompt injection, data exfiltration and phishing.

## card

**Що сталося:** Perplexity випустила Guardian 1 Decider — модель для прийняття рішень із безпеки, яка аналізує логи та сесії агентів і відповідає на питання політики "так/ні" з каліброваною ймовірністю замість простого вердикту; націлена на prompt injection, ексфільтрацію даних і фішинг.

**Контекст:** Модель замінює щільний 27B-бекбон Decider v1.3 на суміш експертів (MoE) на базі Qwen4; розвиває лінійку Decider, яку Perplexity вже використовує для класифікації в Agent API.

**Деталі:**
- Швидкість: у 4.5x швидше за Decider v1.3 на найдовших вхідних даних (256k токенів)
- Контекст: до 262K токенів; може відповідати на кілька питань про один вхід за один прохід (напр. фішинг + prompt injection одночасно)
- Ціна: $0.02 за мільйон вхідних токенів, без плати за вихід і без плати за запит
- Доступ: лише через API (Decisions API, Batch API, OpenRouter) — ваги моделі не випущені
- Обмеження: не підтримує функцію "locate" з Decider v1.3; Perplexity радить фіксувати версію моделі у продакшені, бо ймовірності на виході можуть змінюватися між версіями
