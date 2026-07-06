An end-to-end Machine Learning system optimized for the early prediction and classification of diabetes risk profiles. Built using robust statistical preprocessing pipelines and ensemble learning classifiers, this platform processes clinical risk factors to deliver highly accurate, localized diagnostic risk forecasts.
Core Languages: Python, Machine Learning

Data Processing Libraries: Pandas, NumPy, Scikit-Learn

Machine Learning Algorithms: SVN, KNN, Random Forest, Decision Tree, Logistic Regression

Visualization Suites: Matplotlib, Seaborn

Model Serialization: Joblib / Pickle tracking matrices

Zero-Value Treatment: Replaces biological anomalies (such as invalid 0 measurements for Blood Pressure, BMI, or Insulin) using highly accurate median value group imputations.

Feature Scaling: Uses Robust Standardization matrices to prevent dominant scale bias among features like Insulin and Blood Sugar levels.

Class Balancing Engine: Implements SMOTE (Synthetic Minority Over-sampling Technique) to eliminate class-imbalance variance, ensuring the model tracks true positives evenly.
