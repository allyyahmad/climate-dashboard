# Climate & Natural Disaster Intelligence Dashboard

An interactive dashboard built with D3.js and Chart.js. It sets 45 years (1980–2024) of reported natural disasters against the
climate record: EM-DAT disaster data via Our World in Data, NASA GISTEMP temperature anomalies and NOAA CO₂.
It is a static site with no build step, served by GitHub Pages.

**[▶ Open the live dashboard](https://allyyahmad.github.io/climate-dashboard/)**

![Global overview](docs/screenshots/overview.jpg)

| Climate signals | Impact & correlation |
|---|---|
| ![Temperature and CO2 trends, damage by disaster type](docs/screenshots/climate_signals.jpg) | ![Decade averages and disaster-type heatmap](docs/screenshots/impact_correlation.jpg) |
| **Country explorer** | **Light theme** |
| ![Choropleth, country ranking and drill-down](docs/screenshots/country_explorer.jpg) | ![Light theme](docs/screenshots/light_theme.jpg) |

## What the data shows

| | 1980s (yearly average) | 2020s (yearly average) | Change |
|---|---:|---:|---:|
| Reported disaster events | 165 | 437 | ×2.6 |
| Economic damage (current USD) | $18 bn | $229 bn | ×12 |
| Deaths | 75,000 | 64,000 | no trend |
| Temperature anomaly (NASA GISTEMP) | +0.25 °C | +1.04 °C | +0.79 °C |
| Atmospheric CO₂ (NOAA) | 345 ppm | 417 ppm | +72 ppm |

- **Reported events track the climate signal.** Year by year, the correlation is r = 0.85 with CO₂ and r = 0.82 with the
  temperature anomaly.
- **Deaths don't follow.** Deaths are uncorrelated with every climate series (|r| < 0.1). They are dominated by a few
  catastrophes, such as the 1983–84 Ethiopian drought (300K deaths, which makes Ethiopia the top country overall), the 2004
  tsunami and the 2010 Haiti earthquake.
- **Floods and storms dominate.** Floods are 40 % of reported events; storms caused $2.1 T of the $4.6 T total damage.

**Read these figures with care.** EM-DAT's coverage improved over the period, so part of the rise in *reported* events is
better reporting. Damages are not inflation-adjusted. Every series here rises over time, so the correlations describe shared
trends and are not evidence of causation. The dashboard states these caveats next to the charts as well.

## Features

| Tab | Views |
|---|---|
| Global Overview | Events by type over time, type distribution, top-10 countries, deaths heatmap by type and 5-year band |
| Climate Signals | Temperature anomaly vs CO₂ (two axes), damage ranking by type, people affected vs events, damage trend |
| Impact & Correlation | Decade averages, disaster-type frequency heatmap, CO₂ vs disasters with trend line, temperature × damage × deaths bubble chart |
| Country Explorer | Zoomable D3 choropleth (deaths or affected), country ranking, click-through drill-down with mortality and affected trends |

- **Linked filters:** disaster types (multi-select), years (multi-select, with decade and "last 10 years" presets), a minimum
  deaths threshold and a country. KPIs, insight cards and every chart update together.
- **Tooltips everywhere,** plus legend focus, map zoom/pan and a reset button.
- **Light and dark themes.** Charts, axes and tooltips re-theme, and the choice is remembered.
- **Responsive layout,** down to phone width (<a href="docs/screenshots/mobile.jpg">mobile screenshot</a>).

## Data pipeline

```
data/raw/*.csv ──▶ data/build_real_datasets.py ──▶ data/processed/
   OWID / EM-DAT events, deaths,                     real_global_annual.csv              (45 rows: one per year)
   affected, damage; NASA GISTEMP;                   real_global_disaster_type_year.csv  (360 rows: year × 8 types)
   NOAA CO₂                                          real_country_year_impacts.csv       (4,755 rows: country × year)
                                                     real_data.js                        (same data, loads without a server)
                                                     preprocessing_summary.json          (row counts, missing values, steps)
```

The build script removes OWID aggregate entities (World, continents, income groups) from the country table, so they are not
counted as countries. It also aligns all series on calendar years. Sources, access dates and known limitations are listed in
[data/SOURCES.md](data/SOURCES.md).

The EDA notebook ([notebook/Climate_Disaster_EDA.ipynb](notebook/Climate_Disaster_EDA.ipynb)) covers loading, missing-value and
duplicate checks, the preprocessing summary, the trend and correlation analysis, and the design notes behind the dashboard's
marks and channels.

## Run locally

```bash
git clone https://github.com/allyyahmad/climate-dashboard.git
cd climate-dashboard
python -m http.server 8080        # then open http://localhost:8080
```

The charts load from `data/processed/real_data.js`, so even opening `index.html` directly works. The world map downloads
its TopoJSON outline from a CDN, so it needs internet access.

To rebuild the processed data or the notebook:

```bash
pip install pandas numpy matplotlib seaborn jupyter
python data/build_real_datasets.py
python notebook/build_notebook.py && jupyter notebook notebook/Climate_Disaster_EDA.ipynb
```

## Built with

D3.js 7 (map, heatmaps, rankings, main trend) · Chart.js 4 (donut, dual-axis, scatter and bubble charts) · TopoJSON ·
PapaParse · pandas / Matplotlib / seaborn for the data build and EDA.

Originally built for the DSC327 *Data Visualization Techniques* course.

## Licence

Code: [MIT](LICENSE). The data belongs to its sources (EM-DAT/CRED via Our World in Data, NASA GISS, NOAA GML) and keeps their terms; see [data/SOURCES.md](data/SOURCES.md).
