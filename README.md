# beeskilled-data-science-internship
# Data Science with Python – BeeSkilled Internship

**Faaizah Bader** · B.E. Information Technology, MJCET Hyderabad
Online internship with BeeSkilled · 1 October 2026 – 12 November 2026

This repository contains the four projects I completed during the internship, from basic data analysis to visualization, machine learning and a final end-to-end analysis. All work was done in Google Colab using Pandas, NumPy, Matplotlib, Seaborn and Scikit-Learn.

## Projects

| Week | Project | Dataset | Tools | Key result |
| --- | --- | --- | --- | --- |
| 1 | Student Marks Analysis | Students Performance in Exams (Kaggle), 1,000 rows | Pandas, NumPy | Reading had the highest average (69.17), math the lowest (66.09) |
| 2 | COVID-19 Exploratory Data Analysis | Our World in Data COVID-19, 429,435 rows | Pandas, Matplotlib, Seaborn | 775.9 million global cases by Aug 2024; US had the most (103.4M) |
| 3 | Predicting Student Performance | Student Performance (Kaggle), 10,000 rows | Scikit-Learn | Linear Regression: R² = 0.9884, MAE = 1.647 |
| 4 | Titanic Survival Analysis (final project) | Titanic passenger data, 891 rows | Pandas, Seaborn | 74.2% of women survived vs 18.9% of men |

## Week 1 – Student Marks Analysis
Loaded and inspected the dataset, checked for missing values, duplicates, inconsistent labels and invalid scores (none found, so no rows were removed), and calculated the average, maximum and minimum score per subject with Pandas, verified with NumPy. Also calculated each student's overall average (67.77 across all students).

**Interesting fact:** Math had both extremes: at least one student scored 100 and another scored 0.

## Week 2 – COVID-19 Exploratory Data Analysis
Selected the needed columns, converted dates, and removed non-country rows (World, continents, income groups, UK regions), leaving 237 countries. Created a global trend line, a top-5 countries bar chart and multi-line chart, a correlation heatmap and a log-scale scatter plot of cases vs deaths.

**Interesting fact:** The US and China had almost the same number of cases (about 100 million each), but the US reported roughly 10 times more deaths.

## Week 3 – Predicting Student Performance
Removed 127 duplicate rows, encoded Yes/No as 1/0, split the data 80/20, trained a Linear Regression model and evaluated it on unseen test data (R² = 0.9884, MAE = 1.647).

**Interesting fact:** Previous scores predicted performance far better than anything else (correlation 0.915); sleep and practice papers barely mattered on their own.

## Week 4 – Titanic Survival Analysis (Final Project)
Handled missing data column by column (dropped Cabin, filled 2 Embarked values, left Age unfilled to avoid distortion) and analysed survival by gender, class and age. Delivered a notebook, a written report and an explanation video.

**Interesting fact:** Almost every first-class woman survived (96.8%), but only about 1 in 7 third-class men did (13.5%).

## Repository structure

    ├── README.md
    ├── Week1_Student_Marks_Analysis.ipynb
    ├── Week2_COVID19_EDA.ipynb
    ├── Week3_Student_Performance_Prediction.ipynb
    └── Week4_Titanic_Survival_Analysis.ipynb

## How to run
Open any notebook in Google Colab (File → Upload notebook). Weeks 1, 3 and 4 need their CSV uploaded to the Colab session first; Week 2 loads its data directly from the internet.

## Skills practised
Data loading and inspection · Data cleaning · Data visualization · Correlation analysis · Train-test split · Linear Regression · Model evaluation (R², MAE) · Writing observations and conclusions

## Datasets
- Students Performance in Exams – Kaggle (spscientist)
- COVID-19 Data – Our World in Data
- Student Performance (Multiple Linear Regression) – Kaggle (nikhil7280)
- Titanic passenger data – provided in the BeeSkilled Week 4 materials
