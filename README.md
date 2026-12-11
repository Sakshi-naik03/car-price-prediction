# Car Price Prediction

Predicts a car’s MSRP (US dollars) from its specifications using multiple linear regression, with a Streamlit web app.

## Dataset
`car_data.xlsx`: 1,610 rows and 17 columns covering 2023–2024 models from Aston Martin, Audi, BMW, Bentley, Ford, Mercedes-Benz and Nissan.

## Workflow
1. Data cleaning: dropped columns with many missing values, extracted horsepower and torque numbers, filled the remaining gaps with means
2. Exploratory analysis: pair plots, count plot and correlation heatmap
3. One-hot encoding of categorical features (36 model inputs)
4. 80/20 train-test split and linear regression
5. Feature importance using a decision tree
6. Streamlit app for interactive predictions

## Results
| Split | R² | RMSE |
|---|---|---|
| Train | 0.896 | $17,422 |
| Test | 0.920 | $16,535 |

With 5-fold cross-validation that keeps each car model in a single fold, mean R² is about 0.81. This is a better guide to performance on unseen models.

## Run locally
Requires Python 3.12.

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Files
| File | Purpose |
|---|---|
| `Car Price Prediction.ipynb` | Analysis and model training |
| `app.py` | Streamlit app |
| `linear_model.pkl` | Trained model |
| `car_data.xlsx` | Raw data |
| `data_with_pred.xlsx` | Data with predictions |
| `feature_importance.xlsx` | Scores shown in the app |
| `*.png`, `*.PNG` | Images used by the app and notebook |

## Limitations
Only seven brands are covered, and combinations of inputs that are unlike the training data can give unrealistic prices.
