---
company: nvidia
title: "Scaling Data Processing for Agentic Workloads with NVIDIA Reference Architecture"
url: https://developer.nvidia.com/blog/scaling-data-processing-for-agentic-workloads-with-nvidia-reference-architecture/
date: 2026-12-01
found_via: TIER-1 rss
---

NVIDIA publishes a Reference Architecture for enterprise data processing on Vera RTX PRO and Vera CPU systems that routes compute and storage traffic over the scale-out network (ConnectX SuperNICs over Spectrum-X Ethernet) rather than through a scale-in DPU, aimed at agentic AI data pipelines.

## card

**Що сталося:** NVIDIA публікує Reference Architecture (RA) для обробки корпоративних даних під агентні AI-навантаження, побудовану на серверах Vera RTX PRO і системах Vera CPU; на відміну від типових конфігурацій, трафік зберігання й обчислень іде через scale-out мережу (ConnectX SuperNIC через Spectrum-X Ethernet), а не через DPU у scale-in мережі.

**Контекст:** Пост опубліковано 1 грудня 2026 на технічному блозі NVIDIA; анонс прив'язаний до сесій GTC Washington, D.C.; орієнтований на оптимізацію всього шляху даних (зберігання, мережа, GPU), а не лише обчислень.

**Деталі:**
- Дві конфігурації: Vera RTX PRO RA (NVIDIA MGX, два CPU Vera + до 8 GPU RTX PRO 6000 Blackwell Server Edition) для навантажень з високою конкурентністю; Vera CPU RA — для аналітики з високою пропускною здатністю пам'яті (до 14 ГБ/с на ядро).
- Партнери зі зберігання створюють спільно розроблене масштабоване файлове сховище з підтримкою RDMA і NVIDIA GPUDirect Storage (пряма передача даних між сховищем і пам'яттю GPU).
- Числа: один BlueField-4 DPU забезпечує до 12.5 ГБ/с на GPU (traditional setup) або до 800 Гбіт/с загалом; сканування стиснутих форматів (Parquet) вимагає ≥35 ГБ/с на GPU від сховища; ConnectX SuperNIC — до 400 Гбіт/с (50 ГБ/с) на GPU; Spectrum-X Ethernet дає до 40% вищу пропускну здатність мережі у великих кластерах.
- Відкриті CUDA-X бібліотеки cuDF (SQL/структуровані дані) і cuVS (векторна індексація/пошук) інтегруються з Spark, Ray, Polars, Presto, DuckDB, pandas, OpenSearch, Elasticsearch, Milvus, Faiss.
- Партнери: ISV (Cloudera, Elastic, Starburst, SAP, IBM) оптимізують платформи під RA; компute-партнери (Cisco, Dell, HPE, Lenovo) пропонуватимуть системи на базі RA; storage-партнери (DDN, NetApp, VAST Data, WEKA, Dell, HPE) розробляють сумісні сховища. Конкретних дат постачання чи цін не вказано.
