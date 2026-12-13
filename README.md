# British Airways – Data Science Job Simulation

**Forage Virtual Job Simulation | Data Analysis with R**

## Project Overview

This project was completed as part of the British Airways Data Science Job Simulation on Forage.

The project focuses on analyzing historical flight schedule data to understand lounge eligibility patterns and develop an estimation approach for potentially eligible passengers.

## Objectives

- Explore and understand flight schedule data.
- Perform data cleaning and preprocessing.
- Identify lounge eligibility patterns across different flight categories.
- Develop a lounge eligibility lookup table.
- Estimate potentially eligible passengers based on flight characteristics.

## Tools & Technologies

- R Programming
- RStudio
- R Markdown
- dplyr
- Microsoft Excel
- Exploratory Data Analysis (EDA)

## Methodology

1. Data inspection and preprocessing.
2. Exploratory Data Analysis.
3. Flight segmentation based on Time of Day and Haul.
4. Lounge eligibility rate calculation.
5. Development of an eight-category eligibility lookup table.
6. Estimation of eligible passengers across flight schedules.

## Flight Segmentation

Flights were categorized using two dimensions:

- **Time of Day:** Morning, Lunchtime, Afternoon, and Evening.
- **Haul:** Short and Long.

This resulted in eight flight categories for the eligibility analysis.

## Key Results

- Analyzed 10,000 flight records.
- Developed an eligibility lookup table covering eight flight categories.
- Applied the lookup approach across the full flight schedule.
- Estimated potentially eligible passengers across Tier 1, Tier 2, and Tier 3 categories.

## Project Visualizations

### 1. Flight Distribution by Time of Day

![Flight Distribution by Time of Day](screenshots/01-flight-distribution-time.png)

### 2. Flight Distribution by Haul

![Flight Distribution by Haul](screenshots/02-flight-distribution-haul.png)

### 3. Lounge Eligibility Lookup

The eligibility lookup table contains eight flight categories based on Time of Day and Haul.

[View Eligibility Lookup Table (CSV)](output/lounge_eligibility_lookup.csv)

### 4. Passenger Estimation

Passenger eligibility estimates are summarized across Tier 1, Tier 2, and Tier 3.

[View Passenger Estimation Results (CSV)](output/passenger_estimation.csv)

### 5. Flight Distribution by Arrival Region

![Flight Distribution by Arrival Region](screenshots/05-arrival-region.png)

### 6. Final Eligibility Table
[View Final Eligibility Tables (CSV)](output/final_eligibility_table.csv)

## Key Findings

### 1. Flight Distribution
- Morning accounts for the largest share of flights at 35.30%.
- Evening ranks second, accounting for 29.73% of flights.
- Lunchtime has the smallest share at 11.92%.

### 2. Flight Haul
- Short-haul flights represent 59.75% of the dataset.
- Long-haul flights account for the remaining 40.25%.
- Short-haul flights exceed long-haul flights by 1,950 flights.

### 3. Lounge Eligibility Patterns
- Short-haul flights show higher Tier 1 eligibility percentages than long-haul flights across all time periods.
- The highest Tier 1 eligibility rate is observed in Lunchtime–SHORT flights (0.3941%).
- The lowest Tier 1 eligibility rate is observed in Lunchtime–LONG flights (0.1768%).

### 4. Analytical Outcome
The analysis produced an eight-category eligibility lookup based on Time of Day and Haul. This lookup was used to estimate potentially eligible passengers across three tiers.

## Analysis Workflow

The project was conducted through the following analytical stages:

1. **Data Understanding** – Explored the flight schedule dataset and identified relevant variables.
2. **Data Cleaning and Preprocessing** – Prepared the dataset and calculated total seat capacity and passenger eligibility estimates.
3. **Exploratory Data Analysis (EDA)** – Examined flight distributions across time of day, haul type, aircraft type, and arrival region.
4. **Statistical Analysis** – Applied statistical tests to investigate differences in eligibility patterns across flight categories.
5. **Eligibility Lookup Development** – Created an eight-category lookup table based on Time of Day and Haul.
6. **Passenger Estimation** – Estimated potentially eligible passengers across Tier 1, Tier 2, and Tier 3.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Statistical Hypothesis Testing
- Data Visualization
- Data Aggregation
- Passenger Eligibility Estimation
- R Programming and R Markdown

## Conclusion

This project demonstrates how historical flight schedule data can be analyzed to identify patterns related to lounge eligibility.

The analysis highlights several important findings:

- Short-haul flights consistently show higher Tier 1 eligibility percentages than long-haul flights across all time periods.
- Morning–SHORT flights have the highest estimated number of Tier 1 eligible passengers among the eight flight categories.
- Lunchtime–SHORT flights have the highest Tier 1 eligibility rate, while Lunchtime–LONG flights have the lowest.
- Flight characteristics, particularly the combination of Time of Day and Haul, provide useful information for developing a lounge eligibility lookup table.

The resulting lookup table can serve as an estimation reference for identifying potentially eligible passengers and supporting lounge capacity planning.

The estimates in this project are analytical estimates based on the available flight schedule data and eligibility lookup rates, rather than confirmed actual lounge usage.

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world flight schedule data.
- Cleaning, transforming, and preparing datasets using R.
- Performing exploratory data analysis and statistical testing.
- Creating visualizations to communicate analytical findings.
- Developing lookup tables to support data-driven estimation.
- Translating analytical results into practical business insights.

This project strengthened my understanding of how data science can support operational analysis and business decision-making.

## What I Learned

- Data cleaning and preprocessing using R.
- Exploratory data analysis and statistical interpretation.
- Group-based analysis and eligibility rate estimation.
- Translating analytical findings into a practical lookup approach.
- Communicating data insights through structured documentation.

## Dataset Notice

The original flight schedule dataset was provided as part of the British Airways Data Science Job Simulation on Forage.

The raw dataset is not included in this public repository. The R Markdown source code is shared for educational and portfolio demonstration purposes.

To reproduce the analysis, the original dataset must be obtained through the authorized Forage program and placed in the appropriate working directory.

## Disclaimer

This project was completed as part of a Forage job simulation. It is an educational project and does not represent actual internal British Airways business operations or official passenger eligibility figures.

**Program:** British Airways Data Science Job Simulation  
**Platform:** Forage

## Project Repository

**GitHub:** [British Airways – Data Science Job Simulation](https://github.com/teyateyu/british-airways-data-science)

**Program:** British Airways Data Science Job Simulation – Forage

**Tools:** R, RStudio, R Markdown, GitHub

## Project Report

The complete analysis report is available below:

- [View PDF Report](reports/British_Airways_Report.pdf)
- [View HTML Analysis](reports/BritishAirways.html)
- [View R Markdown Source](analysis/BritishAirways.Rmd)

