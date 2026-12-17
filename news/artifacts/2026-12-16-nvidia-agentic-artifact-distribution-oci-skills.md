---
company: NVIDIA
title: "Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills"
url: https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/
published: 2026-12-16
collected: 2026-12-17
---

NVIDIA now publishes signed, evaluated agent skills and plugins on GitHub plus signed OCI packages on the NGC Catalog, and open-sourced a draft Agent Package Specification for other registries/agent harnesses; includes a walkthrough that retrieves, verifies, and installs a cuOpt skill.

## card

**Що сталося:** NVIDIA почала публікувати підписані, оцінені агентні skills і плагіни на GitHub та підписані OCI-пакети в NGC Catalog, а також відкрила драфт специфікації Agent Package Specification для інших реєстрів і агентних фреймворків.

**Контекст:** Відповідь на проблему безпечного дистрибуції артефактів для AI-агентів; включає практичний walkthrough отримання, верифікації та встановлення skill для cuOpt.

**Деталі:**
- Верифіковані плагіни: NVIDIA DOCA (nvidia-doca) та FLARE (nvidia-nvflare) — підписані пакети з карткою плагіна та підписаним звітом про продуктивність.
- Skills тестуються на якість, безпеку й продуктивність відкритим SkillEvaluator перед підписанням.
- OCI-дистрибуція: підписані skills пакуються як версійні OCI-артефакти в NGC Catalog для схвалення релізів і дзеркалювання у внутрішні реєстри підприємств.
- Walkthrough: cuOpt Numerical Optimization API skill 26.10.00 із cuOpt solver 26.10.1; доступно без логіну.
- Перевірка перед встановленням: digest маніфесту, підпис OCI-пакета (Cosign), підпис вбудованого skill проти кореневого сертифіката NVIDIA Agent.
- Партнерства з Red Hat та JFrog — у розробці (work in progress), ще не випущені.
