---
company: OpenAI
title: "Dynamic Weird Machine Programming"
url: https://openai.com/index/dynamic-weird-machine-programming
published: 2026-12-15
collected: 2026-12-16
---

OpenAI (Dave Aitel) describes "dynamic weird machine programming": GPT-6 Cyber adjusts an exploit's payload and technique live against a target, reading heap memory to adapt on the fly. Tested on an NGINX HTTP/2 vulnerability (CVE-2026-123007, found by Ikotas Labs using Codex) — the model-guided exploit succeeded in every trial on a loaded Rocky Linux server with no prior OS knowledge, where a hardcoded exploit failed every time; F5 fixed it in NGINX Open Source 1.31.9/1.30.7.

## card

**Що сталося:** OpenAI описує «dynamic weird machine programming» — техніку, за якої GPT-6 Cyber на льоту підлаштовує payload і метод експлойту під живу ціль, читаючи вміст heap-пам'яті. На тесті з вразливістю NGINX HTTP/2 (CVE-2026-123007, знайдена Ikotas Labs за допомогою Codex) модель-кероване вторгнення спрацювало в кожній спробі на завантаженому сервері Rocky Linux без попереднього знання ОС, тоді як жорстко закодований експлойт не спрацював жодного разу.

**Контекст:** Робота спирається на класичні дослідження з exploit-розробки — перетворення багів на примітиви (gera, 2002), heap exploitation (jp, 2003) та дослідження «weird machines» (2011). NGINX вже виправлено розробником F5 у версіях Open Source 1.31.9 та 1.30.7.

**Деталі:**
- Модель-кероване вторгнення досягало виконання коду в кожному спостереженому прогоні на навантаженому Rocky Linux-сервері.
- Жорстко закодований експлойт зупинявся в кожному прогоні на тій же цілі.
- Зафіксовано розкриття інформації та виконання коду на машинах як з AVX-512, так і без нього.
- Вразливість NGINX HTTP/2 виправлена в Open Source 1.31.9 та 1.30.7.
