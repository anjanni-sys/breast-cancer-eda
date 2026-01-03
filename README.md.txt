# Breast Cancer Feature Analysis

## Overview
This project analyzes the Breast Cancer Wisconsin Diagnostic dataset to identify features that differ between malignant and benign tumors using exploratory data analysis and statistical testing.

## Dataset
The dataset contains 569 samples with 30 numerical features derived from nuclear morphology measurements of breast tumors.

## What I Did
- Performed exploratory data analysis (EDA)
- Compared feature distributions between malignant and benign tumors
- Analyzed feature correlations to identify redundancy
- Used Mann–Whitney U tests to statistically validate differences

## Key Findings
- Size-related features such as radius_worst show strong differences between classes
- Shape irregularity features such as concavity_mean are significantly higher in malignant tumors
- Texture variability features like texture_se show limited discriminative power
- Many size-related features are highly correlated and redundant

## Tools Used
- Python
- pandas, numpy
- matplotlib, seaborn
- scipy

## Files
- breast_cancer_eda.ipynb – full analysis notebook
