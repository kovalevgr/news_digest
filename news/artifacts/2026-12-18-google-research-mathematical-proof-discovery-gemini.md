---
company: Google Research
title: "Mathematical proof discovery with Gemini"
url: https://research.google/blog/mathematical-proof-discovery-with-gemini/
published: 2026-12-18
collected: 2026-12-19
---

Google Research's Cogentic multi-agent system, built on Gemini 4 models (Argon/Carbon/Neon), reports new results across number theory, game theory, combinatorics and complexity theory, including the first new exact Cohen–Lenstra case since 1971 and the first proven algorithm matching the LN[1/3] integer-factoring exponent; results are verified by human experts or machine-checked in Lean 4, with papers on arXiv.

## card

**Що сталося:** Google Research представляє нові математичні результати, отримані мультиагентною системою Cogentic на базі моделей Gemini 4 — у теорії чисел, теорії ігор, комбінаториці та теорії складності.

**Контекст:** Результати перевірені людьми-експертами або машинно у Lean 4; статті викладено на arXiv і на сайті проєкту Cogentic; продукту чи публічного доступу до Cogentic немає — лише дослідницькі результати.

**Деталі:**
- Теорія чисел: перший новий точний випадок Cohen–Lenstra з 1971 року (середнє для 5-кручення = 2 точно); факторизація цілих покращена з LN[1/2] до LN[1/3] (перший доведений алгоритм такого степеня, хоч і повільніший на практиці за існуючі); детермінований алгоритм LN[3/4]; межа дискретного логарифму покращена з n^O(log n) до n^o(log n) у полях малої характеристики.
- Теорія ігор: поліноміальний 1/5-наближений рівновага Неша для гри двох гравців (покращення з попередньої межі 1/3); показано, що fictitious play збігається експоненційно повільно.
- Комбінаторика: гіпотеза Ердеша–Гайналя доведена для всіх шляхів і всіх P_k; задача реконструкції ребер Харарі розв'язана для графів із лінійною кількістю ребер (було Ω(n log n)); прогрес у гіпотезі log-rank за межу √r до r^(1/2−ε); покращена вибіркова компресія VC-класів до O(d² log² d).
- Автори команди Cogentic: Yang Cai, Vineet Gupta, Yanchen Jiang, Christopher Liaw, Aranyak Mehta, Grigoris Velegkas, Di Wang; зовнішній співавтор Carlo Pagano; Tung H. Nguyen незалежно довів результат для всіх шляхів.
