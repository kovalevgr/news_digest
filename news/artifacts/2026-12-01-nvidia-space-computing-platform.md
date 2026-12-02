---
company: nvidia
title: "NVIDIA Space Computing Platform Expands Computing in Orbit and Accelerates Geospatial Agents"
url: https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/
date: 2026-12-01
found_via: TIER-1 rss
---

NVIDIA introduces NVIDIA Space Computing: Kyber Galaxy, a space-qualified orbital compute system bringing Vera Rubin NVL72-class performance into orbit, and GeoNeMo, an open toolkit for geospatial AI agents; GeoNeMo and its libraries ship now, Kyber Galaxy has no firm availability date.

## card

**Що сталося:** NVIDIA представляє NVIDIA Space Computing — платформу для прискорених обчислень на орбіті з двох частин: Kyber Galaxy (космічна система, що переносить продуктивність рівня Vera Rubin NVL72 на орбіту) та GeoNeMo (відкритий інструментарій для геопросторових AI-агентів, що перетворюють дані супутників на інсайти).

**Контекст:** Пост опубліковано 1 грудня 2026 на технічному блозі NVIDIA; GeoNeMo та пов'язані бібліотеки вже доступні, тоді як Kyber Galaxy описано в майбутньому/цільовому часі без фіксованої дати постачання.

**Деталі:**
- Kyber Galaxy: ціль — до 3.6 ексафлопс NVFP4-інференсу на один супутник (у 900 разів більше за один NVIDIA H100); 72 GPU Rubin + 36 CPU Vera на безкабельній NVLink-мідплейні (NVLink 6, ConnectX-9); ціль — третина маси/об'єму земного Vera Rubin NVL72; охолодження рідинними контурами через радіатори супутника без чилерів/вентиляторів.
- GeoNeMo: три напрямки — прискорені конвеєри (cuGeo для растрових/векторних даних, cuRF для радарних/SAR-даних, Holoscan Radar), агентна робота зі знаннями (cuVS для індексації ембедингів зображень) і розробка сенсор-орієнтованих моделей (toolkit Little Engine).
- Ранні тести: cuGeo на SpatialBench (Q1-12, RTX PRO 6000 Blackwell Server Edition) — до 17x швидше за x86 CPU; cuRF SAR backprojection — до 32x швидше за CPU-конвеєри.
- Partner-приклади: Planet Labs використовує Jetson AGX Orin на супутниках Pelican (напр. виявлення пожеж) і планує Jetson Thor на Owl; на землі застосовує GeoNeMo для прискорення препроцесингу й super-resolution моделі в Planet AI app.
- GeoNeMo, cuGeo та cuRF доступні зараз (туторіал і репозиторії на GitHub); дата постачання Kyber Galaxy не вказана.
