# Week 2 – Data Cleaning: Road Accident Dataset

## 1. Project Overview
This project focuses on cleaning and preprocessing a real-world road accident dataset from Kaggle.

The goal is to handle missing values, identify and treat outliers, and encode categorical variables to prepare the dataset for future machine learning tasks.

## 2. Dataset Details
- **Dataset:** US Accidents (March 2023)
- **Source:** Kaggle
- **Original dataset size:** 7,728,394 rows and 46 columns
- **Sample used:** 100,000 rows
- **Final cleaned dataset:** 100,000 rows and 146 columns

## 3. Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 4. Data Cleaning Steps

### Step 1: Data Loading
Loaded the CSV dataset using Pandas and inspected its shape, columns, and sample records.

### Step 2: Sampling
Selected a reproducible random sample of 100,000 records to make preprocessing manageable.

### Step 3: Duplicate Checking
Checked for duplicate records. No duplicate rows were found in the original dataset.

### Step 4: Missing Value Handling
- Removed `End_Lat` and `End_Lng` because they had a high percentage of missing values.
- Filled missing numerical values using the median.
- Filled missing categorical values using `"Unknown"`.
- Dropped `Weather_Timestamp` because `Start_Time` was retained.
- Filled the remaining missing values in `City` and `Description` with `"Unknown"`.

### Step 5: Outlier Treatment
Used the Interquartile Range (IQR) method to identify potential outliers in `Distance(mi)`.

Capped values above the calculated upper limit while preserving the original values in `Distance_Original`.

### Step 6: Categorical Encoding
Applied one-hot encoding using Pandas `get_dummies()` to selected categorical columns:
- Weather_Condition
- Wind_Direction
- Sunrise_Sunset
- Civil_Twilight
- Nautical_Twilight
- Astronomical_Twilight

## 5. Final Dataset
- **Rows:** 100,000
- **Columns:** 146
- **Missing values:** 0
- **Output file:** `cleaned_road_accidents.csv`

## 6. Conclusion
The road accident dataset was successfully cleaned and preprocessed. Missing values were handled, potential outliers were capped, and selected categorical features were encoded.

The resulting dataset is ready for further exploratory data analysis and future machine learning applications.

## 7. Project Files
- `Week2_Road_Accident_Data_Cleaning.ipynb` – Jupyter Notebook containing the cleaning process.
- `US_Accidents_March23.csv` – Original dataset.
- `cleaned_road_accidents.csv` – Final cleaned dataset.
- `README.md` – Project documentation.