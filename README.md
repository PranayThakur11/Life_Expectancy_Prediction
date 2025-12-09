Life Expectancy Prediction using Linear Regression

       

This project models the relationship between Life Expectancy and various socioeconomic, health, and demographic parameters using Linear Regression and Ridge Regression.
It demonstrates a complete machine learning workflow including data cleaning, exploratory data analysis, feature selection, model building, evaluation, and saving the trained model.

The contents of this project are divided into the following topics:

<b>Table of Contents</b>

1. Introduction

2. License Information

3. Python Libraries

4. Problem Statement

5. Linear Regression

6. Independent and Dependent Variables

7. Simple & Multiple Linear Regression

8. About the Dataset

9. Exploratory Data Analysis

10. Data Preprocessing

11. Model Training

12. Model Coefficients & Interpretation

13. Making Predictions

14. Regression Metrics for Model Performance
i. RMSE
ii. R² Score

15. Ridge Regression & Hyperparameter Tuning

16. Best Model Selection

17. Residual Analysis

18. Checking Overfitting / Underfitting

19. Model Assumptions

20. Saving & Loading the Model

21. Conclusion

22. References

1. Introduction

In this project, I build a machine learning model to understand and predict Life Expectancy using multiple real-world health indicators such as adult mortality, schooling, BMI, GDP per capita, etc.
The model is implemented in Python using Scikit-Learn, one of the most widely used ML libraries.
The objective is to examine both the statistical relationships and predictive capabilities of Linear Regression.

 

2. License Information

This project is made available under the Creative Commons Attribution 4.0 License.

You are free to:

Share — copy and redistribute the material

Adapt — remix, transform, and build upon the material

The work is intended solely for learning and demonstration purposes.

 

3. Python Libraries

The project uses the following major Python libraries:

NumPy – Fast numerical computations

Pandas – Data manipulation and analysis

Matplotlib / Seaborn – Data visualization

Scikit-Learn – Machine learning models and metrics

Joblib – Model serialization

All packages are listed in requirements.txt.

 

4. Problem Statement

The goal is to:

Study how different factors affect Life Expectancy

Build a regression model to predict Life Expectancy

Evaluate the model using RMSE and R² score

Improve the baseline model using Ridge Regression & GridSearchCV

This is a supervised regression problem.

5. Linear Regression

Linear Regression is a statistical technique used to estimate the linear relationship between a dependent variable (Life Expectancy) and one or more independent variables.

Types:

Simple Linear Regression – 1 feature

Multiple Linear Regression – Many features (used in this project)

6. Independent and Dependent Variables
Independent Variables (Features, X)

Examples:

* Adult mortality

* Infant deaths

* BMI

* GDP per capita

* Schooling

* HIV/AIDS prevalence

* Dependent Variable (Target, y)

* Life Expectancy

7. Simple & Multiple Linear Regression

Although EDA uses simple scatter plots to check linearity, the final model is Multiple Linear Regression, since multiple factors influence life expectancy simultaneously.

The model estimates:

Intercept (β₀)

Coefficients (β) for each feature

These parameters represent how strongly each variable influences life expectancy.
8. About the Dataset

The dataset includes health statistics from multiple countries over several years (2000–2015).
It contains variables such as:

* Alcohol consumption

* Adult mortality

* Income composition of resources

* Immunization factors

* Life expectancy (target)

Dataset shape: ~2938 rows × 22 columns

9. Exploratory Data Analysis (EDA)

EDA includes:

Checking missing values

Distribution plots

Correlation heatmap

Linearity checks for key variables

Country-wise trends

Outlier detection

Major findings:

Adult mortality, infant deaths → strong negative correlation

Schooling, GDP per capita → strong positive correlation

 

10. Data Preprocessing

Steps performed:

Handling missing values

Removing/transforming skewed variables

Scaling features using StandardScaler

Encoding categorical variables

Splitting into train/test sets

Result saved in:
processed_dataset.csv

 

11. Model Training

Models used:

Linear Regression

Ridge Regression (with cross-validation)

GridSearchCV to find best hyperparameters

12. Model Coefficients & Interpretation

Coefficients indicate the direction and strength of influence

Positive coefficient → increases life expectancy

Negative coefficient → decreases life expectancy

Example:

Schooling and GDP strongly increase life expectancy

Adult mortality significantly decreases life expectancy

13. Making Predictions

`model.predict(X_test)`

The predicted values are compared with actual values to compute metrics.

14. Regression Metrics
i. RMSE (Root Mean Squared Error)

Measures the average magnitude of prediction error.
Lower = better.

ii. R² Score

Indicates how well the model explains variance in the target.
Closer to 1 = better.

 

15. Ridge Regression & Hyperparameter Tuning

Ridge Regression introduces L2 regularization to reduce:

Overfitting

Coefficient variance

GridSearchCV is used to tune the hyperparameter alpha.

The best alpha value is chosen automatically.

 

16. Best Model Selection

Based on validation scores:

Ridge Regression performs slightly better than Linear Regression.

Final model is saved as:

best_model.joblib


 

17. Residual Analysis

* Residual plots help check:

* Linearity

* Homoscedasticity

* Model fit

Findings:

* Some heteroscedasticity exists

* Residuals widen at lower life expectancy

* Indicates some non-linear patterns in the data

 

18. Checking Overfitting / Underfitting

Typical results:

* Train R² < Test R² → Underfitting

* Can be addressed using:

* Ridge regularization

* Polynomial features

* More complex models (Random Forest, XGBoost)

19. Model Assumptions

* Linearity

* No multicollinearity

* Normality of residuals

* Homoscedasticity

* No autocorrelation

* Assumptions checked during EDA and residual analysis.

20. Saving & Loading the Model
Saving:
`joblib.dump(model, "best_model.joblib")`

Loading:
`model = joblib.load("best_model.joblib")`


 

21. Conclusion

1. Life Expectancy can be moderately predicted using Linear Regression

2. Adult mortality, infant deaths → strong negative impact

3. Schooling, GDP per capita → strong positive impact

4. Ridge Regression provides improved generalization

5. Some non-linear relationships exist, suggesting more advanced models may perform better

 

22. References

1. Andrew Ng Machine Learning Notes

2. https://en.wikipedia.org/wiki/Life_expectancy

3. https://scikit-learn.org/

4. Python Data Science Handbook — Jake VanderPlas

5. Hands-On Machine Learning with Scikit-Learn — Aurélien Géron