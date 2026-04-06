# LAPD Crime Prediction — Project Summary

## Overview
Built a machine learning model to predict crime volume per LAPD area per time slot,
using 4 years of crime reports merged with daily weather data.
Goal: assist patrol allocation by forecasting where and when crime is most likely.

---

## Data

| Source | Details |
|--------|---------|
| LAPD Crime Reports | ~930k rows, 2020–2025, from data.gov |
| NOAA Weather (LAX) | Daily TMAX, TMIN, PRCP, fog/thunder/smoke flags |

---

## Cleaning Steps

1. **Noon spike investigation** — identity theft crimes were being logged with a default
   12:00 time, creating a false peak. Removed by filtering crime types.
2. **Non-physical crimes removed** — 28 crime types with no physical scene (fraud, forgery,
   court violations, identity theft) were dropped. Location/time data is unreliable for these.
3. **Final dataset**: 900,039 physical crime reports (2020–2023 used for modeling).

---

## Feature Engineering

| Feature | Description |
|---------|-------------|
| `area_mean_crime` | Target encoding — area name replaced by its historical mean crime count (training years only) |
| `month` | Month of year (1–12) |
| `day_of_week` | 0=Monday, 6=Sunday |
| `hour_bucket` | 0=Night (0–5), 1=Morning (6–11), 2=Afternoon (12–17), 3=Evening (18–23) |
| `is_weekend` | 1 if Saturday or Sunday |
| `is_holiday` | 1 if US federal holiday |
| `TMAX` / `TMIN` | Daily high/low temperature (°F) |
| `PRCP` | Precipitation (inches) |
| `is_rainy` | 1 if any rain that day |
| `is_hot` | 1 if TMAX ≥ 90°F |
| `WT01/WT03/WT08` | Fog, thunder, smoke flags |

**Target variable**: crime count per (area, month, day_of_week, hour_bucket)

---

## Model Comparison

| Model | Granularity | MAE | % of Mean |
|-------|-------------|-----|-----------|
| Linear Regression | Hourly | 2.13 | 46.6% |
| Random Forest | Hourly | 2.17 | 47.5% |
| Gradient Boosting | Hourly | 1.93 | 42.2% |
| XGBoost | Bucketed | 7.05 | 23.7% |
| XGBoost + target encoding | Bucketed | 6.61 | 22.2% |
| XGBoost + weather + holiday | Bucketed | 6.73 | 22.7% |

*Cross-validation scores on full dataset. Time-based split (train 2020–2022, test 2023) gives 22.7%.*

---

## Validation Strategy

- **Cross-validation (3-fold)**: ~20–22% MAE — optimistic, future data leaks into training
- **Time-based split**: Train 2020–2022, Test 2023 → **22.7% MAE** — honest future prediction estimate

% reported relative to 2023 test set mean (~29.7 crimes per slot) — more meaningful than overall mean.

Time-based split chosen as the reported accuracy because it simulates real deployment:
the model only knows the past when predicting the future.

---

## Final Model

**XGBoost** (`n_estimators=200`, `max_depth=5`, `learning_rate=0.1`)
- Trained on 2020–2022
- Tested on 2023
- `year` removed as feature — makes model stable for future years
- `area_mean_crime` computed from training years only (no leakage from 2024–2025 partial data)

**MAE = 22.7%** on 2023 test data (2023 mean crime count per slot ≈ 29.7)

---

## Key Findings

- **Area is the strongest predictor** — some LAPD areas are consistently higher crime
- **Evening (18–23) is the highest crime period** across most areas
- **77th Street, Southwest, Southeast** are consistently the busiest areas
- **Weather has modest effect** — limited because one LAX station covers all 21 areas
- **Holidays slightly increase crime** — model captures the signal (+5 crimes on holidays)
- **Noon spike was data noise** — not a real pattern, caused by default timestamp on identity theft reports
- **Remaining ~23% error is inherent randomness** — not fixable with public data alone

---

## Prediction Function

```python
predict_crime(area_name, month, day_of_week, hour_bucket, tmax, tmin, prcp, is_holiday=0)

# Example
predict_crime('77th Street', month=7, day_of_week=4, hour_bucket=2, tmax=85, tmin=65, prcp=0)
# → Predicted crimes: 42.8
```

---

## Limitations

| Limitation | Impact |
|-----------|--------|
| 22.7% error | Too noisy for confident operational use |
| Single weather station (LAX) | Same weather applied to all 21 areas |
| Area-level only | Cannot predict location within an area |
| No live signals | No 911 call volume, active incidents, events |
| Federal holidays only | Misses game days, concerts, local events |
| Frozen model | No automatic retraining on new data |

---

## What Would Improve It (Mostly Not Public)

- Per-area weather stations (public but requires pipeline work)
- Live 911 call feed — LAPD internal only
- Lakers/Dodgers/Clippers game schedule — public, easy to add
- School calendar (`is_school_day`) — public, easy to add
- Continuous retraining pipeline
- Neighborhood-level granularity

---

## Files

| File | Description |
|------|-------------|
| `step1.ipynb` | Main analysis and modeling notebook |
| `weather.ipynb` | Weather data cleaning |
| `crime_cleaned.csv` | Original cleaned crime data |
| `crime_physical.csv` | After removing non-physical crimes |
| `crime_target_final.csv` | Aggregated training data |
| `weather_clean.csv` | Cleaned LAX weather data |
| `xgb_model_final.pkl` | Saved final XGBoost model |

---

## Analogy

Like weather forecasting — even at 15% error, "probably going to rain" is still useful.
"77th Street evening will be busy" is actionable for scheduling even if the exact count is off.
The remaining ~23% error is largely inherent randomness in crime patterns — not a data quality
problem. The most predictive signals (live 911 volume, event feeds) are not publicly available.
