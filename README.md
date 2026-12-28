# House Price Predictor: Data Validation and Cleaning

This project prepares the California Housing dataset for a model that predicts median house prices by district. It runs in Azure Machine Learning.

**Status:** data cleaning and feature engineering are done. Model training is next.

## Result

The cleaned dataset has 19,367 of the original 20,640 rows. Each removal has a reason:

| Step | Rows removed | Rows left | Why |
|---|---|---|---|
| Start | – | 20,640 | – |
| Missing `total_bedrooms` | 207 | 20,433 | About 1% of rows, so dropping them costs little |
| `ISLAND` category | 5 | 20,428 | Too few examples to learn from |
| Prices capped at $500,001 | 958 | 19,470 | The true values are unknown |
| Unrealistic ratios | 103 | 19,367 | For example, 132 rooms per household |

## Other decisions

- **Ratio features:** the raw room, bedroom and population columns are district totals, so they mostly measure district size. I added four ratios that describe a typical home: rooms, bedrooms and people per household, and bedrooms per room.
- **Log of the target price:** this reduces its skew from 0.81 to -0.29.
- **Fixed outlier limits:** the limits don't come from the data, so they don't leak information into the test set.
- **Location:** `ocean_proximity` will be one-hot encoded inside the training pipeline. Its categories have no natural order.

## What stood out

Location matters most between the coast and inland. The median value is about $108,000 inland and $208,000 to $220,000 in the coastal categories.

## Limitations

- The data can't support predictions for island districts or for homes worth $500,000 or more.
- `median_income` is in units of $10,000, so new inputs must use the same unit.
- Inputs beyond the outlier limits should be rejected: more than 20 rooms, 5 bedrooms or 10 people per household.

## Run it

You need an Azure Machine Learning workspace with the dataset registered as a data asset named `housing_csv`, version 1. The data isn't stored in this repo.

1. Add your workspace's `config.json`. Keep it out of Git.
2. Install the packages:
   ```sh
   pip install pandas numpy matplotlib azure-ai-ml azure-identity
   ```
3. Open `01_eda_cleaning.ipynb` and run all the cells.

## Next steps

1. Split the data into training and test sets.
2. Build a scikit-learn pipeline with one-hot encoding.
3. Train a baseline model, then compare an improved one against it.
# azure-price-predictor-model
