# Random Forest Regressor – House Price Prediction

## Project Overview
This project uses a Random Forest Regressor to predict house prices based on different property features. It combines multiple Decision Trees and averages their predictions to improve performance.

## Dataset
- Dataset: Housing Price Prediction
- Records: 545
- Features: 12
- Target: `price`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Dataset Loading and Exploration
2. Data Quality Check
3. Exploratory Data Analysis (EDA)
4. Feature and Target Separation
5. One-Hot Encoding
6. Train-Test Split
7. Random Forest Model Building
8. Model Training and Prediction
9. Model Evaluation
10. Actual vs Predicted Visualization
11. Decision Tree vs Random Forest Comparison

## Model Configuration
- Algorithm: Random Forest Regressor
- Number of Trees: 100
- Train-Test Ratio: 80:20
- Random State: 42

## Model Performance

| Metric | Score |
|---|---:|
| MAE | 1,021,546.04 |
| MSE | 1,961,585,044,320.34 |
| RMSE | 1,400,565.97 |
| R2 Score | 0.6119 |

## Comparison with Decision Tree

Random Forest achieved:
- Lower MAE
- Lower RMSE
- Higher R2 Score

Therefore, Random Forest performed better than Decision Tree Regressor on this dataset.

## Conclusion
Random Forest Regressor achieved better prediction performance than Decision Tree Regressor. The ensemble learning approach helped reduce prediction errors and improve the R2 Score.

## Project Structure
- `random_forest_regressor.ipynb` – Complete implementation
- `Housing.csv` – Dataset
- `README.md` – Project documentation