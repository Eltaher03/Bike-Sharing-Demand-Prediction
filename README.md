# Bike Sharing Demand Prediction

**Author:** Abdelrahman Eltaher

## Abstract

This project involves the use of machine learning regression
models for forecasting hourly bike rental demand based on
historical data from Capital Bikeshare system, located in Washington,
D.C. The dataset comprises 17,379 hourly data records obtained from
2011 to 2012. Features such as weather conditions, seasonal data,
and temporal data were used for estimating the hourly bike rental
demand. Three different regression models were developed in PyCaret,
which include Linear Regression, Ridge Regression, and Random
Forest. Random Forest model performed best among all, having the R²
score of 0.9487, MAE of 24.22, and RMSE of 40.26 on the test
dataset.

## Dataset

## Dataset

The dataset was obtained from the UCI Machine Learning Repository.

- Dataset: Bike Sharing
- File: hour.csv
- Observations: 17,379
- Input features: 13
- Target variable: cnt

[Download Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

## Technologies

- Python
- PyCaret 4.0.0a8
- Pandas
- Scikit-learn
- Google Colab

## Model Comparison

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| Random Forest | 25.6329 | 42.2360 | 0.9463 |
| Ridge Regression | 107.0526 | 143.0353 | 0.3875 |
| Linear Regression | 107.0560 | 143.0388 | 0.3874 |

## Final Test Results

The Random Forest model achieved the following results on the
held-out test dataset.

| Metric | Value |
|--------|-------|
| MAE | 24.2225 |
| RMSE | 40.2595 |
| R² | 0.9487 |

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Download and extract the Bike Sharing dataset.
3. Upload hour.csv to the Colab workspace.
4. Run all notebook cells in order.

## Video Presentation



## License

This project is licensed under the MIT License.
