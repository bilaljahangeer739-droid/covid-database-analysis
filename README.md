# COVID-19 Data Analysis Project

## Project Overview

This project analyzes COVID-19 data using Python and Pandas to discover trends and insights from a large dataset containing information from multiple countries.

## Objectives

* Calculate total confirmed cases.
* Calculate total deaths and recoveries.
* Identify the country with the highest number of confirmed cases.
* Identify the country with the highest number of deaths.
* Analyze country-wise COVID statistics.
* Perform data grouping and sorting operations using Pandas.

## Dataset Information

The dataset contains the following columns:

* Date
* Country
* Confirmed
* Deaths
* Recovered

The dataset includes daily COVID statistics for multiple countries over a one-year period.

## Technologies Used

* Python
* Pandas
* CSV File Handling

## Pandas Functions Used

* `read_csv()`
* `head()`
* `tail()`
* `info()`
* `describe()`
* `groupby()`
* `sort_values()`

## Analysis Performed

### 1. Total Confirmed Cases

Calculated the total number of confirmed COVID cases in the dataset.

### 2. Total Deaths

Calculated the total number of deaths recorded.

### 3. Total Recoveries

Calculated the total number of recovered patients.

### 4. Country with Highest Cases

Identified the country with the highest number of confirmed cases.

### 5. Country with Highest Deaths

Identified the country with the highest number of deaths.

### 6. Country-wise Analysis

Grouped data by country to compare confirmed cases, deaths, and recoveries.

## Project Structure

```text
covid-data-analysis/
│
├── covid_large_dataset.csv
├── covid_analysis.py
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Download or clone the project repository.
2. Install the required libraries:

   ```bash
   pip install pandas
   ```
3. Run the Python file:

   ```bash
   python covid_analysis.py
   ```

## Learning Outcomes

Through this project, I learned:

* Data loading using Pandas.
* Data exploration and analysis.
* Grouping and aggregation techniques.
* Sorting and filtering data.
* Working with CSV files.
* Creating portfolio-ready data analysis projects using Python.

## Author

Bilal Jahangeer
