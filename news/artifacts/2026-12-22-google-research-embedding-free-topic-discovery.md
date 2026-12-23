---
company: Google Research
title: "Embedding-free topic discovery in Google Shopping"
url: https://research.google/blog/embedding-free-topic-discovery-in-google-shopping
published: 2026-12-22
collected: 2026-12-23
---

Google Research introduces CLIOPE, an LLM-driven topic-discovery framework that skips vector embeddings entirely and builds differentially-private taxonomies from discrete text, now powering the "AI insights" shopper-intent feature in Google Merchant Center.

## card

**Що сталося:** Google Research представляє CLIOPE — фреймворк для автоматичного виявлення тем, який працює повністю в дискретному тексті через LLM, без векторних ембеддингів і геометричної кластеризації, і має вбудовані гарантії диференційної приватності (DP). Google Shopping вже використовує його для приватних інсайтів про наміри покупців у функції "AI insights" в Google Merchant Center.

**Контекст:** Стандартний підхід (ембеддинги + k-means/GMM/HDBSCAN + підпис центроїдів) втрачає нюанси, погано вловлює нові тренди і руйнується під DP-шумом ("utility cliff"). CLIOPE розвиває попередню роботу авторів (Urania) та ідеї TopicGPT, замінюючи кластеризацію трьома LLM-операціями: абстракція, синтез таксономії, призначення категорій.

**Деталі:**
- Приватність забезпечується на етапі відбору ключових слів (дискретний Gaussian-шум + поріг відсікання); подальша класифікація мільйонів запитів за готовою таксономією не витрачає додатковий бюджет приватності (post-processing).
- Для масштабування на сотні мільйонів запитів використовуються легкі дистильовані класифікатори замість прямого виклику LLM на кожному запиті.
- Якість вимірюється через SMAPE на агрегованих розподілах тем — бізнесу потрібні макротренди, а не мітки окремих запитів.
- Масштаб розгортання: понад мільярд пошукових запитів Google Shopping на день, покриття 100+ категорій товарів.
- Пост не містить конкретних чисел SMAPE/точності чи прямого порівняння з ембеддинг-базлайнами — емпіричні деталі обіцяні у пов'язаних статтях (arXiv 2610.28797, arXiv 2506.04681).
