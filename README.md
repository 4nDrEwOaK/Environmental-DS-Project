# Bangkok PM2.5, 2021–2026: When, Where and Why the Air Gets Bad

**2107540 Data Science for Environment and Sustainability – Project 1**
Phone Thant Kyaw (6770268221), Chulalongkorn University

![City-wide daily PM2.5](figures/fig01_timeseries.png)

## Environmental problem

Fine particulate matter (PM2.5) is Bangkok's most persistent air-quality problem. Every dry season the city-wide level exceeds the Thai 24-h standard (37.5 µg/m³) for weeks. The Bangkok Metropolitan Administration (BMA) reports that its measures are reducing exceedance days, but year-to-year comparisons are confounded by weather. This project asks:

1. **When** is PM2.5 high (season, month, day of week)?
2. **Where** in Bangkok is it highest?
3. **Why**: how much of the day-to-day variation is explained by weather?
4. **Is it improving** across the dry seasons 2021/22 – 2025/26, once weather is accounted for?

## Dataset source

| Dataset | Source | Content | Period |
|---|---|---|---|
| `data/raw/openaq_bkk_pm25_hourly_2021_2026.csv.gz` | Air4Thai (Pollution Control Department and BMA stations), from the OpenAQ public archive `s3://openaq-data-archive` | PM2.5 at 17 Bangkok stations covering six BMA zones, reported hourly | Apr 2021 – Nov 2026 |
| `data/raw/bkk_era5_hourly_2021_2026.csv` | ERA5 reanalysis via the Open-Meteo Historical Weather API (13.75 °N, 100.52 °E) | Temperature, RH, precipitation, wind speed and direction, boundary-layer height, surface pressure | Apr 2021 – Nov 2026, hourly |
| `data/raw/stations.csv` | Station names and coordinates from the archive; district and BMA zone assigned by the author | 17 stations | – |

Air4Thai's own history API keeps only about two months online, so the multi-year record was taken from the OpenAQ archive of the same Air4Thai feed. **Note:** Air4Thai publishes PM2.5 as a 24-hour running average updated every hour, so the data support daily and seasonal analysis but not diurnal analysis.

## Data cleaning and transformation

| Step | Rule | Effect |
|---|---|---|
| Merge downloads | Two archive formats (before/after late 2023) combined; duplicates removed | 510,054 → 509,393 station-hours |
| Time zone | UTC offsets converted to Asia/Bangkok local time | – |
| Range check | Keep 0–500 µg/m³ | no values removed |
| Flat-line check | Remove runs of ≥ 12 identical consecutive values (instrument fault) | 509,393 → 498,631 |
| Daily mean | Only days with ≥ 18 of 24 hourly reports (75%) | – |
| Station filter | Keep stations with ≥ 35% valid days (Jul 2021 – Nov 2026) | 16 of 17 stations kept (Highway 3902 dropped, 23%) → 17,683 station-days |
| City-wide mean | Days with ≥ 4 valid stations | 1,351 days |
| Weather | ERA5 hourly → daily mean, sum (rain), max and night-time (20:00–05:00) boundary-layer height; wind averaged as u/v vectors | merged by date |
| Features | Dry season (Nov–Apr, labelled e.g. 2025/26), month, weekday, BMA zone, exceedance flags (Thai 37.5, WHO 15) | – |

The archive has network-wide gaps (e.g. Jul–Sep 2022, late 2023), so exceedances are reported as **% of valid days**.

## Exploratory data analysis (EDA)

- Daily city-wide PM2.5: mean 25.7, median 22.7, 95th percentile 48.8, max 90.8 µg/m³ (right-skewed).
- Strong seasonality: dry season ≈ 32 µg/m³ vs wet season ≈ 18 µg/m³; January worst (≈ 41), August cleanest (≈ 14).
- No significant weekday effect in the dry season (Kruskal–Wallis p = 0.26).
- Dry-season Spearman correlations with PM2.5: RH −0.43, night-time boundary-layer height −0.37, ventilation index −0.37, rain −0.35, wind −0.27.

![Monthly climatology](figures/fig02_distribution_monthly.png)
![Calendar and weekday](figures/fig03_calendar_weekday.png)

## Data analysis and insights extraction

