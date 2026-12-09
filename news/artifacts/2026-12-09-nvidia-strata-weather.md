---
company: NVIDIA
title: "Run Global Kilometer-Scale Weather Simulations with 50x More Energy Efficiency"
url: https://developer.nvidia.com/blog/run-global-kilometer-scale-weather-simulations-with-50x-more-energy-efficiency/
published: 2026-12-08
collected: 2026-12-09
---

NVIDIA Research, with three US national labs, releases STRATA: an autoregressive AI emulator for global storm-resolving atmospheric dynamics on a 4.9 km grid (~25M columns, 10-minute steps), claiming >50x the energy efficiency of the physics-based SCREAM model on H100 GPUs, with 98.4% strong-scaling efficiency from 8 to 512 GPUs. Paper slated for NeurIPS 2026; code/weights/datasets on GitHub and Hugging Face.

## card

**Що сталося:** NVIDIA Research разом з трьома національними лабораторіями США (Lawrence Berkeley, Pacific Northwest, Lawrence Livermore) випустили STRATA — авторегресійний AI-емулятор глобальної атмосферної динаміки з роздільною здатністю 4.9 км (~25 млн колонок), крок — 10 хвилин.

**Контекст:** STRATA навчена на 17 днях виходу фізичної моделі SCREAM (з 28 днів даних трьох сезонних симуляцій) і позиціюється як енергоефективна альтернатива для стабільних 24-годинних глобальних прогонів, що зберігають кілометрові структури (тропічні циклони, фронти, орографічні дощі).

**Деталі:**
- Заявлена ефективність: понад 50x за енергоефективністю порівняно з SCREAM на Frontier (460 симульованих днів/день, 0.78 симульованих днів/МВт·г у SCREAM vs. 741 симульованих днів/день, 47.3 симульованих днів/МВт·г у STRATA на 512× H100).
- Масштабування від 8 до 512 GPU — 98.4% ефективності "strong scaling".
- Демонстрація: симуляція урагану Iota за 48 годин у регіональному вікні ~2500 км.
- Обмеження (за даними самого посту): дрейф великомасштабних структур (струменеві течії, фронти, траєкторії штормів) за добові прогони; успадковує упередження SCREAM; не перевірена як прогностична модель.
- Доступність: код — GitHub (NVlabs/STRATA), ваги — Hugging Face (nvidia/strata), набори даних STRATA-SCREAM-*, стаття — arXiv 2606.31248, публікація заявлена на NeurIPS 2026.
