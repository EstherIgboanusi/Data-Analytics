# Healthcare Operations & Billing Intelligence Dashboard

**Student Portfolio Project | Week 3 Application**  
**Role:** Junior Data Analyst / Business Intelligence Analyst  
**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook and GitHub  
**Data:** Public synthetic healthcare dataset, 10,000 records and 15 original columns

## Project overview

This project explores how healthcare admission and billing records can help an organisation understand patient demand, billing patterns and operational pressure points. It uses data cleaning, feature engineering, filtering, GroupBy aggregation and visualisation to answer eight business questions. The updated notebook includes the executed analysis, written interpretations, recommendations and a more detailed conclusion.

## Business questions

1. How are admission records distributed by medical condition, hospital, gender and admission type?
2. Which medical conditions are most common, and which generate the most billing?
3. Which hospitals have the highest admission volumes and average billing?
4. How do billing patterns differ across elective, emergency and urgent admissions?
5. How does length of stay vary by medical condition and admission type?
6. Which insurers have the highest total and average billing?
7. How do age groups compare in admissions, billing and length of stay?
8. How are test results distributed across medical conditions?

## Data preparation and methods

- Inspected data types, column names, missing values and duplicate records.
- Confirmed that the original 10,000 records contained **no missing values, exact duplicate rows or negative billing amounts**. No records were removed by these checks.
- Standardised text categories and converted date and billing columns to suitable types.
- Engineered length of stay, admission year/month/quarter/weekday, weekend flag, age groups and billing bands.
- Used frequency counts, GroupBy summaries, means, medians, sums, cross-tabulations and exploratory filtering.
- Added direct comparisons for gender, hospital average billing and length of stay by admission type.

## Selected findings

| Measure | Finding |
|---|---|
| Highest medical-condition admission count | Asthma: **1,708 records** |
| Highest total billing by medical condition | Cancer |
| Highest average billing by admission type | Urgent: **25,960.83** billing units |
| Highest insurer total billing | Cigna: **52,340,171.59** billing units |
| Largest age group | 66+: **2,934 records** |
| Highest age-group average billing | 0–18: **26,579.23** billing units (164 records) |
| Highest calendar-month admission count | October: **883 records** |
| Highest abnormal-test count for a condition | Asthma: **623** |

Billing currency is not specified in the dataset. Counts refer to records, not necessarily distinct patients. Monthly totals combine observations from multiple years.

## Dashboard charts

All six required charts are displayed together below. These images are linked directly from the existing `charts/` folder in this project.

### 1. Admissions by medical condition
![Admissions by medical condition](charts/admissions_by_condition.png)

**Interpretation:** Asthma has the highest record count, with similar volumes across the six conditions. A horizontal bar chart makes the category ranking easy to compare.

### 2. Total billing by medical condition
![Total billing by medical condition](charts/billing_by_condition.png)

**Interpretation:** Cancer generates the highest total billing. Total billing reflects both record volume and billing amounts, so it should not be interpreted as cost per patient.

### 3. Average billing by admission type
![Average billing by admission type](charts/admission_type_cost.png)

**Interpretation:** Urgent admissions have the highest mean billing, followed by elective and emergency admissions. A bar chart allows a direct comparison of three category averages.

### 4. Length of stay distribution
![Length of stay distribution](charts/length_of_stay_distribution.png)

**Interpretation:** The histogram shows the spread of recorded stay durations. Monitoring length of stay can support operational review, but the chart does not identify the cause of longer stays.

### 5. Monthly admission trend
![Monthly admission trend](charts/monthly_admission_trend.png)

**Interpretation:** October has the highest calendar-month count (883), while February has the lowest (778). The chart pools all available years and is not a single-year trend.

### 6. Test results by medical condition
![Test results heatmap](charts/test_results_heatmap.png)

**Interpretation:** The heatmap compares abnormal, inconclusive and normal test-result counts across conditions. Within-condition percentages are also needed for fair comparisons.

## Business recommendations

1. Use both admission volume and total billing when planning support across medical conditions.
2. Monitor average **and** median billing by admission type.
3. Compare stay durations by condition and admission type when investigating operational pressures.
4. Track inconclusive-test **rates**, rather than counts alone.
5. Standardise hospital names and be cautious about ranking sites with few records.
6. Review insurer-level billing totals and averages separately.

## Conclusion

The project demonstrates how Python can turn a healthcare dataset into interpretable operational and financial summaries. Using pandas for cleaning, feature engineering and aggregation, together with Matplotlib and Seaborn for visualisation, the analysis examined admission demand, billing differences, length of stay, insurance providers, age groups and test results.

The findings show why management should assess multiple indicators together. High admission volume does not automatically mean the highest total billing, and averages alone do not describe the full spread of individual bills. The analysis also highlights the value of monitoring stay duration and test-result patterns as part of operational review.

Overall, the work demonstrates practical skills in preparing data, answering business questions, explaining visualisations and translating findings into recommendations relevant to a Junior Data Analyst or Business Intelligence Analyst.

## Limitations

This analysis uses a public synthetic dataset. The findings describe patterns in the records but do not establish causation. A record is not necessarily a unique patient, and monthly admission totals pool multiple years.

## Repository contents

```text
Healthcare_Operations_Analysis/
├── healthcare_analysis.ipynb              # Completed notebook with outputs
├── README.md                              # This overview and chart gallery
├── summary_report.md                      # Separate report, if uploaded
├── DATASET/
│   └── healthcare_dataset.csv
└── charts/
    ├── admissions_by_condition.png
    ├── billing_by_condition.png
    ├── admission_type_cost.png
    ├── length_of_stay_distribution.png
    ├── monthly_admission_trend.png
    └── test_results_heatmap.png
```

## Reproduce the analysis

1. Open `healthcare_analysis.ipynb` in Jupyter Notebook.
2. Ensure the notebook's dataset path points to `DATASET/healthcare_dataset.csv` when running from this repository folder. If working with the local extracted package, keep the CSV beside the notebook or update the path accordingly.
3. Run all cells and save the notebook to retain outputs. The six PNG charts are saved in `charts/`.

**Portfolio note:** This is an updated version of an existing student project, with the original repository history retained.
