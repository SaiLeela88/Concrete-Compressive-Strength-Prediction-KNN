# Concrete Compressive Strength Prediction Using KNN Regression

## 📌 Project Overview

This project focuses on predicting the compressive strength of concrete using the K-Nearest Neighbors (KNN) Regression algorithm.

The model uses different concrete ingredients, including cement, blast furnace slag, fly ash, water, superplasticizer, coarse aggregate, fine aggregate, and concrete age to predict compressive strength.

The objective is to build a Machine Learning regression model that estimates concrete compressive strength based on its composition and age.

## 🎯 Project Objectives

- Understand and analyze the Concrete Compressive Strength dataset.
- Perform Exploratory Data Analysis (EDA).
- Handle missing values and duplicate records.
- Apply feature scaling using StandardScaler.
- Implement KNN Regression using Scikit-learn.
- Evaluate model performance using regression metrics.
- Compare different KNN distance metrics.
- Predict concrete compressive strength using unseen data.

## 📂 Dataset Description

**Dataset Name:** Concrete_Data.xls

The dataset initially contains 1,030 records, eight independent variables, and one dependent variable.

### Input Features

| Feature | Description |
|---|---|
| Cement | Cement quantity |
| Blast Furnace Slag | Blast furnace slag quantity |
| Fly Ash | Fly ash quantity |
| Water | Water quantity |
| Superplasticizer | Superplasticizer quantity |
| Coarse Aggregate | Coarse aggregate quantity |
| Fine Aggregate | Fine aggregate quantity |
| Age | Concrete age in days |

**Target Variable:** Concrete compressive strength (MPa)

The target variable represents the compressive strength of concrete measured in megapascals (MPa).

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔄 Project Workflow

### 1. Data Loading

- Imported the required Python libraries.
- Loaded the Concrete_Data.xls dataset using Pandas.
- Displayed the first few records using `head()`.

### 2. Data Understanding

- Checked the number of rows and columns.
- Examined dataset column names.
- Checked data types and dataset information.
- Generated statistical summaries using `describe()`.

### 3. Data Cleaning and Preprocessing

- Checked missing values using `isnull().sum()`.
- Identified duplicate records.
- Handled missing numerical values using median imputation.
- Removed duplicate records using `drop_duplicates()`.
- Verified the updated dataset after preprocessing.

### 4. Exploratory Data Analysis (EDA)

Performed data visualization to understand the distribution and relationships between variables.

- Visualized the distribution of concrete compressive strength using a histogram.
- Used a correlation heatmap to understand relationships between input features and the target variable.
- Analyzed numerical feature relationships.

### 5. Feature Selection

Separated the dataset into independent and dependent variables.

**Independent Variables (X):**
- Cement
- Blast Furnace Slag
- Fly Ash
- Water
- Superplasticizer
- Coarse Aggregate
- Fine Aggregate
- Age

**Dependent Variable (y):**
- Concrete Compressive Strength (MPa)

### 6. Train-Test Split

Split the dataset into training and testing sets.

- Training data: 80%
- Testing data: 20%
- Random state: 42

The training dataset was used to train the model, while the testing dataset was used to evaluate its performance on unseen observations.

### 7. Feature Scaling Using StandardScaler

Applied StandardScaler to standardize the numerical input features.

- Fitted the scaler on the training dataset.
- Transformed the training dataset.
- Transformed the testing dataset using the same scaler.

Feature scaling is important for KNN because the algorithm calculates distances between observations.

### 8. KNN Regression Model Implementation

Implemented the K-Nearest Neighbors Regression algorithm using Scikit-learn.

**Model Configuration:**

- Algorithm: KNN Regression
- Number of Neighbors (K): 5
- Distance Metric: Minkowski
- Parameter p: 2

The model uses the five nearest training observations to predict the concrete compressive strength.

### 9. Model Training

- Created the KNeighborsRegressor model.
- Trained the model using scaled training data.
- Used the trained model to learn relationships between concrete ingredients, age, and compressive strength.

### 10. Model Prediction

