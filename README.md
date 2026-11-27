# BIA Lab 7 – Supervised Machine Learning: Linear Regression

**Course:** Introduction to AI – Diploma in Business Intelligence Analyst, Willis College
**Author:** Meryulis Zambrano

## Project Overview
This lab builds a supervised machine learning model that predicts product **sales** based on advertising budgets for **TV, radio and newspaper**. It uses **Linear Regression** from scikit-learn.

## Dataset
- **File:** `advertising.csv` (200 rows, 4 columns, no missing values)
- **Features (X):** `TV`, `radio`, `newspaper` – advertising spend in thousands of dollars
- **Target (y):** `sales` – sales in thousands of units

## Steps
1. **Load Dataset and EDA** – imported libraries, loaded the data, checked for null values, and visualized each feature against sales (scatter plots and pairplot).
2. **Train/Test Split** – 70% training, 30% testing (`random_state=101`).
3. **Create the Model** – `LinearRegression()` from scikit-learn.
4. **Model Training** – fitted the model on the training data only.
5. **Model Evaluation** – calculated MAE, MSE and RMSE on the test set and analyzed the residuals (scatter plot, distribution and probability plot).
6. **Retraining on Full Data** – trained a final model on all the data.
7. **Predictions and Model Persistence** – interpreted the coefficients, predicted sales for a new campaign, and saved/loaded the model with `joblib`.

## Results
| Metric | Value |
|---|---|
| MAE | 1.21 |
| MSE | 2.30 |
| RMSE | 1.52 |
| Average sales | 14.02 |

The RMSE is about 10% of the average sales, so the model performs well.

**Coefficients (final model):**
| Feature | Coefficient | Interpretation |
|---|---|---|
| TV | 0.046 | +$1,000 on TV ≈ +46 units sold |
| Radio | 0.189 | +$1,000 on Radio ≈ +189 units sold |
| Newspaper | -0.001 | Almost no effect on sales |

**New campaign prediction:** TV = 149k, Radio = 22k, Newspaper = 12k → about **13,890 units**.

## Files
- `Lesson_7_lab_sML_regression_Meryulis.ipynb` – Google Colab notebook
- `Lesson_7_lab_sML_regression_Meryulis.pdf` – notebook exported as PDF with outputs
- `advertising.csv` – dataset

## Tools
Python, Google Colab, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, SciPy, joblib
