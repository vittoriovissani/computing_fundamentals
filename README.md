# Is competition in EU public furniture tenders declining?

Final project for *Computing Fundamentals for Social Sciences* (BSc Digital Economics and Business, Università Politecnica delle Marche), January 2026. Graded 30 cum laude.

![Single-bid contracts in EU furniture tenders, 2009–2023](single_bid_trend.png)

## Question

When a public tender receives only one bid, the buyer has no competition to compare prices against. This project asks whether single-bid contracts have become more common in EU public purchases of furniture (CPV division 391) over the last 16 years.

## Data

- EU public procurement records (yearly `data-all-YYYY.csv` extracts, read in chunks), April 2008 – April 2024.
- Kept only furniture tenders (main CPV code starting with `391`), awarded lots and winning bids, one row per lot, with valid prices.
- Result: **43,115 awarded lots** from **26,715 tenders**, worth **€3.2 billion**, aggregated into a monthly time series (193 months).

The raw yearly files are too large for GitHub and are not included; `furniture_monthly_ts_v4.csv` is the cleaned series used for the analysis.

## Method

| Step | Tool | File |
|---|---|---|
| Read the yearly files in chunks, filter, clean and aggregate by month | Python (pandas) | `extract_timeseries_v4.py` |
| Explore one year in detail (prices, bids per lot, procedure types, countries) | R (dplyr, ggplot2) and Python | `exam_project_R.R`, `exam_project_python.py` |
| Linear trend, 12-month moving average, out-of-sample forecast test | Gretl | `exam_project_gretl_Finale.inp` |

Target variable: `share_one_bid_value`, the share of awarded value won by single-bid lots.

## Results

- **Single-bid lots became far more common:** from 13% of lots in 2009 to 46% in 2023 (3-year averages: 22% in 2009–11, 40% in 2021–23).
- **By value the rise is smaller but significant:** the linear trend adds about **0.6 percentage points a year** (t ≈ 2.9, significant at 1%), from about 16% to 25% over the period. Monthly values are noisy (R² ≈ 0.04), so the trend explains the direction, not month-to-month swings.
- **Fewer bidders per lot:** the average number of bids per lot fell from 4.6 in 2009–2011 to 3.0 in 2021–2023.
- **Single-bid lots tend to be small:** they are 29% of all awarded lots but 19% of the awarded value, and their average winning price is lower in every year from 2009 to 2023 (€51k vs €85k). This is descriptive. Smaller contracts attract fewer bidders, so the gap does not show whether a single bid makes a contract cheaper or more expensive.
- **Forecast test:** trained on all months except the last 12, the trend model beat a naive "same month last year" forecast on the hold-out year (RMSE 0.114 vs 0.169, Theil's U2 = 0.68).

Caveats: 2024 covers only four months; data quality varies across countries and years; a single bid does not by itself prove a lack of competition (for example, very specialised lots).

## How to run

1. Download the yearly CSV extracts and set `DATA_DIR` in `extract_timeseries_v4.py`.
2. `python extract_timeseries_v4.py` → writes `furniture_monthly_ts_v4.csv`.
3. Open `exam_project_gretl_Finale.inp` in Gretl, in the same folder as the CSV, and run it.

## Author

Vittorio Vissani · BSc Digital Economics and Business, UnivPM
