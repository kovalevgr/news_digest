---
company: google-research
title: "Introducing MedGemma 2: Our most capable open model for health AI developers"
url: https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/
date: 2026-12-03
found_via: TIER-1 rss
---

Google Research releases MedGemma 2, built on Gemma 4, in a 26B MoE (4B active) size and an E4B edge size, adding native medical tool calling (SQL/FHIR queries, clinical Python code) and grounded-citation reasoning beyond MedGemma 1/1.5's simple question-answering.

## card

**Що сталося:** Google Research випустила MedGemma 2 — відкриту модель для health AI на базі Gemma 4, у двох розмірах: MoE 26B (4B активних параметрів) та E4B для edge-пристроїв. На відміну від MedGemma 1/1.5 (прості питання-відповіді), нова версія вміє нативно викликати медичні інструменти — генерувати SQL/FHIR-запити для витягування записів пацієнтів і Python-код для клінічних розрахунків, а також обґрунтовувати відповіді цитатами з наданих джерел (гайдлайни, література).

**Контекст:** Попередник MedGemma завантажили понад 10 млн разів, має 1000+ похідних моделей і цитується у 2000+ публікаціях; дослідження MedGemma опубліковане в Nature Medicine.

**Деталі:**
- Приріст точності відносно Gemma 4: MedAgentBench +6% (26B) / +9% (E4B); AgentEHR F1 +31% (26B) / понад 2.5x (E4B); MedCalc-Bench-Verified +10% (26B) / +56% (E4B).
- Пам'ять: 26B MoE ~58GB при 16-bit (потрібен один GPU 80GB+); E4B ~18GB при 16-bit (один GPU 24GB); квантована .litertlm-версія ~4-5GB для мобільних/десктопів.
- Доступна через Hugging Face Transformers, vLLM, Ollama, Unsloth, llama.cpp, MLX; на Google Cloud — через Model Garden. Опубліковано 3 грудня 2026.
