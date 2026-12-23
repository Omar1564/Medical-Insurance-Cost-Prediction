# Medical Insurance Cost Prediction

Predicting medical insurance charges with linear regression in Python.

## Data
`insurance.csv`: 1,338 rows (1 duplicate removed). Features: age, sex, BMI, children, smoker, region. Target: charges.

## Approach
1. Data cleaning and exploratory analysis
2. One-hot encoding of categorical columns
3. Feature engineering: `bmi30_smoker` (smoker with BMI of 30 or higher) and `age2` (age squared)
4. Linear regression, evaluated on a 20% test split and with 5-fold cross-validation

## Results
| Metric | Value |
|---|---|
| R² (test) | 0.905 |
| R² (5-fold CV) | 0.861 |
| MAE (test) | 2,428 |
| RMSE (test) | 4,186 |

## Key insight
Smoking has a large effect on charges, and it is much stronger for people with a BMI of 30 or higher.

## Visualizations
### Charges by smoking status
![Charges by smoking status](images/1_smoker_vs_charges.png)

### BMI vs charges
![BMI vs charges](images/2_bmi_vs_charges.png)

### Actual vs predicted charges
![Actual vs predicted charges](images/3_actual_vs_predicted.png)

## How to run
```bash
pip install pandas seaborn matplotlib scikit-learn jupyter
jupyter notebook Medical_Insurance_Cost_Prediction.ipynb
```
Place `insurance.csv` in `/content/` (Google Colab), or change the path in the notebook.

## Author
Omar Elzawawy ([GitHub](https://github.com/Omar1564))

