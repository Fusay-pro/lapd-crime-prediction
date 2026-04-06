# Weather Data - LAX Station (NOAA GHCN-Daily)

## File
`4277695.csv` — Daily weather data from Los Angeles International Airport  
Station ID: `USW00023174`  
Date range: 2020-01-01 to 2025-05-29  

## Columns We Use

| Column | Meaning | Notes |
|--------|---------|-------|
| DATE | Date of observation | Format: YYYY-MM-DD |
| PRCP | Precipitation (inches) | 0.00 = no rain |
| TMAX | Max temperature (°F) | Daytime high |
| TMIN | Min temperature (°F) | Nighttime low |
| TAVG | Average temperature (°F) | Often empty — use (TMAX+TMIN)/2 instead |
| WT01 | Fog / ice fog | 1 = fog occurred that day |
| WT02 | Heavy fog | 1 = heavy fog occurred |
| WT03 | Thunder | 1 = thunderstorm occurred |
| WT08 | Smoke or haze | 1 = smoke/haze occurred |

## Notes
- WT columns contain `1` if the weather event happened, blank/NaN if not
- WT values have leading spaces in raw file — strip them when loading
- TAVG is mostly empty — calculate it as `(TMAX + TMIN) / 2`
- Units are standard English (Fahrenheit, inches)

## How to Load
```python
weather = pd.read_csv(r'C:\Users\apivi\Desktop\1\4277695.csv')
weather['DATE'] = pd.to_datetime(weather['DATE'])
weather['TAVG_calc'] = (weather['TMAX'] + weather['TMIN']) / 2
weather['is_rainy'] = (weather['PRCP'] > 0).astype(int)
weather['is_hot'] = (weather['TMAX'] >= 90).astype(int)

# Fill WT flag nulls with 0
for col in ['WT01', 'WT02', 'WT03', 'WT08']:
    weather[col] = weather[col].apply(lambda x: 1 if str(x).strip() == '1' else 0)
```

## Merge with Crime Data
Join on DATE column — crime data uses `DATE OCC`, weather uses `DATE`.  
Both are daily level so it's a direct 1-to-1 join by date.
```python
crime_with_weather = target2.merge(
    weather[['DATE', 'TMAX', 'TMIN', 'TAVG_calc', 'PRCP', 'is_rainy', 'is_hot', 'WT01', 'WT03', 'WT08']],
    left_on='date',   # need to add date column to target2 first
    right_on='DATE',
    how='left'
)
```
