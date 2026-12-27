<p><a href="https://ashwinpillai.vercel.app">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
<img src="./assets/hero-dark.svg" width="100%" alt="Ashwin Pillai. Two hands drawn in text characters reach for each other and a spark jumps between them">
</picture>
</a></p>

### Data engineer in Melbourne. I build systems for making sense of complicated things.

Open to data engineering roles in Melbourne.

**[Portfolio](https://ashwinpillai.vercel.app)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/ashwinrpillai)** &nbsp;·&nbsp; **[Email](mailto:ashwinrajesh@yahoo.com)**

| 11x faster | 68% fewer | 84,140 |
|:--|:--|:--|
| coursebook builds at Spectrum Tuition | false alarms from its quality checks | F1 laps checked, none lost |

## Projects

### [F1 Pitwall Platform](https://github.com/SharlEclair/f1-pitwall-platform)

<p><a href="https://github.com/SharlEclair/f1-pitwall-platform">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/f1-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./assets/f1-light.svg">
<img src="./assets/f1-dark.svg" width="100%" alt="A Formula 1 car from above with air streaming over it, drawn in text characters">
</picture>
</a></p>

Formula 1 produces a lot of live timing data, and some of it is wrong. This pipeline collects it every week, checks it, and loads it into a cloud database without losing or altering a lap.

**84,140** laps accounted for, across **88** race sessions and **23** data-quality checks.

`AWS Lambda` `S3` `EventBridge` `Polars` `Snowflake` `dbt` `DuckDB` `Power BI` `GitHub Actions`

### [Adaptive Fraud Sentinel](https://github.com/SharlEclair/adaptive-fraud-sentinel)

<p><a href="https://github.com/SharlEclair/adaptive-fraud-sentinel">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/fraud-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./assets/fraud-light.svg">
<img src="./assets/fraud-dark.svg" width="100%" alt="Card payments streaming through two gates, with fraudulent ones turning red and dropping out">
</picture>
</a></p>

Fast models approve or block the easy card payments, and a language model I fine-tuned reasons through the uncertain ones, about one in ten. The blocking limit adjusts itself as fraud changes, to keep false alarms near a set target.

An estimated **$130,148** saved on **99,985** unseen payments, at a **0.5%** false alarm rate, from the fast models and the self-adjusting limit.

`Python` `LightGBM` `XGBoost` `SHAP` `Qwen3.5-9B` `LoRA` `DPO` `GRPO` `FastAPI`

### [Transit Desert](https://github.com/SharlEclair/transit-desert-platform)

<p><a href="https://github.com/SharlEclair/transit-desert-platform">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/transit-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./assets/transit-light.svg">
<img src="./assets/transit-dark.svg" width="100%" alt="A route lighting up through a dark street grid">
</picture>
</a></p>

Some parts of a city are hard to get out of without a car. I split Mumbai into small squares, measured how long trips take from each one, then added the planned metro to see where they get faster.

**10,000+** grid squares and **177** planned stations, with faster travel in **20.2%** of squares.

`H3` `GTFS` `OpenStreetMap` `Conveyal R5` `DuckDB` `Python`

### [Harvest Surprise](https://github.com/SharlEclair/harvest-surprise)

<p><a href="https://github.com/SharlEclair/harvest-surprise">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/harvest-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./assets/harvest-light.svg">
<img src="./assets/harvest-dark.svg" width="100%" alt="A reservoir between hills filling and draining, with rice fields beside it">
</picture>
</a></p>

Can free satellite photos say anything about the economy? I measured three California reservoirs from orbit, and the readings tracked the real water levels closely.

The water also helped predict how much rice farmers plant, even in years the model had not seen.

`Sentinel-2` `Planetary Computer` `Python` `FastAPI` `DuckDB`

### [Self-Healing SQL Agent](https://github.com/SharlEclair/home-credit-agent)

<p><a href="https://github.com/SharlEclair/home-credit-agent">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/sql-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./assets/sql-light.svg">
<img src="./assets/sql-dark.svg" width="100%" alt="A ribbon of query text that snaps, turns red, then mends in gold">
</picture>
</a></p>

Ask a question in plain English and an AI writes the database query. Safety checks review it before it runs, and if it fails, the tool diagnoses the error and fixes it.

**10 / 10** test questions correct after self-healing, up from 9 / 10, with **45** automated tests.

`Python` `DuckDB` `sqlglot` `LLM`

## Experience

**Data Engineer, Spectrum Tuition** (RMIT industry capstone)<br>
Jul 2026 to present

- Made a coursebook build 11 times faster, from 389.9 seconds to 34.2, by running the AI steps in parallel, and tested that the output matched the original.
- Audited the automatic quality checks on real tutor books and shipped 21 fixes. False alarms fell by 68%.
- Helped put the platform’s production website online, setting up the domain, hosting and database.

**Data Analytics Engineer, Embin Technologies**<br>
Dec 2023 to Apr 2024

- Cut manual reporting time by 40% with dashboards that operational managers could drill into.
- Reduced device-level data errors by 25% by finding that sensor readings were drifting out of calibration.
- Built automated pipelines that cleaned IoT sensor data and showed occupancy and peak-demand patterns across 40+ facilities.

**Master of Data Science, RMIT University**<br>
Mar 2025 to Dec 2026, with a Future Leaders Scholarship

## Skills

**Languages:** Python, SQL, R, JavaScript<br>
**Data engineering:** AWS (S3, Lambda, EventBridge), Snowflake, dbt, DuckDB, Polars, FastAPI, Docker<br>
**Analysis and ML:** Pandas, scikit-learn, LightGBM, PyMC, time series<br>
**BI:** Power BI (DAX), Tableau, Streamlit

## Say hello

**[Portfolio](https://ashwinpillai.vercel.app)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/ashwinrpillai)** &nbsp;·&nbsp; **[Email](mailto:ashwinrajesh@yahoo.com)**

Outside work I'm watching F1 tech breakdowns, or Paper Rex pushing into enemy spawn on defence.

<details>
<summary><code>press start</code></summary>
<br>

<p><picture>
<source media="(prefers-color-scheme: dark)" srcset="./assets/console-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./assets/console-light.svg">
<img src="./assets/console-dark.svg" width="100%" alt="A handheld console drawn in text characters, with a pixel dinosaur jumping over cacti on its screen">
</picture></p>

</details>
