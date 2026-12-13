# Google Play Store Apps: EDA Summary

## Question

Which app listing characteristics are associated with recorded ratings and install ranges in this historical dataset?

## Dataset and cleaning

The raw snapshot has 10,841 rows and 13 columns. The cleaned dataset has 10,357 rows and 18 columns after dropping 483 exact duplicate rows and one malformed record. The cleaning process retains missing ratings, preserves unknown version fields, infers one missing app type from a zero listed price, and adds parsed numeric and date columns. See `../data/cleaned/cleaning_log.csv` for counts and reasons.

## Findings

1. **Listings cluster in a few categories.** FAMILY, GAME, and TOOLS account for 37.72% of cleaned listings. This describes the sample composition, not category quality.
2. **Recorded ratings are generally high.** The median is 4.3, with the middle 50% between 4.0 and 4.5. Ratings are missing for 1,465 listings, or 14.15% of the cleaned data.
3. **Category medians vary modestly.** Among categories with at least 50 rated apps, BOOKS_AND_REFERENCE and HEALTH_AND_FITNESS have a median rating of 4.5, while DATING has a median of 4.1.
4. **Free and paid listings differ in this sample.** Median rating is 4.3 for free apps and 4.4 for paid apps. The median install lower-bound proxy is 100,000 for free apps and 1,000 for paid apps. Install values are thresholds, not exact counts.
5. **Reach measures move together.** Review count and install thresholds have a Spearman rank correlation of 0.97. App size and install thresholds have a moderate rank association of 0.342. Neither relationship shows cause and effect.

## Figures

### 1. Listing counts by category

![Top app categories by listing count](figures/chart_01_categories.png)

### 2. Rating distribution

![Distribution of recorded app ratings](figures/chart_02_ratings.png)

### 3. Rating distributions by app type

![Ratings for free and paid apps](figures/chart_03_type_ratings.png)

### 4. App size and install thresholds

![App size and install lower-bound proxy](figures/chart_04_size_installs.png)

### 5. Median rating by last update year

![Median rating by last updated year](figures/chart_05_update_year.png)

### 6. Rank correlations among numeric measures

![Spearman rank correlation heatmap](figures/chart_06_correlation.png)

## Limitations and recommendations

The supplied snapshot is historical and ends in 2018. Install values represent ranges, 14.15% of cleaned listings lack ratings, and the missing app size for `Varies with device` is not imputed. Use these results as exploratory context, check newer data before making current decisions, and avoid causal claims from the observed associations.
