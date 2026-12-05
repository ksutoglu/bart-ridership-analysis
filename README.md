# BART Ridership Analysis

Analysis of two years (2016–2017) of hourly ridership data from BART, the San Francisco Bay Area metro: about 13 million rows of origin–destination trips.

## Questions answered

- **Which station is the busiest?** Embarcadero, followed by Montgomery St.
- **Which route is the least used?** Warm Springs – San Bruno (Warm Springs only opened in 2017).
- **When is the best time to go from Berkeley to San Francisco and find a seat?** The crowd peaks at 8–9 am; 1–4 pm or after 8 pm is much quieter.
- **Which day is the busiest?** Wednesday.
- **How many people ride late at night?** About 18,700 per day, 5.4% of all trips.

## Modeling

1. Straight-line (haversine) distance between every pair of stations.
2. A model that predicts how many people commute to work between any two stations (weekday trips, 5–10 am), from station locations and distance.

Linear models did not fit (R² about 0.07) because ridership does not change linearly with distance. Tree-based models reached R² 0.7–0.8.

## Data

The ridership files are too large for this repo (about 430 MB). Download them from Kaggle and put them next to the notebook:

https://www.kaggle.com/datasets/saulfuh/bart-ridership

- `date-hour-soo-dest-2016.csv`
- `date-hour-soo-dest-2017.csv`
- `station_info.csv` (included here)

If you place the CSV files directly, skip the first cell that unzips `bart.zip`.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, XGBoost
