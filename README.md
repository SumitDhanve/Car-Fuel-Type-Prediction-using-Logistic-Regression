# Car-Fuel-Type-Prediction-using-Logistic-Regression
## Project Overview

This project focuses on predicting whether a car runs on gas (0) or diesel (1) using Logistic Regression. By analyzing car specifications such as engine size, curb weight, horsepower, and fuel system, the model identifies the factors that influence a car’s fuel type in the U.S. market.

## Dataset

Source: Car Price Dataset

Rows: 205

Columns (after cleaning): Reduced after dropping unnecessary columns

## Final Key Features Used

fueltype → Target variable (gas = 0, diesel = 1)

aspiration, carbody, drivewheel, enginelocation → Car design features

curbweight, enginesize, horsepower → Performance-related features

citympg, highwaympg → Fuel efficiency indicators

cylindernumber, enginetype, fuelsystem → Engine-specific details

## Project Workflow
1. Data Sourcing & Understanding

Explored dataset with categorical & numerical features.

Target variable: fueltype (binary classification).

2. Data Cleaning & Manipulation

Dropped irrelevant columns (car_ID, CarName, dimensions like carlength, etc.).

Encoded categorical variables into numerical values for modeling.

3. Exploratory Data Analysis (EDA)

Univariate Analysis: Histograms for numerical features, countplots for categorical features.

Bivariate Analysis: Relationships of features with fueltype.

Identified that enginesize, curbweight, and fuelsystem are important predictors of fuel type.

4. Feature Engineering & Encoding

Converted categorical features into numeric using Label Encoding / One-Hot Encoding.

Checked multicollinearity among predictors.

5. Model Preparation & Split

Train-Test Split: 80% training, 20% testing.

6. Model Building

Implemented Logistic Regression to classify cars as gas or diesel.

7. Model Evaluation

Metrics Used:

Accuracy Score

Confusion Matrix

Precision, Recall, F1-score (via Classification Report)

## Results

The model achieved good classification accuracy in predicting fuel type.

Key Influencing Factors:

Engine Size (enginesize)

Curb Weight (curbweight)

Horsepower (horsepower)

Fuel System (fuelsystem)

Cylinders (cylindernumber)

## Technologies Used

Python

Pandas, NumPy → Data Cleaning & Manipulation

Matplotlib, Seaborn → Data Visualization

Scikit-learn → Logistic Regression & Model Evaluation

## Future Improvements

Try Regularization (L1, L2) to improve generalization.

Compare Logistic Regression with Decision Trees and Random Forests.

Apply SMOTE / Class balancing techniques if data is imbalanced.
