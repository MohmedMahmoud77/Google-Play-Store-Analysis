# Google Play Store Apps: Ratings and Install Ranges

## Student details

- **Name:** Mohamed Mahmoud
- **Student ID:**  30509252601575

## Problem

Android app developers need evidence about how app listing characteristics relate to recorded ratings and install ranges. This project explores a historical Google Play Store snapshot and summarizes patterns that developers can use as context when researching app positioning.

The analysis is descriptive. It does not claim that category, price, app size, or another listing characteristic causes ratings or installs.

## Data source

- **Dataset:** [Google Play Store Apps (Kaggle)](https://www.kaggle.com/datasets/lava18/google-play-store-apps)
- **Raw file:** `data/raw/googleplaystore.csv`
- **Raw size:** 10,841 rows and 13 columns
- **Cleaned copy:** `data/cleaned/googleplaystore_cleaned.csv`
- **Cleaning log:** `data/cleaned/cleaning_log.csv`

The raw file is kept unchanged. The cleaned copy removes 483 exact duplicate rows and one malformed row, retains missing ratings, and adds analysis-ready numeric and date columns.

## Run order

Open the repository folder in VS Code or Jupyter and run every cell in order:

1. `notebooks/01_data_understanding.ipynb`
2. `notebooks/02_data_analysis.ipynb`
3. `notebooks/03_cleaning.ipynb`
4. `notebooks/04_eda.ipynb`
5. `notebooks/05_visualization.ipynb`

Run the cleaning notebook before EDA and visualization so it creates the cleaned data file. The notebooks use relative paths and save results and charts in their outputs.

### Environment setup

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Then select the `.venv` Python kernel in VS Code and use **Run All** for each notebook in the order above.

## Key results

- The `FAMILY`, `GAME`, and `TOOLS` categories make up 37.72% of the cleaned listings.
- The median recorded rating is 4.3. Ratings are missing for 1,465 of 10,357 cleaned listings (14.15%).
- Among categories with at least 50 recorded ratings, `BOOKS_AND_REFERENCE` and `HEALTH_AND_FITNESS` have the highest median rating (4.5). `DATING` has the lowest median (4.1).
- The median install lower-bound proxy is 100,000 for free listings and 1,000 for paid listings. These values come from install thresholds such as `1,000+`, not exact download totals.
- Review count and install threshold have a strong rank association (Spearman ρ = 0.97). This does not establish causation or app quality.

See `report/eda_summary.md` for the full summary and figures. The three minute project talk is in `presentation/google_play_store_talk.pptx`.

## Limitations

- The dataset is a historical snapshot, with update dates ending in 2018. It does not describe the current Play Store.
- Install values are threshold labels. The analysis uses the number before `+` as a lower-bound proxy.
- Ratings are missing for 14.15% of cleaned listings. Rating summaries cover only apps with a recorded rating.
- Removing exact duplicates and one malformed row may affect the results. Missing current and Android versions remain unknown.
- Associations in this observational dataset do not show cause and effect.

## Recommendations

Use these results to form follow-up questions rather than as current market benchmarks. Check a newer dataset before making product decisions, compare apps within relevant categories, and treat install thresholds and missing ratings carefully.

## AI use

AI tools helped interpret the assignment instructions, draft initial analysis notebook code, and troubleshoot errors. I reviewed the saved results and will verify and adjust the analysis decisions myself. I will make sure I can explain and modify every part of the project before the individual discussion.

## Repository structure

```text
data-science-project/
├── data/
│   ├── raw/
│   └── cleaned/
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_analysis.ipynb
│   ├── 03_cleaning.ipynb
│   ├── 04_eda.ipynb
│   └── 05_visualization.ipynb
├── report/
├── presentation/
├── requirements.txt
└── README.md
```

