# Project: California House Pricing Prediction

This project focuses on building machine learning models to predict the median housing price in California districts based on census data.

## Project Stages

### 1. Data Preparation (EDA and Cleaning)
* **Data Analysis:** Checked for duplicates and missing values.
* **Cleaning:** Missing values in the `total_bedrooms` feature were successfully filled using the median (`mean()` strategy).
* **Result:** Obtained a "clean" dataset ready for model training.

### 2. Feature Engineering
* **Encoding:** The categorical feature `ocean_proximity` was transformed using `OneHotEncoder`.
* **Normalization:** Logarithmic transformations were applied to features with skewed distributions (`total_rooms`, `total_bedrooms`, `population`, `households`).
* **Feature Creation:**
    - `bedroom_ratio`: The ratio of bedrooms to total rooms.
    - `household_rooms`: The number of rooms per household.
* **Scaling:** `StandardScaler` was applied to ensure optimal performance for linear models.

### 3. Modeling
Two models were trained and compared:
1. **Linear Regression**: A baseline model to evaluate linear relationships.
2. **Random Forest**: An ensemble model to capture non-linear patterns and improve prediction accuracy.

## Performance Metrics (RMSE & MAE)

| Model | RMSE | MAE | R² Score |
| :--- | :--- | :--- | :--- |
| **Linear Regression** | 69,181.44 | 49,751.77 | 0.63 |
| **Random Forest** | 49,990.14 | 32,743.48 | 0.81 |

## Conclusions
- **Random Forest** significantly outperformed Linear Regression (RMSE ~49.9k) due to its ability to capture complex patterns within the data.
- The most influential features for house pricing are `median_income` and proximity to the ocean (`<1H OCEAN`).
- Visualizations (Actual vs. Predicted, Feature Importance) are saved in the `/results/figures/` folder.

## Results Visualization

Below are the key plots comparing the models.

### Actual vs. Predicted
These plots show how close the model predictions are to real housing prices. The closer the points are to the diagonal line, the more accurate the model is.

| Linear Regression | Random Forest |
| :--- | :--- |
| ![Linear vs Actual](results/figures/linear_actual_vs_predicted.png) | ![Forest vs Actual](results/figures/forest_actual_vs_predicted.png) |

### Feature Importance
These plots demonstrate which factors contributed most significantly to the models' predictions.

![Feature Importance](results/figures/forest_feature_importance.png)