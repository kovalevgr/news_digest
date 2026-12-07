---
company: cursor
title: "Multiplayer Agents Everywhere you Work"
url: https://cursor.com/changelog/multiplayer-slack
date: 2026-12-07
found_via: TIER-1 rss (cursor.com/changelog/rss.xml)
---

Cursor makes Cloud Agents multiplayer by default across Slack, Microsoft Teams, Linear, GitHub, and Jira: agents run as team-owned service accounts with per-user auth, attribution, and billing, so any teammate can steer a running agent without it carrying the original creator's personal secrets or credentials.

## card

**Що сталося:** Cursor запускає "мультиплеєрних" Cloud Agents за замовчуванням: будь-який член команди може долучитися до вже запущеного агента й скеровувати його в Slack, Microsoft Teams, Linear, GitHub та Jira. Агент викликається згадкою `@Build` у каналі, треді, epic або PR.

**Контекст:** Сторінка зміни також показує баннер, що Cursor тепер називається Grok Build — але сам пост не деталізує ребрендинг, лише описує цю конкретну фічу.

**Деталі:**
- Агенти, запущені на спільних поверхнях (Slack/Teams/Linear/GitHub/Jira), працюють під командним service account, а не під акаунтом створювача — особисті секрети, файли й ресурси створювача до VM агента не підключаються.
- Авторизація дій іде через того тедміта, який зараз скеровує агента; запити на підтвердження приходять йому приватно.
- Pull request-и та коміти підписуються іменем того, хто скеровував агента в цей момент; списання оплати також іде на нього.
- Бачити й скеровувати агента можуть лише члени тієї ж команди Cursor, що мають власний доступ до репозиторію.
- Потрібно увімкнути "Team Followups" у налаштуваннях Cloud Agents (або це робить команд-адмін); мультиплеєрні агенти більше не завантажують особисті секрети/файли/skills — залежні від них воркфлоу потрібно переносити на командний/environment-рівень.
- На персональній самохостованій машині, в персональному environment або в команді, що обмежує Cloud Agent лише індивідуальним доступом, агент працює під особистим акаунтом (fallback).
- Опубліковано 7 грудня 2026 року; ціни, тарифні плани чи дати розгортання в пості не вказані.
