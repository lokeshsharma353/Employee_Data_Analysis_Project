# Employee Data Analysis Project

## Overview
Data analysis project examining employee attrition patterns using Python and data visualization.

## Dataset
- **File**: `data/practice_dataset.csv`
- **Records**: 500+ employees
- **Features**: Age, Gender, Salary, Department, Experience, Performance Score, Attrition Status

## Project Structure
```
Employee-Data-Analysis-Project/
├── notebooks/                         # All Jupyter notebooks
│   ├── 01_data_loading_eda.ipynb
│   ├── 02_data_visualization.ipynb
│   ├── 03_data_cleaning.ipynb
│   ├── 04_feature_engineering.ipynb
│   └── 05_data_analysis.ipynb
├── data/                              # Dataset folder
│   └── practice_dataset.csv
├── requirements.txt                   # Dependencies
└── README.md                          # Updated documentation
```

## Setup
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run notebooks in order (01 → 02 → 03 → 04 → 05)

## Key Findings
- Performance score strongly correlates with attrition
- Salary differences between leavers and stayers
- Department-wise attrition patterns

## Technologies
- Python, pandas, numpy
- matplotlib, seaborn
- Jupyter notebooks

## Skills Demonstrated
- Data cleaning and preprocessing
- Exploratory data analysis
- Data visualization
- Statistical analysis
- Business insights generation