# 🧠 Obesity Data Analysis

This project focuses on analyzing obesity levels based on various lifestyle and demographic factors. The dataset includes information such as gender, age, weight, height, family history of overweight, and other behavioral variables.

## 📊 Project Objectives

- Perform **exploratory data analysis (EDA)** on obesity-related factors.
- Visualize **distributions, outliers**, and **relationships** between variables.
- Identify key factors associated with higher obesity levels.

## 🗃️ Dataset Overview

The dataset includes the following key columns:

- `Gender`
- `Age`, `Height`, `Weight`
- `family_history_with_overweight`
- Lifestyle factors like: `SMOKE`, `FAVC`, `FCVC`, `NCP`, `FAF`, `TUE`, etc.
- Target labels: `NObeyesdad` (obesity category), and `obesity_num` (numerical mapping)

## 📌 Key Insights

- **Gender** and **Family History of Overweight** are the most influential factors.
- **Females with a family history of overweight** are more likely to reach **Obesity Type III**.
- **Males**, even with a family history, did **not reach Obesity Type III** in this dataset.
- Features like `SMOKE` had highly imbalanced data and were excluded from the final insights.

## 📈 Visualizations

- Distribution plots for numerical and categorical features.
- Count plots to explore obesity levels by category.
- Box plots to detect outliers.
- Grouped analysis based on gender and family history.

## 🧰 Tools Used

- Python (Pandas, NumPy)
- Seaborn & Matplotlib for visualization
- Jupyter Notebook

## 📁 Files

- `Obesity.ipynb` – Jupyter Notebook with full EDA and visualizations.
- `README.md` – Project overview.
- `train.csv` - Raw Data.
## ✅ Conclusion

The analysis highlights the importance of **demographics and family history** in predicting obesity levels. Additional data is recommended to better evaluate underrepresented features like `SMOKE`.

