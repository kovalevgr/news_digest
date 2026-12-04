---
company: nvidia
title: "How to Validate an AI Factory Software Stack Ahead of Hardware Delivery"
url: https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/
date: 2026-12-03
found_via: TIER-1 rss
---

NVIDIA open-sources Mokka, a Kubernetes-based simulator for GPUs/SuperNICs/switch fabrics on CPU nodes, and shows it running inside the DSX Air simulation platform to validate AI-factory software stacks before hardware arrives.

## card

**Що сталося:** NVIDIA представила Mokka — open-source інструмент, що симулює GPU, SuperNIC та мережеві фабрики на звичайних CPU-вузлах у Kubernetes, обслуговуючи ті самі інтерфейси (NVML, sysfs, device nodes), які читає GPU-софт, тож немодифіковані nvidia-smi, device plugin і GPU Operator працюють без реального заліза. У зв'язці з платформою симуляції DSX Air (моделює топологію мережі Spectrum-X) це дозволяє валідувати софт-стек AI-фабрики ще до постачання апаратного забезпечення.

**Контекст:** Mokka — не емулятор GPU, він не виконує CUDA-ядра. Доступна з Helm-чартом на 8 профілів GPU (a100, b200, gb200, gb300, h100, l40s, t4, vrnvl72).

**Деталі:**
- Інструмент `nvml-mock-ctl` дозволяє інʼєктувати збої (ECC errors, Xid 79) на живому вузлі без передеплою.
- Приклад масштабування симульованого флоту: з 36 вузлів до 288, 1152 та 2304.
- Mokka — open source на GitHub (NVIDIA/k8s-test-infra); доступ до DSX Air — через два демо в DSX Air Demo Marketplace (потрібен NGC-акаунт). Опубліковано 3 грудня 2026.
