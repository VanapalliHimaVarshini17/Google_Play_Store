# Google Play Store Data Analysis

Exploratory Data Analysis (EDA) and visualization of the Google Play Store apps dataset using Python, Pandas, NumPy, Matplotlib, and Seaborn.

---

## Project Overview

This project investigates mobile application trends on the Google Play Store across **10,841 app records** and **13 attributes** (`googleplaystore.csv`), accompanied by **64,295 user review entries** (`googleplaystore_user_reviews.csv`). Through structured data cleaning, analytical querying, and statistical visualizations, the notebook uncovers patterns in app ratings, install counts, pricing models, category dominance, and update timelines.

## Objectives

- Inspect dataset structure, data types, summary statistics, missing values, and duplicate records.
- Clean and normalize string-formatted fields (`Installs`, `Price`, and `Last Updated`) into numeric and datetime types for quantitative analysis.
- Answer targeted analytical questions regarding app categories, ratings, installs, pricing, and content ratings.
- Impute missing app ratings using category-level mean ratings.
- Communicate key findings using clear statistical visualizations.

## Features & Analysis Covered

### 1. Initial Data Exploration
- Dataset inspection (`head`, `tail`, `shape`, `columns`, `dtypes`, `describe`).
- Duplicate detection and missing-value counts and percentages across columns.
- Category distribution, unique app counts, top-rated apps, and most-reviewed apps.

### 2. Data Cleaning & Analytical Queries
- Filtering apps with more than 1 million installs and ratings above 4.5.
- Parsing and filtering `Last Updated` dates (e.g., apps updated after 2018 and most common update year).
- Comparing **Free vs. Paid** app counts, median paid app price, most common price, and most expensive apps.
- Aggregating total installs by `Category` and `Content Rating`, including total installs for `GAME` apps.
- Identifying top and bottom app categories by average rating and handling missing `Rating` values via category-wise mean imputation.

### 3. Data Visualizations
- **Distribution of App Ratings** — Histogram with KDE curve.
- **Total Installs per App Category** — Sorted bar chart.
- **Percentage of Free vs. Paid Apps** — Pie chart.
- **Relationship Between App Ratings and Installs** — Scatter plot.
- **Top 10 Most Installed Apps** — Horizontal bar chart.
- **Average Ratings Across Content Ratings** — Box plot.

## Technologies Used

- **Language:** Python 3
- **Notebook Environment:** Jupyter Notebook
- **Data Manipulation & Analysis:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Standard Library:** `re`, `datetime`

## Repository Structure

```text
Google_Play_Store/
├── project_google_playstore.ipynb     # Main EDA & visualization notebook
├── googleplaystore.csv                # Google Play Store apps dataset (10,841 rows × 13 columns)
├── googleplaystore_user_reviews.csv   # User reviews dataset (64,295 rows × 5 columns)
├── googleplaystore.xls                # CSV-formatted copy of the apps dataset
├── archive.zip                        # Original compressed dataset archive
├── license.txt                        # Dataset license (CC BY 3.0)
├── .gitignore                         # Git ignore rules
└── README.md                          # Project documentation
```

## Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/VanapalliHimaVarshini17/Google_Play_Store.git
   cd Google_Play_Store
   ```

2. **Create and activate a virtual environment (optional, recommended)**
   ```bash
   python -m venv .venv
   # On Windows:
   .venv\Scripts\activate
   # On macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install required dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

## Execution Instructions

1. Launch Jupyter Notebook from the project root:
   ```bash
   jupyter notebook
   ```
2. Open `project_google_playstore.ipynb`.
3. **Dataset path note:** Cell 2 currently references a local Windows path (`C:\Users\V VARSHINI\Data_Analysis_using_Python\googleplaystore.csv`). Update that line to use the relative path before running:
   ```python
   df = pd.read_csv("googleplaystore.csv")
   ```
4. Run all cells sequentially (`Kernel` → `Restart & Run All`).

## Dataset License

The included dataset files (`googleplaystore.csv` and `googleplaystore_user_reviews.csv`) are licensed under the **Creative Commons Attribution 3.0 Unported License (CC BY 3.0)**, as specified in `license.txt`.
