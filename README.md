# 🚀 Dual Machine Learning Pipeline Architecture

> An end-to-end implementation of regression and classification algorithms to solve real-world predictive challenges using Scikit-Learn.

## 📊 Executive Summary
This project explores the practical application of machine learning to solve two distinct problems:
1.  **Continuous Numerical Forecasting (Regression):** Predicting airline ticket prices to enable consumers to maximize travel budgets and equip airlines with reference points for dynamic pricing.
2.  **Discrete Categorization (Classification):** Classifying red wines into quality tiers based on their physicochemical properties, allowing producers to optimize fermentation parameters.

## ✨ Pipeline 1: Flight Price Prediction (Regression)
* **Objective:** Predict the continuous target variable (`Price`) based on features like airline, route, stops, and days left until departure.
* **Data Engineering:** Removed non-predictive serial columns and engineered a new `route` feature by merging source and destination cities to capture route-based pricing patterns.
* **Algorithm:** Evaluated multiple models including Linear Regression and Decision Tree Regressors.
* **Key Insight:** Flight duration and the number of days left before departure proved to be the most heavily weighted numerical features affecting final ticket pricing.

## 🍷 Pipeline 2: Red Wine Quality Prediction (Classification)
* **Objective:** Categorize wines into distinct quality tiers based on chemical inputs (e.g., pH, alcohol, residual sugar).
* **Data Engineering:** Addressed highly skewed categorical values and normalized chemical distributions to ensure unbiased model training.
* **Algorithm:** Implemented classification models (including Random Forest and SVM) to determine the chemical limits at which wine quality shifts from 'Average' to 'Good'.
* **Key Insight:** A feature importance analysis revealed that balancing specific physicochemical properties is directly correlated with higher-tier quality categorizations.

## 🛠️ Tech Stack & Methodology
* **Language:** Python
* **Data Processing:** Pandas, NumPy, KaggleHub
* **Machine Learning:** Scikit-Learn (Pipelines, ColumnTransformer, RandomForest, SVM, DecisionTrees, LogisticRegression)
* **Evaluation Metrics:** $R^2$ Score, Mean Absolute Error (MAE), Precision, Recall, F1-Score, and Confusion Matrices.

## 💡 Technical Challenges & Conclusion
The core takeaway from both pipelines is that algorithm selection must be paired with rigorous data preprocessing. Whether handling highly skewed categorical data in the wine dataset or extracting time-series elements from the flight dataset, the quality of the engineered features ultimately dictated the success of the predictive models. 

### Future Scope
Future iterations of the flight price model will incorporate temporal external data (e.g., seasonality, public holidays, global fuel index prices) to capture macroeconomic impacts on ticket pricing.

## 📥 Download & Run

If you prefer not to use the command line, you can easily download the project files:

1. **[Download the Project ZIP](https://github.com/biikashsubedi/Predictive-Modeling-Regression-Classification/archive/refs/heads/main.zip)**
2. Extract the folder to your local machine.
3. Open the folder in your preferred code editor (like VS Code).
4. Run the notebook.
   
