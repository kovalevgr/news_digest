---
company: nvidia
title: "Enable Reasoning-Based Robotic Navigation with NVIDIA Alpamayo"
url: https://developer.nvidia.com/blog/enable-reasoning-based-robotic-navigation-with-nvidia-alpamayo/
date: 2026-12-03
found_via: TIER-1 rss
---

NVIDIA releases Alpamayo 2 Edge for robotics, a 2B-parameter vision-language-action navigation model running in real time on Jetson Thor, plus SFT and mixture-of-experts fine-tuning recipes for new embodiments.

## card

**Що сталося:** NVIDIA випустила Alpamayo 2 Edge for robotics — 2-мільярдну VLA-модель (vision-language-action), яка передбачає шляхові точки (x, y, yaw) із камер і текстових інструкцій, підтримує до 4 камер і працює в реальному часі на NVIDIA Jetson Thor. Разом з моделлю вийшли рецепти донавчання: SFT для адаптації під нові embodiment (роботи) та mixture-of-experts для поєднання спеціалізованих "водійських" експертів через навчені роутери.

**Контекст:** Це розширення лінійки Alpamayo (раніше NVIDIA випускала Alpamayo 2 Super для роботаксі) на робототехніку — гуманоїдна навігація та офроуд-водіння.

**Деталі:**
- На бенчмарках навігації (room-to-room, room-across-room, object-goal) модель показує найвищий success rate серед порівнюваних моделей, попри найменший розмір.
- SFT для гуманоїдної навігації: 1992 епізоди Unitree G1 у сценах Matterport3D.
- Zero-shot на кар'єрі (quarry): minADE@6 0.335м, minFDE@6 0.828м; донавчання на гірничих сценаріях (60 сценаріїв, 3 епохи) знизило minADE з 1.61м до 0.53м (-67%).
- MoE: minADE на TartanDrive впав з 2.2296м до 1.9399м (-13%); на дорозі на 5.6% краще за офроуд-експерта.
- Чекпоінт — на Hugging Face (nvidia/Alpamayo2-Edge-Robotics), код інференсу та рецепти — на GitHub (NVlabs). Опубліковано 3 грудня 2026.