| Dry season | Valid days | Mean PM2.5 (µg/m³) | Days > Thai 37.5 | Days > WHO 15 |
|---|---|---|---|---|
| 2021/22 | 162 | 32.0 | 26.5% | 98.8% |
| 2022/23 | 127 | 34.2 | 32.3% | 100% |
| 2023/24 | 105 | 32.6 | 28.6% | 100% |
| 2024/25 | 162 | 33.8 | 36.4% | 96.3% |
| 2025/26 | 163 | 31.1 | 21.5% | 99.4% |

- **Peak months (Dec–Feb):** share of days above 37.5 fell from 59.6% (2024/25) to 35.6% (2025/26), a 40% relative drop.
- **Mixing height controls PM2.5:** in the dry season, the lowest fifth of night-time boundary-layer heights (32–108 m) averaged 38.9 µg/m³ with 46% exceedance days; the highest fifth (390–865 m) averaged 26.3 µg/m³ with 11%.
- **Where:** zone averages are similar (31–34 µg/m³ in the dry season), but stations differ strongly. Lat Krabang Hospital (37.7), Din Daeng (37.5) and Seacon Square (36.8) exceed 37.5 on about 40% of dry-season days, against 10% at the Government Public Relations Dept (23.3).
- **Trend:** the seasonal Mann–Kendall test on monthly means finds no significant 2021–2026 trend (p = 1.0).

![Stations](figures/fig04_stations.png)
![Exceedance per season](figures/fig06_exceedance_seasons.png)
![Night-time mixing height](figures/fig07_blh_scatter.png)

## Data visualization

All figures are in `figures/`: time series (fig01), distribution and monthly climatology (fig02), calendar heatmap and weekday (fig03), station boxplots by zone (fig04), correlation matrix (fig05), exceedance per season (fig06), mixing height vs PM2.5 (fig07), ML performance (fig08) and the deweathered comparison (fig09).

## Basic machine learning (optional)

- **Task:** predict city-wide daily PM2.5 from weather and calendar features only.
- **Models:** linear regression baseline vs random forest (500 trees).
- **Validation:** time-based split, training on Jul 2021 – Jun 2025 and testing on Jul 2025 – Nov 2026.

| Model | R² | RMSE (µg/m³) | MAE (µg/m³) |
|---|---|---|---|
| Linear regression (no BLH) | 0.16 | 9.08 | 7.60 |
| Random forest | 0.50 | 6.99 | 5.60 |

- **Deweathering:** for each dry season, a model trained on all *other* seasons predicts the PM2.5 expected from that season's weather.
- **Result:** 2025/26 was 2.4 µg/m³ cleaner than its weather predicted (observed 31.1 vs expected 33.5). Earlier seasons varied by −1.9 to +2.3 µg/m³, so this improvement is encouraging but within year-to-year noise.

![ML](figures/fig08_ml_model.png)
![Deweathered](figures/fig09_deweathered.png)

## Environmental interpretation

- Bangkok's PM2.5 problem is a **dry-season, weather-amplified** problem. Shallow night-time mixing layers, calm and rain-free days trap local emissions, and weather alone explains about half of the day-to-day variation.
- 2025/26 was the best of the five seasons, and part of that improvement is not explained by weather. However, the 2021–2026 record shows **no statistically significant trend** yet. Claims of improvement should therefore be checked against weather-adjusted data, not raw exceedance counts.
- Even in the best season, the city-wide mean exceeded the WHO guideline (15 µg/m³) on about 99% of dry-season days. Hot-spot stations (Lat Krabang, Din Daeng, Seacon Square) point to local traffic and industrial sources that zone-level averages hide.

**Limitations.**
- The data are 24-h running averages, so there is no diurnal analysis.
- The archive has gaps (2023/24 is based on 58% of days).
- ERA5 boundary-layer height is missing for Jan–Jun 2024.
- No fire-hotspot or traffic data were used. Next step: NASA FIRMS hotspots and back-trajectories for the north-easterly flow.

## Repository structure

```
Environmental-DS-Project/
├── README.md
├── data/
│   ├── raw/            # PM2.5 (OpenAQ/Air4Thai), ERA5 weather, station list
│   └── processed/      # daily station and city-wide tables
├── notebooks/
│   └── DS_analysis.ipynb
├── figures/
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook DS_analysis.ipynb   # or: jupyter nbconvert --to notebook --execute DS_analysis.ipynb
```
