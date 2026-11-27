# Delhi Air Quality Pipeline

An hourly pipeline and Power BI dashboard that track Delhi's PM2.5 next to the
things that might explain it: weather, farm fires upwind, and the Diwali night.

**The question:** how much of Delhi's hourly PM2.5 in October and November 2026
moves with weather, fires and firecrackers, and how much is left for local sources?

![Dashboard, page 1: right now](docs/dashboard.png)

![Dashboard, page 2: what drives it](docs/dashboard2.png)

## What I found

From 30 September to 27 November 2026 (1,222 complete hours, `notebooks/03_what_drives_pm25.ipynb`):

- Weather, upwind farm fires and the Diwali night together explained **53%** of the
  hour-to-hour variation in city-average PM2.5. The other **47%** did not move with any of
  them, so year-round local sources (traffic, dust, industry, waste burning) matter as much
  as the seasonal ones.
- **Diwali night** was the largest single jump: its 12 night hours averaged **419 µg/m³**
  against **130** on other nights, about 2.5 times higher with weather held fixed.
- **Wind** was the strongest everyday driver: each extra km/h went with about **6% lower**
  PM2.5. Breezy hours (over 10 km/h) averaged **51 µg/m³**; calm hours averaged **134**.
- Farm fires the day before had a rank correlation of **0.51** with PM2.5, as strong as a
  shallow mixing layer (−0.51).

What the data cannot tell us: these are associations, not causes. Diwali night is 12 hours
of data, weather comes from one point in central Delhi, and fire counts are a rough stand-in
for smoke that actually reached the city. One season does not generalise to other years.

## How it works

```mermaid
flowchart LR
    A[OpenAQ] --> E[Python extract]
    B[Open-Meteo] --> E
    C[NASA FIRMS] --> E
    E --> T[Clean: pandas or Polars]
    T --> R[(PostgreSQL raw)]
    R --> D[dbt: staging, marts, tests]
    D --> G[Power BI dashboard]
    S[Airflow, hourly] -.-> E
    S -.-> D
```

| Layer | Tool |
|---|---|
| Extract and clean | Python, pandas, Polars |
| Store | PostgreSQL 16 |
| Model and test | dbt Core, pytest |
| Schedule | Apache Airflow |
| Dashboard | Power BI Desktop |
| Packaging and CI | Docker Compose, GitHub Actions, pre-commit |

The warehouse has three schemas: `raw` (loaded by Python with upserts, so reruns never
duplicate rows), `staging` (dbt views) and `marts` (dbt tables). Power BI logs in as a
read-only user that can see `marts` only.

## Run it yourself

1. Copy `.env.example` to `.env`, set the passwords, and add a free OpenAQ key and a free
   NASA FIRMS MAP_KEY.
2. `docker compose up -d --build`
3. Load history: `docker compose exec airflow /opt/pipeline-venv/bin/python -m airquality.pipeline backfill --days 40`
4. Build the models: `docker compose exec airflow /opt/pipeline-venv/bin/dbt build --project-dir /opt/project/dbt --profiles-dir /opt/project/dbt`
5. Open Airflow at http://localhost:8081 and switch on the `delhi_air_quality` DAG.
6. Open `powerbi/powerBiReport.pbix` in Power BI Desktop, connect to `localhost:5433`,
   database `airquality`, as user `grafana_reader` (password `GRAFANA_DB_PASSWORD`), and press Refresh.
   The theme is `powerbi/theme/delhi_air_dusk.json`; the layout is in `powerbi/DESIGN.md`.

For local development: `pip install -r requirements-dev.txt && pip install -e .`, then
`pre-commit install`, `ruff check .` and `pytest -q`.

## Limits

- PM2.5 sub-index only. The official AQI also uses other pollutants.
- Monitors go offline most on the worst days, and many stop reading near 1,000 µg/m³.
- OpenAQ publishes some stations a few hours late, so the newest hour can lag.
- The model shows what moves together, not what causes what.

## Data sources

OpenAQ (measurements originally published by CPCB and other agencies),
Open-Meteo weather data, and NASA FIRMS active fire data. Each has its own
licence and attribution terms; check them before reusing the data.
