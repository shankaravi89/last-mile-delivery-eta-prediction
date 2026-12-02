# Last-Mile Delivery ETA and Delay-Risk Prediction

A Python machine-learning project that analyses delivery records and compares models for estimating delivery time and identifying potentially delayed orders.

## Project overview

The analysis uses a Kaggle delivery dataset with 43,739 records and 16 original variables. It explores delivery-time patterns, cleans the data, engineers distance from pickup and drop-off coordinates, and compares regression and classification models.

This was completed as part of an MSc Business Analytics group project. This repository contains a cleaned portfolio copy of my Jupyter notebook. Notebook outputs have been cleared so the repository does not embed raw sample records or bulky rendered results.

## Results reported in the project

| Task | Model | Result |
|---|---|---|
| Delivery-time regression | Tuned CatBoost Regressor | R²: 0.5375; MAE: 24.06 minutes; RMSE: 35.24 minutes |
| Delay-risk classification | Tuned CatBoost Classifier | Accuracy: 79.67%; F1-score: 0.7968 |

For classification, delivery times below 120 minutes were labelled on-time; times of 120 minutes or more were labelled delayed. These are results reported in the original project work, not a fresh run of the cleaned notebook.

## Notebook workflow

- Inspect data types, missing values, categorical values, and coordinate fields.
- Clean invalid or incomplete records and engineer pickup-to-drop-off distance.
- Prepare categorical features and compare baseline, linear, tree-based, and ensemble models.
- Tune selected regression models and evaluate delivery-time prediction.
- Reframe the task as on-time versus delayed classification and compare classifiers.

## Run the notebook

1. Download the source dataset from the [Kaggle dataset page](https://www.kaggle.com/code/nainavallurupalli/amazon-delivery-dataset-eda-regression).
2. Place the CSV in the repository root as `amazon_delivery.csv`. The dataset is not included here.
3. Install dependencies with `pip install -r requirements.txt`.
4. Open `notebooks/delivery_eta_analysis.ipynb` in Jupyter and run the cells in order.

The notebook also writes intermediate CSV files during its workflow. Do not commit those generated files.

## Notes and limitations

The dataset does not capture every operational factor that affects delivery time, such as live traffic, rider availability, or customer reachability. Treat the results as an academic modelling exercise rather than a production ETA service.