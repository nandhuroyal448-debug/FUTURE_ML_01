# FUTURE_ML_01 – Sales and Demand Forecasting

## Project Overview
This project focuses on predicting store sales using Machine Learning. It uses historical sales data to identify patterns and forecast future sales.

## Internship Details
- Internship: Future Interns
- Track: Machine Learning (ML)
- Task: Task 1 – Sales and Demand Forecasting

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset
Store Sales – Time Series Forecasting dataset from Kaggle.

Dataset period: January 2013 – August 2017.

## Project Workflow
1. Loaded and explored the dataset.
2. Checked missing values and duplicate records.
3. Converted the date column into datetime format.
4. Created time-based features such as year, month, day and weekday.
5. Visualized sales trends.
6. Prepared training and testing datasets using chronological splitting.
7. Built a Linear Regression model.
8. Added product category features using one-hot encoding.
9. Evaluated and compared both models.

## Model Performance

| Metric | Original Model | Improved Model |
|---|---:|---:|
| MAE | 477.94 | 308.29 |
| RMSE | 1044.28 | 805.76 |
| R² Score | 0.3725 | 0.6264 |

The improved model performed better than the original model.

## Project Files
- `Sales_Forecasting.ipynb` – Complete Python implementation and analysis.

## Conclusion
The project demonstrates how Machine Learning can be used for sales forecasting. Adding product category information improved the Linear Regression model's performance.

## Status
Completed