- Generated predictions using the testing dataset.
- Compared actual and predicted compressive strength values.
- Created a comparison DataFrame to examine prediction results.

### 11. Model Evaluation

Evaluated the model using the following regression metrics:

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted values.

**Mean Squared Error (MSE)**

Measures the average squared difference between actual and predicted values.

**Root Mean Squared Error (RMSE)**

Measures prediction error in the original unit of the target variable (MPa).

**R² Score**

Measures how well the model explains the variation in concrete compressive strength.

### 12. Actual vs Predicted Visualization

- Created a scatter plot comparing actual and predicted compressive strength.
- Added a diagonal reference line.
- Analyzed how closely predicted values matched actual values.

### 13. Comparison of Distance Metrics

Experimented with three different distance metrics in KNN Regression:

1. Minkowski
2. Manhattan
3. Chebyshev

Trained separate models using each distance metric and compared their performance using:

- MAE
- MSE
- RMSE
- R² Score

### 14. Best Distance Metric Identification

Compared the performance of all three distance metrics.

The best-performing distance metric was selected based on the lowest Mean Absolute Error (MAE).

**Best Performing Metric: Minkowski**

Minkowski achieved the best overall results among the three tested distance metrics.

### 15. Prediction Using New/Unseen Data

Tested the trained KNN Regression model using a new concrete composition containing eight input features.

The new input data was transformed using the previously fitted StandardScaler before making predictions.

**Predicted Concrete Compressive Strength: 44.12 MPa**

## 📊 Model Performance

The KNN Regression model achieved the following evaluation results:

| Evaluation Metric | Result |
|---|---:|
| MAE | 7.1005 |
| MSE | 83.9194 |
| RMSE | 9.1608 |
| R² Score | 0.7187 |

### Performance Interpretation

- **MAE (7.1005):** The average absolute prediction error is approximately 7.10 MPa.
- **MSE (83.9194):** Represents the average squared prediction error.
- **RMSE (9.1608):** The root mean squared prediction error is approximately 9.16 MPa.
- **R² Score (0.7187):** The model explains approximately 71.87% of the variation in concrete compressive strength on the test dataset.

## 📁 Project Structure

```text
Concrete-Compressive-Strength-Prediction-KNN/
│
├── Concrete Compressive Strength Prediction .ipynb
├── Concrete_Data.xls
├── README.md
└── .gitignore
```

## 📌 Key Learnings

Through this project, I gained practical experience in:

- Understanding the K-Nearest Neighbors Regression algorithm.
- Performing Exploratory Data Analysis.
- Handling missing values and duplicate records.
- Understanding correlation between numerical features.
- Selecting independent and dependent variables.
- Applying feature scaling using StandardScaler.
- Implementing KNN Regression using Scikit-learn.
- Understanding different distance metrics.
- Evaluating regression models using MAE, MSE, RMSE, and R² Score.
- Comparing model performance.
- Predicting continuous numerical values using unseen data.

## 🏁 Conclusion

In this project, I successfully implemented the K-Nearest Neighbors (KNN) Regression algorithm to predict concrete compressive strength using the Concrete Compressive Strength dataset.

The dataset initially contained 1,030 records and eight input features. During preprocessing, I checked missing values, handled missing numerical values using median imputation, and removed 25 duplicate records.

I performed Exploratory Data Analysis, feature selection, an 80:20 train-test split, and feature scaling using StandardScaler.

The KNN Regression model was implemented using five nearest neighbors and evaluated using MAE, MSE, RMSE, and R² Score.

The model achieved an R² Score of 0.7187. I also compared Minkowski, Manhattan, and Chebyshev distance metrics, with Minkowski achieving the best overall performance.

Finally, I tested the model using an unseen data point and obtained a predicted concrete compressive strength of 44.12 MPa.

This project helped me strengthen my practical understanding of Machine Learning regression algorithms, feature scaling, distance metrics, model evaluation, and prediction.

## 👩‍💻 Author

**Sai Leela**

GitHub: https://github.com/SaiLeela88
