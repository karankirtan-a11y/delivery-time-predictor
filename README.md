# Delivery Time and Late-Order Predictor for a Food-Delivery App

## Project Overview

This project uses Machine Learning to predict food delivery times and identify orders that are likely to be delivered late.

The goal is to help food-delivery operations teams estimate delivery times more accurately, identify potential delays in advance, and make better operational decisions.

The project includes two prediction tasks:
- **Regression:** Predict the actual delivery time in minutes.
- **Classification:** Predict whether an order will be delivered late or on time.

## Objectives

- Clean and preprocess raw food-order data.
- Explore factors affecting delivery time and late orders.
- Build and compare regression models.
- Build and evaluate classification models.
- Estimate delivery time with a prediction range.
- Generate warnings for potentially late orders.
- Identify the most influential features in delivery-time prediction.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Dataset

The project uses `food_orders_project.csv`, a simulated dataset containing 3,440 food orders from six Indian cities.

It includes information such as:
- City and cuisine
- Delivery distance
- Number of items and order value
- Food preparation time
- Weather and traffic conditions
- Rider and restaurant ratings
- Promised delivery time
- Actual delivery time

**Note:** This is a simulated practice dataset, not real operational data from a food-delivery platform.

## Machine Learning Models

### 1. Delivery Time Prediction (Regression)

Two regression algorithms were implemented:

- Linear Regression
- Decision Tree Regression (maximum depth = 7)

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 6.33 | 8.83 | 0.742 |
| Decision Tree Regression | 5.54 | 7.82 | 0.798 |

The Decision Tree Regressor performed better on the test dataset.

### 2. Late-Order Prediction (Classification)

Two classification algorithms were implemented:

- Logistic Regression
- Decision Tree Classification (maximum depth = 5)

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.889 | 0.848 | 0.773 | 0.809 |
| Decision Tree Classifier | 0.871 | 0.859 | 0.689 | 0.765 |

Logistic Regression achieved the higher F1-score.

## Key Findings

- Delivery distance has a positive correlation with delivery time (0.59).
- Traffic conditions are strongly associated with late deliveries.
- The three most important features for the regression tree were:
  1. Traffic score (0.351)
  2. Distance (0.320)
  3. Promised delivery time (0.221)

## Project Structure

```text
delivery-time-predictor/
│
├── delivery_predictor_project.ipynb
├── food_orders_project.csv
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/karankirtan-a11y/delivery-time-predictor.git
```

2. Navigate to the project directory:

```bash
cd delivery-time-predictor
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Open `delivery_predictor_project.ipynb` in Google Colab or Jupyter Notebook.

5. Run all cells from top to bottom.

Make sure `food_orders_project.csv` is in the same directory as the notebook.

## Conclusion

This project demonstrates how Machine Learning can be used to estimate food delivery times and identify potentially late orders.

The Decision Tree Regressor provided better delivery-time predictions, while Logistic Regression performed better at identifying late orders based on F1-score.

The project also demonstrates data cleaning, exploratory data analysis, feature engineering, model evaluation, and prediction-based decision support.
