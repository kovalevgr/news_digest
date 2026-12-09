---
company: Google Research
title: "Global models, local rivers: our flood forecasting pilot with the WMO"
url: https://research.google/blog/global-models-local-rivers-our-flood-forecasting-pilot-with-the-wmo/
published: 2026-12-08
collected: 2026-12-09
---

Google Research reports results from a three-year pilot with the WMO testing its global ML (LSTM, Earth AI) flood-forecasting model against national operational systems in Czechia, Uruguay, Vietnam, and Nigeria, using shared streamflow records from 279 river gauges across ~15,000 training watersheds. Adding national streamflow data raised median KGE from 0.57 to 0.73 and median NSE from 0.51 to 0.64; Flood Hub now covers 150 countries (~2B people), and the hydrology framework is open-sourced (Apache 2.0).

## card

**Що сталося:** Google Research опублікувала результати трирічного пілоту з WMO, що порівнював глобальну ML-модель прогнозування паводків (LSTM, Earth AI) з національними операційними системами в Чехії, Уругваї, В'єтнамі та Нігерії, використовуючи дані 279 річкових гідропостів.

**Контекст:** Пілот розпочався на Гідрологічній асамблеї WMO у травні 2023 року; Flood Hub від Google вже покриває 150 країн (~2 млрд людей) для найзначніших річкових паводків.

**Деталі:**
- Додавання національних даних про стік підвищило медіанний KGE з 0.57 до 0.73, медіанний NSE — з 0.51 до 0.64.
- Навчання на гідропостах тієї ж річкової мережі відновлює 72% (KGE) до 89% (NSE) розриву в якості між "вимірюваними" та "невимірюваними" ділянками.
- У Чехії локальна операційна модель CHMI (з асиміляцією даних у реальному часі) перевершує модель Google на горизонті 0–1 день; результати зближуються до 6–7 дня.
- Гідрологічний фреймворк викладено у відкритий доступ на GitHub (Apache 2.0); Delft-FEWS (Deltares, версія 2026.02+) додав прямий імпорт прогнозів Flood Hub.
- Наступний етап — розширене пілотне дослідження WMO за участю 7 модельних центрів та 14 національних агентств.
