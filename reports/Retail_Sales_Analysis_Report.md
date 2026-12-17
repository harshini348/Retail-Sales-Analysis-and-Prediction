Retail Sales Analysis and Prediction

Project Overview

This project focuses on analysing retail sales data and building machine learning models to predict sales. It uses the Superstore dataset to identify business trends, understand profitability, and evaluate different regression algorithms.

Dataset

* Source: Kaggle – Superstore Dataset
* Total Records: 9,994
* Total Features: 21

Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab
* Jupyter Notebook

Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Data visualization
5. Feature engineering and encoding
6. Machine learning model training
7. Hyperparameter tuning
8. Model evaluation and comparison

Key Business Insights

* Technology generated the highest category sales.
* The West region recorded the highest sales and profit.
* Furniture had relatively low profit compared with its sales.
* Higher discounts were associated with lower profitability.
* The fourth quarter recorded the highest sales.
* Tables, Bookcases, and Supplies recorded negative total profit.

Machine Learning Models

The following regression models were evaluated:

* Random Forest Regressor
* Decision Tree Regressor
* Gradient Boosting Regressor
* Tuned Random Forest Regressor

Best Model Results

Tuned Random Forest Regressor

Evaluation Metric	Result
MAE	195.61
RMSE	657.41
R² Score	0.268

The Tuned Random Forest achieved the best overall test-set results among the four evaluated models. However, its R² score indicates that further improvements are needed.

Project Structure

Retail_Sales_Analysis/
├── data/
├── notebooks/
├── visualizations/
├── reports/
├── models/
└── README.md

Conclusion

This project demonstrates the use of data analysis, visualization, and machine learning techniques to explore retail sales data and estimate sales values. It also highlights opportunities for improving business decisions through data-driven insights.

Future Improvements

* Improve prediction performance through additional features.
* Explore more advanced machine learning algorithms.
* Develop an interactive sales dashboard.
* Build a user-friendly sales prediction application.

⸻

Project Type: Data Science and Machine Learning