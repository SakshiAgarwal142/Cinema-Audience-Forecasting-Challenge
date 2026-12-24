<div align="center">

<img src="assets/banner.png" alt="Cinema Audience Forecasting" width="100%">

<br>

<p>
  <img src="https://img.shields.io/badge/Leaderboard-Rank_19-F5B841?style=for-the-badge&labelColor=0A0F27" alt="Rank 19">
  <img src="https://img.shields.io/badge/Score-0.43979-E8833A?style=for-the-badge&labelColor=0A0F27" alt="Score 0.43979">
  <img src="https://img.shields.io/badge/Finish-Top_20-2EA043?style=for-the-badge&labelColor=0A0F27" alt="Top 20">
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-tuned-337AB7?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square" alt="LightGBM">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Kaggle-Competition-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle">
</p>

**Forecasting daily audience footfall for cinemas across India** <br>
IIT Madras &middot; Machine Learning Practice &middot; Kaggle Tournament

<a href="https://www.kaggle.com/competitions/Cinema_Audience_Forecasting_challenge">Competition</a>
&nbsp;&middot;&nbsp;
<a href="Cinema_Audience_Forecasting.ipynb">Notebook</a>
&nbsp;&middot;&nbsp;
<a href="#dataset">Dataset</a>

</div>

---

## The Result

A **top-20 finish** on the leaderboard, scoring **0.43979** across 38 submissions.

<p align="center">
  <img src="leaderboard.png" alt="Leaderboard, Sakshi Agarwal at Rank 19" width="780">
</p>

> **The core insight:** audience spikes are **supply-driven** (new theatres coming online mid-2023), while each theatre's **weekly viewing rhythm stays stable and predictable**. The winning move was to model the stable rhythm with machine learning and guard the volatile edges with a rule-based floor.

---

## The Problem

A multi-theatre panel time-series forecast: predict daily audience counts per cinema from messy, multi-source transactional data. Three forces shape the signal.

| Force | Effect |
| --- | --- |
| Weekly seasonality | Weekend footfall sits far above weekday |
| Theatre-level behaviour | Location, type and size pull each venue to its own baseline |
| Structural shift | New theatres join partway through 2023, moving the totals |

---

## The Data

Seven raw sources, stitched together with time-safe left joins.

| Source | What it holds |
| --- | --- |
| BookNow visits | Daily audience counts (the target) |
| BookNow bookings | Online ticket activity |
| CinePOS bookings | Offline ticket activity (~1.1M rows) |
| BookNow theatres | Location, type, latitude / longitude |
| CinePOS theatres | Offline theatre metadata |
| ID relation | Maps BookNow IDs to CinePOS IDs |
| Date info | Calendar metadata |

**Cleaning:** aggregate bookings to theatre-day, deduplicate visits by maximum, cap the target at the 99th percentile, log-transform to tame the skew. Final table: roughly **214K rows**.

---

## The Features

| Group | What goes in |
| --- | --- |
| Time | Cyclical month and weekday (sine / cosine), weekend flag |
| Theatre priors | Historical mean, standard deviation, maximum per theatre |
| Momentum | 30-day recent average relative to lifetime average |
| Interaction | Theatre by day-of-week |
| Encoding | Target encoding for theatre ID, area and type |

---

## The Models

Five models trained through one column-transformer pipeline (median imputation and scaling for numerics, target encoding for categoricals).

| Model | Role |
| --- | --- |
| Ridge | Linear baseline |
| Random Forest | Bagging baseline |
| Gradient Boosting | Boosting baseline |
| LightGBM | Fast gradient boosting |
| **XGBoost (tuned)** | **Final model**, RandomizedSearchCV over TimeSeriesSplit |

**Final forecast** = `0.60 x XGBoost` + `0.40 x rule-based` (theatre-by-weekday mean plus a slice of its standard deviation), then **3-day rolling smoothing**, **holiday adjustments**, and a **soft floor** on very low predictions.

---

## Exploratory Analysis

The notebook opens with a full EDA panel: target distribution, daily and monthly trends, weekly patterns, area performance, booking correlation, autocorrelation, geospatial density, rolling averages and outlier structure.

---

<h2 id="dataset">Reproducing It</h2>

<details>
<summary><b>Setup and run</b></summary>

<br>

```bash
# 1. install dependencies
pip install -r requirements.txt

# 2. unzip the full dataset (includes the 88 MB cinePOS_booking.csv)
unzip Cinema_Dataset/Cinema_Complete_Dataset_Zip.zip -d Cinema_Dataset/

# 3. open the notebook
jupyter notebook Cinema_Audience_Forecasting.ipynb
```

The notebook paths point at the Kaggle competition input directory; repoint them at the local `Cinema_Dataset/` folder to run offline.

</details>

---

## Repository Structure

```
Cinema-Audience-Forecasting-Challenge/
├─ Cinema_Audience_Forecasting.ipynb   end-to-end pipeline: EDA, features, models, submission
├─ Cinema_Dataset/                     competition data
│  ├─ booknow_*/  cinePOS_theaters/  date_info/  ...   browsable source tables
│  └─ Cinema_Complete_Dataset_Zip.zip  full set, incl. cinePOS_booking.csv (~88 MB)
├─ assets/banner.png
├─ leaderboard.png
├─ requirements.txt
└─ README.md
```

---

## Disclaimer

Completed as part of an academic Kaggle competition. The dataset is included for learning and evaluation purposes only; all rights to the competition data remain with the competition organisers.
