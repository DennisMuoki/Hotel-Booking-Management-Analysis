# Hotel Booking Management Analysis — Python Data Analytics Project

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![Status](https://img.shields.io/badge/Status-Completed-2E8B57?style=for-the-badge)

A practical hotel-booking analysis using Python to move from raw reservation data to documented business insights about demand, cancellations, customer behaviour, seasonality, distribution channels, and estimated room revenue. This repository updates the existing project while preserving its original notebook, CSV files, and presentation report.

> **Source of truth:** [From Raw Hotel Data to Business Intelligence: A Complete Hotel Booking Analysis with Python](https://medium.com/@infolinkmuoki/from-raw-hotel-data-to-business-intelligence-a-complete-hotel-booking-analysis-with-python-80c0ed0ba006). All figures and interpretations in this README are taken from that article.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data Cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools Used](#tools-used)
- [Repository Contents](#repository-contents)
- [Conclusion](#conclusion)
- [Scope and Limitations](#scope-and-limitations)
- [Attribution](#attribution)

## Project Overview

The project examines hotel booking records for **City Hotel** and **Resort Hotel**. The documented workflow covers data inspection, missing-value treatment, duplicate handling, validation of unusual observations, feature engineering, exploratory analysis, and visual communication.

The starting dataset contained **119,390 records across 32 columns**. After exact duplicate removal, the documented working dataset contained **87,396 records**.

## Objectives

- Understand the structure and quality of the hotel-booking dataset.
- Handle missing values and duplicate records transparently.
- Improve column names and data consistency.
- Investigate unusual values and data-quality issues.
- Create calculated variables for booking and revenue analysis.
- Examine booking trends, cancellations, seasonality, hotel performance, customers, and channels.
- Build visualisations that communicate results to technical and non-technical audiences.
- Translate the findings into management recommendations.

## Dataset

The dataset includes hotel type, cancellation status, lead time, arrival dates, length of stay, guest counts, market segment, distribution channel, customer type, ADR, special requests, and related reservation fields.

| Item | Documented detail |
|---|---|
| Hotels | City Hotel and Resort Hotel |
| Initial size | 119,390 records; 32 columns |
| Duplicate occurrences | 31,994 |
| Post-deduplication size | 87,396 records |
| Published source | [Medium article](https://medium.com/@infolinkmuoki/from-raw-hotel-data-to-business-intelligence-a-complete-hotel-booking-analysis-with-python-80c0ed0ba006) |

## Data Cleaning

The analysis followed a documented quality and preparation workflow:

1. Inspected the data with `head()`, `tail()`, `shape`, `info()`, `dtypes`, `describe()`, and `describe(include="all")`.
2. Profiled missing values: `children` (4), `country` (488), `agent` (16,340), and `company` (112,593), for **129,425 missing cells** in total.
3. Removed exact duplicate rows with `drop_duplicates()`, while noting that no unique booking identifier existed to independently validate identical reservations.
4. Renamed fields such as `arrival_date_year` → `arrival_year`, `stays_in_weekend_nights` → `weekend_nights`, `is_repeated_guest` → `repeat_guest`, and `total_of_special_requests` → `special_requests`.
5. Replaced missing `children` with zero, `country` with `unknown`, and missing `agent`/`company` values with `Unknown` after nullable-type handling.
6. Converted `reservation_status_date` to datetime and combined arrival year, month, and day into `arrival_date`.
7. Calculated total guests as adults + children + babies and excluded **180 zero-guest records**.
8. Investigated zero-night bookings rather than removing them automatically: the article cites **568 Check-Out** and **13 No-Show** records for this review.
9. Reviewed unusual values, including ADR from **-6.38 to 5,400**, a maximum lead time of **737 days**, and unusually high adult counts in some group bookings.

## Analysis

### Feature engineering

- **Total Nights** = weekend nights + weekday nights
- **Total Guests** = adults + children + babies
- **Lead-time categories** = 0–30, 31–90, 91–180, 181–365, and over 365 days
- **Estimated Revenue** = ADR × Total Nights, excluding cancelled bookings for the hotel revenue comparison

### Published business-question results

| Question | Result |
|---|---|
| Which hotel receives more bookings? | City Hotel: 53,274 (61.07%); Resort Hotel: 33,956 (38.93%) |
| What share of bookings is cancelled? | 24,009 cancellations (27.52%); 63,221 not cancelled (72.48%) |
| Which hotel has the higher cancellation rate? | City Hotel: 30.10%; Resort Hotel: 23.48% |
| Which month has the most arrivals? | August: 11,242 bookings; July: 10,043; January: 4,685 |
| What is average booking lead time? | Mean approximately 79.97 days; median 49 days |
| Which market segment leads? | Online TA: 51,553 bookings (59.10%) |
| Which distribution channel leads? | TA/TO: 69,028 bookings (79.13%) |
| What is average length of stay? | 3.63 nights overall; Resort 4.39; City 3.14 |
| Do longer lead times associate with more cancellations? | Yes in the documented comparison: 16.44% for 0–30 days versus 40.78% for over 365 days; this is an association, not proof of causation. |
| Which customer type has the highest ADR? | Transient: 110.30 |
| Which hotel has higher estimated revenue? | City Hotel: approximately 12.15 million; Resort Hotel: approximately 10.82 million |
| How do special requests vary? | Contract 0.84; Transient 0.73; Group 0.65; Transient-Party 0.46 requests per booking |

## Pivot Tables

The original project is Python-based rather than an Excel PivotTable model. To support portfolio review without inventing a second analysis, the [Excel companion](Hotel_Booking_Management_Analysis.xlsx) documents the published workflow, measures, results, visualization inventory, recommendations, and limitations across separate sheets. It is explicitly **documentation-only**; the preserved notebook and CSV files remain the row-level analytical assets.

## Dashboard

The project communicates results through Python visualisations and the preserved presentation report rather than a Power BI dashboard. The article documents:

- Bar charts for hotel bookings, cancellation rates, and customer comparisons.
- A line chart for monthly booking patterns.
- Histograms for lead-time and length-of-stay distributions.
- Bar charts for market segments, distribution channels, and estimated revenue.

The charts use Matplotlib and Seaborn with titles, labelled axes, and data labels where useful. Selected article screenshots are shown below; the complete screenshot set is in [`Images/`](Images/).

![Hotel booking analysis screenshot](Images/01-hotel-analysis.png)

![Hotel booking analysis chart](Images/16-hotel-analysis.png)

![Hotel booking analysis visualization](Images/22-hotel-analysis.png)

## Key Insights

- City Hotel has the larger booking share and the higher cancellation rate.
- August and July show the highest booking volumes, while January is the lowest month reported.
- Online TA is the leading market segment, and TA/TO is the leading distribution channel.
- Resort Hotel guests stay longer on average, while City Hotel has higher estimated room revenue in the documented comparison.
- Longer lead-time categories show higher cancellation rates, but the article does not claim that lead time directly causes cancellations.
- Customer types differ in ADR and special-request levels, creating opportunities for more targeted pricing and service planning.

## Recommendations

1. Strengthen City Hotel cancellation monitoring and review confirmation and cancellation policies.
2. Prepare staffing, room allocation, and seasonal pricing around the higher July–August demand.
3. Evaluate the performance, cost, and commercial value of Online TA and TA/TO channels while maintaining a balanced channel mix.
4. Investigate deposits, reminder systems, and booking confirmations for advance bookings.
5. Review pricing and service strategies by customer type using ADR, stay length, and special requests.
6. Use estimated revenue together with length of stay and other performance indicators; do not interpret the estimate as verified financial revenue.

## Tools Used

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square) ![Jupyter%20Notebook](https://img.shields.io/badge/Jupyter%20Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)

## Repository Contents

- [`Hotel_Booking_Analysis.ipynb`](Hotel_Booking_Analysis.ipynb) — preserved Python notebook.
- [`hotel_bookings.csv`](hotel_bookings.csv) — preserved source CSV.
- [`Hotel_Booking_Analysis.csv`](Hotel_Booking_Analysis.csv) — preserved project CSV.
- [`Hotel_Booking_Presentation_Report.pptx`](Hotel_Booking_Presentation_Report.pptx) — preserved presentation report.
- [`Hotel_Booking_Management_Analysis.xlsx`](Hotel_Booking_Management_Analysis.xlsx) — documentation-only Excel companion.
- [`Images/`](Images/) — article screenshots organized for GitHub.
- [`ATTRIBUTION.md`](ATTRIBUTION.md) — source-image mapping and scope notes.

## Conclusion

This project demonstrates a complete Python analytics workflow: inspect the raw data, investigate quality issues, clean with context, engineer useful measures, answer business questions, visualise patterns, and translate results into operational recommendations. It also documents an important analytical discipline: estimated revenue, unusual values, and duplicate reservations require careful interpretation rather than unsupported assumptions.

## Scope and Limitations

The results above are limited to the published article and preserved project materials. The article notes that the dataset has no unique booking identifier for independent duplicate validation, estimated revenue is a proxy rather than actual financial revenue, and unusual ADR values were identified but not fully adjusted in the documented workflow.

## Attribution

See [`ATTRIBUTION.md`](ATTRIBUTION.md) for the original Medium article and the source URL for each repository screenshot.
