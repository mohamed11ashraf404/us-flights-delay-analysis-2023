# Airline Operations Analytics | Data Analysis & Business Intelligence

An end-to-end data analysis project exploring U.S. domestic airline operations during 2023 using data from the Bureau of Transportation Statistics (BTS).

The project covers data extraction and cleaning using Python, data preparation, dimensional modeling, and interactive dashboard development using Power BI to explore flight performance, delays, cancellations, airlines, airports, routes, and aircraft.

---

## Project Overview

Airline operations generate large amounts of data every day. Analyzing this data helps identify operational inefficiencies, understand flight delays, and evaluate airline performance.

This project focuses on analyzing U.S. domestic flight operations throughout 2023 to uncover patterns and performance indicators across different operational dimensions.

### Project Objectives

- Analyze overall flight operations and performance.
- Evaluate airline operational performance.
- Identify airports and routes with significant delays.
- Analyze flight delays and their contributing factors.
- Explore aircraft distribution and operational activity.
- Build an interactive Power BI dashboard.

---

## Dataset

**Source:** [Bureau of Transportation Statistics (BTS)](https://www.transtats.bts.gov/)

**Dataset:** 2023 U.S. Domestic Flight Operations.

The project includes raw flight records and cleaned analytical datasets.

### Data Model Tables

| Table | Description |
|---|---|
| Fact_Flights | Main flight operations fact table |
| Dim_Aircraft | Aircraft-related information |
| Dim_Airline | Airline information |
| Dim_Airport | Airport information |
| Dim_Date | Date dimension |
| Dim_Route | Flight route information |

---

## Data Preparation

Python was used for data extraction and cleaning as part of the initial preparation process.

The workflow includes:

- Extracting flight data and collecting additional aircraft information.
- Cleaning and preparing the extracted datasets.
- Organizing the data into structured CSV files.
- Preparing the datasets for dimensional modeling and Power BI analysis.

The extraction and cleaning code is available in the `Cleaning` folder.

---

## Data Modeling

The project uses a dimensional data model with a central fact table connected to multiple dimension tables.

The model separates operational measurements from descriptive attributes, making analysis more organized and efficient.

### Data Model

![Data Model](Photos/Data_Modeling.png)

---

## Power BI Dashboard

The dashboard provides interactive analysis across multiple areas of airline operations.

### Dashboard Screenshots

![Dashboard Screenshot 1](Photos/Screenshot%202026-12-05%20001724.png)

![Dashboard Screenshot 2](Photos/Screenshot%202026-12-05%20001739.png)

![Dashboard Screenshot 3](Photos/Screenshot%202026-12-05%20001800.png)

![Dashboard Screenshot 4](Photos/Screenshot%202026-12-05%20001816.png)

![Dashboard Screenshot 5](Photos/Screenshot%202026-12-05%20001836.png)

![Dashboard Screenshot 6](Photos/Screenshot%202026-12-05%20001853.png)

![Dashboard Screenshot 7](Photos/Screenshot%202026-12-05%20001934.png)

![Dashboard Screenshot 8](Photos/Screenshot%202026-12-05%20001946.png)

---

## Key Analytical Areas

The dashboard explores the following areas:

- **Overall Operations:** Flight activity and general operational performance.
- **Airline Performance:** Comparison of airlines based on operational indicators.
- **Airport Analysis:** Airport activity and performance.
- **Route Analysis:** Flight route patterns and performance.
- **Delay Analysis:** Departure and arrival delays and their causes.
- **Aircraft Analysis:** Aircraft distribution and operational activity.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data extraction and cleaning |
| Pandas | Data manipulation and preparation |
| Requests | Retrieving external data |
| Power BI | Interactive dashboards and data visualization |
| Power Query | Data transformation |
| CSV | Raw and cleaned data storage |
| Dimensional Modeling | Structured analytical data model |
| Git & GitHub | Version control and project documentation |
| Git LFS | Storage of large dataset files |

---

## Repository Structure

```text
Airline-Operations-Analytics/
│
├── Clean_Data/
│   ├── Dim_Aircraft.csv
│   ├── Dim_Airline.csv
│   ├── Dim_Airport.csv
│   ├── Dim_Date.csv
│   ├── Dim_Route.csv
│   └── Fact_Flights.csv
│
├── Cleaning/
│   └── Airline_Data_Extraction_and_Cleaning.ipynb
│
├── Dashboard/
│   └── Dashboard.pbix
│
├── Photos/
│   ├── Data_Modeling.png
│   └── Dashboard Screenshots
│
├── Row_Data/
│   └── Flights_2023_Raw_Filtered.csv
│
├── Video/
│
├── .gitattributes
└── README.md
```

---

## Project Outcome

This project demonstrates a complete data analysis workflow, starting with data extraction and cleaning using Python, organizing the data into structured datasets, building a dimensional data model, and developing an interactive Power BI dashboard.

It showcases practical experience in data preparation, data analysis, dimensional modeling, and business intelligence reporting using real-world airline operational data.

---

## Author

**Mohamed Ashraf**

Computer Science Student | Data Analysis & Business Intelligence

Team project (NTI final project). My contribution: data cleaning and data-type fixes in Python, feature engineering, and the data dictionary.

- GitHub: [@mohamed11ashraf404](https://github.com/mohamed11ashraf404)

---

If you find this project useful, feel free to star the repository!
