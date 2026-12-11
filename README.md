# Airline Operations Analytics | Data Analysis & Business Intelligence

An end-to-end analysis of U.S. domestic airline operations in 2023, using data from the Bureau of Transportation Statistics (BTS).

The project covers data extraction and cleaning with Python, dimensional modeling, and an interactive Power BI dashboard that explores flight performance, delays, cancellations, airlines, airports, routes, and aircraft.

---

## Project Overview

Airline operations generate large amounts of data every day. Analyzing it helps identify operational inefficiencies, understand flight delays, and evaluate airline performance.

### Objectives

- Analyze overall flight operations and performance.
- Evaluate airline operational performance.
- Identify airports and routes with significant delays.
- Analyze flight delays and their contributing factors.
- Explore aircraft distribution and operational activity.
- Build an interactive Power BI dashboard.

---

## Dataset

**Sources:** [Bureau of Transportation Statistics (BTS) - On-Time Reporting Carrier Performance](https://www.transtats.bts.gov/) and the FAA Aircraft Registry (aircraft details).

| | |
|---|---|
| Flights | 890,734 (2023) |
| Columns | 30 |
| Airlines | 8 |
| Airports | 15 major U.S. airports |
| Routes | 208 |
| Cancelled / Diverted | 1.18% / 0.25% |
| Flights arriving 15+ min late | 23.5% of all flights (23.8% of completed flights) |

The full raw file (`Flights_2023_Raw_Filtered.csv`, 139 MB) is kept locally and is not tracked in this repository. A 10,000-row random sample is available in `data/sample_flights.csv`.

> Scope note: the data covers 15 major airports and 8 airlines only, not all U.S. aviation.

---

## Data Preparation

Python (pandas) was used for extraction and cleaning:

- Extracting flight data and collecting additional aircraft information.
- Fixing data types and handling missing values (delay-cause columns only exist when a flight arrives 15+ minutes late).
- Organizing the data into structured tables for dimensional modeling and Power BI.

The code is in `notebooks/`.

---

## Data Modeling

A star schema with a central fact table connected to dimension tables, separating operational measurements from descriptive attributes.

| Table | Description |
|---|---|
| Fact_Flights | Main flight operations fact table |
| Dim_Aircraft | Aircraft information |
| Dim_Airline | Airline information |
| Dim_Airport | Airport information |
| Dim_Date | Date dimension |
| Dim_Route | Route information |

_Data model diagram: export it from Power BI (Model view) and add it as `images/Data_Modeling.png`._

---

## Power BI Dashboard

The dashboard (`reports/Dashboard.pbix`) provides interactive analysis of overall operations, airlines, airports, routes, delays, and aircraft.

![Dashboard 1](images/Screenshot%202026-12-05%20001724.png)

![Dashboard 2](images/Screenshot%202026-12-05%20001739.png)

![Dashboard 3](images/Screenshot%202026-12-05%20001800.png)

![Dashboard 4](images/Screenshot%202026-12-05%20001816.png)

![Dashboard 5](images/Screenshot%202026-12-05%20001836.png)

![Dashboard 6](images/Screenshot%202026-12-05%20001853.png)

![Dashboard 7](images/Screenshot%202026-12-05%20001934.png)

![Dashboard 8](images/Screenshot%202026-12-05%20001946.png)

A presentation of the full project is in `reports/Airline_Operations_Analytics_Full_Project_Presentation.pptx`.

---

## Key Findings

- **Punctuality:** 75.1% of 890,734 flights were on time, 23.5% arrived 15+ minutes late, and 1.18% were cancelled. Average departure delay is 15.8 min and average arrival delay is 9.2 min.
- **Airlines:** American (240K flights) and United (225K) are the largest carriers. Frontier (33.6%), JetBlue (30.1%) and Spirit (28.9%) have the highest delay rates, while Delta (19.2%) has the lowest.
- **Airports and routes:** LAX is the busiest origin (87K departures), followed by DEN and LAS. LAX-LAS is the busiest corridor (about 10K flights in each direction).
- **Delay causes:** Late-arriving aircraft (5.8M minutes) and carrier issues (5.4M) cause most of the 14.9M total delay minutes, then NAS (3.2M). Weather is only 0.5M.
- **Seasonality:** the delay rate peaks in summer (about 32% in July) and is lowest in November (about 14%). Flight volume is highest in summer and lowest in February.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python, pandas, Requests | Data extraction, cleaning and preparation |
| Power BI, Power Query | Transformation, modeling and dashboards |
| Dimensional modeling | Star schema for analysis |
| Git, GitHub, Git LFS | Version control and large-file storage |

---

## Repository Structure

```text
us-flights-delay-analysis-2023/
│
├── notebooks/   Data extraction and cleaning notebook(s)
├── data/        10K-row sample (full dataset not included)
├── reports/     Power BI dashboard (.pbix) and presentation (.pptx)
├── images/      Dashboard screenshots and data model
├── .gitattributes
├── .gitignore
└── README.md
```

---

## Author

**Mohamed Ashraf**

Computer Science Student | Data Analysis & Business Intelligence

Team project (NTI final project). My contribution: data cleaning and data-type fixes in Python, feature engineering, and the data dictionary.

- GitHub: [@mohamed11ashraf404](https://github.com/mohamed11ashraf404)
