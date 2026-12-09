---
company: NVIDIA
title: "Scale Coding Agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell"
url: https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/
published: 2026-12-08
collected: 2026-12-09
---

NVIDIA details inference optimizations for Amazon's new open-weights model Ergo (1.1T total / 55B active params, MoE with 256 routed + 1 shared expert, up to 1M-token context) on Vera Rubin and Blackwell, done with RadixArk/SGLang. Vera Rubin NVL72 reaches up to 89,500 tok/s per GPU (~6.5M tok/s system-wide) vs. GB300 NVL72's 58,500 tok/s per GPU — up to 10x per-GPU throughput and 6x tokens/dollar at high per-user rates. Weights on Hugging Face; serving via SGLang/vLLM/NIM/Dynamo; also on Amazon Bedrock.

## card

**Що сталося:** NVIDIA описала оптимізацію інференсу для нової відкритої моделі Amazon Ergo (архітектура MoE, 1.1 трлн параметрів загалом / 55 млрд активних, контекст до 1M токенів) на платформах Vera Rubin та Blackwell, у співпраці з RadixArk та командою SGLang.

**Контекст:** Ergo — модель для інженерії програмного забезпечення та довготривалих агентних робочих процесів від Amazon Frontier Model Research; оптимізації включають спекулятивне декодування, комунікацію експертів через NVLink (злитий ядро MegaMoE), кешування довгого контексту та CUDA graphs.

**Деталі:**
- Vera Rubin NVL72: до 89 500 токенів/с на GPU (~6.5 млн токенів/с на всю систему).
- GB300 NVL72: до 58 500 токенів/с на GPU.
- При високій швидкості токенів на користувача Vera Rubin NVL72 дає до 10x пропускної здатності на GPU та 6x токенів на долар (оцінка на основі припущених погодинних витрат на GPU) порівняно з GB300 NVL72.
- Бенчмарки — на базі SGLang та трас SemiAnalysis AgentX coding-agent; демонстрація міграції кодової бази на 8× B200.
- Доступність: ваги — Hugging Face (ліцензія Amazon Ergo Open-Weights License), інференс — SGLang/vLLM (Blackwell)/NIM (експериментально)/NVIDIA Dynamo; постнавчання — NeMo AutoModel, NeMo RL (GRPO, рання версія), RadixArk Miles/SkyRL (LoRA RL); також доступна через Amazon Bedrock.
