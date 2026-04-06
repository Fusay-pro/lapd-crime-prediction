# LAPD Crime Prediction

XGBoost model to predict physical crime counts across LAPD areas by time slot and weather conditions, trained on 900K+ crime reports (2020–2023).

## Overview

This project builds a crime forecasting model for the 21 LAPD patrol areas. Given an area, time of day, day of week, and weather conditions, the model predicts the expected number of physical crimes — useful for patrol scheduling decisions.

**Final model accuracy:** MAE = 22.9% of mean crime count (time-based split: trained on 2020–2022, tested on 2023)

## Features Used

- Area (mean target encoding)
- Month, day of week, hour bucket (Night / Morning / Afternoon / Evening)
- Is weekend, is US federal holiday
- Max/min temperature, precipitation, rain/heat flags

## Project Structure

- `Main.ipynb` — full pipeline: EDA, feature engineering, model training and evaluation
- `weather.ipynb` — weather data cleaning and processing
- `LAPD_Model_Results.xlsx` — model comparison results
- `LAPD_Crime_Prediction.pptx` — project presentation
- `summary.md` — project summary

## Data Sources

Data is not included in this repo due to file size. You can download it from:

- **LAPD Crime Data (2020–Present)**  
  Los Angeles Open Data Portal  
  https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8

- **Weather Data**  
  NOAA Global Historical Climatology Network Daily (GHCND)  
  Station: Los Angeles International Airport (USW00023174)  
  https://www.ncdc.noaa.gov/cdo-web/

## Requirements

```
pandas, numpy, matplotlib, scikit-learn, xgboost, joblib, holidays
```
