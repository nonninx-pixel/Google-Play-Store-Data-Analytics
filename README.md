# Google Play Store Data Analytics

An exploratory data analysis project investigating mobile app categories, user ratings, installation thresholds, reviews, and pricing models using Python.

**Author:** Anthony Nonso Okoye  
**Academic project:** Data Engineering | Saskatchewan Polytechnic

## Project objectives

- Prepare a real-world dataset for reliable exploratory analysis.
- Identify the categories with the most app records and highest average user ratings.
- Compare installation thresholds for free and paid apps.
- Investigate whether review count and app size are associated with ratings.
- Identify apps sharing the highest reported installation threshold.
- Translate findings into practical considerations for mobile app developers.

## Dataset and data preparation

Source: [Google Play Store Apps — lava18 on Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps).

| Metric | Value |
|---|---:|
| Original dataset | 10,841 rows × 13 columns |
| Malformed record removed | 1 |
| Exact duplicate rows removed | 483 |
| Cleaned dataset | 10,357 rows × 14 columns |
| Distinct app names | 9,659 |
| Records with valid ratings | 8,892 |

The cleaning workflow converts reviews, installation thresholds and prices to numeric formats, standardizes application size in MB, parses dates and preserves missing ratings rather than inventing values. Multiple records for the same application may remain; counts are therefore record counts unless explicitly stated otherwise.

## Tools and technologies

| Tool | Purpose |
|---|---|
| Python | Data preparation and analysis |
| Jupyter Notebook | Reproducible analytical workflow |
| Pandas | Data cleaning, aggregation and correlation |
| NumPy | Numerical processing |
| Matplotlib and Seaborn | Visualization |
| CSV | Input and cleaned-data export |

## Key findings

| Research question | Result |
|---|---|
| Which categories contain the most app records? | Family: 1,943; Game: 1,121; Tools: 843 |
| Which category has the highest average rating? | Events: 4.44/5, based on 45 rated records |
| Are free apps installed more often? | Median reported installation threshold: free 100,000 vs. paid 1,000 (100×) |
| Are reviews associated with ratings? | Pearson r = 0.0687; very weak positive linear association |
| Which apps reach the highest installation threshold? | 20 distinct app names, across 49 records, share the one-billion-installation threshold |
| Is size associated with ratings? | Pearson r = 0.0820, based on 7,424 records; very weak positive linear association |

**Overall average rating:** 4.19/5; median 4.3/5 among rated records.

## Selected visualizations

### App records by category

![App category records](img/category_counts.png)

### Free vs. paid installation thresholds

![Median installations](img/free_vs_paid_installs.png)

### App reviews and ratings

![Review and rating relationship](img/reviews_vs_rating.png)

Additional charts are available in the [img directory](img/).

## Business implications

Free-access pricing is worth exploring when wider adoption is an objective, but installation thresholds do not establish profitability. High-volume categories may be crowded and warrant competitor research. Review volume and file size alone provide little information about expected user ratings.

## Limitations

- The dataset is a historical snapshot, not a live estimate of today's app market.
- Installation figures are reported bands or thresholds, not exact downloads or current active users.
- Some ratings are missing, app names repeat and some app sizes vary by device.
- Correlation quantifies linear association; it does not demonstrate causation.
- Category averages should be understood alongside their sample sizes.

## Repository structure

```text
Google-Play-Store-Data-Analytics/
├── README.md
├── google_play_store_data_analysis.ipynb
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
└── img/
    ├── category_counts.png
    ├── rating_distribution.png
    ├── average_rating_by_category.png
    ├── reviews_vs_rating.png
    ├── free_vs_paid_installs.png
    └── size_vs_rating.png
```

## How to run

1. Clone or download the repository.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Download the dataset from the linked Kaggle source and place `googleplaystore.csv` in `data/`.
4. Start Jupyter from the repository root: `jupyter notebook`.
5. Open `google_play_store_data_analysis.ipynb` and run all cells. Charts are saved to `img/`, and the full cleaned CSV is saved to `data/`.

The public repository package excludes full source and cleaned CSVs because redistribution terms were not confirmed; the local package includes both files for reproducibility.

## Conclusion

This project demonstrates a practical end-to-end workflow for data engineering and exploratory analysis, with insight into the app marketplace and the limitations of observational data.
