---
company: Hugging Face
title: "Granite Switch 4.1.2: Augmenting Frontier Models with Granite Switch"
url: https://huggingface.co/blog/ibm-granite/granite-switch-4-1-2
published: 2026-12-17
collected: 2026-12-18
---

IBM releases Granite Switch 4.1.2, improving the Decision adapter (adapters add capability without retraining the base model) and shipping agent-helper functions (query clarification, answerability checks, hallucination detection, citation generation) as an MCP server usable by any tool-calling model.

## card

**Що сталося:** IBM випускає Granite Switch 4.1.2 — оновлення модульних Granite Switch моделей, що додають можливості через адаптери без перенавчання базової моделі; реліз покращує адаптер Decision і виносить допоміжні агентні функції (уточнення запиту, перевірка відповідності, виявлення галюцинацій, генерація цитат) як MCP-сервер.

**Контекст:** Продовження серії Granite Switch; MCP-сервер робить ці функції доступними для будь-якої tool-calling моделі, не лише IBM Granite.

**Деталі:**
- Перенавчений адаптер Decision підняв Jev Decision Index з 53.8 до 67.6 (30B LoRA) і з 48.2 до 64.4 (8B LoRA).
- У тестах AskIBM 3-адаптерна 8B модель завершує хід за медіанні 3.65с проти 8.5с при поточному маршрутизуючому виклику Claude.
- Та сама 8B модель збіглась з рішенням Claude (відповісти самому чи маршрутизувати) у 85% випадків.
