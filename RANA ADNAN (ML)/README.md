#Cardiovascular Disease Risk Analysis System (EDA) 🩺💻

📝 Project Overview
This project presents an Intelligent Exploratory Data Analysis (EDA) System designed to identify critical risk factors associated with cardiovascular diseases (CVD). By analyzing a dataset of 70,000 patient records, this system provides data-driven insights into how biological markers (Blood Pressure, Cholesterol, BMI) and lifestyle habits interact to influence heart health.

🚀 Key Features & Engineering
Advanced Preprocessing: Handled unrealistic blood pressure outliers and unit conversions.

Feature Engineering: Derived BMI and Age in Years to align with clinical standards.

Predictive Insights: Identified Systolic Blood Pressure and Age Thresholds (50+) as the most significant predictors of CVD.

Statistical Visualization: Multi-dimensional dashboards using Seaborn and Matplotlib.


🛠️ Technical Challenges & Solutions
Challenge,Solution,Impact
Outliers in BP,Custom filtering for unrealistic values (ap_hi > 250).,Ensured statistical stability.
Age Format,Converted days to years and applied data binning.,Improved interpretability for medical use.
Feature Complexity,Built a high-density Correlation Heatmap.,"Quantified the ""Cascade Effect"" of BMI on BP."

📊 Sample Insights
BMI Impact: 26.4% of the high-risk population is classified as obese.

The 50-Year Threshold: A significant jump in disease probability occurs after age 50.

Primary Driver: Systolic Blood Pressure (ap_hi) shows the strongest correlation with the target variable.

📂 Project Structure
cardio_analysis.ipynb: The main Jupyter Notebook containing the full pipeline.

data/: Directory containing the medical dataset (CSV).

requirements.txt: List of Python libraries required to run the project.

Report/: Professional documentation of the findings.


