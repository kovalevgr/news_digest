---
company: OpenAI
date: 2026-12-21
title: "Addendum to GPT-6.3 Astra System Card: GPT-Ada"
url: https://deploymentsafety.openai.com/gpt-ada
found_via: gap-scrape (WebFetch openai.com/news, backfilled — missed by prior runs' fallbacks since Dec 21)
---

OpenAI's Deployment Safety Hub publishes a system-card addendum for GPT-Ada, the model behind the invite-only Voyager preview (announced Dec 21). The model is rated Critical for cybersecurity and High for biological/chemical and AI-self-improvement risk, with reported results including 96.97% on GPQA Diamond, 95.0% arbitrary code execution on a Chrome-renderer exploit test, and 89.4% on UK AISI's vulnerability-discovery suite; it does not meet the Critical threshold for AI self-improvement.

## card

**Що сталося:** OpenAI опублікувала доповнення до системної картки GPT-6.3 Astra для моделі GPT-Ada — тієї, що лежить в основі програми раннього доступу Voyager (анонсованої того ж дня). Модель оцінена як Critical за ризиком кібербезпеки та High за біологічним/хімічним ризиком і ризиком самовдосконалення ШІ.

**Контекст:** Документ супроводжує запуск програми Voyager — обмеженого, запрошувального попереднього доступу для перевірених підприємств і дослідницьких організацій до найпросунутіших можливостей OpenAI.

**Деталі:**
- Опубліковано: 2026-12-21 (OpenAI Deployment Safety Hub)
- Рівні ризику: Critical (кібербезпека), High (біо/хім), High (самовдосконалення ШІ, але нижче порогу Critical)
- GPQA Diamond: 96.97%; SEC-Bench Pro: 91.44%
- Arbitrary code execution на експлойт-тесті Chrome-рендерера: 95.0%
- UK AISI vulnerability discovery suite: 89.4%
- Економія часу тренування на NanoGPT: 94.63%
- Знайдено через gap-scrape (WebFetch), пропущено попередніми щоденними прогонами; підтверджено сьогодні за першоджерелом
