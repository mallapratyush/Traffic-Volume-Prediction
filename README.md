**Traffic Volume Prediction using Machine Learning
Overview
**
This project focuses on predicting hourly traffic volume using historical traffic and weather data. The goal is to understand how different factors such as time and environmental conditions affect traffic flow, and to build models that can make accurate predictions based on these patterns.

**Dataset**

The dataset used is the Metro Interstate Traffic Volume dataset from the UCI Machine Learning Repository. It contains 48,000+ records of traffic data collected from the I-94 highway.

**Key features include:**

Temperature

Rainfall and snowfall

Cloud coverage

Weather conditions

Date and time

Holiday indicator

The target variable is traffic volume.

**Approach**
Data Preprocessing

The dataset was cleaned by handling missing values and converting categorical variables into numerical format. The date-time column was transformed into a usable format for analysis.

Feature Engineering

Additional features were created from the date-time data, including hour of the day, day of the week, and month. These features helped capture patterns in traffic behavior.

Model Development

Three regression models were implemented and compared:

Linear Regression

Decision Tree Regression

Random Forest Regression

Each model was trained on the same dataset to ensure a fair comparison.

**Evaluation**

The models were evaluated using standard regression metrics:

R² Score

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

**Results**
Model	R² Score
Linear Regression	~0.16
Decision Tree	~0.75–0.91
Random Forest	~0.84+

Random Forest performed the best overall, as it was able to capture non-linear relationships and reduce overfitting compared to the other models.

Hyperparameter tuning was also applied to improve model performance and stability.

**Key Findings**

Traffic volume is strongly influenced by time-related features such as hour and day

Weather conditions also have a noticeable impact on traffic patterns

Linear models are limited in this context due to non-linearity in the data

Ensemble methods such as Random Forest provide more reliable predictions

**Technologies Used**

Python

pandas, NumPy

matplotlib

scikit-learn

**Conclusion
**
This project demonstrates the use of machine learning techniques to model and predict traffic volume using real-world data. Among the models tested, Random Forest provided the most consistent and accurate results.

**Future Work**

Experiment with more advanced models such as XGBoost or LSTM

Incorporate real-time data for better prediction accuracy

Deploy the model as a web-based application

Note

The performance values are based on model evaluation during development. These may vary slightly depending on data splits or parameter settings.
