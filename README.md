# Housing Price Prediction | Machine Learning & Data Engineering
This project was developed collaboratively by a team of three students. The primary objective was to build a predictive model capable of estimating residential property market values by integrating advanced data engineering processes and regression models.

Project Description
The project addresses the challenge of real estate valuation using a dataset with multiple descriptive variables. The focus is centered on transforming raw data into high-value features to improve the accuracy of supervised learning models.

Technical Highlights
Data Engineering
Various techniques were applied to ensure data integrity and quality:

Statistical Analysis: Study of the target variable and application of logarithmic transformations to normalize its distribution.

Preprocessing: Missing value management, outlier removal, and categorical variable encoding using One-Hot and Ordinal Encoding techniques.

Feature Scaling: Implementation of RobustScaler and PowerTransformer to optimize algorithm convergence.

Machine Learning
The development of the predictive model includes:

Algorithm: Selection of XGBoost for its ability to handle non-linear relationships and its efficiency with tabular data.

Optimization: Hyperparameter tuning and the use of Cross-Validation to ensure the model's generalization capabilities.

Evaluation: Monitoring error metrics to validate prediction accuracy against actual market values.

Technologies Used
Language: Python

Data Libraries: Pandas, NumPy, SciPy

Visualization: Matplotlib, Seaborn

Modeling: Scikit-learn, XGBoost
