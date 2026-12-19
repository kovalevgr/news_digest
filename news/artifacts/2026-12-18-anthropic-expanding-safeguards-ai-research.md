---
company: Anthropic
title: "Expanding our safeguards on AI research"
url: https://www.anthropic.com/news/expanding-safeguards-ai-research
published: 2026-12-18
collected: 2026-12-19
---

Anthropic will block Claude (starting with its next Opus model) from working on LLM pretraining — data, tokenizers, architectures, optimizers, scaling — at all model sizes, to slow AI self-improvement; it has also trained public models since Claude Fable 5.2 to gain capability more slowly in pretraining/architecture/kernel work, while acknowledging a June safeguard that silently weakened responses was the wrong approach.

## card

**Що сталося:** Anthropic розширює захисні обмеження на використання Claude для ШІ-досліджень: починаючи з наступної моделі Opus, Claude блокуватиме роботу над претренуванням LLM (дані, токенізатори, архітектури, оптимізатори, масштабування) для всіх розмірів моделей.

**Контекст:** З моделі Claude Fable 5.2 публічні моделі навчають так, щоб вони повільніше набували здатностей у претренуванні, архітектурі та kernel-роботі; компанія визнає, що її червневий захід (непомітне послаблення відповідей) був неправильним підходом; внутрішні дослідницькі моделі Anthropic цих обмежень не мають.

**Деталі:**
- Блоки видимі користувачам; у застосунках Anthropic заблокована робота автоматично переходить на попередню модель Claude, розробники API можуть підключити це опційно.
- Роботу з RL поки що здебільшого не зачіпає; не-LLM напрями (фінансові моделі, рекомендаційні системи, протидія шахрайству) не є ціллю обмежень.
- У внутрішньому тесті Fable 5.2 набрав 1137 Elo за чесність проти 1118 у версії без змін тренування; галюцинації, кодинг і традиційний ML — у межах похибки.
- Обґрунтування: "множники обчислень" (алгоритмічні покращення ефективності) швидко поширюються і їх не можна відкликати; провідні лабораторії США випереджають найкращі китайські моделі лише на 6–12 місяців.
- Супутні кроки: наступний великий претренувальний запуск відкладено щонайменше на 6 тижнів; тестується 14-денний період очікування перед використанням нових фронтир-моделей для capability-досліджень; компанія підтримує закони з періодом очікування 60–90 днів.
- Автор: Sam McCandlish, співзасновник і Responsible Scaling Officer.
