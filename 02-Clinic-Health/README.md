# Climate-Sensitive Health Prediction

A machine learning project developed with Python to predict whether a health case is climate-sensitive using weather and geographical information.

Author: Oso Kehinde Jeremiah

Project Overview

The project explores how climate conditions such as temperature and rainfall relate to health outcomes. It uses a binary classification model to predict the probability of a health case being climate-sensitive.

* Training data: 3,146 rows
* Test data: 1,030 rows
* Target: is_climate_sensitive
* Notebook: Climate_Health_Full_Project.ipynb
* Predictions: climate_submission.csv

Project Workflow

The project covered:

* Business problem and dataset understanding
* Data cleaning and quality assessment
* Exploratory Data Analysis (EDA)
* Feature engineering and preprocessing
* Model development and comparison
* Model evaluation and hyperparameter tuning
* Overfitting assessment and model selection
* Business interpretation and final predictions

Models and Results

Four classification algorithms were developed and compared: Logistic Regression, Decision Tree, Random Forest and Gradient Boosting.

The tuned Gradient Boosting model was selected as the final model.

Model	ROC-AUC	Log Loss
Logistic Regression	0.837	0.473
Decision Tree	0.813	0.596
Random Forest	0.825	0.476
Gradient Boosting	0.835	0.468
Tuned Gradient Boosting	0.838	0.465

The final model demonstrated the strongest overall performance among the evaluated models.

Business Value

The model helps distinguish between health cases with lower and higher climate-sensitivity probabilities. These predictions could support health planners in prioritising climate-related health preparation and resource allocation.

Tools and Technologies

Python, JupyterLab, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

Limitations

The dataset is relatively small, and the model uses only the available weather and geographical features. Predictions should support, not replace, professional judgement.

## Project Status

Completed
