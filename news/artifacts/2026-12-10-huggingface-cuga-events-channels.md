---
company: Hugging Face
title: "Agents That Wake Up: How CUGA Listens, Acts and Reports Back"
url: https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up
published: 2026-12-09
collected: 2026-12-10
---

IBM Research adds Events and Channels to its open-source CUGA agent (`pip install cuga`): agents can now start on a schedule, a webhook, or a polling check, then report results into chat apps such as Discord, Slack, and Telegram. Demonstrated with a GitHub Watcher that monitors the cuga-agent repositories and posts daily reports using gpt-oss-120b on watsonx.ai.

## card

**Що сталося:** IBM Research додала до свого відкритого агента CUGA (`pip install cuga`) функції Events і Channels: тепер агенти можуть запускатися за розкладом, через webhook або через періодичний опитувальний чек, а результати — надсилати у чат-застосунки (Discord, Slack, Telegram).

**Контекст:** Це продовження серії публікацій IBM Research про CUGA (раніше — покращення VAKRA-метрик, голосовий агент для індійських мов); цей випуск додає "проактивний" шар запуску й доставки замість суто реактивного виклику агента.

**Деталі:**
- Демо: GitHub Watcher, що стежить за репозиторіями cuga-agent і щодня публікує звіт.
- Використана модель у демо: gpt-oss-120b через watsonx.ai.
- Встановлення: `pip install cuga`, CUGA — open source.
- У пості є розділ "fully proactive agents" як напрямок майбутньої роботи (ще не реалізовано).
