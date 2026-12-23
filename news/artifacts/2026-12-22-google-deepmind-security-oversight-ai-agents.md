---
company: Google DeepMind
title: "Bringing real-time security oversight to AI agents"
url: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents
published: 2026-12-22
collected: 2026-12-23
---

Google DeepMind launches a built-in security oversight agent that screens each action an AI agent takes against prompt-injection and misuse, before execution and across multi-step workflows — now rolling out in Google Antigravity and the Gemini app.

## card

**Що сталося:** Google DeepMind представляє вбудованого агента безпекового нагляду (security oversight agent), який перевіряє кожну дію AI-агента перед виконанням — у межах багатокрокових робочих процесів, а не лише на рівні промптів і виводу. Він поєднує детермінований код, інструменти безпеки та вибіркове AI-міркування, видаючи вердикт Allow/Ask/Deny для кожної дії.

**Контекст:** Це один із шарів багаторівневого захисту Google для агентів (разом із безпекою акаунтів, поведінковим моніторингом, захистом на рівні моделі, пісочницею, DLP та інфраструктурною безпекою); супроводжується технічним white paper про захист від prompt injection.

**Деталі:**
- У 4 рази менше успішних атак порівняно з чисто AI-монітором при прямій атаці зовнішнім open-source фреймворком.
- Майже втричі менше успішних prompt injection у незалежних тестах Gray Swan AI (агент на Gemini 3.8 Flash) порівняно лише з наявними запобіжниками.
- Вдвічі менше успішних атак у тестах на основі власного red-teaming дослідження Google (скоординовані агенти, непрямі prompt injection).
- Близько 99% дій у внутрішніх робочих процесах Google проходять без переривання; захищено вже десятки мільйонів дій внутрішніх розробників.
- Перший розкат: Google Antigravity (режим Auto, для окремих користувачів) та Gemini app (виконання коду); далі — поступове розширення на інші продукти.
