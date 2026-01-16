# Airfare Price Prediction Using Linear Regression (Machine Learning)

This project builds a **regression** model to predict **airfare price** based on trip details like **distance, duration, and number of stops**. It follows the standard ML workflow:

**Problem Statement → Selection of Data → Collection of Data → EDA → Train/Test Split → Model Selection → Evaluation Metric**

---

## Problem Statement
Predict the **airfare price** using flight/trip features so pricing can be estimated quickly.

**Input Features:**
- `Distance_km`
- `Duration_hr`
- `Stops`

**Output:**
- Predicted airfare price (₹ thousands)

---

## Selection of Data
**Dataset Type Used:** Structured tabular dataset (numeric features)

Why this dataset is suitable:
- Clear regression target (`Price`)
- Numeric features make modeling straightforward
- Good beginner project to understand regression workflow

---

## Collection of Data
In this project, the dataset is created inside the code as a sample dictionary and converted into a DataFrame using `pandas`.  
(The same pipeline works with real flight datasets loaded using `pd.read_csv()`.)

---

## EDA (Exploratory Data Analysis)
EDA is kept simple to verify the dataset before training:
- Check first few rows (`df.head()`)
- Confirm feature columns and target column are correct
- Understand value ranges for distance, duration, stops, and price

---

## Dividing Training and Testing
The dataset is split using `train_test_split`:

---

## Model Selection
**Model used:** Linear Regression (`sklearn.linear_model.LinearRegression`)

Why Linear Regression:
- Simple baseline model for regression
- Works well when relationships are roughly linear
- Easy to train and interpret for beginners

---

## Evaluation Metric (Used in this Project)
This project uses **R² Score** (`r2_score`) to evaluate the model.

Simple meaning:
- R² shows how well the model fits the test data
- Higher R² means the predictions match actual prices better

Used in code:
- `r2_score(y_test, y_pred)`

---

## Main Libraries Used (and why)

1. `pandas`  
   - Creates and manages the dataset as a DataFrame.

2. `numpy`  
   - Supports numerical operations and array handling.

3. `sklearn.model_selection.train_test_split`  
   - Splits the dataset into training and testing sets.

4. `sklearn.linear_model.LinearRegression`  
   - Trains the regression model.

5. `sklearn.metrics.r2_score`  
   - Evaluates model performance using R² score.

---

## Output
- Printed **R² Score** for model performance
- Predicted airfare price for a new input (example: `[1300, 3.0, 1]`)

---

## Developer
Grishma C.D
