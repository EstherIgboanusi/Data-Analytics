# Bike Sharing Analysis | Washington, DC (2011–2012)

## Project overview

An exploratory analysis of daily bike-sharing rentals in Washington, DC, covering 1 January 2011 to 31 December 2012. The aim is to understand overall demand, customer mix, year-on-year changes, seasonality, weather conditions and day-of-week patterns.

## Dashboard

![Bike-sharing analysis dashboard](BIKE%20SHARING%20ANALYSIS%20Wahington%20DC%202011-2012.png)

*Dashboard image supplied with this project. Keep the PNG alongside this README for GitHub to display it.*

## Dataset and scope

- **Source workbook:** [`BIKE SALES.xlsx`](BIKE%20SALES.xlsx), worksheet `day`, Excel table `Table1`.
- **Grain:** one record per calendar day.
- **Coverage:** 731 daily observations across 2011 and 2012, including the leap day in 2012.
- **Measures:** casual rentals, registered rentals and total daily rentals.
- **Dimensions:** date, year, month, season, weekday, holiday/working-day status and weather category.
- **Additional variables:** normalised temperature, feeling temperature, humidity and windspeed.

## Key performance indicators

| Metric | Result |
|---|---:|
| Days recorded | 731 |
| Total rentals | 3,292,679 |
| Registered rentals | 2,672,662 |
| Casual rentals | 620,017 |
| Registered share | 81.2% |
| Casual share | 18.8% |
| Average rentals per day | 4,504 |

The figures are **rental counts**, not numbers of unique riders.

## Analysis workflow and methodology

The steps below describe a **reproducible analytical workflow based on the supplied workbook and dashboard**. They are not a verified log of every action originally taken to create the dashboard; the original authoring history and chart-building software are not available.

### 1. Define the analytical questions

Assess total demand and customer type, compare 2011 with 2012, rank seasons, examine weather-related differences and identify which weekdays record the most rentals.

### 2. Inspect and understand the data

Open the `day` worksheet; confirm the header row, date coverage, 731 observations and the rental-count fields. Each row represents one day. The source already contains readable season, weekday and weather labels, so no code-to-label mapping is needed for these groupings.

### 3. Prepare and check the data

Use `Date of rental` as the date field; treat rental-count columns as numbers. Check for blank dates, repeated dates, missing or negative counts and inconsistencies between `Total daily rentals` and the sum of casual plus registered rentals. Check that year and weekday labels agree with dates. The supplied dashboard does not document which, if any, cleaning operations were previously performed, so do not claim records were removed or values imputed.

### 4. Calculate the headline measures

- Days recorded: count the dated rows.
- Total rentals: sum `Total daily rentals`.
- Casual rentals: sum `Casual customer rentals`.
- Registered rentals: sum `Registered customer rentals`.
- Reconcile: total rentals = casual + registered rentals.
- Calculate segment share as segment rentals divided by all rentals.

In Excel, these can be reproduced with `COUNTA`, `SUM` and division, or with a PivotTable using **Sum** aggregation.

### 5. Aggregate for comparisons

Group by `Year`, `Season code`, `Weather category` and `Day of the week`, summing `Total daily rentals` for each category. Use totals rather than averages to match the supplied dashboard. For a fairer comparison across groups containing different numbers of days, also consider **average daily rentals** as a follow-up metric.

### 6. Build the dashboard

Present four headline KPIs and four charts: seasonal rentals, annual comparison, weather impact and weekday totals. Use clear labels and consistent rental-count units. The attached dashboard is the reference visual; its original creation tool and formatting steps cannot be confirmed from the supplied files.

### 7. Validate and interpret

Reconcile category totals against the grand total, compare the calculated values with the dashboard and interpret differences as descriptive associations, not proof of causation.

## Results and interpretation

### Annual rental comparison

| Year | Rentals |
|---|---:|
| 2011 | 1,243,103 |
| 2012 | 2,049,576 |

**Year-on-year change:** +64.9% from 2011 to 2012. This is a descriptive change, not evidence of a specific cause.

### Seasonal demand

| Season | Rentals |
|---|---:|
| Summer | 1,061,129 |
| Spring | 918,589 |
| Fall | 841,613 |
| Winter | 471,348 |

Summer has the highest total rentals; winter has the lowest. Seasonal totals combine observations from both years.

### Weather categories

| Weather condition | Rentals |
|---|---:|
| Clear, few clouds or partly cloudy | 2,257,952 |
| Misty/cloudy conditions | 996,858 |
| Light rain, light snow or similar conditions | 37,869 |

The largest aggregate number of rentals occurs on clear or partly cloudy days. Because the number of days per weather category differs, total rentals alone do not measure the effect of weather on an individual day.

### Day-of-week demand

| Day | Rentals |
|---|---:|
| Monday | 455,503 |
| Tuesday | 469,109 |
| Wednesday | 473,048 |
| Thursday | 485,395 |
| Friday | 487,790 |
| Saturday | 477,807 |
| Sunday | 444,027 |

The weekday chart shows relatively steady demand across the week, with a modest dip on Sunday.

## Recommendations

1. **Seasonal capacity:** plan for stronger summer demand and lower winter usage.
2. **Weather-responsive operations:** monitor forecasts and compare average rentals per weather category before setting staffing or bicycle availability.
3. **Customer segments:** account for the dominant registered-rental share when considering retention and commuter-focused services.
4. **Further analysis:** examine monthly trends, working-day versus non-working-day behaviour and weather-adjusted daily averages before making causal claims.

## Limitations

- The dataset covers only 2011–2012 and cannot establish present-day demand.
- Counts reflect rental transactions, not unique customers.
- Category totals are influenced by how many days fall in each group.
- This is descriptive analysis; no controlled statistical model was used here to establish causal effects.
- The workbook and image do not document the original cleaning, PivotTable or visual-design history.

## Repository files

- `README.md` — project report and methodology.
- `BIKE SALES.xlsx` — supplied daily bike-sharing data.
- `BIKE SHARING ANALYSIS Wahington DC 2011-2012.png` — supplied dashboard screenshot (original spelling retained for the image link).

## Reproduce the summary in Excel

1. Open `BIKE SALES.xlsx` and select the `day` table.
2. Insert a PivotTable, placing `Year` in Rows and `Total daily rentals` in Values (Sum).
3. Repeat with `Season code`, `Weather category` and `Day of the week` in Rows.
4. Calculate KPI sums directly from the three rental columns and count the date rows.
5. Insert column or bar charts from each grouped summary and arrange them into a dashboard.
6. Confirm that each grouped chart totals 3,292,679 rentals.

## Attribution

Analysis documentation prepared from the user-supplied workbook and dashboard image. Dataset origin and licence were not specified in the supplied materials; add the original source and any reuse terms before public redistribution.
