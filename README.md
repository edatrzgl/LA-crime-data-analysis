# Los Angeles Crime Data Analysis (2020–Present)

A Jupyter Notebook project exploring crime data from the Los Angeles Police Department (LAPD) from 2020 to the present.

## Project Overview

This repository contains exploratory data analysis of publicly available crime records from Los Angeles. The notebook focuses on:

- Data loading and cleaning
- Understanding the structure and quality of the dataset
- Analyzing crime types and their frequency
- Investigating hourly crime patterns (with and without identity theft)
- Visualizing peak crime hours

<img width="961" height="688" alt="image" src="https://github.com/user-attachments/assets/58e8043e-740f-4424-8b24-e206a972bf54" />


## Dataset

- **File**: `Crime_Data_from_2020_to_Present.csv`
- **Source**: [Los Angeles Open Data Portal](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8) (LAPD official open data)
- **Rows**: ≈ 852,950
- **Columns**: 27
- **Key columns**:
  - `date_occurred` – date and time of the crime
  - `crime_description` – type of crime
  - `area_name` – geographic area/neighborhood
  - `victim_age`, `victim_sex`, `victim_descent`
  - `latitude`, `longitude` – location coordinates
  - `modus_operandi` – MO codes (method of operation)

**Important**: The raw CSV file is **not** included in this repository due to its large size.  
Download the dataset from the [official source](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8) and place it in the path expected by the notebook (or update the file path in the code).

## Technologies Used

- Python 3.9+
- pandas
- matplotlib
- Jupyter Notebook / JupyterLab
