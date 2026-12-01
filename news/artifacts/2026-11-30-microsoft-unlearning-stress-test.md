---
company: microsoft
title: "Forgotten, or just hidden? Stress testing how AI models unlearn"
url: https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/
date: 2026-11-30
found_via: TIER-1 rss
---

Microsoft Research and UMass Amherst's paper "Can LLMs Truly Forget?" finds that standard unlearning benchmarks overstate how well "forgotten" information is actually protected from adversarial extraction.

## card

**Що сталося:** Microsoft Research та UMass Amherst публікують дослідження "Can LLMs Truly Forget?", яке перевіряє, чи дійсно AI-моделі "забувають" цільову інформацію після unlearning, чи вона просто прихована від стандартних тестів. На бенчмарку TOFU (200 вигаданих авторів) навчили Llama-3.2-3B-Instruct, потім застосували шість методів unlearning (2 prompt-based, 4 зі зміною ваг) для "забування" 2, 10 або 20 авторів, і атакували результат адверсаріальними промптами.

**Контекст:** Пост опубліковано 30 листопада 2026 на блозі Microsoft Research; стандартні метрики unlearning (Forget Quality) показували високі результати (0.919-0.999) для методів зі зміною ваг — дослідження перевіряє, чи це відображає реальну стійкість до відновлення інформації.

**Деталі:**
- Adversarial Success Rate (ASR) для чотирьох методів зі зміною ваг — 72.8-84.3%, проти 87.5% у немодифікованої базової моделі: найкращий метод знизив "витік" лише на 3.2-14.7 п.п.
- Prompt-injection атаки найефективніші (~86.6% успіху в середньому); multiple-choice — найменш ефективні (45-70%); completion-атаки проти методу RMU досягли 95%.
- Питання іншими мовами (7 мов) "витікали" значно рідше — 2.95% відповідей (33 з 1116), найбільше німецькою (10%), жодного витоку арабською, хінді чи японською.
- Висновок авторів: "високий бал забування сам по собі не доводить, що цільова інформація стійка до відновлення."
