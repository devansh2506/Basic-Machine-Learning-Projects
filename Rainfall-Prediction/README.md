# Rainfall Prediction

This project aims to predict whether it will rain or not based on various weather parameters. Using a tabular weather dataset, a machine learning classification model is trained to forecast rainfall, which is a crucial task for agriculture and meteorology.

## Dataset
The dataset `train.csv` contains daily weather observations. Key features include:
- `pressure`, `maxtemp`, `temparature`, `mintemp`
- `dewpoint`, `humidity`, `cloud`, `sunshine`
- `winddirection`, `windspeed`
- Target variable: `rainfall` (1 for Rain, 0 for No Rain)

## Data Processing
- **Data Loading & Inspection:** Loaded the dataset using pandas and inspected its shape and statistical properties.
- **Data Cleaning:** Removed the redundant `id` column.
- **Exploratory Data Analysis:** Analyzed the distribution of the target variable `rainfall` to check for class imbalance.

## Model Training
The dataset features are used to train a classification model that predicts the binary target `rainfall`. Standard machine learning techniques were applied to handle the weather features and output accurate predictions.

## Conclusion
The model successfully leverages weather indicators to predict rainfall occurrences, demonstrating the effectiveness of machine learning in meteorological forecasting.
