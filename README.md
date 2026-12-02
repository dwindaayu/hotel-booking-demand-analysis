# Hotel Booking Demand Analysis

## Project Overview

This project presents an end-to-end exploratory data analysis
of hotel booking demand, cancellation patterns, pricing, and
customer behavior using Python.

The analysis compares City Hotel and Resort Hotel to identify
business opportunities, improve reservation management, and
support data-driven decision-making.

**Industry:** Hospitality and Tourism

## Project Objectives

- Analyze booking demand and seasonal trends.
- Identify factors associated with booking cancellations.
- Evaluate pricing patterns and customer behavior.
- Provide actionable business insights and recommendations.

## Dataset Description

| Attribute | Description |
|---|---|
| Dataset | Hotel Booking Demand |
| Period | July 2015 – August 2017 |
| Original Records | 119,390 |
| Original Variables | 32 |
| Cleaned Records | 119,209 |
| Hotel Types | City Hotel and Resort Hotel |
| File Format | CSV |

The dataset contains reservation information, customer
characteristics, arrival dates, booking channels,
cancellation status, and pricing information.

## Tools and Technologies

- **Python** — Data analysis
- **Pandas** — Data manipulation and cleaning
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualization
- **Jupyter Notebook** — Analysis and documentation

## Project Workflow

### 1. Data Understanding
- Dataset structure and data types
- Missing value identification
- Duplicate record investigation

### 2. Data Cleaning
- Missing value treatment
- Duplicate handling
- Invalid guest count removal
- ADR validation and outlier investigation

### 3. Feature Engineering
- Total guests and length of stay
- Arrival date
- Lead time grouping
- Stay length grouping
- Booking changes grouping

### 4. Exploratory Data Analysis
- Booking demand analysis
- Cancellation analysis
- Pricing analysis (ADR)
- Length of stay analysis
- Customer behavior analysis
- Distribution channel analysis
- Geographic market analysis

### 5. Sensitivity Analysis
- Impact of duplicate record removal
- Robustness of key analytical findings

### 6. Business Insights and Recommendations

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Bookings | 119,209 |
| City Hotel Bookings | 79,163 |
| Resort Hotel Bookings | 40,046 |
| Canceled Bookings and No-Shows | 44,199 |
| Overall Cancellation Rate | 37.08% |
| Average Daily Rate (ADR) | 101.97 |
| Average Booked Length of Stay | 3.43 nights |
| Average Lead Time | 104.11 days |

## Key Findings

- City Hotel accounted for 66.4% of total bookings
  but recorded a higher cancellation rate (41.79%)
  than Resort Hotel (27.77%).

- Cancellation rates increased from 9.60% for bookings
  made within seven days to 57.01% for bookings made
  at least 181 days in advance.

- Resort Hotel exhibited stronger seasonal pricing
  and demand fluctuations.

- Resort Hotel attracted guests with longer booked
  stays compared to City Hotel.

- Returning guests demonstrated lower cancellation
  rates than non-returning guests.

- Portugal represented the largest geographic
  source market.

## Sensitivity Analysis

A sensitivity analysis was conducted to evaluate
the impact of retaining versus removing exact
duplicate records.

| Metric | Duplicates Retained | Duplicates Removed |
|---|---:|---:|
| Total Bookings | 119,209 | 87,229 |
| Cancellation Rate | 37.08% | 27.52% |
| Average ADR | 101.97 | 106.52 |
| Average Booked Nights | 3.43 | 3.63 |
| Average Lead Time | 104.11 | 79.97 |

Although exact performance metrics changed, key
directional findings regarding hotel type and
lead time remained consistent.

Duplicate records were retained in the primary
analysis because the dataset lacks a unique
booking identifier.

## Business Recommendations

### Cancellation Management
Implement targeted reservation reminders and review
deposit policies for high-risk bookings.

### Pricing Optimization
Adjust room rates according to seasonal demand
and hotel-specific pricing patterns.

### Customer Retention
Encourage direct bookings and strengthen customer
loyalty programs.

### Targeted Marketing
Develop promotional strategies based on customer
preferences, stay duration, and geographic markets.

## Conclusion

This project demonstrates an end-to-end data analysis
workflow, from data preparation and exploratory analysis
to sensitivity testing and business recommendations.

The findings provide insights that can support hotel
reservation management, pricing strategies, customer
retention, and operational planning.

## Project Files

- **[Jupyter Notebook](Hotel_Booking_Demand.ipynb)** — Complete Python analysis covering data validation, cleaning, feature engineering, exploratory data analysis, and sensitivity analysis.
- **[Cleaned Dataset](hotel_bookings.csv)** — Processed dataset after data cleaning and feature engineering.
- **[Project Presentation](Hotel_Booking_Demand_Presentation.pdf)** — Full project documentation, visualizations, key findings, business interpretations, and recommendations.

## Data Source
**Source:** (https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand/data)

## Author

**Dwinda Ayu Prihantini**  
Data Analytics Portfolio Project  
**GitHub:** [@dwindaayu](https://github.com/dwindaayu)

This project was developed for portfolio and educational purposes to demonstrate SQL-based data preparation, business intelligence reporting, and data-driven decision-making.
