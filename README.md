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

[View Eligibility Lookup Table (CSV)](screenshots/03-eligibility-lookup.csv)

### 4. Passenger Estimation

Passenger eligibility estimates are summarized across Tier 1, Tier 2, and Tier 3.

[View Passenger Estimation Results (CSV)](screenshots/04-passenger-estimation.csv)

### 5. Flight Distribution by Arrival Region

![Flight Distribution by Arrival Region](screenshots/05-arrival-region.png)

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

## What I Learned

- Data cleaning and preprocessing using R.
- Exploratory data analysis and statistical interpretation.
- Group-based analysis and eligibility rate estimation.
- Translating analytical findings into a practical lookup approach.
- Communicating data insights through structured documentation.

## Disclaimer

This project was completed as part of a Forage job simulation. It is an educational project and does not represent actual internal British Airways business operations or official passenger eligibility figures.

**Program:** British Airways Data Science Job Simulation  
**Platform:** Forage
