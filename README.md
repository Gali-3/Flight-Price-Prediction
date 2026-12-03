# ✈️ Flight Price Prediction Using Machine Learning

## Project Overview
This project uses machine learning regression algorithms to predict flight ticket prices based on airline, journey date, source, destination, stops, departure time and other flight-related features.

## Project Objective
To analyze flight fare data, identify important price-related features, and build a predictive model that estimates flight ticket prices.

## Dataset
- Dataset: Flight_Fare.xlsx
- Original records: 10,683
- Records after preprocessing: 10,462
- Target variable: Price

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Machine Learning Algorithms
1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1773.06 | 2656.29 | 0.6616 |
| Random Forest | 674.54 | 1495.84 | 0.8927 |
| Gradient Boosting | 1251.75 | 2018.72 | 0.8045 |

**Best Performing Model:** Random Forest Regressor

## Project Structure
- `dataset/` – Dataset files
- `notebooks/` – Complete project notebook
- `models/` – Saved trained model and feature columns
- `requirements.txt` – Python dependencies

## How to Run the Project

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `notebooks/Flight_Price_Prediction.ipynb` and run the cells.

## Conclusion
Three regression algorithms were evaluated. Random Forest achieved the best performance on the test dataset, with an MAE of ₹674.54 and an R² score of 0.8927.

This project demonstrates practical skills in data preprocessing, exploratory data analysis, feature engineering, machine learning and model evaluation.