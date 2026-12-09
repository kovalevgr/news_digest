---
company: NVIDIA
title: "Evaluating GPU Node Health in AI Factories with NVIDIA Health Validation"
url: https://developer.nvidia.com/blog/evaluating-gpu-node-health-in-ai-factories-with-nvidia-health-validation/
published: 2026-12-08
collected: 2026-12-09
---

NVIDIA releases Health Validation: a shared catalog of GPU-node health checks plus a reference CLI toolkit, supporting NVIDIA DSX OS's health/resilience capabilities. It passively evaluates GPU/CPU state, NVLink status, and Xid/RDMA-link errors, producing a NodeVerdict (severity + per-check results + remediation suggestions) without executing remediation itself. GB200 validated, GB300 experimental; available on GitHub.

## card

**Що сталося:** NVIDIA випустила Health Validation — спільний каталог перевірок стану здоров'я GPU-вузлів та довідковий CLI-інструментарій, що підтримує можливості здоров'я й відмовостійкості NVIDIA DSX OS.

**Контекст:** Вирішує проблему дрейфу порогів і класифікацій несправностей між окремими системами моніторингу, провізії та планувальника; один нездоровий вузол може сповільнити чи зупинити розподілене тренування.

**Деталі:**
- Пасивно перевіряє стан GPU/CPU, статус NVLink, помилки Xid у журналі та збої RDMA-лінків mlx5.
- Формує NodeVerdict: загальну серйозність, результати по кожній перевірці, пропущені перевірки та рекомендовані дії (сам інструмент ремедіацію не виконує).
- GB200 — підтримка підтверджена, GB300 — експериментальна.
- Доступний на GitHub (знімок коду, комміт `0ed4778`); вимоги: Linux, NVIDIA-драйвери/NVML, DCGM 4, Docker з NVIDIA Container Toolkit, systemd ≥236, Bazelisk.
