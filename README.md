# Week 2 – AI/ML Assignments

## Overview
This repository contains my Week 2 compulsory assignments for the AI and Machine Learning learning program.

The work focuses on data preprocessing, exploratory data analysis, and feature engineering using the Kaggle US Road Accidents dataset.

## Dataset
- **Dataset:** US Accidents (March 2023)
- **Source:** Kaggle – US Accidents Dataset
- **Original size:** 7,728,394 rows and 46 columns
- **Sample used:** 100,000 records

## Tasks

### 1. Data Cleaning
**Folder:** `Week-2/`

Notebook: `Week2_Road_Accident_Data_Cleaning.ipynb`

Work completed:
- Inspected the dataset and checked for duplicate records.
- Handled missing numerical values using median imputation.
- Handled missing categorical values using an `Unknown` label.
- Removed columns with a high percentage of missing values.
- Identified potential outliers using the IQR method.
- Capped unusually high distance values while preserving the original values.
- Applied one-hot encoding to selected categorical features.

**Final sample:** 100,000 rows and 146 columns, with no missing values.

### 2. Exploratory Data Analysis (EDA)
**Folder:** `EDA/`

Planned work:
- Perform exploratory analysis of road accident patterns.
- Create at least six visualisations.
- Study accident trends, weather conditions, severity, and other relevant patterns.
- Document meaningful observations and insights.

### 3. Feature Engineering
**Folder:** `Feature-Engineering/`

Planned work:
- Create at least five new features.
- Derive useful information from existing columns.
- Compare and measure the impact of engineered features.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

## Repository Structure

```text
Week2-AI-ML-Assignments/
│
├── README.md
│
├── Week-2/
│   ├── README.md
│   └── Week2_Road_Accident_Data_Cleaning.ipynb
│
├── EDA/
│   └── (EDA notebook and visualisations)
│
└── Feature-Engineering/
    └── (Feature engineering notebook)
```

## Conclusion
These assignments demonstrate practical skills in preparing real-world datasets for machine learning through data cleaning, exploratory analysis, and feature engineering.

**Status:** Data Cleaning completed. EDA and Feature Engineering are in progress.
