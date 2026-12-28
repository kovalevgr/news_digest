---
company: Google DeepMind
date: 2026-12-27
title: "Dedicated cryptanalysis safeguards for Gemini"
url: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
found_via: TIER-1 rss
---

Google DeepMind updates its Generative AI Prohibited Use Policy to explicitly ban using its models to break widely used cryptographic schemes, and adds matching safeguards on the Gemini Carbon and Neon models — alongside existing restrictions on cyberattacks and CBRN misuse. Defensive security work (post-quantum migration, security reviews) and cryptography education/research stay allowed.

## card

**Що сталося:** Google DeepMind оновив свою Generative AI Prohibited Use Policy, явно заборонивши використовувати її моделі для злому поширених криптографічних схем, і додав відповідні запобіжники в моделі Gemini Carbon і Neon — поруч із вже наявними обмеженнями на кібератаки та CBRN-зловживання.

**Контекст:** 2 грудня NSA, CISA та Office of the National Cyber Director випустили спільну рекомендацію щодо прискорення переходу на постквантове шифрування; DeepMind приєднався до семи інших AI-лабораторій та інтернет-компаній, що публічно підтримали цей перехід.

**Деталі:**
- Нові запобіжники блокують запити, здатні зламати поширені криптосхеми, послабити припущення про складність, що лежать в їх основі, або звузити розрив між класами обчислювальної складності у спосіб, що впливає на криптографію
- Дозволено й надалі: перехід на постквантову криптографію, захист ПЗ криптобібліотеками, security review, hardening, захисні операції
- Дозволено й надалі: освітнє/дослідницьке вивчення криптографії та алгоритмів криптоаналізу, генерація й перевірка математичних доведень (приклад у пості — формальна верифікація протоколу Signal за допомогою AlphaProof Code)
- DeepMind очікує, що обмеження торкнуться лише вузького кола дуже специфічних запитів, і визнає ризик хибних відмов — працює над їх зменшенням
- Кількісних показників чи бенчмарків у пості немає
