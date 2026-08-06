# TCS Next-Day Return Prediction

Capstone Assignment 11.1

Can next-day returns for TCS stock be predicted from the technical, momentum, and volume indicators already sitting in the data — and if a straight line isn't enough, do some nonlinear tweaks to the oscillator-style indicators (`rs`, `mom`, `vol_bop`) recover any signal a linear model misses?

The full writeup — data cleaning, correlation analysis, and the Ridge/ElasticNet baselines — is in [notebook/tcs-linear-regression.ipynb](notebook/tcs-linear-regression.ipynb).

## Repo layout

```
data/       TCS OHLCV history + technical indicators (TCS.csv, and the source .xlsx)
notebook/   the analysis notebook
```

## Setup

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Running it

Open `notebook/tcs-linear-regression.ipynb` and run all cells — it loads `data/TCS.csv` using a path relative to the notebook's own folder, so it should work as-is from a fresh clone.
