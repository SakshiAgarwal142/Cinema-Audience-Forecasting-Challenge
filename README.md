# Cinema Audience Forecasting Challenge

IIT Madras Machine Learning Practice (MLP) Kaggle Tournament

Competition: https://www.kaggle.com/competitions/Cinema_Audience_Forecasting_challenge

Objective: forecast daily audience counts for cinemas across India using messy, multi-source transactional and calendar data.

---

## Result

Finished 19th on the leaderboard with a score of 0.43979, a top-20 placement in the cohort.

![Leaderboard](leaderboard.png)

---

## Problem Framing

This is a multi-theatre panel time-series forecasting problem. The signal has three main properties:

- Strong weekly seasonality (weekend footfall far above weekday)
- Theatre-level behaviour differences (location, type, size)
- A structural shift partway through 2023 as new theatres came online

The practical insight is that audience spikes are largely supply-driven (new theatres being added), while each theatre's weekly viewing pattern stays stable and predictable.

---

## Data and Feature Engineering

Seven raw CSV sources were loaded and combined with time-safe left joins:

- BookNow visits (daily audience counts, the target)
- BookNow theatres (location, type, latitude/longitude)
- BookNow bookings (online ticket activity)
- CinePOS bookings (offline ticket activity, roughly 1.1M rows)
- CinePOS theatres
- Movie-theatre ID relation (maps BookNow IDs to CinePOS IDs)
- Date info (calendar metadata)

Preprocessing:

- Aggregated transactional booking data to theatre-day level
- Deduplicated visit records (kept the maximum audience count per theatre-day)
- Capped the target at the 99th percentile to limit outlier influence
- Log-transformed the target to handle right skew

Engineered features:

- Cyclical encodings of month and day-of-week (sine/cosine)
- Theatre-level statistics (historical mean, standard deviation, maximum)
- A momentum/trend factor (recent 30-day average relative to lifetime average)
- Weekend indicator
- Theatre-by-day-of-week interaction term
- Target encoding for high-cardinality categoricals (theatre ID, area, type)

Final modelling table: roughly 214K rows.

---

## Modelling Approach

- Column transformer pipeline: median imputation and scaling for numeric features, target encoding for categoricals
- Five models trained: Ridge, Random Forest, Gradient Boosting, LightGBM, and a RandomizedSearchCV-tuned XGBoost (time-series cross-validation)
- Final submission is a blended forecast: 60% XGBoost prediction and 40% rule-based estimate (theatre-by-weekday mean plus a fraction of its standard deviation)

Post-processing:

- 3-day rolling smoothing per theatre
- Holiday adjustments for specific calendar dates
- A soft floor for very low predictions

---

## Exploratory Analysis

The notebook includes a full EDA panel covering target distribution, daily and monthly trends, weekly patterns, area performance, booking correlation, autocorrelation, geospatial density, rolling averages, and outlier structure.

---

## Repository Structure

- `Cinema_Audience_Forecasting.ipynb` - full end-to-end pipeline: data loading, EDA, feature engineering, modelling, and submission
- `Cinema_Dataset/` - the competition dataset
  - individual source folders for the smaller tables (booknow and cinePOS theatres, bookings, visits, date info, ID relation, sample submission)
  - `Cinema_Complete_Dataset_Zip.zip` - the complete dataset, including `cinePOS_booking.csv` (around 88 MB), which is too large to host as a loose file
- `requirements.txt` - Python dependencies
- `leaderboard.png` - leaderboard screenshot
- `README.md` - project overview

To reproduce, unzip `Cinema_Complete_Dataset_Zip.zip` so every source table is present, then run the notebook. The notebook paths point at the Kaggle competition input directory and can be adjusted to the local `Cinema_Dataset/` folder.

---

## Disclaimer

Completed as part of an academic Kaggle competition. The dataset is included for learning and evaluation purposes only; all rights to the competition data remain with the competition organisers.
