# BART Ridership Analysis and Prediction

This project analyzes ridership on the San Francisco Bay Area Rapid Transit system using 2016 and 2017 data. A regression model then predicts passenger demand between station pairs.

## Dataset

BART hourly origin and destination data for 2016 and 2017, plus station information (not included).

## Results

| Model | R² | MAE | RMSE |
|---|---|---|---|
| HistGradientBoosting | 0.77 | 6.26 | 16.37 |

## Run

```
pip install -r requirements.txt
jupyter notebook bart_ridership.ipynb
```
