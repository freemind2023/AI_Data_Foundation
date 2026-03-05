# DC_Titanic_MV — Titanic Missing Value Strategy Comparison

## Project Overview
This project is part of the **AI_Data_Foundation** repository, under the **Data_Cleaning** domain.

The goal is to systematically explore, compare, and validate multiple strategies for handling missing values in the classic Titanic dataset.

## Objective
Missing data is one of the most common challenges in real-world data science. This project benchmarks the following strategies:

- **Drop** — Remove rows or columns with missing values
- **Mean / Median / Mode Imputation** — Fill with central tendency statistics
- **Forward / Backward Fill** — Propagate known values across gaps
- **KNN Imputation** — Use nearest neighbours to estimate missing values
- **Iterative Imputation (MICE)** — Model each feature with missing values as a function of others

## Folder Structure
```
DC_Titanic_MV/
├── data/
│   ├── raw/          # Original Titanic dataset (train.csv)
│   └── clean/        # Cleaned output after imputation
├── nb/               # Jupyter notebooks (analysis pipeline)
├── src/              # Reusable Python utility functions
├── rep/              # Reports and strategy notes
├── out/              # Output stats and visualisation plots
├── req.txt           # Python dependencies
└── README.md         # Project documentation
```

## Notebook Pipeline
| Notebook | Purpose |
|---|---|
| `01_understand.ipynb` | Load data, explore shape, dtypes, and distributions |
| `02_mv_analysis.ipynb` | Quantify and visualise missing values per feature |
| `03_mv_compare.ipynb` | Apply and compare imputation strategies |
| `04_validate.ipynb` | Validate cleaned data and assess strategy impact |

## Getting Started
```bash
pip install -r req.txt
jupyter notebook
```

## Dataset
Place the raw Titanic training file at:
```
data/raw/train.csv
```
Download from: https://www.kaggle.com/competitions/titanic/data

## Repository
**AI_Data_Foundation** > Data_Cleaning > DC_Titanic_MV
